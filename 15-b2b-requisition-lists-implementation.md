# Requisition Lists (B2B) Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Authentication and session persistence implemented (`08-authentication-implementation.md`)
> - Cart & Checkout implemented (`09-cart-implementation.md`, `10-checkout-implementation.md`)
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Token handling (`WCToken` / `WCTrustedToken`)
> - Contract-aware pricing and inventory
> - Reusing cart/product enrichment patterns

## 📋 IMPLEMENT REQUISITION LISTS (B2B)

**User Command**:  
- "implement requisition lists"  
- "add B2B saved lists"  
- "let buyers save items for later and copy to cart"

### What You’ll Build

- **Requisition Lists page** that shows all lists for the current buyer/org  
- **Requisition List details** page with items, quantities, and contract prices  
- **"Add to Requisition List" button/action** on:
  - **Product Detail Pages (PDP)** - Allow buyers to add items directly from product pages
  - **Product Cards** (PLP/Category pages, search results) - Quick-add from listing pages
- **List Selection Modal/Dropdown** that:
  - Shows all available requisition lists when button is clicked
  - Allows user to select a list (or create a new one)
  - Adds the selected item(s) to the chosen list
- **Actions** to:
  - Create a new list
  - Add items to a list from PDP/PLP/cart
  - Copy list items to cart (respecting contract pricing)

---

## 📍 Where to Implement "Add to Requisition List"

**⚠️ CRITICAL**: You **MUST** implement "Add to Requisition List" functionality on **ALL** product touchpoints throughout your site:

1. **Product Detail Pages (PDP)**
   - Place button near "Add to Cart" button
   - Show list selection dropdown/modal when clicked
   - Include quantity selector if applicable

2. **Product Cards on Category Pages (PLP)**
   - Include as quick action button on each product card
   - Show expandable list selection UI when clicked
   - Consider icon-only button for space-constrained cards

3. **Search Results Pages**
   - Same as PLP product cards
   - Include on every product card in search results
   - Maintain consistent UX with category pages

4. **Featured Product Sections**
   - Homepage featured products
   - Category spotlight sections
   - Cross-sell/up-sell recommendations
   - Include on all product cards in these sections

5. **Product Recommendations**
   - "You may also like" sections
   - "Frequently bought together" sections
   - Any eSpot/recommendation widgets showing products

6. **Quick View Modals**
   - If your site has quick view/product preview modals
   - Include "Add to Requisition List" alongside "Add to Cart"

7. **Cart Page**
   - Optional: Allow adding cart items to requisition lists
   - Useful for saving items for later without purchasing

**Common Pattern for All Locations:**
- Button/link labeled "Add to List" or "Save to List"
- Clicking shows a dropdown/modal with all available requisition lists
- User selects a list (or creates new one)
- Item is added with confirmation feedback
- Only show when user is logged in (B2B buyers require authentication)

---

## 🔑 Critical Concepts (Requisition Lists)

- Requisition lists are stored as **orders** with:
  - `orderTypeCode: "SRL"` (Saved Requisition List)
  - `orderStatus: "Z"` (Draft/Private) or `"Y"` (Active/Shared)
- **List Visibility/Status:**
  - **`"Z"` (Private/Draft)**: Only the creator can see and use this list
  - **`"Y"` (Shared/Active)**: Visible to others in the organization, can be used by team members
  - Status can be changed at any time via the update API
- The `requisitionListId` is the **same as** the `orderId`
- Two API families are involved:
  - `/requisition_list` → create/find/add/remove lists & items
  - `/order/{requisitionListId}` → fetch list with full items (via Orders API)

### ⚠️ CRITICAL: Product Details for Requisition List Items

**When fetching product details to display requisition list items, DO NOT pass `contractId`:**

```typescript
// ✅ CORRECT - No contractId for requisition list product details
const products = await commerceClient.products.getProductsByPartNumber(
  partNumbers,
  { langId: '-1' } // ✅ Do NOT include contractId
);

// ❌ INCORRECT - Passing contractId prevents product details from loading
const products = await commerceClient.products.getProductsByPartNumber(
  partNumbers,
  { contractId: currentContractId, langId: '-1' } // ❌ This will fail
);
```

**Why?** Requisition list items need to display product information (names, images, descriptions) without contract-specific pricing constraints. Contract pricing is applied when items are copied to cart, not when viewing the list.

**Note:** This is the ONLY use case where `contractId` should be omitted from product API calls in B2B scenarios. All other product lookups should include `contractId` for contract-aware pricing.

---

## Step 1: Create RequisitionLists Context

Provide global access to lists and a simple API for creating and refreshing them.

```typescript
// src/contexts/RequisitionListsContext.tsx
import { createContext, useContext, useEffect, useState, ReactNode } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';

interface RequisitionListSummary {
  id: string;
  name: string;
  status: 'Z' | 'Y';
  orderItemCount: number;
  lastUpdate?: string;
}

interface RequisitionListsContextValue {
  lists: RequisitionListSummary[];
  loading: boolean;
  refresh: () => Promise<void>;
  createList: (name: string, status?: 'Z' | 'Y') => Promise<RequisitionListSummary | null>;
  updateListStatus: (requisitionListId: string, status: 'Z' | 'Y') => Promise<boolean>;
}

const RequisitionListsContext = createContext<RequisitionListsContextValue | undefined>(undefined);

export function useRequisitionLists() {
  const context = useContext(RequisitionListsContext);
  if (!context) {
    throw new Error('useRequisitionLists must be used within RequisitionListsProvider');
  }
  return context;
}

export function RequisitionListsProvider({ children }: { children: ReactNode }) {
  const { isLoggedIn } = useAuth();
  const [lists, setLists] = useState<RequisitionListSummary[]>([]);
  const [loading, setLoading] = useState(false);

  const refresh = async () => {
    if (!isLoggedIn) {
      setLists([]);
      return;
    }

    setLoading(true);
    try {
      const response = await commerceClient.requisitionLists.getRequisitionLists({
        q: 'usable',
        orderBy: 'D-lastUpdate',
        pageNumber: 1,
        pageSize: -1,
        langId: '-1',
      });

      const resultList = response.resultList || [];
      const mapped: RequisitionListSummary[] = resultList.map((row: any) => ({
        id: String(row.orderId ?? row.requisitionListId),
        name: row.description || `Requisition List ${row.orderId}`,
        status: (row.status as 'Z' | 'Y') ?? 'Z',
        orderItemCount: Number(row.orderItemCount || 0),
        lastUpdate: row.lastUpdate,
      }));

      setLists(mapped);
    } catch (error) {
      console.error('Failed to load requisition lists', error);
      setLists([]);
    } finally {
      setLoading(false);
    }
  };

  const createList = async (name: string, status: 'Z' | 'Y' = 'Z') => {
    if (!isLoggedIn) return null;

    try {
      const response = await commerceClient.requisitionLists.createRequisitionList({
        name,
        status,
        langId: '-1',
      });

      const requisitionListId = String(response.requisitionListId);

      const newList: RequisitionListSummary = {
        id: requisitionListId,
        name,
        status,
        orderItemCount: 0,
      };

      setLists((prev) => [newList, ...prev]);
      return newList;
    } catch (error) {
      console.error('Failed to create requisition list', error);
      return null;
    }
  };

  const updateListStatus = async (requisitionListId: string, status: 'Z' | 'Y') => {
    if (!isLoggedIn) return false;

    try {
      await commerceClient.requisitionLists.updateRequisitionList(requisitionListId, {
        status,
      });

      // Refresh lists to show updated status
      await refresh();
      return true;
    } catch (error) {
      console.error('Failed to update requisition list status', error);
      return false;
    }
  };

  useEffect(() => {
    if (isLoggedIn) {
      void refresh();
    } else {
      setLists([]);
    }
  }, [isLoggedIn]);

  const value: RequisitionListsContextValue = {
    lists,
    loading,
    refresh,
    createList,
    updateListStatus,
  };

  return <RequisitionListsContext.Provider value={value}>{children}</RequisitionListsContext.Provider>;
}
```

Wrap your app:

```typescript
// src/main.tsx or App.tsx
import { RequisitionListsProvider } from '@/contexts/RequisitionListsContext';

function App() {
  return (
    <RequisitionListsProvider>
      {/* existing providers: AuthProvider, CartProvider, ContractProvider, Router, etc. */}
    </RequisitionListsProvider>
  );
}
```

---

## Step 2: Requisition Lists Page (List of Lists)

Create a simple page under `/requisition-lists`.

```typescript
// src/pages/RequisitionListsPage.tsx
import { useState } from 'react';
import { Link } from 'react-router-dom';
import { useRequisitionLists } from '@/contexts/RequisitionListsContext';

export function RequisitionListsPage() {
  const { lists, loading, createList } = useRequisitionLists();
  const [newListName, setNewListName] = useState('');
  const [newListStatus, setNewListStatus] = useState<'Z' | 'Y'>('Z');
  const [creating, setCreating] = useState(false);

  const handleCreate = async (event: React.FormEvent) => {
    event.preventDefault();
    if (!newListName.trim()) return;

    setCreating(true);
    try {
      await createList(newListName.trim(), newListStatus);
      setNewListName('');
      setNewListStatus('Z'); // Reset to default
    } finally {
      setCreating(false);
    }
  };

  return (
    <div className="container mx-auto py-8 space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-3xl font-bold">Requisition Lists</h1>
      </div>

      <form onSubmit={handleCreate} className="bg-muted/40 border rounded-lg p-4 space-y-4">
        <div className="flex flex-col sm:flex-row gap-3 items-start sm:items-center">
          <input
            type="text"
            className="flex-1 border rounded-md px-3 py-2 w-full"
            placeholder="New requisition list name"
            value={newListName}
            onChange={(e) => setNewListName(e.target.value)}
            required
          />
        </div>

        {/* ✅ Status Selection: Private or Shared */}
        <div className="space-y-2">
          <label className="block text-sm font-medium">List Visibility</label>
          <div className="flex gap-4">
            <label className="flex items-center gap-2 cursor-pointer">
              <input
                type="radio"
                name="listStatus"
                value="Z"
                checked={newListStatus === 'Z'}
                onChange={(e) => setNewListStatus('Z')}
                className="h-4 w-4"
              />
              <span className="text-sm">
                <span className="font-medium">Private</span>
                <span className="text-muted-foreground ml-1">(Only you can see and use this list)</span>
              </span>
            </label>
            <label className="flex items-center gap-2 cursor-pointer">
              <input
                type="radio"
                name="listStatus"
                value="Y"
                checked={newListStatus === 'Y'}
                onChange={(e) => setNewListStatus('Y')}
                className="h-4 w-4"
              />
              <span className="text-sm">
                <span className="font-medium">Shared</span>
                <span className="text-muted-foreground ml-1">(Visible to others in your organization)</span>
              </span>
            </label>
          </div>
        </div>

        <button
          type="submit"
          disabled={creating || !newListName.trim()}
          className="inline-flex items-center px-4 py-2 rounded-md bg-primary text-primary-foreground disabled:opacity-60"
        >
          {creating ? 'Creating…' : 'Create List'}
        </button>
      </form>

      {loading && <div>Loading requisition lists…</div>}

      {!loading && !lists.length && (
        <div className="text-muted-foreground text-sm">
          You don&apos;t have any requisition lists yet. Create your first list above.
        </div>
      )}

      {!loading && lists.length > 0 && (
        <div className="grid gap-4 md:grid-cols-2">
          {lists.map((list) => (
            <Link
              key={list.id}
              to={`/requisition-lists/${list.id}`}
              className="block border rounded-lg p-4 hover:border-primary transition-colors"
            >
              <div className="flex items-center justify-between mb-2">
                <h2 className="font-semibold">{list.name}</h2>
                <span
                  className={`text-xs px-2 py-1 rounded-full ${
                    list.status === 'Y'
                      ? 'bg-emerald-50 text-emerald-700'
                      : 'bg-muted text-muted-foreground'
                  }`}
                >
                  {list.status === 'Y' ? 'Shared' : 'Private'}
                </span>
              </div>
              <div className="text-sm text-muted-foreground">
                {list.orderItemCount} item{list.orderItemCount === 1 ? '' : 's'}
              </div>
              {list.lastUpdate && (
                <div className="text-xs text-muted-foreground mt-1">
                  Updated {new Date(list.lastUpdate).toLocaleString()}
                </div>
              )}
            </Link>
          ))}
        </div>
      )}
    </div>
  );
}
```

Register the route as a **protected** page (buyers must be logged in):

```typescript
// In your router
import { ProtectedRoute } from '@/components/ProtectedRoute';
import { RequisitionListsPage } from '@/pages/RequisitionListsPage';
import { RequisitionListDetailsPage } from '@/pages/RequisitionListDetailsPage';

<Route
  path="/requisition-lists"
  element={
    <ProtectedRoute requireAuth={true}>
      <RequisitionListsPage />
    </ProtectedRoute>
  }
/>;

<Route
  path="/requisition-lists/:id"
  element={
    <ProtectedRoute requireAuth={true}>
      <RequisitionListDetailsPage />
    </ProtectedRoute>
  }
/>;
```

---

## Step 3: Requisition List Details Page (with Items)

Use the Orders API to fetch the list with its items.

```typescript
// src/pages/RequisitionListDetailsPage.tsx
import { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl } from '@/lib/imageHelpers';
import { useContract } from '@/contexts/ContractContext';
import { useRequisitionLists } from '@/contexts/RequisitionListsContext';

interface RequisitionListItem {
  orderItemId: string;
  partNumber: string;
  quantity: number;
  description?: string;
  thumbnail?: string;
  contractPrice?: number | null;
}

interface RequisitionListDetails {
  id: string;
  name: string;
  status: string;
  items: RequisitionListItem[];
}

export function RequisitionListDetailsPage() {
  const { id } = useParams<{ id: string }>();
  const { currentContractId } = useContract?.() ?? { currentContractId: null };
  const { refresh, updateListStatus } = useRequisitionLists();
  const [list, setList] = useState<RequisitionListDetails | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [copying, setCopying] = useState(false);
  const [updatingStatus, setUpdatingStatus] = useState(false);

  useEffect(() => {
    const load = async () => {
      if (!id) return;

      setLoading(true);
      setError(null);

      try {
        // 1) Get requisition list as order
        // ✅ Correct: orderId is the first parameter (string), options are second parameter (object)
        const order = await commerceClient.orders.getOrderById(id, {
          currency: 'USD',
          langId: '-1',
        });

        // 2) Enrich items with product details (names, images, etc.)
        // ⚠️ CRITICAL: Do NOT pass contractId when fetching product details for requisition list items
        // This prevents product details from loading correctly in B2B contract scenarios
        let enrichedItems = (order.orderItem || []).map((item: any) => ({
          orderItemId: String(item.orderItemId),
          partNumber: item.partNumber,
          quantity: Number(item.quantity || 0),
          description: item.description || item.partNumber,
          thumbnail: item.orderItemInventory?.thumbnail || item.thumbnail,
          contractPrice: item.unitPrice ? Number(item.unitPrice) : null,
        }));

        // Enrich with product details (without contractId)
        if (order.orderItem && order.orderItem.length > 0) {
          try {
            const partNumbers = order.orderItem
              .map((item: any) => item.partNumber)
              .filter(Boolean);
            
            // ✅ DO NOT pass contractId - this is the ONLY use case where contractId should be omitted
            const productsResponse = await commerceClient.products.getProductsByPartNumber(
              partNumbers,
              { langId: '-1' } // ✅ No contractId parameter
            );
            
            const productsMap = new Map(
              (productsResponse.contents || []).map((p: any) => [p.partNumber, p])
            );

            // Merge product details into items
            enrichedItems = enrichedItems.map((item) => {
              const productDetails = productsMap.get(item.partNumber);
              return {
                ...item,
                // ✅ Use product name instead of generic description
                description: productDetails?.name || item.description,
                // ✅ Use high-quality product thumbnail
                thumbnail: productDetails?.thumbnail 
                  ? getCommerceImageUrl(productDetails.thumbnail) 
                  : item.thumbnail,
                // ✅ Add product metadata
                manufacturer: productDetails?.manufacturer,
                seo: productDetails?.seo,
              };
            });
          } catch (error) {
            console.error('Failed to enrich requisition list items with product details:', error);
            // Continue with basic items if enrichment fails
          }
        }

        setList({
          id: String(order.orderId),
          name: order.orderDescription || `Requisition List ${order.orderId}`,
          status: order.orderStatus,
          items: enrichedItems,
        });
      } catch (err) {
        console.error('Failed to load requisition list', err);
        setError('Unable to load requisition list.');
      } finally {
        setLoading(false);
      }
    };

    load();
  }, [id]);

  const handleCopyToCart = async () => {
    if (!id || !list || !list.items.length) return;
    setCopying(true);
    try {
      await commerceClient.requisitionLists.copyRequisitionListToCart({
        requisitionListId: id,
        contractId: currentContractId ?? undefined,
        x_calculateOrder: '1',
        x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',
      });

      // Refresh requisition lists and cart (see CartContext)
      await refresh();
      // await refreshCart(); // from useCart()
    } catch (err) {
      console.error('Failed to copy requisition list to cart', err);
      // Surface error via toast
    } finally {
      setCopying(false);
    }
  };

  const handleStatusChange = async (newStatus: 'Z' | 'Y') => {
    if (!id || !list) return;
    setUpdatingStatus(true);
    try {
      const success = await updateListStatus(id, newStatus);
      if (success) {
        setList((prev) => prev ? { ...prev, status: newStatus } : null);
      }
    } finally {
      setUpdatingStatus(false);
    }
  };

  if (loading) {
    return <div className="container mx-auto py-8">Loading requisition list…</div>;
  }

  if (error || !list) {
    return (
      <div className="container mx-auto py-8">
        <div className="bg-destructive/10 text-destructive p-4 rounded-lg">
          {error || 'Requisition list not found.'}
        </div>
      </div>
    );
  }

  const isShared = list.status === 'Y';
  const isPrivate = list.status === 'Z';

  return (
    <div className="container mx-auto py-8 space-y-6">
      <div className="flex items-start justify-between">
        <div className="flex-1">
          <h1 className="text-3xl font-bold">{list.name}</h1>
          <div className="text-sm text-muted-foreground mt-1">
            {list.items.length} item{list.items.length === 1 ? '' : 's'}
          </div>
        </div>
        <div className="flex items-center gap-3">
          {/* ✅ Status Toggle UI */}
          <div className="flex items-center gap-2 border rounded-md p-2 bg-background">
            <span className="text-sm font-medium text-muted-foreground">Visibility:</span>
            <div className="flex gap-1">
              <button
                type="button"
                disabled={updatingStatus || isPrivate}
                onClick={() => handleStatusChange('Z')}
                className={`px-3 py-1 text-xs rounded-md transition-colors ${
                  isPrivate
                    ? 'bg-primary text-primary-foreground'
                    : 'bg-muted text-muted-foreground hover:bg-muted/80'
                } disabled:opacity-60`}
              >
                Private
              </button>
              <button
                type="button"
                disabled={updatingStatus || isShared}
                onClick={() => handleStatusChange('Y')}
                className={`px-3 py-1 text-xs rounded-md transition-colors ${
                  isShared
                    ? 'bg-primary text-primary-foreground'
                    : 'bg-muted text-muted-foreground hover:bg-muted/80'
                } disabled:opacity-60`}
              >
                Shared
              </button>
            </div>
            {updatingStatus && (
              <span className="text-xs text-muted-foreground ml-2">Updating…</span>
            )}
          </div>

          <button
            type="button"
            disabled={copying || list.items.length === 0}
            onClick={handleCopyToCart}
            className="inline-flex items-center px-4 py-2 rounded-md bg-primary text-primary-foreground disabled:opacity-60"
          >
            {copying ? 'Copying…' : 'Copy All to Cart'}
          </button>
        </div>
      </div>

      {/* Status Description */}
      <div className="bg-muted/40 border rounded-lg p-3 text-sm">
        <div className="flex items-start gap-2">
          <span className="font-medium">
            {isShared ? '🔗 Shared List' : '🔒 Private List'}
          </span>
          <span className="text-muted-foreground">
            {isShared
              ? 'This list is visible to others in your organization and can be used by team members.'
              : 'This list is private and only visible to you.'}
          </span>
        </div>
      </div>

      {list.items.length === 0 ? (
        <div className="text-muted-foreground text-sm">This requisition list is empty.</div>
      ) : (
        <div className="border rounded-lg divide-y">
          {list.items.map((item) => (
            <RequisitionListItem
              key={item.orderItemId}
              item={item}
              requisitionListId={id!}
              onUpdate={async () => {
                // Reload list after update
                // ✅ Correct: orderId is the first parameter (string), options are second parameter (object)
                const order = await commerceClient.orders.getOrderById(id!, {
                  currency: 'USD',
                  langId: '-1',
                });
                const items = (order.orderItem || []).map((item: any) => ({
                  orderItemId: String(item.orderItemId),
                  partNumber: item.partNumber,
                  quantity: Number(item.quantity || 0),
                  description: item.description || item.partNumber,
                  thumbnail: item.orderItemInventory?.thumbnail || item.thumbnail,
                  contractPrice: item.unitPrice ? Number(item.unitPrice) : null,
                }));
                setList((prev) => prev ? { ...prev, items } : null);
              }}
            />
          ))}
        </div>
      )}
    </div>
  );
}
```

---

## Step 3b: Requisition List Item Component (with Update/Delete)

Create a reusable component for list items that supports updating quantities and deleting items:

```typescript
// src/components/RequisitionListItem.tsx
import { useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl } from '@/lib/imageHelpers';

interface RequisitionListItemProps {
  item: {
    orderItemId: string;
    partNumber: string;
    quantity: number;
    description?: string;
    thumbnail?: string;
    contractPrice?: number | null;
  };
  requisitionListId: string;
  onUpdate: () => Promise<void>;
}

export function RequisitionListItem({ item, requisitionListId, onUpdate }: RequisitionListItemProps) {
  const [quantity, setQuantity] = useState<number>(item.quantity);
  const [updating, setUpdating] = useState(false);
  const [deleting, setDeleting] = useState(false);

  const handleQuantityChange = async (newQuantity: number) => {
    if (newQuantity < 1) {
      // ✅ If quantity is 0 or less, delete the item by setting quantity to 0
      // This is the proper HCL Commerce method for removing items
      newQuantity = 0;
    }

    setUpdating(true);
    try {
      await commerceClient.requisitionLists.updateItemQuantity({
        requisitionListId,
        orderItemId: item.orderItemId,
        quantity: newQuantity,
        langId: '-1',
      });
      
      // If quantity is 0, the item is deleted - onUpdate will refresh the list
      if (newQuantity === 0) {
        await onUpdate();
      } else {
        setQuantity(newQuantity);
        await onUpdate();
      }
    } catch (error) {
      console.error('Failed to update quantity', error);
      // Reset to original quantity on error
      setQuantity(item.quantity);
    } finally {
      setUpdating(false);
    }
  };

  const handleDelete = async () => {
    if (!confirm('Remove this item from the list?')) return;

    setDeleting(true);
    try {
      // ✅ CRITICAL: Delete items by setting quantity to 0 (not using deleteItemFromRequisitionList)
      // This is the proper HCL Commerce method for removing items from requisition lists
      await commerceClient.requisitionLists.updateItemQuantity({
        requisitionListId,
        orderItemId: item.orderItemId,
        quantity: 0,
        langId: '-1',
      });
      await onUpdate();
    } catch (error) {
      console.error('Failed to delete item', error);
    } finally {
      setDeleting(false);
    }
  };

  return (
    <div className="flex items-center gap-4 p-4 hover:bg-muted/40 transition-colors">
      {item.thumbnail && (
        <img
          src={getCommerceImageUrl(item.thumbnail)}
          alt={item.description}
          className="h-16 w-16 object-contain border rounded-md bg-white"
        />
      )}
      <div className="flex-1 min-w-0">
        <div className="font-medium truncate">{item.description}</div>
        <div className="text-sm text-muted-foreground">SKU: {item.partNumber}</div>
      </div>
      <div className="flex items-center gap-3">
        {/* Quantity Selector */}
        <div className="flex items-center gap-2">
          <label className="text-sm text-muted-foreground">Qty:</label>
          <input
            type="number"
            min={1}
            value={quantity}
            onChange={(e) => {
              const newQty = Number(e.target.value) || 1;
              setQuantity(newQty);
            }}
            onBlur={(e) => {
              const newQty = Number(e.target.value) || 1;
              if (newQty !== item.quantity) {
                handleQuantityChange(newQty);
              }
            }}
            onKeyDown={(e) => {
              if (e.key === 'Enter') {
                e.currentTarget.blur();
              }
            }}
            disabled={updating || deleting}
            className="w-20 border rounded-md px-2 py-1 text-sm disabled:opacity-60"
          />
          {updating && (
            <span className="text-xs text-muted-foreground">Updating...</span>
          )}
        </div>

        {/* Price Display */}
        {item.contractPrice != null && (
          <div className="text-right min-w-[80px]">
            <div className="font-semibold">{formatPrice(item.contractPrice)}</div>
            <div className="text-xs text-muted-foreground">
              {formatPrice(item.contractPrice * quantity)} total
            </div>
          </div>
        )}

        {/* Delete Button */}
        <button
          type="button"
          onClick={handleDelete}
          disabled={deleting || updating}
          className="px-3 py-1 text-sm text-destructive hover:bg-destructive/10 rounded-md disabled:opacity-60 transition-colors"
          title="Remove item from list"
        >
          {deleting ? 'Removing...' : 'Remove'}
        </button>
      </div>
    </div>
  );
}
```

Update the details page to use this component:

```typescript
// In RequisitionListDetailsPage.tsx, add import:
import { RequisitionListItem } from '@/components/RequisitionListItem';
```

---

## Step 4: Add "Add to Requisition List" on Product Detail Pages & Product Cards

**⚠️ CRITICAL**: This is a core feature requirement. You **MUST** implement "Add to Requisition List" functionality on:
- **Product Detail Pages (PDP)** - Display the button alongside "Add to Cart"
- **Product Cards** (PLP/Category pages, search results) - Include as a quick action on product cards

**User Flow:**
1. User clicks **"Add to Requisition List"** button on PDP or product card
2. A modal/dropdown appears showing **all available requisition lists**
3. User **selects a list** from the available options
4. (Optional) User can also create a new list inline
5. Item is added to the selected list with confirmation feedback

Allow buyers to add items directly to a selected list.

```typescript
// src/components/AddToRequisitionListButton.tsx
import { useState } from 'react';
import { useRequisitionLists } from '@/contexts/RequisitionListsContext';
import { commerceClient } from '@/lib/commerce';

interface AddToRequisitionListButtonProps {
  skuPartNumber: string;
  defaultQuantity?: number;
}

export function AddToRequisitionListButton({
  skuPartNumber,
  defaultQuantity = 1,
}: AddToRequisitionListButtonProps) {
  const { lists, loading, refresh, createList } = useRequisitionLists();
  const [selectedListId, setSelectedListId] = useState<string | ''>('');
  const [quantity, setQuantity] = useState<number>(defaultQuantity);
  const [adding, setAdding] = useState(false);
  const [showCreate, setShowCreate] = useState(false);
  const [newListName, setNewListName] = useState('');

  const handleAdd = async () => {
    if (!selectedListId || !quantity || quantity <= 0) return;
    setAdding(true);
    try {
      await commerceClient.requisitionLists.addItemToRequisitionList({
        requisitionListId: selectedListId,
        partNumber: skuPartNumber,
        quantity: String(quantity),
        langId: '-1',
      });

      await refresh();
      // Optionally show toast
    } catch (error) {
      console.error('Failed to add item to requisition list', error);
    } finally {
      setAdding(false);
    }
  };

  const handleCreateAndAdd = async () => {
    if (!newListName.trim()) return;
    setAdding(true);
    try {
      const created = await createList(newListName.trim(), 'Z');
      if (created) {
        setSelectedListId(created.id);
        await commerceClient.requisitionLists.addItemToRequisitionList({
          requisitionListId: created.id,
          partNumber: skuPartNumber,
          quantity: String(quantity),
          langId: '-1',
        });
        await refresh();
        setNewListName('');
        setShowCreate(false);
      }
    } finally {
      setAdding(false);
    }
  };

  if (loading) {
    return <button className="px-3 py-2 text-sm rounded-md border" disabled>Loading lists…</button>;
  }

  return (
    <div className="space-y-2">
      {lists.length > 0 && !showCreate && (
        <div className="flex flex-col sm:flex-row gap-2 items-start sm:items-center">
          <select
            className="border rounded-md px-2 py-1 text-sm"
            value={selectedListId}
            onChange={(e) => setSelectedListId(e.target.value)}
          >
            <option value="">Select a requisition list…</option>
            {lists.map((list) => (
              <option key={list.id} value={list.id}>
                {list.name} ({list.orderItemCount} items)
              </option>
            ))}
          </select>
          <input
            type="number"
            min={1}
            className="w-24 border rounded-md px-2 py-1 text-sm"
            value={quantity}
            onChange={(e) => setQuantity(Number(e.target.value) || 1)}
          />
          <button
            type="button"
            disabled={adding || !selectedListId}
            onClick={handleAdd}
            className="inline-flex items-center px-3 py-2 rounded-md border bg-background text-sm disabled:opacity-60"
          >
            {adding ? 'Adding…' : 'Add to List'}
          </button>
        </div>
      )}

      {showCreate ? (
        <div className="flex flex-col sm:flex-row gap-2 items-start sm:items-center">
          <input
            type="text"
            className="flex-1 border rounded-md px-2 py-1 text-sm"
            placeholder="New list name"
            value={newListName}
            onChange={(e) => setNewListName(e.target.value)}
          />
          <button
            type="button"
            disabled={adding || !newListName.trim()}
            onClick={handleCreateAndAdd}
            className="inline-flex items-center px-3 py-2 rounded-md bg-primary text-primary-foreground text-sm disabled:opacity-60"
          >
            {adding ? 'Creating…' : 'Create & Add'}
          </button>
          <button
            type="button"
            className="text-xs text-muted-foreground underline"
            onClick={() => setShowCreate(false)}
          >
            Cancel
          </button>
        </div>
      ) : (
        <button
          type="button"
          className="text-xs text-muted-foreground underline"
          onClick={() => setShowCreate(true)}
        >
          + Create new requisition list
        </button>
      )}
    </div>
  );
}
```

---

## Step 4b: Integrate "Add to Requisition List" on Product Detail Pages

Add the `AddToRequisitionListButton` component to your PDP, placing it near the "Add to Cart" button.

```typescript
// src/pages/ProductDetailPage.tsx (excerpt)
import { AddToRequisitionListButton } from '@/components/AddToRequisitionListButton';
import { useAuth } from '@/contexts/AuthContext';

export function ProductDetailPage() {
  const { isLoggedIn } = useAuth();
  const [selectedSku, setSelectedSku] = useState<string | null>(null);
  // ... product data loading ...

  return (
    <div className="product-detail-page">
      {/* Product images, title, description, etc. */}
      
      {/* Variant selection */}
      {/* ... variant picker ... */}
      
      {/* Actions Section */}
      <div className="flex flex-col gap-3 mt-6">
        <button
          onClick={() => handleAddToCart(selectedSku)}
          className="px-6 py-3 bg-primary text-primary-foreground rounded-md"
        >
          Add to Cart
        </button>
        
        {/* ✅ CRITICAL: Add Requisition List button for logged-in B2B users */}
        {isLoggedIn && selectedSku && (
          <div className="border-t pt-4">
            <label className="block text-sm font-medium mb-2">
              Add to Requisition List
            </label>
            <AddToRequisitionListButton
              skuPartNumber={selectedSku}
              defaultQuantity={selectedQuantity || 1}
            />
          </div>
        )}
      </div>
    </div>
  );
}
```

---

## Step 4c: Integrate "Add to Requisition List" on Product Cards (PLP)

Add a quick action button on product cards in category pages, search results, and other listing views.

```typescript
// src/components/ProductCard.tsx (excerpt)
import { AddToRequisitionListButton } from '@/components/AddToRequisitionListButton';
import { useAuth } from '@/contexts/AuthContext';
import { useState } from 'react';

interface ProductCardProps {
  product: {
    partNumber: string;
    name: string;
    thumbnail?: string;
    price?: number;
  };
}

export function ProductCard({ product }: ProductCardProps) {
  const { isLoggedIn } = useAuth();
  const [showRequisitionListOptions, setShowRequisitionListOptions] = useState(false);

  return (
    <div className="product-card border rounded-lg p-4">
      {/* Product image */}
      <img src={getCommerceImageUrl(product.thumbnail)} alt={product.name} />
      
      {/* Product info */}
      <h3>{product.name}</h3>
      <p>{formatPrice(product.price)}</p>
      
      {/* Actions */}
      <div className="flex flex-col gap-2 mt-4">
        <button
          onClick={() => handleAddToCart(product.partNumber)}
          className="w-full px-4 py-2 bg-primary text-primary-foreground rounded-md text-sm"
        >
          Add to Cart
        </button>
        
        {/* ✅ CRITICAL: Add Requisition List quick action for logged-in B2B users */}
        {isLoggedIn && (
          <>
            {!showRequisitionListOptions ? (
              <button
                onClick={() => setShowRequisitionListOptions(true)}
                className="w-full px-4 py-2 border rounded-md text-sm text-muted-foreground hover:bg-muted"
              >
                Add to List
              </button>
            ) : (
              <div className="border rounded-md p-3 bg-background">
                <div className="flex items-center justify-between mb-2">
                  <span className="text-xs font-medium">Select List</span>
                  <button
                    onClick={() => setShowRequisitionListOptions(false)}
                    className="text-xs text-muted-foreground"
                  >
                    ✕
                  </button>
                </div>
                <AddToRequisitionListButton
                  skuPartNumber={product.partNumber}
                  defaultQuantity={1}
                />
              </div>
            )}
          </>
        )}
      </div>
    </div>
  );
}
```

**Key Integration Points:**
- ✅ **Product Detail Pages**: Show the full `AddToRequisitionListButton` component with list selection dropdown
- ✅ **Product Cards**: Show a button that expands to reveal the list selection UI
- ✅ **Only show for logged-in users** (B2B buyers typically require authentication)
- ✅ **Display list selection immediately** when button is clicked - show all available lists
- ✅ **Allow quick selection** - user clicks button → sees lists → selects → item added

---

## Step 4d: Integrate on Search Results Pages

Search results should follow the same pattern as PLP product cards:

```typescript
// src/pages/SearchResultsPage.tsx (excerpt)
import { AddToRequisitionListButton } from '@/components/AddToRequisitionListButton';
import { useAuth } from '@/contexts/AuthContext';

export function SearchResultsPage() {
  const { isLoggedIn } = useAuth();
  // ... search logic ...

  return (
    <div className="search-results">
      {products.map((product) => (
        <ProductCard
          key={product.partNumber}
          product={product}
          showAddToRequisitionList={isLoggedIn} // ✅ Show for logged-in users
        />
      ))}
    </div>
  );
}
```

---

## Step 4e: Integrate on Featured Products & Recommendations

For homepage featured products, recommendations, and eSpot sections:

```typescript
// src/components/FeaturedProducts.tsx (excerpt)
import { AddToRequisitionListButton } from '@/components/AddToRequisitionListButton';
import { useAuth } from '@/contexts/AuthContext';

export function FeaturedProducts() {
  const { isLoggedIn } = useAuth();
  // ... load products ...

  return (
    <div className="featured-products">
      {products.map((product) => (
        <div key={product.partNumber} className="product-card">
          {/* Product image, name, price */}
          
          {/* Actions */}
          <div className="flex flex-col gap-2">
            <button onClick={() => handleAddToCart(product.partNumber)}>
              Add to Cart
            </button>
            
            {/* ✅ Include Add to Requisition List on all featured product cards */}
            {isLoggedIn && (
              <AddToRequisitionListButton
                skuPartNumber={product.partNumber}
                defaultQuantity={1}
              />
            )}
          </div>
        </div>
      ))}
    </div>
  );
}
```

**Important:** Use the same `AddToRequisitionListButton` component everywhere for consistency. Always check `isLoggedIn` before showing the button.

---

## Step 5: Ensure Contract & Cart Integration

When copying a requisition list to cart, respect the current contract:

- Use `contractId` from `ContractContext` (see `14-b2b-contracts-pricing-implementation.md`)
- Include calculation flags for accurate totals (`x_calculateOrder`, `x_calculationUsage`)

```typescript
await commerceClient.requisitionLists.copyRequisitionListToCart({
  requisitionListId: id,
  contractId: currentContractId ?? import.meta.env.VITE_CONTRACTID,
  x_calculateOrder: '1',
  x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',
});
```

After copying:

- Call `refreshCart()` (from `CartContext`) to update cart badge/count  
- Optionally navigate to `/cart` or show a confirmation toast

---

## ✅ Integration Checklist

- [ ] `RequisitionListsProvider` wraps the app and exposes `lists`, `refresh`, `createList`, and `updateListStatus`  
- [ ] `/requisition-lists` page lists all available lists with create capability  
- [ ] **✅ CRITICAL**: Create list form includes **Private/Shared status selection** (radio buttons or dropdown):
  - Clear labels explaining Private vs Shared
  - Default to Private (\'Z\') for new lists
  - Users can choose Shared ('Y') to make lists visible to organization
- [ ] **✅ CRITICAL**: List cards display **status badges** showing Private/Shared with appropriate styling
- [ ] **✅ CRITICAL**: List details page includes **status toggle UI** to change between Private and Shared:
  - Visible toggle buttons or dropdown
  - Clear indication of current status
  - Descriptive text explaining what Private vs Shared means
  - Status updates immediately after change
- [ ] `/requisition-lists/:id` shows list items and supports “Copy All to Cart”  
- [ ] **✅ CRITICAL**: **Product Detail Pages (PDP)** include "Add to Requisition List" button that:
  - Shows a list selection dropdown/modal when clicked
  - Displays all available requisition lists for the user
  - Allows selection and immediate addition to chosen list
  - Only visible when user is logged in
- [ ] **✅ CRITICAL**: **Product Cards** on **Category Pages (PLP)** include "Add to Requisition List" quick action
- [ ] **✅ CRITICAL**: **Product Cards** on **Search Results Pages** include "Add to Requisition List" quick action
- [ ] **✅ CRITICAL**: **Featured Product Sections** (homepage, category spotlights) include "Add to Requisition List" on product cards
- [ ] **✅ CRITICAL**: **Product Recommendation Sections** (cross-sell, up-sell, "you may also like") include "Add to Requisition List" on product cards
- [ ] **✅ CRITICAL**: **Quick View Modals** (if applicable) include "Add to Requisition List" alongside "Add to Cart"
- [ ] All "Add to Requisition List" implementations:
  - Show a button/link to add to list
  - Expand to show list selection UI when clicked
  - Display all available requisition lists with names and item counts
  - Allow quick selection and addition
  - Only visible when user is logged in
- [ ] Users can create new lists inline from the selection UI  
- [ ] Copy to cart uses current `contractId` and recalculates order totals  
- [ ] Requisition list flows reuse cart/product enrichment rules from other cookbooks
- [ ] Consistent UX pattern across all product touchpoints (same component, same behavior)  

For detailed endpoint usage and payloads, see:  
`docs/cheatsheets/requisition-lists-api-cheatsheet.md`.

