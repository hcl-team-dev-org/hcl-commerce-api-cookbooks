# Order History Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - AuthContext created (see `docs/cookbooks/08-authentication-implementation.md`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Order history 2-step pattern (CRITICAL - see below)
> - Image helper wrapper (`src/lib/imageHelpers.ts`) - REQUIRED for order item images
> - Product details enrichment (fetching product names and images for order items)

## 📜 IMPLEMENT ORDER HISTORY

**User Command**: "implement order history" OR "show past orders" OR "add order history page"

## ⚠️ CRITICAL - 2-Step Pattern for Order History

**This is a CRITICAL requirement that is often missed:**

- **`getOrderHistory()` and `getOrdersByStatus()` return summary data ONLY** - NO `orderItem` array!
- **To get item counts and details, you MUST fetch individual order details** using `getOrderById()`
- Use `Promise.all()` to fetch order details in parallel for performance
- Use `profileName: 'IBM_Details'` to get full order data including `orderItem` array
- Calculate item count: `fullOrder.orderItem?.length || 0`
- Calculate total quantity: `orderItem.reduce((sum, item) => sum + Number(item.quantity), 0)`
- Handle errors gracefully - if detail fetch fails, show order without item count

## Critical Requirements

- Create an OrderHistoryPage component that displays past orders
- Fetch order summaries using `getOrderHistory()`
- Fetch individual order details using `getOrderById()` for each order (2-step pattern)
- **CRITICAL: Fetch product details** for order items to get product names and images
- **CRITICAL: Use image helper** (`getCommerceImageUrl()`) to resolve relative image paths
- Display order information: order number, date, status, item count, total
- Display order items with product images and names (not just SKU codes)
- Handle loading states for both summary and detail fetches
- Support pagination if needed
- Link to order detail page for full order view

## Step-by-Step Implementation

### Step 1: Create Order History Page Route

```typescript
// In your router (e.g., App.tsx)
import { ProtectedRoute } from '@/components/ProtectedRoute';
import { OrderHistoryPage } from '@/pages/OrderHistoryPage';

<Route 
  path="/account/orders" 
  element={
    <ProtectedRoute requireAuth={true}>
      <OrderHistoryPage />
    </ProtectedRoute>
  } 
/>
```

### Step 2: Fetch Order History with 2-Step Pattern

```typescript
// src/pages/OrderHistoryPage.tsx
import { useEffect, useState } from 'react';
import { useAuth } from '@/contexts/AuthContext';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl } from '@/lib/imageHelpers';  // ✅ CRITICAL: Image helper for order item images

interface OrderSummary {
  orderId: string;
  orderNumber: string;
  orderDate: string;
  totalProductPrice?: string;
  grandTotal?: string;
  status?: string;
  // ⚠️ NOTE: Summary does NOT include orderItem array!
}

interface OrderDetail {
  orderId: string;
  orderNumber: string;
  orderDate: string;
  totalProductPrice?: string;
  grandTotal?: string;
  status?: string;
  orderItem?: Array<{
    partNumber: string;
    quantity: string;
    unitPrice?: string;
    productName?: string;
    productImage?: string;  // ✅ Enriched: Product image URL from image helper
    manufacturer?: string;   // ✅ Enriched: Product manufacturer
    [key: string]: any;
  }>;
  [key: string]: any;
}

interface OrderWithDetails extends OrderSummary {
  itemCount?: number;
  totalQuantity?: number;
  details?: OrderDetail;
}

export function OrderHistoryPage() {
  const { userId, isLoggedIn } = useAuth();
  const [orders, setOrders] = useState<OrderWithDetails[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadOrderHistory = async () => {
      if (!isLoggedIn || !userId) {
        setError('Please log in to view order history');
        setLoading(false);
        return;
      }

      try {
        setLoading(true);
        setError(null);

        // ✅ STEP 1: Fetch order summaries (NO orderItem array!)
        const historyResponse = await commerceClient.orders.getOrderHistory({
          userId: userId,
          pageNumber: 1,
          pageSize: 20
        });

        const orderSummaries: OrderSummary[] = historyResponse.order || [];
        
        if (orderSummaries.length === 0) {
          setOrders([]);
          setLoading(false);
          return;
        }

        // ✅ STEP 2: Fetch individual order details in parallel
        // Extract order IDs from summaries
        const orderIds = orderSummaries.map(order => order.orderId);
        
        // Fetch details for all orders in parallel (with chunking for large lists)
        const orderDetails = await commerceClient.orders.getOrdersByIds(orderIds, {
          profileName: 'IBM_Details',  // ✅ CRITICAL: Use IBM_Details to get orderItem array
          chunkSize: 10  // Fetch 10 at a time to avoid overwhelming server
        });

        // ✅ STEP 3: Merge summary data with details
        let ordersWithDetails: OrderWithDetails[] = orderSummaries.map((summary) => {
          const detail = orderDetails.find(d => d.orderId === summary.orderId);
          
          return {
            ...summary,
            itemCount: detail?.orderItem?.length || 0,
            totalQuantity: detail?.orderItem?.reduce(
              (sum, item) => sum + Number(item.quantity || 0),
              0
            ) || 0,
            details: detail
          };
        });

        // ✅ STEP 4: Enrich order items with product details (names, images)
        // Collect all unique partNumbers from all orders
        const allPartNumbers = new Set<string>();
        ordersWithDetails.forEach(order => {
          order.details?.orderItem?.forEach(item => {
            if (item.partNumber) {
              allPartNumbers.add(item.partNumber);
            }
          });
        });

        // Fetch product details for all order items in one batch
        if (allPartNumbers.size > 0) {
          try {
            const partNumbersArray = Array.from(allPartNumbers);
            const productsResponse = await commerceClient.products.getProductsByPartNumber(partNumbersArray);
            const productsMap = new Map(
              (productsResponse.contents || []).map((p: any) => [p.partNumber, p])
            );

            // Enrich order items with product details
            ordersWithDetails = ordersWithDetails.map(order => {
              if (!order.details?.orderItem) return order;

              const enrichedItems = order.details.orderItem.map(item => {
                const productDetails = productsMap.get(item.partNumber);
                return {
                  ...item,
                  // ✅ Use product name instead of generic description
                  productName: productDetails?.name || item.productName || item.partNumber,
                  // ✅ Add product image using image helper
                  productImage: productDetails?.thumbnail 
                    ? getCommerceImageUrl(productDetails.thumbnail) 
                    : undefined,
                  // ✅ Add product metadata
                  manufacturer: productDetails?.manufacturer,
                };
              });

              return {
                ...order,
                details: {
                  ...order.details,
                  orderItem: enrichedItems
                }
              };
            });
          } catch (error) {
            console.error('Failed to enrich order items with product details:', error);
            // Continue with basic order items if enrichment fails
          }
        }

        setOrders(ordersWithDetails);
      } catch (err) {
        console.error('Failed to load order history:', err);
        setError('Failed to load order history. Please try again.');
      } finally {
        setLoading(false);
      }
    };

    loadOrderHistory();
  }, [isLoggedIn, userId]);

  if (loading) {
    return (
      <div className="container mx-auto py-8">
        <div className="text-center">Loading order history...</div>
      </div>
    );
  }

  if (error) {
    return (
      <div className="container mx-auto py-8">
        <div className="bg-destructive/10 text-destructive p-4 rounded-lg">
          {error}
        </div>
      </div>
    );
  }

  if (orders.length === 0) {
    return (
      <div className="container mx-auto py-8">
        <h1 className="text-3xl font-bold mb-6">Order History</h1>
        <div className="bg-white border rounded-lg p-8 text-center">
          <p className="text-muted-foreground">You haven't placed any orders yet.</p>
        </div>
      </div>
    );
  }

  return (
    <div className="container mx-auto py-8">
      <h1 className="text-3xl font-bold mb-6">Order History</h1>

      <div className="space-y-4">
        {orders.map((order) => (
          <OrderCard key={order.orderId} order={order} />
        ))}
      </div>
    </div>
  );
}
```

### Step 3: Create Order Card Component

```typescript
// Order card component displaying order summary
function OrderCard({ order }: { order: OrderWithDetails }) {
  const orderDate = order.orderDate 
    ? new Date(order.orderDate).toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
    : 'Date not available';

  return (
    <div className="bg-white border rounded-lg p-6 hover:shadow-md transition-shadow">
      <div className="flex justify-between items-start mb-4">
        <div>
          <h3 className="text-lg font-semibold">
            Order #{order.orderNumber || order.orderId}
          </h3>
          <p className="text-sm text-muted-foreground">{orderDate}</p>
        </div>
        
        {order.status && (
          <span className={`px-3 py-1 rounded-full text-sm ${
            order.status === 'M' || order.status === 'A'
              ? 'bg-green-100 text-green-800'
              : 'bg-gray-100 text-gray-800'
          }`}>
            {getStatusLabel(order.status)}
          </span>
        )}
      </div>

      <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-4">
        <div>
          <p className="text-sm text-muted-foreground">Items</p>
          <p className="font-semibold">{order.itemCount || 0}</p>
        </div>
        
        <div>
          <p className="text-sm text-muted-foreground">Total Quantity</p>
          <p className="font-semibold">{order.totalQuantity || 0}</p>
        </div>
        
        <div>
          <p className="text-sm text-muted-foreground">Subtotal</p>
          <p className="font-semibold">
            {order.totalProductPrice 
              ? formatPrice(order.totalProductPrice)
              : 'N/A'}
          </p>
        </div>
        
        <div>
          <p className="text-sm text-muted-foreground">Total</p>
          <p className="font-semibold text-lg">
            {order.grandTotal 
              ? formatPrice(order.grandTotal)
              : 'N/A'}
          </p>
        </div>
      </div>

      <div className="flex justify-end gap-2">
        <a
          href={`/account/orders/${order.orderId}`}
          className="px-4 py-2 text-primary hover:underline"
        >
          View Details
        </a>
      </div>
    </div>
  );
}

// Helper function to convert status codes to labels
function getStatusLabel(status: string): string {
  const statusMap: Record<string, string> = {
    'N': 'New',
    'P': 'Pending',
    'M': 'Submitted',
    'A': 'Approved',
    'B': 'Backordered',
    'C': 'Cancelled',
    'S': 'Shipped',
    'D': 'Delivered'
  };
  return statusMap[status] || status;
}
```

### Step 4: Alternative - Manual Promise.all() Pattern (Advanced)

If you need more control over error handling per order:

```typescript
// Alternative approach with individual error handling
const loadOrderHistoryManual = async () => {
  // Step 1: Get summaries
  const historyResponse = await commerceClient.orders.getOrderHistory({
    userId: userId,
    pageNumber: 1,
    pageSize: 20
  });

  const orderSummaries = historyResponse.order || [];
  const orderIds = orderSummaries.map(order => order.orderId);

  // Step 2: Fetch details with individual error handling
  const detailPromises = orderIds.map(async (orderId) => {
    try {
      return await commerceClient.orders.getOrderById(orderId, {
        profileName: 'IBM_Details'
      });
    } catch (err) {
      console.error(`Failed to fetch order ${orderId}:`, err);
      return null;  // Return null for failed fetches
    }
  });

  const orderDetails = await Promise.all(detailPromises);
  
  // Filter out null results and merge with summaries
  const ordersWithDetails = orderSummaries.map((summary) => {
    const detail = orderDetails.find(d => d && d.orderId === summary.orderId);
    
    return {
      ...summary,
      itemCount: detail?.orderItem?.length || 0,
      totalQuantity: detail?.orderItem?.reduce(
        (sum, item) => sum + Number(item.quantity || 0),
        0
      ) || 0,
      details: detail || undefined
    };
  });

  setOrders(ordersWithDetails);
};
```

### Step 5: Create Order Detail Page (Optional)

```typescript
// src/pages/OrderDetailPage.tsx
import { useParams } from 'react-router-dom';
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl } from '@/lib/imageHelpers';  // ✅ CRITICAL: Image helper for order item images

export function OrderDetailPage() {
  const { orderId } = useParams();
  const [order, setOrder] = useState<OrderDetail | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const loadOrder = async () => {
      if (!orderId) return;

      try {
        setLoading(true);
        // ✅ STEP 1: Fetch order details
        const orderDetail = await commerceClient.orders.getOrderById(orderId, {
          profileName: 'IBM_Details'  // ✅ Get full order details including items
        });

        // ✅ STEP 2: Enrich order items with product details (names, images)
        if (orderDetail.orderItem && orderDetail.orderItem.length > 0) {
          try {
            const partNumbers = orderDetail.orderItem
              .map(item => item.partNumber)
              .filter(Boolean);
            
            const productsResponse = await commerceClient.products.getProductsByPartNumber(partNumbers);
            const productsMap = new Map(
              (productsResponse.contents || []).map((p: any) => [p.partNumber, p])
            );

            // Enrich order items with product details
            const enrichedItems = orderDetail.orderItem.map(item => {
              const productDetails = productsMap.get(item.partNumber);
              return {
                ...item,
                // ✅ Use product name instead of generic description
                productName: productDetails?.name || item.productName || item.partNumber,
                // ✅ Add product image using image helper
                productImage: productDetails?.thumbnail 
                  ? getCommerceImageUrl(productDetails.thumbnail) 
                  : undefined,
                // ✅ Add product metadata
                manufacturer: productDetails?.manufacturer,
              };
            });

            setOrder({
              ...orderDetail,
              orderItem: enrichedItems
            });
          } catch (error) {
            console.error('Failed to enrich order items with product details:', error);
            // Continue with basic order items if enrichment fails
            setOrder(orderDetail);
          }
        } else {
          setOrder(orderDetail);
        }
      } catch (error) {
        console.error('Failed to load order:', error);
      } finally {
        setLoading(false);
      }
    };

    loadOrder();
  }, [orderId]);

  if (loading) return <div>Loading order...</div>;
  if (!order) return <div>Order not found</div>;

  return (
    <div className="container mx-auto py-8">
      <h1 className="text-3xl font-bold mb-6">
        Order #{order.orderNumber || order.orderId}
      </h1>

      {/* Order Items */}
      <div className="bg-white border rounded-lg p-6 mb-6">
        <h2 className="text-xl font-semibold mb-4">Order Items</h2>
        <div className="space-y-4">
          {order.orderItem?.map((item, index) => (
            <div key={index} className="flex gap-4 items-center border-b pb-4">
              {/* ✅ Product Image */}
              {item.productImage && (
                <img
                  src={item.productImage}
                  alt={item.productName || item.partNumber}
                  className="w-20 h-20 object-cover rounded"
                />
              )}
              
              <div className="flex-1">
                {/* ✅ Product Name from enriched data */}
                <p className="font-semibold">{item.productName || item.partNumber}</p>
                {item.manufacturer && (
                  <p className="text-sm text-muted-foreground">{item.manufacturer}</p>
                )}
                <p className="text-sm text-muted-foreground">
                  SKU: {item.partNumber} × {item.quantity}
                </p>
              </div>
              
              <div className="text-right">
                <p className="font-semibold">
                  {item.unitPrice 
                    ? formatPrice(String(Number(item.unitPrice) * Number(item.quantity)))
                    : 'N/A'}
                </p>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* Order Summary */}
      <div className="bg-white border rounded-lg p-6">
        <h2 className="text-xl font-semibold mb-4">Order Summary</h2>
        <div className="space-y-2">
          <div className="flex justify-between">
            <span>Subtotal:</span>
            <span>{order.totalProductPrice ? formatPrice(order.totalProductPrice) : 'N/A'}</span>
          </div>
          <div className="flex justify-between font-semibold text-lg pt-2 border-t">
            <span>Total:</span>
            <span>{order.grandTotal ? formatPrice(order.grandTotal) : 'N/A'}</span>
          </div>
        </div>
      </div>
    </div>
  );
}
```

## Integration Checklist

- ✅ **Order history page route** created with ProtectedRoute wrapper
- ✅ **2-step pattern implemented**: Fetch summaries first, then details
- ✅ **Order summaries** fetched using `getOrderHistory()`
- ✅ **Order details** fetched using `getOrderById()` with `profileName: 'IBM_Details'`
- ✅ **Parallel fetching** using `getOrdersByIds()` or `Promise.all()`
- ✅ **CRITICAL: Product details fetched** using `getProductsByPartNumber()` for order items
- ✅ **CRITICAL: Image helper used** (`getCommerceImageUrl()`) to resolve relative image paths
- ✅ **Order items enriched** with product names and images (not just SKU codes)
- ✅ **Item count** calculated from `orderItem.length`
- ✅ **Total quantity** calculated from sum of item quantities
- ✅ **Loading states** handled for both summary and detail fetches
- ✅ **Error handling** with graceful fallbacks (show order without item count if detail fetch fails)
- ✅ **Order cards** display order number, date, status, item count, total
- ✅ **Order detail page** displays order items with product images and names
- ✅ **Product images displayed** in order detail page using image helper

## Common Issues & Solutions

**Issue**: Order history shows "0 items" even though orders have items
**Solution**: You're only using `getOrderHistory()` which doesn't include `orderItem` array. You MUST fetch order details using `getOrderById()` with `profileName: 'IBM_Details'`.

**Issue**: Order history page is slow to load
**Solution**: Use `getOrdersByIds()` with chunking, or implement pagination to limit the number of orders fetched at once.

**Issue**: Some orders show "N/A" for item count
**Solution**: The detail fetch for that order likely failed. Check error handling - the code should gracefully handle failed detail fetches.

**Issue**: Order status codes showing as letters (N, P, M, etc.)
**Solution**: Create a status mapping function to convert status codes to user-friendly labels (see `getStatusLabel()` example above).

**Issue**: Order dates are in wrong format
**Solution**: Parse the `orderDate` string and format it using JavaScript's `Date` object and `toLocaleDateString()`.

**Issue**: Order items show SKU codes instead of product names
**Solution**: Fetch product details using `getProductsByPartNumber()` with all order item partNumbers, then merge product names into order items. Use `productDetails.name` instead of `item.productName` or `item.partNumber`.

**Issue**: Order items don't have images
**Solution**: After fetching product details, use `productDetails.thumbnail` with `getCommerceImageUrl()` helper to get the full image URL. Store this as `productImage` on each order item.

**Issue**: Order item images are broken or not displaying
**Solution**: Ensure you're using `getCommerceImageUrl()` from `@/lib/imageHelpers` (not directly from SDK). This helper properly prefixes relative image paths with `VITE_STORE_HOST`. Without it, relative paths won't resolve correctly.

## TypeScript Interfaces

```typescript
interface OrderSummary {
  orderId: string;
  orderNumber: string;
  orderDate: string;
  totalProductPrice?: string;
  grandTotal?: string;
  status?: string;
  // ⚠️ NOTE: Summary does NOT include orderItem array!
  [key: string]: any;
}

interface OrderDetail {
  orderId: string;
  orderNumber: string;
  orderDate: string;
  totalProductPrice?: string;
  grandTotal?: string;
  status?: string;
  orderItem?: Array<{
    partNumber: string;
    quantity: string;
    unitPrice?: string;
    productName?: string;
    productImage?: string;  // ✅ Enriched: Product image URL from image helper
    manufacturer?: string;   // ✅ Enriched: Product manufacturer
    [key: string]: any;
  }>;
  [key: string]: any;
}

interface OrderWithDetails extends OrderSummary {
  itemCount?: number;
  totalQuantity?: number;
  details?: OrderDetail;
}
```

## Next Steps

After implementing order history:

1. **Add Order Detail Page**: Create a detailed view for individual orders
2. **Add Pagination**: Implement pagination for large order lists
3. **Add Filtering**: Filter orders by status or date range
4. **Add Reorder**: Implement reorder functionality using order items
