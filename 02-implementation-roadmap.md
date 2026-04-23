# HCL Commerce Implementation Roadmap

## 📋 RECOMMENDED IMPLEMENTATION ORDER

Follow this order to minimize rework and handle authentication dependencies properly:

### Phase 1: Browsing & Discovery (No Auth Required)
1. ✅ **Categories** - Navigation structure
2. ✅ **Category Pages** - Product listing with facets
3. ✅ **Product Detail Pages** - Single product view with variants
4. ✅ **Inventory** - Stock status on PLP and PDP
5. **Search** - Product search with facets

### Phase 2: User Authentication & Cart
6. **Authentication** - Login/logout/guest sessions
7. **Cart/Add to Cart** - Shopping cart functionality
8. **Promotions** - Deals, sales, coupons (show on products/cart)

### Phase 3: Purchase Flow
9. **Checkout** - Order submission
10. **Order History** - Past orders view

### Phase 4: B2B Features (Optional)
11. **Requisition Lists** - Shopping lists
12. **Organizations** - B2B org management
13. **User Management** - Buyer/approver roles

### Phase 5: Supporting Features
14. **Store Locator** - Physical store finder
15. **Marketing/E-Spots** - Featured content

**Why This Order?**
- Browse features work without login (better UX)
- Auth before cart = simpler implementation, persisted carts
- Checkout and orders require auth anyway
- B2B features build on basic cart/checkout

## 🚀 COMMON INTEGRATION COMMANDS

When user says these phrases, follow the patterns:

### Phase 1: Browsing & Discovery
- "Implement categories" → Categories pattern
- "Implement category pages" → PLP pattern (includes facet transformation)
- "Implement product pages" OR "Implement product detail pages" → PDP pattern (fullImage + VITE_HOST_URL, check for multi-SKU, show SKU number)
- "Show inventory" → Inventory pattern (3-step PLP flow or SDK helper)
- "Implement search" → Search pattern (includes facet transformation)

### Phase 2: Authentication & Cart
- "Implement login" OR "Implement authentication" → Auth pattern
- "Implement cart" → Cart/Add to cart pattern
- "Show promotions" → Promotions pattern
- "Implement wishlists" OR "Add favorites" → Wishlists pattern

### Phase 3: Purchase Flow
- "Implement checkout" → Checkout flow pattern
- "Show order history" OR "Implement order history" → Orders pattern
- "Implement user account" OR "Add account page" → User account page pattern (profile, orders, wishlists, checkout profiles)

### Phase 4: B2B & Supporting Features
- "Add B2B features" → Requisition lists + Organizations
- "Add store locator" → Store locator pattern
- "Add marketing content" → E-spots/featured products pattern

### Troubleshooting
- "Fix facet filtering" → Use mandatory facet transformation patterns
- "Format price ranges" → Use formatPriceRangeLabel helper function
- "Implement facets" → Use complete facet transformation with price range formatting

## 📄 MOCK DATA REPLACEMENT STRATEGY

### When Replacing Mock Data:

1. **Locate mock data** (usually arrays of objects in components or separate files)
2. **Identify the shape** (what properties exist)
3. **Find matching SDK API** (use list above)
4. **Fetch real data** from API
5. **Transform response** to match original mock shape
6. **Replace mock with state** populated from API
7. **Add loading and error states**

### Example Pattern:
```typescript
// BEFORE (Mock):
const products = [
  { id: 1, title: 'Product 1', price: 99.99, image: '/mock.jpg' },
  { id: 2, title: 'Product 2', price: 149.99, image: '/mock2.jpg' }
];

// AFTER (Real API):
const [products, setProducts] = useState([]);
const [loading, setLoading] = useState(true);

useEffect(() => {
  const load = async () => {
    try {
      const response = await commerceClient.products.getProductsByCategory({
        categoryId: '10501',
        limit: 12
      });
      
      const transformed = (response.contents || []).map(transformProductForCard);
      setProducts(transformed);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  };
  load();
}, []);
```

## ⚠️ CRITICAL RULES - NEVER VIOLATE

1. **IMAGE HANDLING - CRITICAL:**
   - **REQUIRED: Create image helper wrapper** in `src/lib/imageHelpers.ts` (see 01-setup-and-configuration.md)
   - **Category/Product List pages**: Use `getCommerceImageUrl()` from `@/lib/imageHelpers` with `thumbnail` or `path` property
   - **Product Detail pages**: Use `fullImage` property with `VITE_HOST_URL` prefix (not STORE_HOST)
   - **Cart items**: Use `getCommerceImageUrl(item.thumbnail)` from `@/lib/imageHelpers` - SAME helper as PLP
   - **Cart icon/thumbnails**: ALWAYS use `getCommerceImageUrl()` from `@/lib/imageHelpers` for consistency
   - **⚠️ Without the wrapper, images will work inconsistently (50/50) - MUST create it first!**

2. **CATEGORY TRANSFORMATION - CRITICAL:**
   - **ALWAYS preserve BOTH `id` AND `uniqueID` fields** in transformation
   - `id: cat.uniqueID` - For React keys
   - `uniqueID: cat.uniqueID` - For API calls (NEVER OMIT!)
   - **Without `uniqueID` preserved, CategoryPage cannot make API calls**

3. **CATEGORY ID vs NAME - CRITICAL:**
   - **For API calls**: ALWAYS use `category.uniqueID` (numeric ID like "3074457345616677684")
   - **For display**: ALWAYS use `category.name` (text like "Living Room")
   - **NEVER pass category.name to API calls** - will cause errors

4. **PRICE FORMATTING - CRITICAL:**
   - **ALWAYS use `formatPrice()`** for displaying prices from API
   - API returns strings like "10.5" - MUST format to "$10.50"
   - **NEVER display raw price values** - they may have 1 decimal place

5. **FACET RULES - MANDATORY:**
   - **ALWAYS use `entry.value`** for filtering (URL-encoded format)
   - **ALWAYS use `entry.label`** for display text
   - **ALWAYS decode values** before sending to API (`decodeURIComponent(value)`)
   - **ALWAYS format price ranges** using `formatPriceRangeLabel()` helper

6. **SESSION PERSISTENCE - CRITICAL:**
   - **ALWAYS persist tokens** (WCToken, WCTrustedToken) in localStorage
   - **ALWAYS restore tokens** on app mount from localStorage
   - **Session must survive page refresh** - Users stay logged in

7. **ORDER HISTORY - 2-STEP PATTERN (CRITICAL):**
   - **`getOrderHistory()` returns summary data ONLY** - NO `orderItem` array!
   - **To get item counts, you MUST fetch individual order details** using `getOrderById()`

8. **Other Critical Rules:**
   - **NEVER show IDs** in UI (use .name fields for display)
   - **ALWAYS use seo.href** for navigation (not /category/{id})
   - **SKU partNumber for cart**, NOT product partNumber
   - **ALWAYS display SKU number** on product detail pages under title
   - **Quantity as string** in cart API: `String(quantity)`
   - **Filter "Defining" attributes** for variants: `usage === 'Defining'`
   - **Wrap API calls** in try-catch always

Always transform API responses to match existing component prop names and structures.
