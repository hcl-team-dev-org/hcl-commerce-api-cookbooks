# Search Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Image helper wrapper created (`src/lib/imageHelpers.ts`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Facet rules (mandatory patterns)
> - Price formatting
> - Image handling

## 🔍 IMPLEMENT SEARCH

**User Command**: "implement search" OR "add product search functionality"

## What to Do

1. Find existing search input component
2. Add search handler
3. Fetch: `commerceClient.products.getProductsBySearchTerm({ searchTerm, limit: 24 })`
4. Reuse the same product card transformation from category pages
5. Display results with count
6. **Transform facets** - Search results include category facets that need friendly labels

## Basic Search Implementation

```typescript
import { useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { formatPrice, getCommerceImageUrl } from 'hcl-commerce-api-sdk';

export function SearchPage() {
  const [searchTerm, setSearchTerm] = useState('');
  const [searchResults, setSearchResults] = useState([]);
  const [facets, setFacets] = useState([]);
  const [resultCount, setResultCount] = useState(0);
  const [loading, setLoading] = useState(false);
  const [currentPage, setCurrentPage] = useState(1);
  const [activeFilters, setActiveFilters] = useState<Record<string, string[]>>({});

  const handleSearch = async (searchTerm: string, page: number = 1) => {
    if (!searchTerm.trim()) return;
    
    setLoading(true);
    try {
      const response = await commerceClient.products.getProductsBySearchTerm({
        searchTerm,
        limit: 24,
        offset: (page - 1) * 24,
        profileName: 'HCL_V2_findProductsBySearchTermWithPrice'
      });
      
      // Transform products (reuse PLP transformation)
      const products = (response.contents || []).map(transformProductForCard);
      setSearchResults(products);
      setResultCount(response.total || 0);
      setFacets(transformFacets(response.facets || []));  // Search supports facets too
    } catch (error) {
      console.error('Search failed:', error);
    } finally {
      setLoading(false);
    }
  };

  const transformProductForCard = (product: any) => {
    const offerPrice = product.price?.find(p => p.usage === 'Offer')?.value;
    const displayPrice = product.price?.find(p => p.usage === 'Display')?.value;
    
    return {
      id: product.partNumber,
      name: product.name,
      brand: product.manufacturer,
      image: getCommerceImageUrl(product.thumbnail),
      price: formatPrice(offerPrice),
      originalPrice: formatPrice(displayPrice),
      href: product.seo?.href || `/product/${product.partNumber}`,
      onSale: displayPrice !== offerPrice,
    };
  };

  return (
    <div className="container py-8">
      {/* Search input */}
      <div className="mb-8">
        <input
          type="text"
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && handleSearch(searchTerm)}
          placeholder="Search products..."
          className="w-full px-4 py-2 border rounded-lg"
        />
        <button 
          onClick={() => handleSearch(searchTerm)}
          className="mt-2 px-6 py-2 bg-primary text-primary-foreground rounded-lg"
        >
          Search
        </button>
      </div>

      {/* Results */}
      {resultCount > 0 && (
        <p className="mb-4 text-muted-foreground">
          {resultCount} results for "{searchTerm}"
        </p>
      )}

      {/* Product grid */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        {searchResults.map(product => (
          <ProductCard key={product.id} product={product} />
        ))}
      </div>
    </div>
  );
}
```

## Advanced Search with Facet Filtering

**⚠️ CRITICAL - ParentCatalogGroup Facet Special Handling:**
- Search results include a `ParentCatalogGroup` facet representing categories
- Display label: "Found in Categories"
- **Filtering requires special handling**: Use `path.tree:{categoryId}` format (NOT the raw facet value!)
- The `entry.label` contains the category name for display
- The `entry.value` must be parsed to extract the categoryId for filtering

**✅ SDK now includes facet utilities!** Import from SDK instead of writing manually:

```typescript
import { 
  extractCategoryIdFromFacet,
  formatPriceRangeLabel,
  isCategoryFacet,
  isPriceFacet,
  buildFacetParams 
} from 'hcl-commerce-api-sdk';

// Transform facets from API response using SDK utilities
const transformFacets = (facets: any[]) => 
  facets.map((facet: any) => {
    const isPrice = isPriceFacet(facet);      // ✅ SDK utility
    const isCategory = isCategoryFacet(facet); // ✅ SDK utility
    
    // Map facet names to user-friendly labels
    let displayName = facet.name;
    if (isPrice) {
      displayName = 'Price Range';
    } else if (isCategory) {
      displayName = 'Found in Categories';  // ✅ User-friendly label
    }
    
    return {
      id: facet.name,
      name: displayName,
      title: displayName,
      facetType: isCategory ? 'category' : 'standard',  // ✅ Mark category facets
      options: (facet.entry || []).map((entry: any) => ({
        id: entry.value,
        value: entry.value,
        label: isPrice ? formatPriceRangeLabel(entry.label) : entry.label,  // ✅ SDK utility
        count: Number(entry.count || 0),
        // ✅ For category facets, extract the numeric categoryId using SDK utility
        categoryId: isCategory ? extractCategoryIdFromFacet(entry.value) : undefined,
      }))
    };
  });
```

## Search with Facet Filtering Implementation

```typescript
import { buildFacetParams } from 'hcl-commerce-api-sdk';  // ✅ Use SDK utility

const [activeFilters, setActiveFilters] = useState<Record<string, string[]>>({});

// ✅ SIMPLE: Use SDK utility to build facet parameters
// Automatically handles category facets (path.tree conversion) and standard facets (decode)
const performSearch = async (searchTerm: string, currentPage: number = 1) => {
  try {
    const facetParams = buildFacetParams(activeFilters, facets);
    
    const response = await commerceClient.products.getProductsBySearchTerm({
      searchTerm,
      limit: 12,
      offset: (currentPage - 1) * 12,
      profileName: 'HCL_V2_findProductsBySearchTermWithPrice',
      facet: facetParams.length > 0 ? facetParams : undefined,
    });
    
    setSearchResults((response.contents || []).map(transformProductForCard));
    setFacets(transformFacets(response.facets || []));
    setResultCount(response.total || 0);
  } catch (error) {
    console.error('Search failed:', error);
  }
};

// Re-fetch when facets change
useEffect(() => {
  if (searchTerm) {
    performSearch(searchTerm, currentPage);
  }
}, [searchTerm, activeFilters, currentPage]);
```

## Complete Search Page with Filters

```typescript
import { useEffect, useState } from 'react';
import { useSearchParams } from 'react-router-dom';
import { commerceClient } from '@/lib/commerce';
import { 
  formatPrice, 
  getCommerceImageUrl,
  formatPriceRangeLabel,
  isPriceFacet,
  isCategoryFacet,
  buildFacetParams 
} from 'hcl-commerce-api-sdk';

export function SearchPage() {
  const [searchParams, setSearchParams] = useSearchParams();
  const [searchTerm, setSearchTerm] = useState(searchParams.get('q') || '');
  const [searchResults, setSearchResults] = useState([]);
  const [facets, setFacets] = useState([]);
  const [activeFilters, setActiveFilters] = useState<Record<string, string[]>>({});
  const [resultCount, setResultCount] = useState(0);
  const [loading, setLoading] = useState(false);
  const [currentPage, setCurrentPage] = useState(1);

  useEffect(() => {
    const query = searchParams.get('q');
    if (query && query !== searchTerm) {
      setSearchTerm(query);
      performSearch(query);
    }
  }, [searchParams]);

  const performSearch = async (term: string, page: number = 1) => {
    if (!term.trim()) return;
    
    setLoading(true);
    try {
      const facetParams = buildFacetParams(activeFilters, facets);
      
      const response = await commerceClient.products.getProductsBySearchTerm({
        searchTerm: term,
        limit: 12,
        offset: (page - 1) * 12,
        profileName: 'HCL_V2_findProductsBySearchTermWithPrice',
        facet: facetParams.length > 0 ? facetParams : undefined,
      });
      
      setSearchResults((response.contents || []).map(transformProductForCard));
      setFacets(transformFacets(response.facets || []));
      setResultCount(response.total || 0);
    } catch (error) {
      console.error('Search failed:', error);
    } finally {
      setLoading(false);
    }
  };

  const handleSearch = (term: string) => {
    setSearchTerm(term);
    setSearchParams({ q: term });
    setCurrentPage(1);
    setActiveFilters({});
    performSearch(term);
  };

  const transformProductForCard = (product: any) => {
    const offerPrice = product.price?.find(p => p.usage === 'Offer')?.value;
    const displayPrice = product.price?.find(p => p.usage === 'Display')?.value;
    
    return {
      id: product.partNumber,
      name: product.name,
      brand: product.manufacturer,
      image: getCommerceImageUrl(product.thumbnail),
      price: formatPrice(offerPrice),
      originalPrice: formatPrice(displayPrice),
      href: product.seo?.href || `/product/${product.partNumber}`,
      onSale: displayPrice !== offerPrice,
    };
  };

  const transformFacets = (facets: any[]) => 
    facets.map((facet: any) => {
      const isPrice = isPriceFacet(facet);
      const isCategory = isCategoryFacet(facet);
      
      let displayName = facet.name;
      if (isPrice) {
        displayName = 'Price Range';
      } else if (isCategory) {
        displayName = 'Found in Categories';
      }
      
      return {
        id: facet.name,
        name: displayName,
        title: displayName,
        facetType: isCategory ? 'category' : 'standard',
        options: (facet.entry || []).map((entry: any) => ({
          id: entry.value,
          value: entry.value,
          label: isPrice ? formatPriceRangeLabel(entry.label) : entry.label,
          count: Number(entry.count || 0),
        }))
      };
    });

  const handleFilterChange = (facetId: string, optionValue: string, checked: boolean) => {
    setActiveFilters(prev => {
      const newFilters = { ...prev };
      
      if (checked) {
        newFilters[facetId] = [...(newFilters[facetId] || []), optionValue];
      } else {
        newFilters[facetId] = (newFilters[facetId] || []).filter(v => v !== optionValue);
        if (newFilters[facetId].length === 0) {
          delete newFilters[facetId];
        }
      }
      
      return newFilters;
    });
    
    setCurrentPage(1);
    performSearch(searchTerm, 1);
  };

  return (
    <div className="container py-8">
      {/* Search Header */}
      <div className="mb-8">
        <div className="flex gap-4 mb-4">
          <input
            type="text"
            value={searchTerm}
            onChange={(e) => setSearchTerm(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && handleSearch(searchTerm)}
            placeholder="Search products..."
            className="flex-1 px-4 py-2 border rounded-lg"
          />
          <button 
            onClick={() => handleSearch(searchTerm)}
            className="px-6 py-2 bg-primary text-primary-foreground rounded-lg"
          >
            Search
          </button>
        </div>
        
        {resultCount > 0 && (
          <p className="text-muted-foreground">
            {resultCount} results for "{searchParams.get('q')}"
          </p>
        )}
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-4 gap-8">
        {/* Filters Sidebar */}
        {facets.length > 0 && (
          <div className="lg:col-span-1">
            <h2 className="text-lg font-semibold mb-4">Filters</h2>
            
            {facets.map(facet => (
              <div key={facet.id} className="mb-6">
                <h3 className="font-medium mb-3">{facet.name}</h3>
                <div className="space-y-2 max-h-48 overflow-y-auto">
                  {facet.options.map(option => (
                    <label key={option.id} className="flex items-center gap-2 cursor-pointer">
                      <input
                        type="checkbox"
                        checked={(activeFilters[facet.id] || []).includes(option.value)}
                        onChange={(e) => handleFilterChange(facet.id, option.value, e.target.checked)}
                        className="rounded"
                      />
                      <span className="text-sm flex-1">{option.label}</span>
                      <span className="text-xs text-muted-foreground">({option.count})</span>
                    </label>
                  ))}
                </div>
              </div>
            ))}
          </div>
        )}

        {/* Results */}
        <div className={facets.length > 0 ? "lg:col-span-3" : "lg:col-span-4"}>
          {loading ? (
            <div>Loading results...</div>
          ) : searchResults.length > 0 ? (
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
              {searchResults.map(product => (
                <div key={product.id} className="border rounded-lg p-4">
                  <img 
                    src={product.image} 
                    alt={product.name}
                    className="w-full aspect-square object-cover mb-4 rounded"
                  />
                  <h3 className="font-semibold mb-2">{product.name}</h3>
                  {product.brand && (
                    <p className="text-sm text-muted-foreground mb-2">{product.brand}</p>
                  )}
                  <div className="flex items-center gap-2">
                    <span className="font-bold">{product.price}</span>
                    {product.onSale && product.originalPrice && (
                      <span className="text-sm text-muted-foreground line-through">
                        {product.originalPrice}
                      </span>
                    )}
                  </div>
                  
                  <a 
                    href={product.href}
                    className="mt-2 block px-4 py-2 bg-primary text-primary-foreground text-center rounded hover:bg-primary/90"
                  >
                    View Details
                  </a>
                </div>
              ))}
            </div>
          ) : (
            <div className="text-center py-8">
              <p className="text-muted-foreground">
                {searchTerm ? 'No results found' : 'Enter a search term to get started'}
              </p>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}
```

## Search URL Parameters

**Handle search query in URL for better UX:**

```typescript
// Update URL when searching
const handleSearch = (term: string) => {
  setSearchTerm(term);
  setSearchParams({ q: term });
  setCurrentPage(1);
  setActiveFilters({});
  performSearch(term);
};

// Read from URL on page load
useEffect(() => {
  const query = searchParams.get('q');
  if (query && query !== searchTerm) {
    setSearchTerm(query);
    performSearch(query);
  }
}, [searchParams]);
```

## Key Points

- ✅ **ParentCatalogGroup facet** → Display as "Found in Categories"
- ✅ **Category filtering** → Use `path.tree:{categoryId}` format
- ✅ **Extract categoryId** from facet value using regex
- ✅ **Store categoryId** in transformed facet options
- ✅ **Check facetType** when building filter params
- ❌ **NEVER** pass raw ParentCatalogGroup facet values to API - won't work!

**Example API Call with Category Filter:**
```
/search/resources/api/v2/products?
  storeId=10001&
  searchTerm=luxury&
  limit=12&
  facet=path.tree:3074457345616677683&  ← Category filter (numeric ID)
  facet=price_USD:(* TO 100)             ← Price filter
```

## Integration Checklist

- ✅ **Basic search** with term input and results display
- ✅ **Product transformation** using same helper as PLP
- ✅ **Facet transformation** with SDK utilities for price ranges and categories
- ✅ **Category facet handling** with special `ParentCatalogGroup` transformation
- ✅ **Facet filtering** with `buildFacetParams()` SDK utility
- ✅ **URL parameter handling** for shareable search URLs
- ✅ **Empty state** when no results found
- ✅ **Loading states** during search operations
- ✅ **Error handling** for search failures
- ✅ **Responsive design** with sidebar filters
- ✅ **Count display** showing number of results

## Common Issues & Solutions

**Issue**: Category facets don't filter properly
**Solution**: Use `extractCategoryIdFromFacet()` SDK utility and `path.tree:{categoryId}` format

**Issue**: Price range facets show raw API format
**Solution**: Use `formatPriceRangeLabel()` SDK utility and detect with `isPriceFacet()`

**Issue**: Search doesn't update URL
**Solution**: Use `useSearchParams` hook to sync search term with URL parameters

**Issue**: Facets don't trigger re-search
**Solution**: Include `activeFilters` in useEffect dependencies array
