# Cart & Add to Cart Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Image helper wrapper created (`src/lib/imageHelpers.ts`)
> - AuthContext created (see `docs/cookbooks/08-authentication-implementation.md`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Cart enrichment (fetching product details)
> - Image handling for cart items
> - SKU partNumber vs product partNumber

## 🛒 IMPLEMENT CART / ADD TO CART

**User Command**: "implement cart" OR "wire up add to cart buttons"

## ⚠️ CRITICAL - Cart Retrieval

- The cart is NOT a separate entity - it's an order with status "N" (New) or "P" (Pending)
- Use `commerceClient.cart.getCartDirect()` for cart page (direct endpoint)
- Use `commerceClient.cart.getCart()` for simple cart count (uses orders API)
- Returns empty object or `null` if no cart exists

## ⚠️ CRITICAL - Add to Cart Parameters

From analysis of actual HCL Commerce requests, these parameters are REQUIRED for proper cart behavior:
- `orderId: "."` - Targets current cart
- `x_calculateOrder: "1"` - Triggers price/tax calculation
- `x_calculationUsage: "-1,-2,-3,-4,-5,-6,-7"` - Enables all calculations
- `x_inventoryValidation: true` - Validates inventory on add
- `contractId` - Include in orderItem for B2B

## ⚠️ CRITICAL - Inventory Validation Before Add to Cart

**MUST check inventory BEFORE adding items to cart:**
- If no inventory found (`availableQuantity === 0`), prevent adding to cart
- Show "Out of Stock" message to user
- Check if requested quantity exceeds available quantity
- Display "Out of Stock" in cart for items with no inventory

## What to Do

1. Create Cart Context Provider for global cart state
2. Wire Add to Cart buttons with proper parameters
3. Implement cart icon/badge with auto-refresh
4. Create cart page with full workflow:
   - Get cart contents
   - **Enrich with product details** (names, images, metadata)
   - Get shipping options
   - Display order summary
5. Handle cart updates and deletions with proper recalculation
6. **Use same image helper** - `getCommerceImageUrl()` for cart items (consistency with PLP/PDP)
7. **Fetch product details** for SKUs in cart using `getProductsByPartNumber()`

## Step 1: Create Cart Context Provider (CRITICAL for cart icon updates)

**File: `src/contexts/CartContext.tsx`**

```typescript
import { createContext, useContext, useState, useCallback, useEffect, ReactNode } from 'react';
import { commerceClient } from '@/lib/commerce';

interface CartContextType {
  cartCount: number;
  isLoading: boolean;
  refreshCart: () => Promise<void>;
}

const CartContext = createContext<CartContextType>({
  cartCount: 0,
  isLoading: false,
  refreshCart: async () => {},
});

export function useCart() {
  const context = useContext(CartContext);
  if (!context) {
    throw new Error('useCart must be used within CartProvider');
  }
  return context;
}

export function CartProvider({ children }: { children: ReactNode }) {
  const [cartCount, setCartCount] = useState(0);
  const [isLoading, setIsLoading] = useState(false);
  
  const refreshCart = useCallback(async () => {
    setIsLoading(true);
    try {
      const cart = await commerceClient.cart.getCart();
      
      if (!cart || !cart.orderItem) {
        setCartCount(0);
        return;
      }
      
      // Calculate total quantity across all items
      const count = (cart.orderItem || [])
        .reduce((sum: number, item: any) => sum + Number(item.quantity || 0), 0);
      
      setCartCount(count);
    } catch (error) {
      console.error('Failed to refresh cart:', error);
      setCartCount(0);
    } finally {
      setIsLoading(false);
    }
  }, []);
  
  // Load cart count on mount
  useEffect(() => {
    refreshCart();
  }, [refreshCart]);
  
  return (
    <CartContext.Provider value={{ cartCount, isLoading, refreshCart }}>
      {children}
    </CartContext.Provider>
  );
}
```

**Wrap your app with CartProvider:**
```typescript
// src/App.tsx or main.tsx
import { CartProvider } from '@/contexts/CartContext';

function App() {
  return (
    <CartProvider>
      {/* Your app routes */}
    </CartProvider>
  );
}
```

## Step 2: Cart Icon/Badge Component

**File: `src/components/CartIcon.tsx`**

```typescript
import { ShoppingCart } from 'lucide-react';
import { Link } from 'react-router-dom';
import { useCart } from '@/contexts/CartContext';

export function CartIcon() {
  const { cartCount, isLoading } = useCart();
  
  return (
    <Link to="/cart" className="relative">
      <ShoppingCart className="h-6 w-6" />
      {cartCount > 0 && (
        <span className="absolute -top-2 -right-2 bg-primary text-primary-foreground rounded-full h-5 w-5 flex items-center justify-center text-xs font-bold">
          {cartCount > 99 ? '99+' : cartCount}
        </span>
      )}
    </Link>
  );
}
```

## Step 3: Enhanced Add to Cart Hook with Inventory Check

**⚠️ CRITICAL: Check inventory BEFORE adding to cart!**

**⚠️ CRITICAL: Use ALL required parameters for proper cart behavior!**

```typescript
// src/hooks/useAddToCart.ts
import { useState } from 'react';
import { useCart } from '@/contexts/CartContext';
import { commerceClient } from '@/lib/commerce';
import { useToast } from '@/hooks/use-toast';

export function useAddToCart() {
  const { refreshCart } = useCart();
  const { toast } = useToast();
  const [isAdding, setIsAdding] = useState(false);
  
  const addToCart = async (skuPartNumber: string, quantity: number = 1) => {
    setIsAdding(true);
    
    try {
      // ✅ CRITICAL: Check inventory BEFORE adding to cart
      // If no inventory found, prevent adding to cart
      let inventoryAvailable = false;
      let availableQuantity = 0;
      
      try {
        const inventoryResponse = await commerceClient.inventory.getInventory({
          partNumber: [skuPartNumber]
        });
        
        // Handle both Commerce+ and Commerce 9.x responses
        const inventory = inventoryResponse.contents?.[0] || 
                         inventoryResponse.InventoryAvailability?.[0];
        
        if (inventory) {
          availableQuantity = Number(inventory.availableQuantity || 0);
          inventoryAvailable = availableQuantity > 0;
        }
      } catch (inventoryError) {
        console.error('Inventory check failed:', inventoryError);
        // If inventory check fails, allow add to cart (API will validate)
        // But show warning to user
        toast({
          title: 'Inventory check unavailable',
          description: 'Adding to cart...',
          variant: 'default',
        });
      }
      
      // ✅ CRITICAL: Prevent adding if no inventory found
      if (!inventoryAvailable) {
        toast({
          title: 'Out of Stock',
          description: 'This item is currently out of stock and cannot be added to cart.',
          variant: 'destructive',
        });
        return false;
      }
      
      // ✅ CRITICAL: Check if requested quantity exceeds available
      if (quantity > availableQuantity) {
        toast({
          title: 'Insufficient Stock',
          description: `Only ${availableQuantity} item(s) available.`,
          variant: 'destructive',
        });
        return false;
      }
      
      // ✅ CRITICAL: Include ALL parameters for proper cart behavior
      await commerceClient.cart.addOrderItem({
        orderId: '.',                                    // ✅ Current cart
        x_calculateOrder: '1',                           // ✅ Trigger calculation
        x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',     // ✅ All calculations
        x_inventoryValidation: true,                     // ✅ Validate inventory
        orderItem: [{
          partNumber: skuPartNumber,                     // ✅ SKU part number
          quantity: String(quantity),                    // ✅ Must be string
          contractId: import.meta.env.VITE_CONTRACTID    // ✅ Contract ID
        }]
      });
      
      // ✅ CRITICAL: Refresh cart count immediately
      await refreshCart();
      
      toast({
        title: 'Added to cart',
        description: `${quantity} item(s) added successfully`,
      });
      
      return true;
    } catch (error: any) {
      console.error('Add to cart failed:', error);
      
      // Handle inventory-related errors from API
      if (error?.message?.includes('inventory') || error?.message?.includes('stock')) {
        toast({
          title: 'Out of Stock',
          description: 'This item is currently out of stock.',
          variant: 'destructive',
        });
      } else {
        toast({
          title: 'Failed to add to cart',
          description: 'Please try again.',
          variant: 'destructive',
        });
      }
      return false;
    } finally {
      setIsAdding(false);
    }
  };
  
  return { addToCart, isAdding };
}
```

**Usage in PDP:**
```typescript
const { addToCart, isAdding } = useAddToCart();

const handleAddToCart = () => {
  const skuToAdd = selectedSKU?.partNumber || product?.partNumber;
  addToCart(skuToAdd, quantity);
};

<button onClick={handleAddToCart} disabled={isAdding}>
  {isAdding ? 'Adding...' : 'Add to Cart'}
</button>
```

**Usage in PLP (Quick Add):**
```typescript
const { addToCart, isAdding } = useAddToCart();

const handleQuickAdd = (product: any) => {
  const skuPartNumber = product.items?.[0]?.partNumber || product.partNumber;
  addToCart(skuPartNumber, 1);
};

<button onClick={() => handleQuickAdd(product)} disabled={isAdding}>
  Quick Add
</button>
```

## Step 4: Complete Cart Page Implementation

**⚠️ CRITICAL: Cart page requires multiple API calls in sequence**

Based on actual HCL Commerce workflow, the cart page needs:
1. **Cart contents** (`getCartDirect`) - Get order items with basic info
2. **Product details** (`getProductsByPartNumber`) - Enrich cart items with product names, images, metadata
3. **Shipping options** (`getUsableShippingInfo`) - Get available shipping methods

**Why Step 2 is Critical:**
- Cart API returns minimal data: `item.description` (often just SKU), basic thumbnail
- Products API returns rich data: `product.name`, `product.manufacturer`, high-quality images
- Without enrichment: Cart shows "LR-FNTR-0003-0001" instead of "Supreme Rocoz Vintage Sofa Chair"

**File: `src/pages/CartPage.tsx`**

**⚠️ CRITICAL - Cart Images:**
- **ALWAYS use `getCommerceImageUrl()` for cart item images**
- Cart items return `item.thumbnail` - must be prefixed like PLP/PDP
- Same helper ensures consistent image handling across the entire app
- Handles relative paths, absolute URLs, and missing images uniformly

```typescript
import { useEffect, useState } from 'react';
import { useCart } from '@/contexts/CartContext';
import { commerceClient } from '@/lib/commerce';
import { formatPrice, getCommerceImageUrl } from 'hcl-commerce-api-sdk';  // ✅ Import from SDK
import { useToast } from '@/hooks/use-toast';

export function CartPage() {
  const { refreshCart } = useCart();
  const { toast } = useToast();
  const [cart, setCart] = useState<any>(null);
  const [cartItems, setCartItems] = useState<any[]>([]);
  const [shippingInfo, setShippingInfo] = useState<any>(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    loadCartData();
  }, []);
  
  const loadCartData = async () => {
    setLoading(true);
    try {
      // Step 1: Get cart contents (use direct endpoint for cart page)
      const cartData = await commerceClient.cart.getCartDirect({
        langId: '-1',
        currency: 'USD',
        sortOrderItemBy: 'orderItemID'
      });
      
      setCart(cartData);
      
      if (!cartData || !cartData.orderItem) {
        setCartItems([]);
        return;
      }
      
      // Transform cart items for display
      // ⚠️ CRITICAL: Always use getCommerceImageUrl() for cart item images
      // This ensures consistency with PLP/PDP and handles relative paths correctly
      const items = (cartData.orderItem || []).map((item: any) => ({
        id: item.orderItemId,
        orderItemId: item.orderItemId,
        sku: item.partNumber,
        partNumber: item.partNumber,
        productId: item.productId,
        name: item.description || item.partNumber,
        quantity: Number(item.quantity),
        
        // ✅ CRITICAL: Format prices to 2 decimal places
        price: formatPrice(item.unitPrice),
        total: formatPrice(item.orderItemPrice),
        priceValue: item.unitPrice,
        totalValue: item.orderItemPrice,
        
        // ✅ CRITICAL: Use getCommerceImageUrl() for all cart images
        // Same helper used for PLP/PDP - ensures consistent image handling
        thumbnail: getCommerceImageUrl(item.thumbnail),
        image: getCommerceImageUrl(item.thumbnail),
        
        // Additional fields from API
        adjustment: item.adjustment || [],
        totalAdjustment: item.totalAdjustment,
        inventoryStatus: item.orderItemInventoryStatus,
        // ✅ Initialize inventory fields (will be enriched in next step)
        availableQuantity: 0,
        inStock: true,
      }));
      
      setCartItems(items);
      
      // Step 2: Enrich cart items with product details AND inventory (CRITICAL for images, names, stock status)
      // ⚠️ Cart API returns minimal item data - fetch full product details for better display
      // ⚠️ CRITICAL: Also check inventory to show "Out of Stock" status
      if (items.length > 0) {
        try {
          const partNumbers = items.map(item => item.partNumber).filter(Boolean);
          
          // Fetch product details and inventory in parallel
          const [productsResponse, inventoryResponse] = await Promise.all([
            commerceClient.products.getProductsByPartNumber(partNumbers),
            commerceClient.inventory.getInventory({ partNumber: partNumbers }).catch(() => null)
          ]);
          
          const productsMap = new Map(
            (productsResponse.contents || []).map((p: any) => [p.partNumber, p])
          );
          
          // Build inventory map (handle both Commerce+ and Commerce 9.x responses)
          const inventoryMap = new Map();
          if (inventoryResponse) {
            const inventoryItems = inventoryResponse.contents || 
                                  inventoryResponse.InventoryAvailability || [];
            inventoryItems.forEach((inv: any) => {
              const partNum = inv.partNumber || inv.partnumber;
              if (partNum) {
                inventoryMap.set(partNum, {
                  availableQuantity: Number(inv.availableQuantity || 0),
                  inventoryStatus: inv.inventoryStatus || 'unknown',
                  inStock: Number(inv.availableQuantity || 0) > 0
                });
              }
            });
          }
          
          // Merge product details and inventory into cart items
          const enrichedItems = items.map(item => {
            const productDetails = productsMap.get(item.partNumber);
            const inventory = inventoryMap.get(item.partNumber);
            
            return {
              ...item,
              // ✅ Use product name instead of cart's generic description
              name: productDetails?.name || item.name,
              // ✅ Use high-quality product thumbnail
              thumbnail: getCommerceImageUrl(productDetails?.thumbnail || item.thumbnail),
              image: getCommerceImageUrl(productDetails?.thumbnail || item.thumbnail),
              // ✅ Add product metadata
              manufacturer: productDetails?.manufacturer,
              seo: productDetails?.seo,
              // ✅ CRITICAL: Add inventory status for "Out of Stock" display
              availableQuantity: inventory?.availableQuantity ?? 0,
              inventoryStatus: inventory?.inventoryStatus ?? item.inventoryStatus ?? 'unknown',
              inStock: inventory?.inStock ?? (inventory?.availableQuantity ?? 0) > 0,
            };
          });
          
          setCartItems(enrichedItems);
        } catch (error) {
          console.error('Failed to enrich cart items with product details:', error);
          // Continue with basic cart items if enrichment fails
          setCartItems(items);
        }
      }
      
      // Step 3: Get shipping information (parallel)
      try {
        const shipping = await commerceClient.cart.getUsableShippingInfo({
          langId: '-1'
        });
        setShippingInfo(shipping);
      } catch (error) {
        console.error('Failed to load shipping info:', error);
      }
      
    } catch (error) {
      console.error('Failed to load cart:', error);
      setCartItems([]);
    } finally {
      setLoading(false);
    }
  };
  
  const updateQuantity = async (orderItemId: string, newQty: number) => {
    // ⚠️ CRITICAL: If quantity is 0 or less, remove the item
    if (newQty < 1) {
      return removeItem(orderItemId);
    }
    
    try {
      // ✅ SDK now automatically includes calculation parameters
      await commerceClient.cart.updateOrderItem({
        orderItemId,  // ✅ Include at top level for single item updates
        orderItem: [{ 
          orderItemId, 
          quantity: String(newQty) 
        }]
      });
      
      // Reload cart data
      await loadCartData();
      await refreshCart(); // Update cart icon
      
      toast({ title: 'Quantity updated' });
    } catch (error) {
      console.error('Failed to update quantity:', error);
      toast({ 
        title: 'Failed to update quantity', 
        variant: 'destructive' 
      });
    }
  };
  
  const removeItem = async (orderItemId: string) => {
    try {
      // ✅ SDK now uses quantity="0" pattern (proper HCL Commerce method)
      // This ensures cart totals, taxes, and promotions recalculate correctly
      await commerceClient.cart.deleteOrderItem(orderItemId);
      
      // Reload cart data
      await loadCartData();
      await refreshCart(); // Update cart icon
      
      toast({ title: 'Item removed from cart' });
    } catch (error) {
      console.error('Failed to remove item:', error);
      toast({ 
        title: 'Failed to remove item', 
        variant: 'destructive' 
      });
    }
  };
  
  if (loading) {
    return <div>Loading cart...</div>;
  }
  
  if (cartItems.length === 0) {
    return (
      <div className="container py-8">
        <h1 className="text-3xl font-bold mb-4">Shopping Cart</h1>
        <p>Your cart is empty.</p>
        <a href="/" className="mt-4 inline-block px-6 py-2 bg-primary text-primary-foreground rounded-lg">
          Continue Shopping
        </a>
      </div>
    );
  }
  
  return (
    <div className="container py-8">
      <h1 className="text-3xl font-bold mb-8">Shopping Cart</h1>
      
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        {/* Cart Items */}
        <div className="lg:col-span-2">
          {cartItems.map(item => (
            <div key={item.id} className="flex gap-4 border-b py-4">
              {/* ✅ Image from enriched product data */}
              <img 
                src={item.image} 
                alt={item.name}
                className="w-24 h-24 object-cover rounded"
              />
              
              <div className="flex-1">
                {/* ✅ Product name from enriched data (not cart's description) */}
                <h3 className="font-semibold">{item.name}</h3>
                {item.manufacturer && (
                  <p className="text-xs text-muted-foreground">{item.manufacturer}</p>
                )}
                <p className="text-sm text-muted-foreground">SKU: {item.sku}</p>
                
                {/* ✅ CRITICAL: Display "Out of Stock" if no inventory found */}
                {!item.inStock || item.availableQuantity === 0 ? (
                  <p className="text-sm font-semibold text-red-600 mt-1">Out of Stock</p>
                ) : (
                  <p className="font-semibold mt-2">{item.price}</p>
                )}
                
                {/* Quantity controls - Disable if out of stock */}
                <div className="flex items-center gap-2 mt-2">
                  <button 
                    onClick={() => updateQuantity(item.orderItemId, item.quantity - 1)}
                    className="px-2 py-1 border rounded hover:bg-muted"
                    disabled={item.quantity <= 1}
                  >
                    -
                  </button>
                  <span className="px-4">{item.quantity}</span>
                  <button 
                    onClick={() => updateQuantity(item.orderItemId, item.quantity + 1)}
                    className="px-2 py-1 border rounded hover:bg-muted disabled:opacity-50 disabled:cursor-not-allowed"
                    disabled={!item.inStock || item.availableQuantity === 0 || item.quantity >= item.availableQuantity}
                    title={!item.inStock || item.availableQuantity === 0 ? 'Out of Stock' : item.quantity >= item.availableQuantity ? 'Maximum quantity reached' : ''}
                  >
                    +
                  </button>
                </div>
              </div>
              
              <div className="text-right">
                {!item.inStock || item.availableQuantity === 0 ? (
                  <p className="text-sm text-red-600 font-semibold">Out of Stock</p>
                ) : (
                  <p className="font-bold">{item.total}</p>
                )}
                <button 
                  onClick={() => removeItem(item.orderItemId)}
                  className="text-sm text-destructive mt-2 hover:underline"
                >
                  Remove
                </button>
              </div>
            </div>
          ))}
        </div>
        
        {/* Order Summary */}
        <div className="bg-muted p-6 rounded-lg h-fit">
          <h2 className="text-xl font-bold mb-4">Order Summary</h2>
          
          <div className="space-y-2">
            <div className="flex justify-between">
              <span>Subtotal</span>
              <span>{formatPrice(cart?.totalProductPrice)}</span>
            </div>
            
            {cart?.totalAdjustment && Number(cart.totalAdjustment) !== 0 && (
              <div className="flex justify-between text-green-600">
                <span>Discount</span>
                <span>{formatPrice(cart.totalAdjustment)}</span>
              </div>
            )}
            
            <div className="flex justify-between">
              <span>Shipping</span>
              <span>{formatPrice(cart?.totalShippingCharge || '0')}</span>
            </div>
            
            <div className="flex justify-between">
              <span>Tax</span>
              <span>{formatPrice(cart?.totalSalesTax || '0')}</span>
            </div>
            
            <div className="border-t pt-2 mt-2">
              <div className="flex justify-between font-bold text-lg">
                <span>Total</span>
                <span>{formatPrice(cart?.grandTotal)}</span>
              </div>
            </div>
          </div>
          
          <button 
            className="w-full bg-primary text-primary-foreground py-3 rounded-lg mt-6 hover:bg-primary/90"
            onClick={() => window.location.href = '/checkout'}
          >
            Proceed to Checkout
          </button>
        </div>
      </div>
    </div>
  );
}
```

## Integration Checklist

- ✅ **Cart Context Provider** created and wrapping app
- ✅ **Cart Icon** using `useCart()` hook for real-time count
- ✅ **Add to Cart** includes ALL required parameters:
  - `orderId: "."`
  - `x_calculateOrder: "1"`
  - `x_calculationUsage: "-1,-2,-3,-4,-5,-6,-7"`
  - `x_inventoryValidation: true`
  - `contractId` in orderItem
- ✅ **Cart refreshes** after every add/update/delete operation
- ✅ **Cart Page** uses `getCartDirect()` for full data
- ✅ **Product details fetched** using `getProductsByPartNumber()` to enrich cart items
- ✅ **Inventory checked** before adding to cart - prevent add if no inventory
- ✅ **Inventory status displayed** in cart - show "Out of Stock" when no inventory found
- ✅ **Product names displayed** from enriched data (not cart's generic description)
- ✅ **Product images** from enriched data for high-quality thumbnails
- ✅ **Prices formatted** with `formatPrice()` helper for ALL price displays
- ✅ **Images use `getCommerceImageUrl()`** - SAME helper as PLP/PDP
- ✅ **Error handling** for all cart operations with toast notifications
- ✅ **Loading states** displayed during operations
- ✅ **Edge cases handled**: quantity < 1 triggers delete, not update
- ✅ **Quantity controls disabled** when out of stock or at max available quantity
- ✅ **Graceful degradation**: If product detail fetch fails, use cart's basic data

## Common Issues & Solutions

**Issue**: Cart icon doesn't update after adding items
**Solution**: Call `refreshCart()` from CartContext after `addOrderItem()`

**Issue**: Cart totals don't calculate
**Solution**: Include `x_calculateOrder: "1"` in addOrderItem request (SDK now does this automatically)

**Issue**: Promotions don't apply
**Solution**: Include `x_calculationUsage: "-1,-2,-3,-4,-5,-6,-7"` for all calculations (SDK now does this automatically)

**Issue**: Items added but inventory not checked
**Solution**: Include `x_inventoryValidation: true` in request (SDK now does this automatically)

**Issue**: Cart page shows empty but icon shows items
**Solution**: Use `getCartDirect()` instead of `getCart()` for cart page

**Issue**: Delete item doesn't work or cart doesn't recalculate
**Solution**: SDK now properly deletes items by setting `quantity: "0"` (HCL Commerce standard pattern)

**Issue**: Cart shows SKU codes instead of product names (e.g., "LR-FNTR-0003-0001")
**Solution**: Enrich cart items with product details using `getProductsByPartNumber()` - see Step 2 in cart page implementation

**Issue**: Cart images are low quality or missing
**Solution**: Fetch product details and use `productDetails.thumbnail` with `getCommerceImageUrl()` helper

**Issue**: Cart items missing product metadata (manufacturer, SEO links, etc.)
**Solution**: Merge product details into cart items as shown in Step 2 enrichment pattern

**Issue**: Items added to cart even when out of stock
**Solution**: Check inventory BEFORE adding to cart using `commerceClient.inventory.getInventory()`. If `availableQuantity === 0`, prevent adding and show "Out of Stock" message.

**Issue**: Cart doesn't show "Out of Stock" for items with no inventory
**Solution**: Fetch inventory for cart items using `getInventory()` and merge into cart items. Display "Out of Stock" when `inStock === false` or `availableQuantity === 0`.

**Issue**: User can increase quantity beyond available stock
**Solution**: Disable quantity increase button when `quantity >= availableQuantity`. Show tooltip explaining why button is disabled.

---

## B2B Cart Implementation

### B2B-Specific Cart Features

B2B carts include additional organization context, purchase order requirements, and organization address support. The SDK automatically handles B2B-specific parameters when adding items to cart.

#### Key B2B Cart Fields

When retrieving the cart, you'll receive B2B-specific information:

```typescript
const cart = await commerceClient.cart.getCartDirect();

// B2B organization context
const orgId = cart.orgUniqueID;                    // "7333333333333342335"
const orgName = cart.orgDistinguishedName;         // "o=demoorg_rossi,o=root organization"
const buyerId = cart.buyerId;                      // "33"
const buyerDN = cart.buyerDistinguishedName;      // "uid=rossidemo,o=demoorg_rossi,o=root organization"

// B2B flags
const poRequired = cart.x_isPurchaseOrderNumberRequired === 'true' || 
                   cart.x_isPurchaseOrderNumberRequired === true;
const personalAddressesAllowed = cart.x_isPersonalAddressesAllowedForShipping === 'true' || 
                                  cart.x_isPersonalAddressesAllowedForShipping === true;
```

#### Purchase Order Number Handling

If `x_isPurchaseOrderNumberRequired` is `true`, you must collect a purchase order number before checkout. See the [Checkout Implementation Guide](10-checkout-implementation.md) for complete PO number handling.

**Quick Example:**
```typescript
// Check if PO number is required
const isPORequired = cart?.x_isPurchaseOrderNumberRequired === 'true' || 
                     cart?.x_isPurchaseOrderNumberRequired === true;

// In your cart/checkout UI
{isPORequired && (
  <div>
    <label>Purchase Order Number *</label>
    <input
      value={purchaseOrderNumber}
      onChange={(e) => setPurchaseOrderNumber(e.target.value)}
      required
    />
  </div>
)}
```

#### Organization Addresses in Shipping

B2B carts support both personal and organization addresses. The `getUsableShippingInfo()` response includes both types:

```typescript
const shippingInfo = await commerceClient.cart.getUsableShippingInfo();

// Shipping addresses include both personal and organization addresses
shippingInfo.usableShippingAddress?.forEach((addr: any) => {
  console.log(addr.nickName);  // Could be "rossidemo" (personal) or "demoorg_rossi" (org)
  console.log(addr.addressId);
});

// Display addresses with organization indicator
{shippingInfo.usableShippingAddress?.map((addr: any) => (
  <div key={addr.addressId}>
    <span>{addr.nickName}</span>
    {addr.nickName.includes('org') || addr.nickName === cart?.orgDistinguishedName?.split(',')[0]?.replace('o=', '') && (
      <span className="badge">Organization Address</span>
    )}
  </div>
))}
```

#### Enhanced Add to Cart for B2B

The SDK automatically includes B2B parameters when adding items. These parameters are included by default but can be overridden:

```typescript
// SDK automatically includes B2B parameters:
// - x_allocate: "***"
// - x_backorder: "***"
// - x_remerge: "***"
// - x_check: "*n"
// - x_validateInventoryForFulfillmentCenter: true

await commerceClient.cart.addOrderItem({
  orderId: '.',
  x_calculateOrder: '1',
  x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',
  x_inventoryValidation: true,
  // B2B parameters are automatically included, but can be overridden:
  // x_allocate: '***',  // Optional override
  // x_backorder: '***', // Optional override
  orderItem: [{
    partNumber: skuPartNumber,
    quantity: String(quantity),
    contractId: currentContractId ?? import.meta.env.VITE_CONTRACTID, // ✅ Required for B2B
    shipModeId: '23001' // Optional: specify shipping mode
  }]
});
```

#### Contract-Aware Cart Operations

All cart operations should respect the current contract from ContractContext:

```typescript
// src/hooks/useB2BCart.ts
import { useContract } from '@/contexts/ContractContext';
import { useCart } from '@/contexts/CartContext';
import { commerceClient } from '@/lib/commerce';

export function useB2BCart() {
  const { currentContractId } = useContract();
  const { refreshCart } = useCart();
  
  const addToCart = async (skuPartNumber: string, quantity: number = 1) => {
    await commerceClient.cart.addOrderItem({
      orderId: '.',
      x_calculateOrder: '1',
      x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',
      x_inventoryValidation: true,
      // B2B parameters automatically included by SDK
      orderItem: [{
        partNumber: skuPartNumber,
        quantity: String(quantity),
        contractId: currentContractId ?? import.meta.env.VITE_CONTRACTID, // ✅ Required for B2B
      }]
    });
    
    await refreshCart();
  };
  
  // When contract changes, refresh cart to get recalculated prices
  const refreshCartOnContractChange = async () => {
    const cart = await commerceClient.cart.getCartDirect();
    // Cart will have contract-aware pricing based on current contract
    await refreshCart();
  };
  
  return { addToCart, refreshCartOnContractChange };
}
```

#### B2B Cart Display Example

When displaying the cart, show B2B-specific information:

```typescript
// src/pages/CartPage.tsx (excerpt)
export function CartPage() {
  const [cart, setCart] = useState<any>(null);
  
  useEffect(() => {
    loadCart();
  }, []);
  
  const loadCart = async () => {
    const cartData = await commerceClient.cart.getCartDirect();
    setCart(cartData);
  };
  
  // Check for B2B flags
  const isPORequired = cart?.x_isPurchaseOrderNumberRequired === 'true' || 
                       cart?.x_isPurchaseOrderNumberRequired === true;
  const orgId = cart?.orgUniqueID;
  const buyerId = cart?.buyerId;
  
  return (
    <div>
      {/* Show organization context if available */}
      {orgId && (
        <div className="mb-4 p-3 bg-blue-50 rounded">
          <p className="text-sm">
            <strong>Organization:</strong> {cart.orgDistinguishedName}
          </p>
          {buyerId && (
            <p className="text-sm">
              <strong>Buyer ID:</strong> {buyerId}
            </p>
          )}
        </div>
      )}
      
      {/* Show PO number requirement warning */}
      {isPORequired && (
        <div className="mb-4 p-3 bg-yellow-50 rounded border border-yellow-200">
          <p className="text-sm font-semibold text-yellow-800">
            ⚠️ Purchase Order Number Required
          </p>
          <p className="text-xs text-yellow-700">
            A purchase order number will be required at checkout.
          </p>
        </div>
      )}
      
      {/* Rest of cart display */}
    </div>
  );
}
```

### B2B Cart Integration Checklist

- ✅ Cart includes `orgUniqueID` and `orgDistinguishedName` in response
- ✅ Purchase order number collected if `x_isPurchaseOrderNumberRequired` is true
- ✅ Organization addresses displayed in shipping address selection
- ✅ Contract ID included in all `addOrderItem` calls
- ✅ Cart refreshed when contract changes (prices recalculate)
- ✅ B2B allocation parameters included in add to cart (handled automatically by SDK)
- ✅ Personal vs organization addresses distinguished in UI
- ✅ B2B context information displayed in cart UI (organization, buyer ID)
- ✅ PO number requirement warning shown to user if applicable
