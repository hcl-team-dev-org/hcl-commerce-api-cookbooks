# E-Marketing Spots (eSpot) Product Recommendations Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Image helper wrapper created (`src/lib/imageHelpers.ts`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Image handling (use `getCommerceImageUrl()` helper)
> - Price formatting
> - Product enrichment patterns

## 🎯 IMPLEMENT E-MARKETING SPOTS (eSpot) PRODUCT RECOMMENDATIONS

**User Command**: "implement featured products" OR "add product recommendations" OR "implement eSpot recommendations" OR "add homepage featured products"

## ⚠️ CRITICAL - eSpot Overview

E-Marketing Spots (eSpots) are configured marketing sections in HCL Commerce that return product recommendations. They are used for:
- **Homepage featured products** - Showcase curated products
- **Cross-sell recommendations** - "You may also like" on product pages
- **Up-sell recommendations** - "Complete the look" suggestions
- **Category page highlights** - Featured products within categories
- **Cart page recommendations** - "Frequently bought together"

**Key Points:**
- eSpot API returns **basic product info** (part numbers, names, prices from marketing activity)
- **ALWAYS enrich** eSpot data with full product details from Products API for accurate pricing, inventory, and metadata
- eSpot responses include `productPartNumber` - use this to fetch full product details
- Most eSpot endpoints are **public** (no authentication required)
- eSpot names are configured in HCL Commerce Management Center

## ⚠️ CRITICAL - Two-Step Integration Pattern

**The eSpot API returns basic product info, but you should ALWAYS fetch full product details for accurate pricing, inventory, and metadata.**

### Step 1: Fetch eSpot Data
Call the eSpot endpoint to get product part numbers and basic marketing data.

### Step 2: Enrich with Product Details
Use the **Products API** (`getProductsByPartNumber`) to fetch full product details including:
- Accurate contract pricing (not marketing prices)
- Product attributes and metadata
- SKU information
- SEO URLs
- Complete image galleries
- Inventory status

## What to Do

1. Create eSpot service helper function for fetching and enriching products
2. Configure eSpot names in environment variables
3. Create reusable FeaturedProducts component
4. Implement eSpot sections on homepage, PDP, cart, and category pages
5. Handle loading and error states with fallback content
6. Add caching for performance (eSpots change infrequently)

## Step 1: Create eSpot Service Helper

**File: `src/services/espot.ts`**

```typescript
import { commerceClient } from '@/lib/commerce';

/**
 * Raw eSpot response type
 */
interface ESpotResponse {
  MarketingSpotData?: Array<{
    eSpotName: string;
    baseMarketingSpotActivityData?: Array<{
      productPartNumber: string;
      productId: string;
      baseMarketingSpotActivityName: string;
      description?: Array<{
        productName: string;
        shortDescription?: string;
        thumbnail?: string;
        fullImage?: string;
        language: string;
      }>;
      standardPrice?: string;
      standardPriceCurrency?: string;
      listPrice?: string;
      listPriceCurrency?: string;
    }>;
  }>;
}

/**
 * Fetches raw eSpot data from HCL Commerce
 */
export async function fetchESpot(params: {
  espotName: string;
  catalogId?: string;
  returnCatalogGroupId?: boolean;
  filterResults?: boolean;
  reqCmd?: string;
  langId?: string;
}): Promise<ESpotResponse> {
  const config = commerceClient.getConfig();
  const storeId = config.storeId || import.meta.env.VITE_STOREID;
  
  const queryParams = new URLSearchParams({
    catalogId: params.catalogId || config.catalogId || import.meta.env.VITE_CATALOGID || '',
    DM_ReturnCatalogGroupId: params.returnCatalogGroupId !== false ? 'true' : 'false',
    DM_FilterResults: params.filterResults ? 'true' : 'false',
    DM_ReqCmd: params.reqCmd || 'TopCategoriesDisplay',
    langId: params.langId || '-1',
  });
  
  const url = `/wcs/resources/store/${storeId}/espot/${params.espotName}?${queryParams.toString()}`;
  
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`eSpot API failed: ${response.statusText}`);
  }
  
  return response.json();
}

/**
 * Fetches eSpot data and enriches with full product details
 * Returns ProductDetailsResponse ready for display
 */
export async function fetchESpotProducts(
  espotName: string,
  options?: {
    catalogId?: string;
    returnCatalogGroupId?: boolean;
    filterResults?: boolean;
    reqCmd?: string;
    langId?: string;
  }
) {
  // Step 1: Fetch eSpot configuration
  const espotData = await fetchESpot({
    espotName,
    catalogId: options?.catalogId,
    returnCatalogGroupId: options?.returnCatalogGroupId,
    filterResults: options?.filterResults,
    reqCmd: options?.reqCmd,
    langId: options?.langId,
  });
  
  // Step 2: Extract product part numbers
  const partNumbers: string[] = [];
  if (espotData.MarketingSpotData?.[0]?.baseMarketingSpotActivityData) {
    espotData.MarketingSpotData[0].baseMarketingSpotActivityData.forEach(activity => {
      if (activity.productPartNumber) {
        partNumbers.push(activity.productPartNumber);
      }
    });
  }
  
  // Step 3: If no products found, return empty response
  if (partNumbers.length === 0) {
    return {
      contents: [],
      total: 0,
    };
  }
  
  // Step 4: Fetch full product details
  const productsResponse = await commerceClient.products.getProductsByPartNumber(partNumbers);
  
  return productsResponse;
}
```

## Step 2: Configure Environment Variables

**File: `.env`**

```env
# E-Marketing Spot names (configured in HCL Commerce Management Center)
VITE_FEATURED_PRODUCTS_ESPOT=test_prods
VITE_HOMEPAGE_FEATURED_ESPOT=homepage_featured
VITE_PDP_CROSSSELL_ESPOT=pdp_crosssell
VITE_PDP_UPSELL_ESPOT=pdp_upsell
VITE_CART_RECOMMENDATIONS_ESPOT=cart_recommendations
VITE_CATEGORY_SPOTLIGHT_ESPOT=category_spotlight

# Store configuration (required for eSpot API)
VITE_STOREID=11
VITE_CATALOGID=11501
VITE_CONTRACTID=-11005
```

## Step 3: Create Featured Products Component

**File: `src/components/FeaturedProducts.tsx`**

```typescript
import { useState, useEffect } from 'react';
import { fetchESpotProducts } from '@/services/espot';
import { formatPrice, getCommerceImageUrl } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl as getImageUrl } from '@/lib/imageHelpers';  // ✅ Import from wrapper
import { Link } from 'react-router-dom';

interface FeaturedProductsProps {
  espotName: string;
  title?: string;
  maxItems?: number;
  reqCmd?: string;
  className?: string;
}

export function FeaturedProducts({
  espotName,
  title = 'Featured Products',
  maxItems,
  reqCmd = 'TopCategoriesDisplay',
  className = '',
}: FeaturedProductsProps) {
  const [products, setProducts] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadProducts = async () => {
      setLoading(true);
      setError(null);
      
      try {
        const result = await fetchESpotProducts(espotName, {
          reqCmd,
          filterResults: false,
        });
        
        // Transform products for display
        let displayProducts = (result.contents || []).map(product => ({
          id: product.partNumber,
          name: product.name,
          image: getImageUrl(product.thumbnail),  // ✅ Use image helper
          price: product.price?.find(p => p.usage === 'Offer')?.value || 
                 product.price?.find(p => p.usage === 'Display')?.value,
          formattedPrice: formatPrice(
            product.price?.find(p => p.usage === 'Offer')?.value || 
            product.price?.find(p => p.usage === 'Display')?.value
          ),
          href: product.seo?.href || `/product/${product.partNumber}`,
          manufacturer: product.manufacturer,
          shortDescription: product.shortDescription,
        }));
        
        // Limit items if maxItems specified
        if (maxItems) {
          displayProducts = displayProducts.slice(0, maxItems);
        }
        
        setProducts(displayProducts);
      } catch (err: any) {
        console.error('Failed to load eSpot products:', err);
        setError('Failed to load featured products');
        setProducts([]);
      } finally {
        setLoading(false);
      }
    };
    
    if (espotName) {
      loadProducts();
    }
  }, [espotName, reqCmd, maxItems]);

  if (loading) {
    return (
      <div className={className}>
        <h2 className="text-2xl font-bold mb-6">{title}</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
          {[...Array(4)].map((_, i) => (
            <div key={i} className="animate-pulse">
              <div className="bg-muted h-64 rounded-lg mb-2" />
              <div className="bg-muted h-4 rounded mb-2" />
              <div className="bg-muted h-4 rounded w-2/3" />
            </div>
          ))}
        </div>
      </div>
    );
  }

  if (error || products.length === 0) {
    // ✅ Graceful fallback - don't show error, just hide section or show placeholder
    return null;
  }

  return (
    <section className={className}>
      <h2 className="text-2xl font-bold mb-6">{title}</h2>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        {products.map(product => (
          <Link
            key={product.id}
            to={product.href}
            className="group hover:shadow-lg transition-shadow"
          >
            <div className="border rounded-lg overflow-hidden">
              <img
                src={product.image}
                alt={product.name}
                className="w-full h-64 object-cover group-hover:scale-105 transition-transform"
                onError={(e) => {
                  // Fallback image on error
                  (e.target as HTMLImageElement).src = '/placeholder-image.jpg';
                }}
              />
              <div className="p-4">
                {product.manufacturer && (
                  <p className="text-xs text-muted-foreground mb-1">
                    {product.manufacturer}
                  </p>
                )}
                <h3 className="font-semibold mb-2 line-clamp-2 group-hover:text-primary transition-colors">
                  {product.name}
                </h3>
                {product.shortDescription && (
                  <p className="text-sm text-muted-foreground mb-2 line-clamp-2">
                    {product.shortDescription}
                  </p>
                )}
                <p className="font-bold text-lg">{product.formattedPrice}</p>
              </div>
            </div>
          </Link>
        ))}
      </div>
    </section>
  );
}
```

## Step 4: Implement on Homepage

**File: `src/pages/HomePage.tsx`**

```typescript
import { FeaturedProducts } from '@/components/FeaturedProducts';

export function HomePage() {
  const featuredEspot = import.meta.env.VITE_FEATURED_PRODUCTS_ESPOT || 
                        import.meta.env.VITE_HOMEPAGE_FEATURED_ESPOT;

  return (
    <div className="container py-8">
      <h1 className="text-4xl font-bold mb-8">Welcome</h1>
      
      {/* Hero section, banners, etc. */}
      
      {/* Featured Products Section */}
      {featuredEspot && (
        <FeaturedProducts
          espotName={featuredEspot}
          title="Featured Products"
          maxItems={8}
          reqCmd="TopCategoriesDisplay"
          className="my-12"
        />
      )}
      
      {/* Other sections */}
    </div>
  );
}
```

## Step 5: Implement Cross-Sell on Product Detail Page

**File: `src/pages/ProductDetailPage.tsx`**

```typescript
import { FeaturedProducts } from '@/components/FeaturedProducts';

export function ProductDetailPage() {
  // ... existing product detail code ...
  
  const crossSellEspot = import.meta.env.VITE_PDP_CROSSSELL_ESPOT;

  return (
    <div className="container py-8">
      {/* Product details */}
      
      {/* Cross-Sell Recommendations */}
      {crossSellEspot && (
        <FeaturedProducts
          espotName={crossSellEspot}
          title="You May Also Like"
          maxItems={4}
          reqCmd="ProductDisplay"  // ✅ Use ProductDisplay context for PDP
          className="mt-12"
        />
      )}
    </div>
  );
}
```

## Step 6: Implement Cart Recommendations

**File: `src/pages/CartPage.tsx`**

```typescript
import { FeaturedProducts } from '@/components/FeaturedProducts';

export function CartPage() {
  // ... existing cart code ...
  
  const cartRecommendationsEspot = import.meta.env.VITE_CART_RECOMMENDATIONS_ESPOT;

  return (
    <div className="container py-8">
      {/* Cart items */}
      
      {/* Cart Recommendations */}
      {cartRecommendationsEspot && (
        <FeaturedProducts
          espotName={cartRecommendationsEspot}
          title="Frequently Bought Together"
          maxItems={4}
          reqCmd="OrderDisplay"  // ✅ Use OrderDisplay context for cart
          className="mt-12"
        />
      )}
    </div>
  );
}
```

## Step 7: Add Caching for Performance (Optional but Recommended)

**File: `src/services/espot.ts`** (Enhanced with caching)

```typescript
// Simple in-memory cache (5 minutes)
const cache = new Map<string, { data: any; timestamp: number }>();
const CACHE_DURATION = 5 * 60 * 1000; // 5 minutes

export async function fetchESpotProducts(
  espotName: string,
  options?: {
    catalogId?: string;
    returnCatalogGroupId?: boolean;
    filterResults?: boolean;
    reqCmd?: string;
    langId?: string;
  }
) {
  // Create cache key
  const cacheKey = `${espotName}-${options?.reqCmd || 'default'}`;
  
  // Check cache
  const cached = cache.get(cacheKey);
  if (cached && Date.now() - cached.timestamp < CACHE_DURATION) {
    return cached.data;
  }
  
  // Fetch fresh data
  const result = await fetchESpotProductsInternal(espotName, options);
  
  // Store in cache
  cache.set(cacheKey, {
    data: result,
    timestamp: Date.now(),
  });
  
  return result;
}

// Internal function (renamed from original)
async function fetchESpotProductsInternal(
  espotName: string,
  options?: {
    catalogId?: string;
    returnCatalogGroupId?: boolean;
    filterResults?: boolean;
    reqCmd?: string;
    langId?: string;
  }
) {
  // ... existing implementation from Step 1 ...
}
```

## Step 8: Advanced - Multiple eSpots with Different Contexts

**File: `src/components/ProductRecommendations.tsx`**

```typescript
import { useState, useEffect } from 'react';
import { fetchESpotProducts } from '@/services/espot';
import { getCommerceImageUrl } from '@/lib/imageHelpers';
import { formatPrice } from 'hcl-commerce-api-sdk';

interface ProductRecommendationsProps {
  espotName: string;
  context?: 'TopCategoriesDisplay' | 'ProductDisplay' | 'CategoryDisplay' | 'OrderDisplay';
  excludePartNumber?: string;  // Exclude current product from recommendations
  maxItems?: number;
}

export function ProductRecommendations({
  espotName,
  context = 'TopCategoriesDisplay',
  excludePartNumber,
  maxItems = 4,
}: ProductRecommendationsProps) {
  const [products, setProducts] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const load = async () => {
      try {
        const result = await fetchESpotProducts(espotName, {
          reqCmd: context,
          filterResults: false,
        });
        
        let displayProducts = (result.contents || [])
          .filter(p => p.partNumber !== excludePartNumber)  // Exclude current product
          .slice(0, maxItems)
          .map(product => ({
            id: product.partNumber,
            name: product.name,
            image: getCommerceImageUrl(product.thumbnail),
            price: formatPrice(
              product.price?.find(p => p.usage === 'Offer')?.value || 
              product.price?.find(p => p.usage === 'Display')?.value
            ),
            href: product.seo?.href || `/product/${product.partNumber}`,
          }));
        
        setProducts(displayProducts);
      } catch (error) {
        console.error('Failed to load recommendations:', error);
        setProducts([]);
      } finally {
        setLoading(false);
      }
    };
    
    load();
  }, [espotName, context, excludePartNumber, maxItems]);

  if (loading || products.length === 0) {
    return null;
  }

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

## Integration Checklist

- ✅ **eSpot service helper** created (`src/services/espot.ts`)
- ✅ **Environment variables** configured for eSpot names
- ✅ **FeaturedProducts component** created with loading/error states
- ✅ **Homepage** displays featured products from eSpot
- ✅ **Product detail page** shows cross-sell/up-sell recommendations
- ✅ **Cart page** shows "frequently bought together" recommendations
- ✅ **Category pages** show category-specific eSpot products (optional)
- ✅ **Product enrichment** implemented (eSpot → Products API)
- ✅ **Image helper** used for all product images (`getCommerceImageUrl`)
- ✅ **Price formatting** applied with `formatPrice()` helper
- ✅ **Error handling** with graceful fallback (hide section if empty/failed)
- ✅ **Loading states** displayed during fetch
- ✅ **Caching** implemented (optional but recommended)
- ✅ **Context-aware** eSpot calls (`TopCategoriesDisplay`, `ProductDisplay`, etc.)
- ✅ **Exclude current product** from recommendations (for PDP cross-sell)

## Common Issues & Solutions

**Issue**: eSpot returns empty array or no products
**Solution**: 
- Verify eSpot name is configured correctly in HCL Commerce Management Center
- Check that eSpot has active marketing activities assigned
- Verify `catalogId` matches the catalog where products are configured
- Try different `reqCmd` values (`TopCategoriesDisplay`, `ProductDisplay`, etc.)

**Issue**: Products show wrong prices (marketing prices instead of contract prices)
**Solution**: 
- ✅ **CRITICAL**: Always enrich eSpot data with Products API
- eSpot returns marketing activity prices, not contract prices
- Use `fetchESpotProducts()` which automatically enriches with full product details

**Issue**: Images don't load or are low quality
**Solution**: 
- ✅ Use `getCommerceImageUrl()` helper from `@/lib/imageHelpers`
- Products API returns higher quality images than eSpot
- Enrichment step replaces eSpot thumbnails with product images

**Issue**: eSpot API fails with 404 or authentication error
**Solution**: 
- Verify eSpot endpoint path: `/wcs/resources/store/{storeId}/espot/{eSpotName}`
- Check that Vite proxy includes `/wcs/resources` path
- Most eSpots are public, but some may require authentication (check Commerce config)
- Verify `storeId` matches your environment

**Issue**: Recommendations don't update when products change
**Solution**: 
- eSpots are configured in Commerce Management Center
- Clear cache if using caching (or reduce cache duration)
- Verify marketing activities are active and assigned to eSpot
- Check that `DM_FilterResults` parameter matches your needs

**Issue**: Too many API calls (performance issue)
**Solution**: 
- Implement caching (5-15 minutes recommended)
- Batch product enrichment (already handled by `getProductsByPartNumber`)
- Lazy load eSpot sections below the fold
- Consider server-side rendering for homepage featured products

**Issue**: Direct eSpot API usage shows basic data
**Solution**: 
- ✅ **ALWAYS use `fetchESpotProducts()` instead of `fetchESpot()`**
- Direct eSpot API returns minimal data
- Enrichment step provides full product details, accurate pricing, and metadata

**Issue**: eSpot context doesn't match page type
**Solution**: 
- Use `TopCategoriesDisplay` for homepage/category pages
- Use `ProductDisplay` for product detail pages
- Use `CategoryDisplay` for category-specific eSpots
- Use `OrderDisplay` for cart/checkout pages

**Issue**: Component shows error message to users
**Solution**: 
- ✅ **CRITICAL**: Don't show error messages - gracefully hide section
- Return `null` if eSpot fails or is empty
- Log errors to console for debugging
- Provide fallback placeholder content if needed

**Issue**: Same product appears in cross-sell recommendations
**Solution**: 
- Pass `excludePartNumber` prop to filter out current product
- Filter products before displaying: `.filter(p => p.partNumber !== excludePartNumber)`
