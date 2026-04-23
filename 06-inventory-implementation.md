# Inventory Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Commerce version configured in `.env` (`VITE_COMMERCE_VERSION`)
> - For Commerce+: `VITE_STORE_NAME` and `VITE_FULFILLMENT_CENTER` configured
> - Environment variables configured
> - Vite proxy configured (including `/inventory` proxy for Commerce+)
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Commerce version configuration
> - Inventory API endpoints (Commerce+ vs 9.x)

## 📦 IMPLEMENT INVENTORY

**User Command**: "implement inventory" OR "show stock status"

## ⚠️ CRITICAL - PLP Inventory Requires 3 API Calls

1. **Category API** → Get products (has product.partNumber)
2. **Product Details API** → Get items[] array (has SKU.partNumber) ← **DO NOT SKIP!**
3. **Inventory API** → Get stock (requires SKU.partNumber from Step 2)

**Common Bug:** Passing product.partNumber to inventory API → NO DATA ❌  
**Correct:** Get SKU.partNumber from items[0] first → SUCCESS ✅

## Required Environment Variables

```env
VITE_STOREID=41
VITE_CATALOGID=11501
VITE_CONTRACTID=-11005
VITE_LANGID=-1
VITE_COMMERCE_VERSION=commerce-plus  # or commerce-9x

# For Commerce+ only:
VITE_STORE_NAME=Ruby
VITE_FULFILLMENT_CENTER=R00B2C
```

## ✅ SIMPLE PLP Pattern (Recommended)

**Use the SDK helper - handles everything automatically:**

```typescript
// src/pages/CategoryPage.tsx
import { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import { commerceClient } from '@/lib/commerce';

export function CategoryPage() {
  const { categoryId } = useParams();  // ⚠️ This should be category.uniqueID from route
  const [data, setData] = useState({ products: [], total: 0, facets: [] });
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    const load = async () => {
      try {
        // ONE LINE - SDK handles all 3 API calls automatically!
        // ⚠️ CRITICAL: categoryId must be the category.uniqueID (numeric ID), NOT name
        const result = await commerceClient.helpers.loadCategoryWithInventory(
          categoryId,  // ✅ category.uniqueID (e.g., "3074457345616677684")
          { page: 1, limit: 12 }
        );
        
        setData(result);
        // Products already have inventory merged:
        // - product.availableQuantity
        // - product.inventoryStatus
        // - product.inStock
      } catch (error) {
        console.error('Failed to load:', error);
      } finally {
        setLoading(false);
      }
    };
    
    load();
  }, [categoryId]);
  
  return (
    <div>
      {data.products.map(product => (
        <ProductCard
          key={product.partNumber}
          {...product}
          // Inventory already merged!
          inStock={product.inStock}
          availableQuantity={product.availableQuantity}
        />
      ))}
    </div>
  );
}
```

**That's it!** The SDK automatically:
- Gets products by category
- Fetches product details with SKU partNumbers
- Gets inventory using the correct API (Commerce+ or 9.x)
- Merges everything and returns products with inventory

## 🔧 Manual PLP Pattern (Advanced - if you need custom logic)

**⚠️ CRITICAL - DO NOT SKIP STEP 2!**

Product Listing Pages require **3 API calls** to get inventory. **You MUST do all 3 steps** because:

1. Category API returns products **WITHOUT** `items[]` array
2. Product Details API returns products **WITH** `items[]` array containing SKU partNumbers
3. Inventory API requires **SKU partNumbers** (from items[]), NOT product partNumbers

### Step 1: Get Products by Category
```typescript
// First call - Get basic product info
const step1Response = await fetch(
  `/search/resources/api/v2/products?` +
  `storeId=${import.meta.env.VITE_STOREID}&` +
  `catalogId=${import.meta.env.VITE_CATALOGID}&` +
  `contractId=${import.meta.env.VITE_CONTRACTID}&` +
  `langId=${import.meta.env.VITE_LANGID}&` +
  `currency=USD&` +
  `categoryId=${categoryId}&` +
  `limit=100&offset=0&` +
  `profileName=HCL_V2_findProductsByCategoryWithPriceRange`
);

const categoryData = await step1Response.json();
const productPartNumbers = (categoryData.contents || []).map(p => p.partNumber);
```

### Step 2: Get Product Details with Items[]
```typescript
// Second call - Get detailed product info with items[] (SKUs)
const step2Params = new URLSearchParams({
  storeId: import.meta.env.VITE_STOREID,
  catalogId: import.meta.env.VITE_CATALOGID,
  contractId: import.meta.env.VITE_CONTRACTID,
  langId: import.meta.env.VITE_LANGID
});

productPartNumbers.forEach(pn => step2Params.append('partNumber', pn));

const step2Response = await fetch(
  `/search/resources/api/v2/products?${step2Params.toString()}`
);

const productsWithItems = await step2Response.json();

// Extract SKU partNumbers from items[] array
const skuPartNumbers = (productsWithItems.contents || []).flatMap(product => 
  product.items?.[0]?.partNumber || product.partNumber
);
```

### Step 3: Get Inventory (Version-Specific)

**If VITE_COMMERCE_VERSION=commerce-plus:**
```typescript
// Commerce+ - Use /inventory/api/v1/item-inventories
const invParams = new URLSearchParams({
  store: import.meta.env.VITE_STORE_NAME,
  fulfillmentCenter: import.meta.env.VITE_FULFILLMENT_CENTER,
  limit: skuPartNumbers.length.toString(),
  availableToPromise: 'false'
});

skuPartNumbers.forEach(sku => invParams.append('partNumber', sku));

const inventoryResponse = await fetch(
  `/inventory/api/v1/item-inventories?${invParams.toString()}`
);

const inventoryData = await inventoryResponse.json();

// Build inventory map
const inventoryMap = new Map();
(inventoryData.contents || []).forEach(item => {
  const fc = item.fulfillmentCenters?.[0];
  const qty = Number(fc?.availableQuantity || item.totalAvailableQuantity || 0);
  inventoryMap.set(item.partNumber, qty);
});
```

**If VITE_COMMERCE_VERSION=commerce-9x:**
```typescript
// Commerce 9.x - Use /wcs/resources
const skuPartNumbersStr = skuPartNumbers.join(',');

const inventoryResponse = await fetch(
  `/wcs/resources/store/${import.meta.env.VITE_STOREID}/inventoryavailability/byPartNumber/${skuPartNumbersStr}?langId=${import.meta.env.VITE_LANGID}`
);

const inventoryData = await inventoryResponse.json();

// Build inventory map
const inventoryMap = new Map();
(inventoryData.InventoryAvailability || []).forEach(item => {
  inventoryMap.set(item.partNumber, Number(item.availableQuantity || 0));
});
```

### Step 4: Map SKU Inventory Back to Products
```typescript
// Create product-to-SKU mapping
const productToSkuMap = new Map<string, string>();
productsWithItems.forEach((product: any) => {
  const skuPartNumber = product.items?.[0]?.partNumber || product.partNumber;
  productToSkuMap.set(product.partNumber, skuPartNumber);
});

// Merge inventory into original products using the mapping
const productsWithInventory = originalProducts.map(product => {
  const skuPartNumber = productToSkuMap.get(product.partNumber) || product.partNumber;
  const inventory = inventoryMap.get(skuPartNumber);
  
  return {
    ...product,
    availableQuantity: inventory?.qty || 0,
    inventoryStatus: inventory?.status || 'Unknown',
    inStock: (inventory?.qty || 0) > 0
  };
});
```

## Complete SDK Helper Example

```typescript
// In CategoryPage.tsx - fetchInventory helper
const fetchInventory = async (productsToCheck: any[]) => {
  if (productsToCheck.length === 0) return productsToCheck;

  try {
    // Step 1: Get product part numbers
    const productPartNumbers = productsToCheck.map(p => p.partNumber).filter(Boolean);
    
    // Step 2: Fetch product details with items[] (CRITICAL - DO NOT SKIP!)
    const productDetailsResponse = await commerceClient.products.getProductsByPartNumber(productPartNumbers);
    const productsWithItems = productDetailsResponse.contents || [];

    // Extract SKU part numbers from items[] array
    const skuPartNumbers = productsWithItems.map((product: any) => 
      product.items?.[0]?.partNumber || product.partNumber
    ).filter(Boolean);

    // Step 3: Fetch inventory using SKU part numbers
    const commerceVersion = import.meta.env.VITE_COMMERCE_VERSION;
    let inventoryMap = new Map<string, { qty: number; status: string }>();

    if (commerceVersion === 'commerce-plus') {
      const params = new URLSearchParams({
        store: import.meta.env.VITE_STORE_NAME,
        fulfillmentCenter: import.meta.env.VITE_FULFILLMENT_CENTER,
        limit: skuPartNumbers.length.toString(),
        availableToPromise: 'false'
      });
      skuPartNumbers.forEach(sku => params.append('partNumber', sku));
      
      const response = await fetch(`/inventory/api/v1/item-inventories?${params.toString()}`);
      const data = await response.json();
      
      (data.contents || []).forEach((item: any) => {
        const fc = item.fulfillmentCenters?.[0];
        const qty = Number(fc?.availableQuantity || item.totalAvailableQuantity || 0);
        const status = fc?.inventoryStatus || 'Available';
        inventoryMap.set(item.partNumber, { qty, status });
      });
    } else {
      // Commerce 9.x flow...
    }

    // Step 4: Create mapping and merge
    const productToSkuMap = new Map<string, string>();
    productsWithItems.forEach((product: any) => {
      const skuPartNumber = product.items?.[0]?.partNumber || product.partNumber;
      productToSkuMap.set(product.partNumber, skuPartNumber);
    });

    return productsToCheck.map(product => {
      const skuPartNumber = productToSkuMap.get(product.partNumber) || product.partNumber;
      const inventory = inventoryMap.get(skuPartNumber);
      
      return {
        ...product,
        availableQuantity: inventory?.qty || 0,
        inventoryStatus: inventory?.status || 'Unknown',
        inStock: (inventory?.qty || 0) > 0
      };
    });
  } catch (error) {
    console.error('Failed to fetch inventory:', error);
    return productsToCheck; // Return without inventory on error
  }
};
```

## PDP Inventory Pattern (Single SKU)

**For Product Detail Pages, fetch inventory when user selects a variant:**

```typescript
// If VITE_COMMERCE_VERSION=commerce-plus:
useEffect(() => {
  if (!selectedSKU?.partNumber) return;
  
  const checkInventory = async () => {
    try {
      const params = new URLSearchParams({
        store: import.meta.env.VITE_STORE_NAME,
        fulfillmentCenter: import.meta.env.VITE_FULFILLMENT_CENTER,
        limit: '1',
        availableToPromise: 'false'
      });
      params.append('partNumber', selectedSKU.partNumber);
      
      const response = await fetch(
        `/inventory/api/v1/item-inventories?${params.toString()}`
      );
      const data = await response.json();
      
      const item = data.contents?.[0];
      const fc = item?.fulfillmentCenters?.[0];
      const qty = Number(fc?.availableQuantity || 0);
      
      setInventoryQty(qty);
      setInventoryStatus(fc?.inventoryStatus || 'unknown');
    } catch (error) {
      console.error('Inventory check failed:', error);
    }
  };
  
  checkInventory();
}, [selectedSKU]);

// If VITE_COMMERCE_VERSION=commerce-9x:
useEffect(() => {
  if (!selectedSKU?.partNumber) return;
  
  const checkInventory = async () => {
    try {
      const response = await fetch(
        `/wcs/resources/store/${import.meta.env.VITE_STOREID}/inventoryavailability/byPartNumber/${selectedSKU.partNumber}?langId=${import.meta.env.VITE_LANGID}`
      );
      const data = await response.json();
      
      const item = data.InventoryAvailability?.[0];
      const qty = Number(item?.availableQuantity || 0);
      
      setInventoryQty(qty);
      setInventoryStatus(item?.inventoryStatus || 'unknown');
    } catch (error) {
      console.error('Inventory check failed:', error);
    }
  };
  
  checkInventory();
}, [selectedSKU]);
```

## Display Inventory Status

```typescript
// Product card inventory badge
{product.inStock ? (
  <span className="inline-flex items-center px-2 py-1 rounded-full text-xs bg-green-100 text-green-800">
    ✓ In Stock
    {product.availableQuantity && (
      <span className="ml-1">({product.availableQuantity} available)</span>
    )}
  </span>
) : (
  <span className="inline-flex items-center px-2 py-1 rounded-full text-xs bg-red-100 text-red-800">
    Out of Stock
  </span>
)}

// PDP inventory display
<div className="flex items-center gap-2 text-sm">
  {inventoryQty > 0 ? (
    <>
      <span className="text-green-600">✓ In Stock</span>
      <span className="text-muted-foreground">
        ({inventoryQty} available)
      </span>
    </>
  ) : (
    <span className="text-red-600">Out of Stock</span>
  )}
</div>
```

## Integration Checklist

- ✅ `.env` has all required variables (STOREID, CATALOGID, CONTRACTID, LANGID)
- ✅ `.env` has VITE_COMMERCE_VERSION set correctly
- ✅ For Commerce+: Also has STORE_NAME and FULFILLMENT_CENTER
- ✅ **ALL API calls go through local proxy** (never direct Commerce URL)
- ✅ **PLP uses 3-step flow: category → product details → inventory**
- ✅ **Step 1**: Get products by category (product partNumbers)
- ✅ **Step 2**: Fetch product details with `getProductsByPartNumber()` to get `items[]` array
- ✅ **Step 2 CRITICAL**: Extract SKU partNumbers from `items[0].partNumber` (NOT product.partNumber!)
- ✅ **Step 3**: Pass SKU partNumbers (from Step 2) to inventory API
- ✅ **Step 4**: Map SKU inventory back to original products using product→SKU mapping
- ✅ Step 3 uses correct endpoint based on commerce version
- ✅ Display availability badges based on quantity
- ✅ **NEVER pass product partNumbers directly to inventory API** - always get SKU partNumbers first!

## Common Issues & Solutions

**Issue**: Inventory API returns empty results for all products
**Solution**: Check that you're passing SKU partNumbers (from Step 2) not product partNumbers

**Issue**: Step 2 is skipped, inventory calls fail
**Solution**: Always fetch product details with `getProductsByPartNumber()` to get the `items[]` array

**Issue**: Wrong inventory API endpoint used
**Solution**: Check `VITE_COMMERCE_VERSION` environment variable and use correct endpoint

**Issue**: Commerce+ inventory fails
**Solution**: Verify `VITE_STORE_NAME` and `VITE_FULFILLMENT_CENTER` are set correctly
