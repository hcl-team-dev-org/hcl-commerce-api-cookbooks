# Category Pages (Product Listing) Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Image helper wrapper created (`src/lib/imageHelpers.ts`) - **REQUIRED before implementing category pages**
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Image handling (PLP vs PDP patterns)
> - Price formatting
> - Facet rules (mandatory patterns)
> - Category ID vs name usage

## 🛍️ IMPLEMENT CATEGORY PAGES (Product Listing)

**User Command**: "implement dynamic category pages" OR "implement category pages" OR "replace mock products with real API"

**⚠️ CRITICAL - Category ID vs Name**:
- **For API calls**: ALWAYS use `category.uniqueID` (numeric ID like "3074457345616677684")
- **For display**: ALWAYS use `category.name` (text like "Living Room")
- **For navigation**: Use `category.seo?.href` (like "/living-room") or fallback to `/category/${category.uniqueID}`

## Critical Requirements

- **⚠️ REQUIRED: Image helper wrapper must be created first** (see 01-setup-and-configuration.md)
  - Create `src/lib/imageHelpers.ts` with `getCommerceImageUrl()` wrapper
  - This ensures images work consistently - without it, images will work 50/50
  - Import from `@/lib/imageHelpers` (NOT directly from SDK)
- Create (or reuse) a **DYNAMIC** CategoryPage component that accepts category from route parameters. If a CategoryPage already exists, reuse and wire it up rather than creating a duplicate.
- Support both category IDs and SEO URLs in routing
- Fetch category details dynamically for header/breadcrumbs
- Update all navigation links to point to the dynamic category route
- **NEVER pass category.name to API calls - only use category.uniqueID**

## ⚠️ CRITICAL - SEO URLs vs Numeric IDs (COMMON BUG)

- **Route parameters** can be either numeric IDs (`"10501"`) OR SEO slugs (`"faux-plants"`)
- **Products API** ONLY accepts numeric `uniqueID` - NEVER SEO slugs!
- **Solution**: Pass category data from Navigation via React Router state
- **DO NOT** pass route parameter directly to products API without ensuring it's numeric

**Common Bug - AVOID THIS:**
```typescript
❌ const categoryIdentifier = categoryId || categorySlug;  // Could be "faux-plants"!
❌ await commerceClient.products.getProductsByCategory({
❌   categoryId: categoryIdentifier  // FAILS if it's a slug!
❌ });
```

**Correct Pattern - USE THIS:**
```typescript
✅ // Navigation passes category data via state
✅ <Link to={category.seo?.href} state={{ categoryData: category }}>

✅ // CategoryPage receives and uses numeric uniqueID
✅ const categoryFromState = location.state?.categoryData;
✅ const numericCategoryId = categoryFromState?.uniqueID || /* fetch to get ID */;
✅ await commerceClient.products.getProductsByCategory({
✅   categoryId: numericCategoryId  // Always numeric!
✅ });
```

## Step-by-Step Implementation

### Step 1: Create Dynamic Route
```typescript
// In your router (e.g., App.tsx or routes.tsx)
<Route path="/category/:categoryId" element={<CategoryPage />} />
// OR for SEO URLs
<Route path="/:categorySlug" element={<CategoryPage />} />
```

### Step 2: Create Dynamic CategoryPage Component

```typescript
// src/pages/CategoryPage.tsx
import { useParams, useLocation } from 'react-router-dom';  // ✅ Import useLocation
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl } from '@/lib/imageHelpers';  // ✅ Import from wrapper helper

export function CategoryPage() {
  const { categoryId, categorySlug } = useParams();  // Get from route
  const location = useLocation();  // ✅ Get location for state
  const categoryIdentifier = categoryId || categorySlug;
  
  // ✅ CRITICAL: Get category data from navigation state (contains numeric uniqueID)
  const categoryFromState = location.state?.categoryData;
  
  const [category, setCategory] = useState(categoryFromState || null);
  const [products, setProducts] = useState([]);
  const [facets, setFacets] = useState([]);
  const [loading, setLoading] = useState(true);
  const [currentPage, setCurrentPage] = useState(1);
  const [activeFilters, setActiveFilters] = useState<Record<string, string[]>>({});
  
  useEffect(() => {
    const load = async () => {
      try {
        // ⚠️ CRITICAL: Extract numeric uniqueID (NEVER pass slug to products API!)
        let numericCategoryId: string;
        
        if (categoryFromState?.uniqueID) {
          // ✅ BEST: Use uniqueID from navigation state (no API call needed!)
          numericCategoryId = categoryFromState.uniqueID;
          console.log('Using uniqueID from navigation state:', numericCategoryId);
          setCategory(categoryFromState);
        } else {
          // Fallback: Fetch category to get uniqueID (for direct URL access)
          try {
            const categoryResponse = await commerceClient.categories.getCategoryById(
              categoryIdentifier
            );
            const categoryData = categoryResponse.contents?.[0];
            setCategory(categoryData);
            numericCategoryId = categoryData?.uniqueID || categoryIdentifier;
            console.log('Fetched category, using uniqueID:', numericCategoryId);
          } catch (error) {
            console.log('Category not found, assuming numeric ID:', categoryIdentifier);
            numericCategoryId = categoryIdentifier;
            setCategory({
              name: categoryIdentifier.replace(/-/g, ' ').replace(/\b\w/g, l => l.toUpperCase()),
              uniqueID: categoryIdentifier,
            });
          }
        }
        
        // ✅ Now fetch products with NUMERIC uniqueID (guaranteed!)
        // ⚠️ B2B: Pass contractId to get contract-aware pricing in response
        const config = commerceClient.getConfig();
        const productsResponse = await commerceClient.products.getProductsByCategory({
          categoryId: numericCategoryId,  // ✅ Always numeric - never a slug!
          limit: 12,
          offset: (currentPage - 1) * 12,
          contractId: config.contractId,  // ✅ B2B: Pass contractId for contract pricing
          currency: config.currency,
          langId: config.langId,
          profileName: 'HCL_V2_findProductsByCategoryWithPriceRange'
        });
        
        const transformedProducts = (productsResponse.contents || []).map(transformProductForCard);
        setProducts(transformedProducts);
        setFacets(transformFacets(productsResponse.facets || []));
      } catch (error) {
        console.error('Failed to load category:', error);
      } finally {
        setLoading(false);
      }
    };
    load();
  }, [categoryIdentifier, categoryFromState, currentPage, activeFilters]);  // ✅ Include categoryFromState
  
  // Rest of component uses category and products state
}
```

### Prevent Re-fetch Loops (avoid flashing/refresh storms)
- **Do not depend on `facets` state for fetch callbacks**: building facet params inside a callback tied to `facets` will recreate the function each response and re-trigger the effect.
- **Use a stable ref or memo for facet params**: e.g., keep `facetsRef` to store the latest facets used for building params without changing dependencies.
- **Effect dependencies should be stable**: include only `categoryIdentifier` (or numeric uniqueID) and `activeFilters` when fetching; avoid derived facets data in the dependency array.
- **Stable loading flags**: keep `loading` scoped per request; avoid toggling from facet updates.
- Result: data fetch runs when category or active filters change, not on every facets update.

### Step 3: Update Navigation Links - PASS CATEGORY DATA VIA STATE

**⚠️ CRITICAL: ALWAYS pass category data via React Router state!**

This ensures CategoryPage has the numeric `uniqueID` without needing to resolve SEO slugs.

```typescript
// ✅ BEST - Pass full category object via state
<Link 
  to={category.seo?.href || `/category/${category.uniqueID}`}
  state={{ categoryData: category }}  // ✅ CRITICAL: Pass category data!
>
  {category.name}
</Link>
```

**Why This Matters:**
- ✅ Navigation already loaded full category tree with all numeric `uniqueID` values
- ✅ Passing via state avoids slug→ID conversion and extra API calls
- ✅ CategoryPage gets numeric `uniqueID` directly - no guessing!
- ✅ Works with both SEO URLs (`/faux-plants`) and ID routes (`/category/10501`)

**Examples for Desktop and Mobile Navigation:**
```typescript
// Desktop dropdown menu
{category.subcategories.map((sub) => (
  <Link
    key={sub.uniqueID}
    to={sub.href}
    state={{ categoryData: sub }}  // ✅ Pass data
  >
    {sub.name}
  </Link>
))}

// Mobile menu
{categories.map((category) => (
  <Link
    to={category.href}
    state={{ categoryData: category }}  // ✅ Pass data
    onClick={() => setMobileMenuOpen(false)}
  >
    {category.name}
  </Link>
))}
```

### Step 4: Product Card Transformation

**⚠️ CRITICAL: Import image helper from wrapper, not SDK directly!**

```typescript
import { formatPrice } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl } from '@/lib/imageHelpers';  // ✅ Import from wrapper helper

const transformProductForCard = (product: any) => {
  const offerPrice = product.price?.find(p => p.usage === 'Offer')?.value;
  const displayPrice = product.price?.find(p => p.usage === 'Display')?.value;
  
  return {
    // Common prop variations - map to what your component uses
    id: product.partNumber,
    productId: product.partNumber,
    sku: product.partNumber,
    
    title: product.name,
    name: product.name,
    productName: product.name,
    
    brand: product.manufacturer,
    brandName: product.manufacturer,
    
    description: product.shortDescription,
    shortDescription: product.shortDescription,
    
    image: getCommerceImageUrl(product.thumbnail),      // ✅
    imageUrl: getCommerceImageUrl(product.thumbnail),   // ✅
    thumbnail: getCommerceImageUrl(product.thumbnail),  // ✅
    src: getCommerceImageUrl(product.thumbnail),        // ✅
    
    link: product.seo?.href || '#',
    href: product.seo?.href || '#',
    url: product.seo?.href || '#',
    
    // ✅ CRITICAL: Always format prices to 2 decimal places!
    price: formatPrice(offerPrice),              // "$10.50" not "$10.5"
    salePrice: formatPrice(offerPrice),
    currentPrice: formatPrice(offerPrice),
    
    originalPrice: formatPrice(displayPrice),
    listPrice: formatPrice(displayPrice),
    compareAtPrice: formatPrice(displayPrice),
    
    // Raw values (if needed for calculations)
    priceValue: offerPrice,
    originalPriceValue: displayPrice,
    
    onSale: displayPrice !== offerPrice,
    inStock: true, // Add inventory integration if needed
    available: true,
  };
};
```

### Step 5: Build Dynamic Breadcrumbs

```typescript
// Use fetched category data for breadcrumbs
const breadcrumbs = [
  { label: 'Home', href: '/' },
  { 
    label: category?.name || 'Category',     // ✅ Dynamic name
    href: category?.seo?.href || '#'
  }
];
```

### Step 6: Handle Facet Filtering

**⚠️ CRITICAL: Facet Implementation Rules**

**1. Facet Data Structure from API:**
```typescript
// API Response Format
{
  "facets": [
    {
      "name": "Brand",                    // Facet name
      "value": "manufacturer.raw",        // Facet field
      "entry": [
        {
          "label": "Apex Lux",                                    // Display text
          "value": "manufacturer.raw%3A%22Apex+Lux%22",          // URL-encoded filter value
          "count": "1"                                            // Product count
        }
      ]
    }
  ]
}
```

**2. Facet Transformation (SIMPLIFIED WITH SDK):**
```typescript
import { formatPriceRangeLabel, isPriceFacet, buildFacetParams } from 'hcl-commerce-api-sdk';

// Transform facets from API using SDK utilities
const transformFacets = (facets: any[]) => 
  facets.map((facet: any) => {
    // Use SDK utility to detect price facets
    const isPrice = isPriceFacet(facet);  // ✅ SDK utility
    
    return {
      id: facet.name,
      name: isPrice ? 'Price Range' : facet.name,        // ✅ Change price facets to "Price Range"
      title: isPrice ? 'Price Range' : facet.name,
      options: (facet.entry || []).map((entry: any) => ({
        id: entry.value,                                      // Use API value as ID
        value: entry.value,                                   // ✅ Use exact API value (URL-encoded)
        label: isPrice ? formatPriceRangeLabel(entry.label) : entry.label,  // ✅ SDK utility
        count: Number(entry.count || 0),                      // ⚠️ MUST coerce to number
        // Swatch fields (color/texture facets)
        image: entry.image || entry.image1 || entry.image1path,   // raw path from API
      }))
    };
  });
```

**Swatch rendering (color/texture facets):**
- Some facet entries include swatch fields like `image`, `image1`, or `image1path`.
- When rendering facet options, map these fields onto the option and pass through `getCommerceImageUrl()` so the swatch shows (mock hex values are not in API responses).
- Example in your filter UI:
```tsx
const swatchUrl = option.image ? getCommerceImageUrl(option.image) : undefined;
<button
  style={swatchUrl ? { backgroundImage: `url(${swatchUrl})` } : undefined}
  aria-label={option.label}
>
  {option.label}
</button>
```

**3. Facet Filtering Implementation (SIMPLIFIED WITH SDK):**
```typescript
const [activeFilters, setActiveFilters] = useState<Record<string, string[]>>({});

// ✅ SIMPLE: Use SDK utility - handles decoding automatically
const facetParams = buildFacetParams(activeFilters, facets);

// Fetch products with facet filters
// ⚠️ B2B: Pass contractId to get contract-aware pricing in response
const config = commerceClient.getConfig();
const productsResponse = await commerceClient.products.getProductsByCategory({
  categoryId: numericCategoryId,
  limit: 100,
  offset: (currentPage - 1) * itemsPerPage,
  contractId: config.contractId,  // ✅ B2B: Pass contractId for contract pricing
  currency: config.currency,
  langId: config.langId,
  profileName: 'HCL_V2_findProductsByCategoryWithPriceRange',
  facet: facetParams.length > 0 ? facetParams : undefined,  // ✅ Pass decoded facet values
});

// Re-fetch when facets change
useEffect(() => {
  loadCategoryData();
}, [categoryIdentifier, activeFilters, currentPage]);  // ✅ Include activeFilters in dependencies
```

### Step 7: Create Faceted Navigation UI Components

**⚠️ CRITICAL: Faceted navigation UI components MUST be implemented as part of the category page implementation.**

This step shows how to create the actual UI components that users interact with to filter products by facets.

**1. Create ProductFilters Component:**

```typescript
// src/components/ProductFilters.tsx
import { useState } from 'react';

interface FacetOption {
  id: string;
  value: string;
  label: string;
  count: number;
}

interface Facet {
  id: string;
  name: string;
  title: string;
  options: FacetOption[];
}

interface ProductFiltersProps {
  facets: Facet[];
  activeFilters: Record<string, string[]>;
  onFilterChange: (filters: Record<string, string[]>) => void;
}

export function ProductFilters({ facets, activeFilters, onFilterChange }: ProductFiltersProps) {
  const handleToggleFilter = (facetName: string, optionValue: string) => {
    const currentValues = activeFilters[facetName] || [];
    const isSelected = currentValues.includes(optionValue);
    
    const newFilters = { ...activeFilters };
    
    if (isSelected) {
      // Remove filter
      newFilters[facetName] = currentValues.filter(v => v !== optionValue);
      if (newFilters[facetName].length === 0) {
        delete newFilters[facetName];
      }
    } else {
      // Add filter
      newFilters[facetName] = [...currentValues, optionValue];
    }
    
    onFilterChange(newFilters);
  };

  const handleClearAll = () => {
    onFilterChange({});
  };

  const hasActiveFilters = Object.keys(activeFilters).length > 0;

  return (
    <div className="product-filters">
      <div className="filters-header">
        <h2>Filters</h2>
        {hasActiveFilters && (
          <button onClick={handleClearAll} className="clear-all-btn">
            Clear All
          </button>
        )}
      </div>

      {facets.map((facet) => (
        <FacetGroup
          key={facet.id}
          facet={facet}
          activeValues={activeFilters[facet.name] || []}
          onToggle={handleToggleFilter}
        />
      ))}
    </div>
  );
}

interface FacetGroupProps {
  facet: Facet;
  activeValues: string[];
  onToggle: (facetName: string, optionValue: string) => void;
}

function FacetGroup({ facet, activeValues, onToggle }: FacetGroupProps) {
  const [isExpanded, setIsExpanded] = useState(true);

  return (
    <div className="facet-group">
      <button
        className="facet-header"
        onClick={() => setIsExpanded(!isExpanded)}
        aria-expanded={isExpanded}
      >
        <span className="facet-title">{facet.title}</span>
        <span className="facet-toggle">{isExpanded ? '−' : '+'}</span>
      </button>

      {isExpanded && (
        <div className="facet-options">
          {facet.options.map((option) => {
            const isSelected = activeValues.includes(option.value);
            
            return (
              <label key={option.id} className="facet-option">
                <input
                  type="checkbox"
                  checked={isSelected}
                  onChange={() => onToggle(facet.name, option.value)}
                />
                <span className="option-label">{option.label}</span>
                <span className="option-count">({option.count})</span>
              </label>
            );
          })}
        </div>
      )}
    </div>
  );
}
```

**2. Create ActiveFilters Component (Optional but Recommended):**

```typescript
// src/components/ActiveFilters.tsx
interface ActiveFiltersProps {
  facets: Facet[];
  activeFilters: Record<string, string[]>;
  onRemoveFilter: (facetName: string, optionValue: string) => void;
  onClearAll: () => void;
}

export function ActiveFilters({ facets, activeFilters, onRemoveFilter, onClearAll }: ActiveFiltersProps) {
  const activeFilterEntries: Array<{ facetName: string; optionValue: string; label: string }> = [];

  // Build list of active filters with labels
  Object.entries(activeFilters).forEach(([facetName, values]) => {
    const facet = facets.find(f => f.name === facetName);
    if (facet) {
      values.forEach(value => {
        const option = facet.options.find(opt => opt.value === value);
        if (option) {
          activeFilterEntries.push({
            facetName,
            optionValue: value,
            label: `${facet.title}: ${option.label}`
          });
        }
      });
    }
  });

  if (activeFilterEntries.length === 0) {
    return null;
  }

  return (
    <div className="active-filters">
      <span className="active-filters-label">Active Filters:</span>
      {activeFilterEntries.map((entry, index) => (
        <span key={index} className="active-filter-tag">
          {entry.label}
          <button
            onClick={() => onRemoveFilter(entry.facetName, entry.optionValue)}
            className="remove-filter-btn"
            aria-label={`Remove filter: ${entry.label}`}
          >
            ×
          </button>
        </span>
      ))}
      <button onClick={onClearAll} className="clear-all-filters-btn">
        Clear All
      </button>
    </div>
  );
}
```

**3. Integrate Filters into CategoryPage:**

```typescript
// Update CategoryPage.tsx to include filters
import { ProductFilters } from '@/components/ProductFilters';
import { ActiveFilters } from '@/components/ActiveFilters';

export function CategoryPage() {
  // ... existing state and useEffect ...

  const handleFilterChange = (newFilters: Record<string, string[]>) => {
    setActiveFilters(newFilters);
    setCurrentPage(1); // Reset to first page when filters change
  };

  const handleRemoveFilter = (facetName: string, optionValue: string) => {
    const currentValues = activeFilters[facetName] || [];
    const newValues = currentValues.filter(v => v !== optionValue);
    
    const newFilters = { ...activeFilters };
    if (newValues.length === 0) {
      delete newFilters[facetName];
    } else {
      newFilters[facetName] = newValues;
    }
    
    setActiveFilters(newFilters);
    setCurrentPage(1);
  };

  const handleClearAllFilters = () => {
    setActiveFilters({});
    setCurrentPage(1);
  };

  return (
    <div className="category-page">
      <div className="category-header">
        <h1>{category?.name || 'Category'}</h1>
        <Breadcrumbs breadcrumbs={breadcrumbs} />
      </div>

      <ActiveFilters
        facets={facets}
        activeFilters={activeFilters}
        onRemoveFilter={handleRemoveFilter}
        onClearAll={handleClearAllFilters}
      />

      <div className="category-content">
        <aside className="filters-sidebar">
          <ProductFilters
            facets={facets}
            activeFilters={activeFilters}
            onFilterChange={handleFilterChange}
          />
        </aside>

        <main className="products-grid">
          {loading ? (
            <div>Loading products...</div>
          ) : products.length === 0 ? (
            <div>No products found</div>
          ) : (
            <>
              <div className="products-list">
                {products.map((product) => (
                  <ProductCard key={product.id} product={product} />
                ))}
              </div>
              {/* Add pagination component here if needed */}
            </>
          )}
        </main>
      </div>
    </div>
  );
}
```

**4. Key Implementation Points:**

- ✅ **Use `entry.value` for filter state** - Store the URL-encoded value from the API
- ✅ **Use `entry.label` for display** - Show human-readable labels to users
- ✅ **Show product counts** - Display `(count)` next to each option
- ✅ **Support multiple selections** - Users can select multiple options within a facet
- ✅ **Support multiple facets** - Users can filter by Brand AND Price Range simultaneously
- ✅ **Reset pagination on filter change** - Always go to page 1 when filters change
- ✅ **Show active filters** - Display selected filters as removable tags
- ✅ **Clear all functionality** - Allow users to quickly remove all filters

**5. Mobile Considerations:**

For mobile devices, consider:
- Collapsible filter sidebar (drawer/modal)
- Sticky active filters bar at top
- "Show Filters" button to open filter panel

```typescript
// Mobile filter button example
const [isMobileFiltersOpen, setIsMobileFiltersOpen] = useState(false);

// In mobile view:
<button onClick={() => setIsMobileFiltersOpen(true)}>
  Show Filters ({Object.values(activeFilters).flat().length})
</button>

{isMobileFiltersOpen && (
  <FilterModal onClose={() => setIsMobileFiltersOpen(false)}>
    <ProductFilters ... />
  </FilterModal>
)}
```

## Integration Checklist

- ✅ **CRITICAL: Image helper wrapper created** in `src/lib/imageHelpers.ts` (see 01-setup-and-configuration.md)
- ✅ **CRITICAL: Import `getCommerceImageUrl` from `@/lib/imageHelpers`** (NOT from SDK directly)
- ✅ Component accepts categoryId/categorySlug from route params
- ✅ **CRITICAL: Navigation transformation MUST preserve both id AND uniqueID fields**
- ✅ **CRITICAL: Navigation MUST pass category data via state={{ categoryData: category }}**
- ✅ **CRITICAL: CategoryPage MUST use useLocation() to get categoryData from state**
- ✅ **CRITICAL: Extract numeric uniqueID from categoryFromState.uniqueID (NOT from route param!)**
- ✅ **CRITICAL: Use category.uniqueID (numeric ID) for API calls, NOT category.name or slug**
- ✅ Fetch category details for header/breadcrumbs (only if not in state)
- ✅ Fetch products dynamically using NUMERIC categoryId
- ✅ Re-fetch when category changes (useEffect dependency includes categoryFromState)
- ✅ Update all navigation links to pass state={{ categoryData: category }}
- ✅ Use category.name for display ONLY (never for API calls)
- ✅ Use category.seo?.href for links
- ✅ Transform products to match existing card component props
- ✅ **CRITICAL: Use `getCommerceImageUrl()` from wrapper helper for all product images**
- ✅ **CRITICAL: Implement facets with proper transformation**
- ✅ **CRITICAL: Format price ranges using helper function**
- ✅ **CRITICAL: Decode facet values before API calls**
- ✅ **CRITICAL: Use entry.value for filtering, entry.label for display**
- ✅ **CRITICAL: Create ProductFilters UI component for faceted navigation**
- ✅ **CRITICAL: Create ActiveFilters component to show selected filters**
- ✅ **CRITICAL: Integrate filters into CategoryPage layout**
- ✅ **CRITICAL: Reset pagination when filters change**
- ✅ Handle pagination if needed

## Common Issues & Solutions

**Issue**: CategoryPage shows "No products found" even though category has products
**Solution**: Check navigation passes `state={{ categoryData: category }}` and CategoryPage uses `categoryFromState?.uniqueID`

**Issue**: Products API fails with "Invalid category" error when using SEO URLs
**Solution**: Always extract numeric `uniqueID` from categoryFromState, never pass slug directly to API

**Issue**: Direct URL access to category pages fails
**Solution**: Implement fallback to fetch category details when state is not available

**Issue**: Facet filtering doesn't work
**Solution**: Use SDK utilities (`buildFacetParams`, `formatPriceRangeLabel`) and include `activeFilters` in useEffect dependencies

**Issue**: Images work inconsistently (50/50) - some load, some don't
**Solution**: 
- Create the image helper wrapper in `src/lib/imageHelpers.ts` (see 01-setup-and-configuration.md)
- Import `getCommerceImageUrl` from `@/lib/imageHelpers` (NOT from SDK directly)
- Ensure `VITE_STORE_HOST` is set correctly in `.env` file
- The wrapper ensures all relative image paths are prefixed with the store hostname
