# HCL Commerce Frontend Setup & Configuration

## Project Context
This is a Lovable.dev frontend being integrated with HCL Commerce APIs.
SDK: github:hcl-team-dev-org/hcl_commerce_api_sdk

## Mission
Replace all mock/static data with real HCL Commerce API calls while preserving existing UI components and design.

## ⚙️ CONFIGURATION - SET THIS FIRST

**HCL Commerce Version**: [USER MUST SPECIFY]
- Set to: **"Commerce+"** if using HCL Commerce+ (latest version with advanced inventory)
- Set to: **"Commerce 9.x"** if using HCL Commerce 9.x (legacy version)

**This determines which inventory API pattern to use:**
- Commerce+ → Use `/inventory/api/v1/item-inventories` (fulfillment center aware)
- Commerce 9.x → Use `/wcs/resources/store/{storeId}/inventoryavailability/byPartNumber`

**How to specify**: Add to .env file:
```env
VITE_COMMERCE_VERSION=commerce-plus
# OR
VITE_COMMERCE_VERSION=commerce-9x
```

## Setup Requirements (Must Complete First)

1. **SDK installed**: `npm install git+https://TOKEN@github.com/hcl-team-dev-org/hcl_commerce_api_sdk.git#v1.0.0`
2. **Commerce version configured** in `.env` (see CONFIGURATION section above)
3. **Environment variables** configured in `.env` (see Commerce Client Setup below)
4. **Vite proxy** configured in `vite.config.ts` (see Vite Proxy Configuration below)
5. **Commerce client** initialized in `src/lib/commerce.ts` ⬇️ **(See section below)**
6. **Image helper wrapper** - REQUIRED for consistent image URLs ⬇️ **(See section below)**
7. **Price helper** (optional wrapper) - SDK includes `formatPrice()` and `formatPriceValue()` ⬇️ **(See section below)**
8. **AuthContext** created in `src/contexts/AuthContext.tsx` for session persistence ⬇️ **(See Authentication section)**
9. **CartContext** created in `src/contexts/CartContext.tsx` for cart state ⬇️ **(See Cart section)**

**Complete step 5 BEFORE implementing any API integrations!**
**Complete step 6 BEFORE implementing category pages or any features that display images!**
**Complete steps 8 and 9 BEFORE implementing authentication and cart features!**
**Step 7 is optional - the SDK now includes price formatting utilities!**

## 🔧 CRITICAL: Commerce Client Setup (CREATE FIRST)

**File: `src/lib/commerce.ts`**
```typescript
import { createCommerceClient } from 'hcl-commerce-api-sdk';

/**
 * Initialize HCL Commerce API Client
 * 
 * This client handles all API communication with HCL Commerce.
 * Tokens (WCToken, WCTrustedToken) are managed automatically.
 */
export const commerceClient = createCommerceClient({
  // Base URLs
  hostUrl: import.meta.env.VITE_HOST_URL,              // Base Commerce host URL
  storeHost: import.meta.env.VITE_STORE_HOST || '',    // For image URLs (full URL)
  
  // API context paths (proxied through Vite)
  transactionContext: import.meta.env.VITE_TRANSACTION_CONTEXT,  // e.g., '/wcs/resources'
  searchContext: import.meta.env.VITE_SEARCH_CONTEXT,            // e.g., '/search/resources'
  
  // Store configuration
  storeId: import.meta.env.VITE_STOREID,
  catalogId: import.meta.env.VITE_CATALOGID,
  contractId: import.meta.env.VITE_CONTRACTID,
  langId: import.meta.env.VITE_LANGID || '-1',
  currency: 'USD',
  
  // Proxy configuration (default: true)
  useProxy: true,  // Use local proxy (Vite dev server or BFF) - recommended for development
  
  // Optional: Commerce version and inventory settings
  // Required for inventory API calls - determines which inventory endpoint to use
  commerceVersion: import.meta.env.VITE_COMMERCE_VERSION,  // 'commerce-plus' or 'commerce-9x'
  storeName: import.meta.env.VITE_STORE_NAME,  // Required for Commerce+ inventory (e.g., 'Ruby')
  fulfillmentCenter: import.meta.env.VITE_FULFILLMENT_CENTER,  // Required for Commerce+ inventory (e.g., 'R00B2C')
});

export default commerceClient;
```

**Environment Variables Required** (`.env` file):
```env
# Commerce host URLs
VITE_HOST_URL=https://your-commerce-host.com
VITE_STORE_HOST=https://your-commerce-host.com

# API Context Paths (must match vite.config.ts proxy)
VITE_TRANSACTION_CONTEXT=/wcs/resources
VITE_SEARCH_CONTEXT=/search/resources

# Store Configuration
VITE_STOREID=10001
VITE_CATALOGID=11501
VITE_CONTRACTID=-11005
VITE_LANGID=-1

# Commerce Version (determines inventory API)
VITE_COMMERCE_VERSION=commerce-plus
# OR
# VITE_COMMERCE_VERSION=commerce-9x

# For Commerce+ inventory (REQUIRED if using Commerce+)
# These are needed for inventory.getInventoryPlus() and inventory.getInventory() calls
VITE_STORE_NAME=YourStoreName
VITE_FULFILLMENT_CENTER=YourFulfillmentCenterCode

# Note: Commerce 9.x inventory uses the transaction context (already configured above)
# No additional inventory settings needed for Commerce 9.x
```

## 🌐 CRITICAL: Vite Proxy Configuration (REQUIRED)

**File: `vite.config.ts`**

**Why Needed**: 
- Avoids CORS issues by proxying API requests through Vite dev server
- Allows using relative URLs instead of full Commerce URLs
- Required for authentication tokens to work properly

**Configuration**:
```typescript
import { defineConfig, loadEnv } from 'vite';
import react from '@vitejs/plugin-react-swc';  // Lovable uses -swc variant
import path from 'path';

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '');
  const TARGET = env.VITE_HOST_URL;

  return {
    plugins: [react()],
    resolve: {
      alias: {
        '@': path.resolve(__dirname, './src'),
      },
    },
    server: {
      proxy: {
        // Transaction context - cart, auth, orders, price, etc.
        // Also handles Commerce 9.x inventory: /wcs/resources/store/{storeId}/inventoryavailability/byPartNumber
        [env.VITE_TRANSACTION_CONTEXT]: {
          target: TARGET,
          changeOrigin: true,
          secure: false,
        },
        
        // Search context - products, categories
        [env.VITE_SEARCH_CONTEXT]: {
          target: TARGET,
          changeOrigin: true,
          secure: false,
        },
        
        // Inventory context - Commerce+ only
        // Handles: /inventory/api/v1/item-inventories
        // Include for compatibility even if using Commerce 9.x (won't break anything)
        '/inventory': {
          target: TARGET,
          changeOrigin: true,
          secure: false,
        },
      },
    },
  };
});
```

**Proxy Mapping**:
- `VITE_TRANSACTION_CONTEXT` (`/wcs/resources`) → Transaction API (cart, orders, auth, checkout, **Commerce 9.x inventory**)
- `VITE_SEARCH_CONTEXT` (`/search/resources`) → Search API (products, categories, facets)
- `/inventory` → **Inventory API (Commerce+ only)** - Handles `/inventory/api/v1/item-inventories` endpoint

**Inventory API Routes**:
- **Commerce+**: `/inventory/api/v1/item-inventories` → Proxied through `/inventory` proxy
- **Commerce 9.x**: `/wcs/resources/store/{storeId}/inventoryavailability/byPartNumber` → Proxied through `VITE_TRANSACTION_CONTEXT`

### useProxy Configuration

**⚠️ IMPORTANT:** The `useProxy` option controls how API URLs are constructed.

**Development (Vite Proxy) - DEFAULT:** Set `useProxy: true`
- All API calls use **relative URLs** like `/inventory/...`, `/wcs/resources/...`
- Proxied through Vite dev server to avoid CORS issues
- Requires proxy configuration in `vite.config.ts`
- ✅ **Recommended for development**

**Production (Direct Calls):** Set `useProxy: false`
- API calls use **full URLs** like `https://commerce.com/inventory/...`
- Calls go directly to Commerce server (no proxy)
- Requires CORS to be properly configured on HCL Commerce server
- Use when deploying without a proxy layer

**Production (Backend-for-Frontend):** Set `useProxy: true`
- If your production app has its own backend proxy (BFF pattern)
- API calls use **relative URLs**, proxied through your backend
- Your backend handles forwarding to Commerce server

## 🖼️ Image URL Helper - REQUIRED WRAPPER

**⚠️ CRITICAL: You MUST create this wrapper helper for images to work consistently!**

The SDK includes `getCommerceImageUrl()`, but it requires passing `storeHost` as a parameter. Without the wrapper, images will work inconsistently (50/50) because developers may forget to pass the hostname or pass it incorrectly.

**✅ REQUIRED: Create this wrapper helper:**

**File: `src/lib/imageHelpers.ts`** (CREATE THIS FILE)
```typescript
import { getCommerceImageUrl as sdkGetImageUrl } from 'hcl-commerce-api-sdk';

/**
 * Image URL helper that prefixes relative image paths with store hostname
 * 
 * This wrapper pre-fills the storeHost from environment variables,
 * ensuring all images are properly prefixed with VITE_STORE_HOST.
 * 
 * Without this wrapper, images will work inconsistently because:
 * - Developers may forget to pass storeHost parameter
 * - storeHost may be passed incorrectly
 * - Relative paths won't resolve correctly
 * 
 * @param path - Image path from API (e.g., "/wcsstore/EmeraldSAS/images/product.jpg")
 * @returns Complete image URL with hostname prefix
 * 
 * @example
 * ```typescript
 * import { getCommerceImageUrl } from '@/lib/imageHelpers';
 * 
 * // Usage in components
 * const imageUrl = getCommerceImageUrl(product.thumbnail);
 * // Returns: "https://your-store.com/wcsstore/EmeraldSAS/images/product.jpg"
 * ```
 */
export function getCommerceImageUrl(path: string | undefined): string {
  return sdkGetImageUrl(path, import.meta.env.VITE_STORE_HOST);
}
```

**Then import from your local wrapper in components:**
```typescript
import { getCommerceImageUrl } from '@/lib/imageHelpers';

// Now you can use it without the storeHost parameter
const imageUrl = getCommerceImageUrl(product.thumbnail);
```

**⚠️ CRITICAL RULES:**
- ✅ **ALWAYS use this wrapper** for ALL Commerce images (products, categories, marketing, user avatars, etc.)
- ✅ **MUST be created before implementing category pages** - images won't work consistently without it
- ✅ **Import from `@/lib/imageHelpers`** (not directly from SDK) to ensure consistent usage
- ❌ **NEVER use raw image paths** from the API - they're relative and won't resolve correctly
- ❌ **NEVER call SDK's `getCommerceImageUrl()` directly** - always use the wrapper

**USE THIS FOR ALL COMMERCE IMAGES - products, categories, marketing, user avatars, etc.**

## 💰 Price Formatting Helper (NOW IN SDK!)

⚠️ **CRITICAL**: HCL Commerce API returns prices as strings like "10.5" or "99" - you MUST format them to always show 2 decimal places!

**✅ These utilities are now included in the SDK!**

Import from the SDK:
```typescript
import { formatPrice, formatPriceValue } from 'hcl-commerce-api-sdk';

// Format with currency symbol
formatPrice("10.5")        // "$10.50"
formatPrice(99)            // "$99.00"
formatPrice("10.5", "€")   // "€10.50"

// Format without currency (for calculations)
formatPriceValue("10.5")   // "10.50"
formatPriceValue(99)       // "99.00"
```

**⚠️ CRITICAL RULES:**
- ✅ **ALWAYS use `formatPrice()`** for displaying ANY price from the API
- ✅ **NEVER display raw price values** - they may have 1 decimal place
- ✅ **Format in transformation** - add formatted prices during data transformation
- ❌ **NEVER assume prices are already formatted** - API returns strings like "10.5"

**Usage in Components:**
```typescript
import { formatPrice } from 'hcl-commerce-api-sdk';

// Product card
<p className="text-lg font-semibold">
  {formatPrice(product.price)}  {/* ✅ Always shows "$10.50", never "$10.5" */}
</p>

// Cart item
<span>{formatPrice(item.unitPrice)}</span>

// Original/strike-through price
{originalPrice && (
  <span className="line-through text-gray-500">
    {formatPrice(originalPrice)}
  </span>
)}
```
