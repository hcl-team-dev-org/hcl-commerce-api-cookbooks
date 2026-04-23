# Wishlists Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - AuthContext created (see `docs/cookbooks/08-authentication-implementation.md`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - SKU partNumber usage (not product partNumber for wishlists)

## ❤️ IMPLEMENT WISHLISTS

**User Command**: "implement wishlists" OR "add wishlist feature" OR "add favorites"

## ⚠️ CRITICAL API Field Mappings (VERIFIED FROM HAR)

- **Wishlist ID:** Use `list.uniqueID` (NOT `giftListId`)
- **Display Name:** Use `list.description` (NOT `descriptionName`)
- **Item Deletion:** Pass `item.productId` (NOT `giftListItemID`)

## ⚠️ CRITICAL API Endpoints (VERIFIED FROM HAR)

- **Add Item:** `PUT /wcs/resources/store/{storeId}/wishlist/{uniqueID}?addItem=true`
- **Payload Format:** `{"item":[{"partNumber":"SKU123","quantityRequested":"1"}]}`
- **SDK handles wrapping:** Pass `{partNumber, quantityRequested}` directly, SDK wraps in `item` array
- **Delete Item:** `DELETE /wishlist/{uniqueID}?productId={productId}`

## 🔥 CRITICAL - Product vs SKU partNumber (COMMON BUG)

- **Wishlist API ONLY accepts SKU (item) partNumbers** - NOT product partNumbers!
- **Product Listing Pages**: Have product partNumbers, must fetch SKU partNumber first
- **Product Detail Pages**: Already have SKU partNumber from selected variant
- **Solution**: Fetch product details to get `items[0].partNumber` for PLP

## ⚠️ CRITICAL UI Requirements

- **Display wishlists as CARDS** in a responsive grid layout: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`
- **Equal height cards** using `flex flex-col h-full`
- **Action buttons at bottom** using `mt-auto` to push to card bottom
- **Use `list.description`** for wishlist display name (NOT `descriptionName`)

## What to Do

1. Add "Add to Wishlist" button/icon to product cards (PLP) and product detail pages (PDP)
2. When clicked, show wishlist selector dialog
3. **CRITICAL**: Dialog must resolve product→SKU partNumber for PLP
4. Allow user to select existing wishlist or create new one
5. Add wishlist section to account page displaying wishlists as **cards in a grid**
6. Support removing individual items from wishlists
7. Support adding individual items to cart
8. Support adding entire wishlist to cart (batch operation)
9. Support deleting entire wishlists

## Step 1: Add to Wishlist Button Component

**File: `src/components/AddToWishlistButton.tsx`**

```typescript
import { Heart } from 'lucide-react';
import { useState } from 'react';
import { WishlistSelectorDialog } from './WishlistSelectorDialog';

interface AddToWishlistButtonProps {
  product: {
    partNumber: string;
    name: string;
    productId?: string;
    id?: string;
  };
  className?: string;
  iconOnly?: boolean;
  isSKU?: boolean; // ✅ Flag to indicate if partNumber is already a SKU
}

export function AddToWishlistButton({ 
  product, 
  className = "", 
  iconOnly = false, 
  isSKU = false  // ✅ Default false for product cards
}: AddToWishlistButtonProps) {
  const [showDialog, setShowDialog] = useState(false);

  return (
    <>
      <button
        onClick={(e) => {
          e.preventDefault();
          e.stopPropagation();
          setShowDialog(true);
        }}
        className={className}
        aria-label="Add to wishlist"
      >
        <Heart className="h-5 w-5" />
        {!iconOnly && <span>Add to Wishlist</span>}
      </button>

      {showDialog && (
        <WishlistSelectorDialog
          product={product}
          isSKU={isSKU}  // ✅ Pass through to dialog
          onClose={() => setShowDialog(false)}
        />
      )}
    </>
  );
}
```

**Usage on Product Cards (PLP) - NOT a SKU:**
```typescript
// Product listing pages - partNumber is product partNumber, needs conversion
<AddToWishlistButton
  product={{
    partNumber: product.partNumber,  // ✅ Product partNumber
    name: product.name,
    productId: product.partNumber,
  }}
  isSKU={false}  // ✅ NOT a SKU yet, will fetch SKU partNumber
  iconOnly
/>
```

**Usage on Product Detail Page (PDP) - IS a SKU:**
```typescript
// PDP has selected SKU - no conversion needed
<AddToWishlistButton
  product={{
    partNumber: selectedSKU?.partNumber || product?.partNumber,
    name: product?.name,
    productId: product?.partNumber,
  }}
  isSKU={!!selectedSKU}  // ✅ True if SKU selected
  iconOnly
/>
```

## Step 2: Wishlist Selector Dialog with SKU Resolution

**File: `src/components/WishlistSelectorDialog.tsx`**

**⚠️ CRITICAL: This component must handle product→SKU partNumber conversion!**

```typescript
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useToast } from '@/hooks/use-toast';

export function WishlistSelectorDialog({ 
  product, 
  onClose,
  isSKU = false  // ✅ Flag to indicate if partNumber is already a SKU
}: { 
  product: any; 
  onClose: () => void;
  isSKU?: boolean;
}) {
  const [wishlists, setWishlists] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  const [creating, setCreating] = useState(false);
  const [adding, setAdding] = useState(false);
  const [newWishlistName, setNewWishlistName] = useState('');
  const [skuPartNumber, setSKUPartNumber] = useState<string | null>(null);  // ✅ Store resolved SKU
  const { toast } = useToast();
  
  useEffect(() => {
    loadWishlists();
    
    // ✅ CRITICAL: If partNumber is not already a SKU, fetch product details to get SKU partNumber
    if (!isSKU) {
      fetchSKUPartNumber();
    } else {
      setSKUPartNumber(product.partNumber);
    }
  }, []);
  
  // ✅ CRITICAL: Fetch SKU partNumber from product details
  const fetchSKUPartNumber = async () => {
    try {
      // Fetch product details to get the first SKU's partNumber
      const response = await commerceClient.products.getProductsByPartNumber(product.partNumber);
      const productData = response.contents?.[0];
      
      if (productData) {
        // Get first SKU/item partNumber (NOT product partNumber!)
        const firstSKU = productData.items?.[0]?.partNumber || productData.partNumber;
        setSKUPartNumber(firstSKU);
      } else {
        // Fallback to product partNumber
        setSKUPartNumber(product.partNumber);
      }
    } catch (error) {
      console.error('Failed to fetch SKU partNumber:', error);
      // Fallback to product partNumber
      setSKUPartNumber(product.partNumber);
    }
  };
  
  const loadWishlists = async () => {
    setLoading(true);
    try {
      const response = await commerceClient.orders.getWishlists({
        langId: '-1'
      });
      
      const lists = (response.GiftList || []).map(list => ({
        id: list.uniqueID,  // ✅ Use uniqueID (NOT giftListId!)
        externalId: list.externalIdentifier,
        name: list.description || 'My Wishlist',  // ✅ Use description field
        itemCount: list.item?.length || 0
      }));
      
      setWishlists(lists);
    } catch (error) {
      console.error('Failed to load wishlists:', error);
      toast({
        title: 'Failed to load wishlists',
        variant: 'destructive'
      });
    } finally {
      setLoading(false);
    }
  };
  
  const handleAddToWishlist = async (wishlistId: string) => {
    if (!skuPartNumber) {
      toast({
        title: "Product not ready",
        description: "Please wait a moment and try again",
        variant: "destructive",
      });
      return;
    }
    
    setAdding(true);
    try {
      // ✅ SDK wraps this in {"item": [...]} automatically
      // Pass SKU partNumber (NOT product partNumber!)
      await commerceClient.orders.addToWishlist(wishlistId, {
        partNumber: skuPartNumber,        // ✅ CRITICAL: SKU/item partNumber
        quantityRequested: "1"            // ✅ Must be string
      });
      
      toast({
        title: 'Added to wishlist',
        description: `${product.name} has been added to your wishlist`
      });
      
      onClose();
    } catch (error) {
      console.error('Failed to add to wishlist:', error);
      toast({
        title: 'Failed to add to wishlist',
        description: 'Please try again',
        variant: 'destructive'
      });
    } finally {
      setAdding(false);
    }
  };
  
  const handleCreateWishlist = async () => {
    if (!newWishlistName.trim()) {
      toast({
        title: 'Please enter a name',
        variant: 'destructive'
      });
      return;
    }
    
    setCreating(true);
    try {
      const response = await commerceClient.orders.createWishlist({
        description: newWishlistName,
        registry: false
      });
      
      // Add item to newly created wishlist
      const wishlistId = response.uniqueID;  // ✅ Use uniqueID
      await handleAddToWishlist(wishlistId);
      
    } catch (error) {
      console.error('Failed to create wishlist:', error);
      toast({
        title: 'Failed to create wishlist',
        variant: 'destructive'
      });
    } finally {
      setCreating(false);
    }
  };
  
  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg p-6 max-w-md w-full mx-4">
        <div className="flex justify-between items-center mb-4">
          <h2 className="text-xl font-bold">Add to Wishlist</h2>
          <button onClick={onClose} className="text-gray-500 hover:text-gray-700">
            ×
          </button>
        </div>
        
        {loading ? (
          <div>Loading wishlists...</div>
        ) : (
          <>
            {/* Existing Wishlists */}
            {wishlists.length > 0 && (
              <div className="space-y-2 mb-4">
                <p className="text-sm text-muted-foreground">Select a wishlist:</p>
                {wishlists.map(wishlist => (
                  <button
                    key={wishlist.id}
                    onClick={() => handleAddToWishlist(wishlist.id)}
                    className="w-full text-left p-3 border rounded-lg hover:border-primary hover:bg-primary/5"
                  >
                    <p className="font-semibold">{wishlist.name}</p>
                    <p className="text-sm text-muted-foreground">
                      {wishlist.itemCount} {wishlist.itemCount === 1 ? 'item' : 'items'}
                    </p>
                  </button>
                ))}
              </div>
            )}
            
            {/* Create New Wishlist */}
            <div className="border-t pt-4">
              <p className="text-sm text-muted-foreground mb-2">Or create a new wishlist:</p>
              <div className="flex gap-2">
                <input
                  type="text"
                  value={newWishlistName}
                  onChange={(e) => setNewWishlistName(e.target.value)}
                  placeholder="Wishlist name"
                  className="flex-1 px-3 py-2 border rounded-lg"
                  onKeyPress={(e) => e.key === 'Enter' && handleCreateWishlist()}
                />
                <button
                  onClick={handleCreateWishlist}
                  disabled={creating || !newWishlistName.trim()}
                  className="px-4 py-2 bg-primary text-primary-foreground rounded-lg disabled:opacity-50"
                >
                  {creating ? 'Creating...' : 'Create'}
                </button>
              </div>
            </div>
          </>
        )}
      </div>
    </div>
  );
}
```

## Step 3: Wishlist Page in Account Section

**File: `src/pages/AccountPage.tsx` (Wishlists Tab)**

```typescript
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';
import { getCommerceImageUrl } from '@/lib/imageHelpers';
import { useToast } from '@/hooks/use-toast';
import { Heart } from 'lucide-react';

const WishlistsSection = () => {
  const [wishlists, setWishlists] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);
  const [showCreateModal, setShowCreateModal] = useState(false);
  const [editingWishlist, setEditingWishlist] = useState<any | null>(null);
  const { toast } = useToast();
  
  useEffect(() => {
    loadWishlists();
  }, []);
  
  const loadWishlists = async () => {
    setLoading(true);
    try {
      const response = await commerceClient.orders.getWishlists({
        langId: '-1'
      });
      
      // ✅ Handle 404 or empty response
      if (!response.GiftList || response.GiftList.length === 0) {
        setWishlists([]);
        setLoading(false);
        return;
      }
      
      // Transform wishlists with items
      const lists = await Promise.all(
        (response.GiftList || []).map(async (list) => {
          // Enrich wishlist items with product details
          const items = list.item || [];
          
          if (items.length > 0) {
            try {
              const partNumbers = items.map(item => item.partNumber).filter(Boolean);
              const productsResponse = await commerceClient.products.getProductsByPartNumber(partNumbers);
              const productsMap = new Map(
                (productsResponse.contents || []).map(p => [p.partNumber, p])
              );
              
              // Merge product details into wishlist items
              const enrichedItems = items.map(item => {
                const productDetails = productsMap.get(item.partNumber);
                return {
                  id: item.giftListItemID,
                  partNumber: item.partNumber,
                  productId: item.productId,  // ✅ Keep for deletion API
                  quantityRequested: Number(item.quantityRequested || 0),
                  quantityBought: Number(item.quantityBought || 0),
                  
                  // Enriched product data
                  name: productDetails?.name || item.partNumber,
                  image: getCommerceImageUrl(productDetails?.thumbnail),
                  price: productDetails?.price?.find(p => p.usage === 'Offer')?.value,
                  manufacturer: productDetails?.manufacturer,
                  seo: productDetails?.seo
                };
              });
              
              return {
                id: list.uniqueID,  // ✅ Use uniqueID (NOT giftListId!)
                externalId: list.externalIdentifier,
                name: list.description || 'My Wishlist',  // ✅ Use description field
                state: list.state,
                itemCount: items.length,
                items: enrichedItems
              };
            } catch (error) {
              console.error(`Failed to enrich wishlist ${list.uniqueID}:`, error);
              return {
                id: list.uniqueID,  // ✅ Use uniqueID (NOT giftListId!)
                externalId: list.externalIdentifier,
                name: list.description || 'My Wishlist',  // ✅ Use description field
                itemCount: items.length,
                items: items.map(item => ({
                  id: item.giftListItemID,
                  partNumber: item.partNumber,
                  productId: item.productId,  // ✅ Keep productId for deletion
                  name: item.partNumber,
                  quantityRequested: Number(item.quantityRequested || 0)
                }))
              };
            }
          }
          
          return {
            id: list.uniqueID,  // ✅ Use uniqueID (NOT giftListId!)
            externalId: list.externalIdentifier,
            name: list.description || 'My Wishlist',  // ✅ Use description field
            itemCount: 0,
            items: []
          };
        })
      );
      
      setWishlists(lists);
    } catch (error: any) {
      console.error('Failed to load wishlists:', error);
      
      // ✅ Handle 404 error specifically
      if (error?.status === 404 || error?.response?.status === 404) {
        setWishlists([]);  // Empty array for "No Wishlists Found" display
      } else {
        toast({
          title: 'Failed to load wishlists',
          description: 'Please try again',
          variant: 'destructive'
        });
      }
    } finally {
      setLoading(false);
    }
  };
  
  const handleRemoveItem = async (wishlistId: string, productId: string) => {
    try {
      // ✅ Pass productId (NOT giftListItemID!)
      await commerceClient.orders.deleteWishlistItem(wishlistId, productId);
      
      toast({ title: 'Item removed from wishlist' });
      loadWishlists();  // Refresh
    } catch (error) {
      console.error('Failed to remove item:', error);
      toast({ 
        title: 'Failed to remove item', 
        variant: 'destructive' 
      });
    }
  };
  
  const handleCreateWishlist = async (name: string) => {
    if (!name.trim()) {
      toast({
        title: 'Please enter a name',
        variant: 'destructive'
      });
      return;
    }
    
    try {
      const response = await commerceClient.orders.createWishlist({
        description: name.trim(),
        registry: false
      });
      
      toast({ 
        title: 'Wishlist created',
        description: `${name} has been created`
      });
      
      setShowCreateModal(false);
      loadWishlists();  // Refresh
    } catch (error) {
      console.error('Failed to create wishlist:', error);
      toast({ 
        title: 'Failed to create wishlist', 
        variant: 'destructive' 
      });
    }
  };

  const handleEditWishlist = async (wishlistId: string, externalId: string, newName: string) => {
    if (!newName.trim()) {
      toast({
        title: 'Please enter a name',
        variant: 'destructive'
      });
      return;
    }
    
    try {
      // ✅ Use updateWishlist with externalId to update description
      await commerceClient.orders.updateWishlist(externalId, {
        description: newName.trim()
      });
      
      toast({ 
        title: 'Wishlist updated',
        description: 'Wishlist name has been updated'
      });
      
      setEditingWishlist(null);
      loadWishlists();  // Refresh
    } catch (error) {
      console.error('Failed to update wishlist:', error);
      toast({ 
        title: 'Failed to update wishlist', 
        variant: 'destructive' 
      });
    }
  };

  const handleDeleteWishlist = async (wishlistId: string) => {
    if (!confirm('Are you sure you want to delete this wishlist?')) return;
    
    try {
      await commerceClient.orders.deleteWishlist(wishlistId);
      
      toast({ title: 'Wishlist deleted' });
      loadWishlists();  // Refresh
    } catch (error) {
      console.error('Failed to delete wishlist:', error);
      toast({ 
        title: 'Failed to delete wishlist', 
        variant: 'destructive' 
      });
    }
  };
  
  const handleMoveToCart = async (item: any) => {
    try {
      // ✅ Add single item to cart
      await commerceClient.cart.addOrderItem({
        orderId: '.',
        x_calculateOrder: '1',
        x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',
        x_inventoryValidation: true,
        orderItem: [{
          partNumber: item.partNumber,
          quantity: String(item.quantityRequested || 1),
          contractId: import.meta.env.VITE_CONTRACTID
        }]
      });
      
      toast({ 
        title: 'Added to cart',
        description: `${item.name} has been added to your cart`
      });
    } catch (error) {
      console.error('Failed to add to cart:', error);
      toast({ 
        title: 'Failed to add to cart', 
        variant: 'destructive' 
      });
    }
  };
  
  const handleMoveAllToCart = async (wishlist: any) => {
    if (wishlist.items.length === 0) return;
    
    try {
      // ✅ Add all wishlist items to cart in one API call
      await commerceClient.cart.addOrderItem({
        orderId: '.',
        x_calculateOrder: '1',
        x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',
        x_inventoryValidation: true,
        orderItem: wishlist.items.map((item: any) => ({
          partNumber: item.partNumber,
          quantity: String(item.quantityRequested || 1),
          contractId: import.meta.env.VITE_CONTRACTID
        }))
      });
      
      toast({ 
        title: 'Added to cart',
        description: `All ${wishlist.items.length} items from "${wishlist.name}" have been added to your cart`
      });
    } catch (error) {
      console.error('Failed to add wishlist to cart:', error);
      toast({ 
        title: 'Failed to add to cart', 
        description: 'Please try again',
        variant: 'destructive' 
      });
    }
  };
  
  if (loading) {
    return <div>Loading wishlists...</div>;
  }
  
  return (
    <div>
      {/* Header with Create Button */}
      <div className="flex justify-between items-center mb-6">
        <h2 className="text-2xl font-bold">My Wishlists</h2>
        <button
          onClick={() => setShowCreateModal(true)}
          className="px-4 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90"
        >
          Create Wishlist
        </button>
      </div>

      {/* Create Wishlist Modal */}
      {showCreateModal && (
        <CreateWishlistModal
          onSave={handleCreateWishlist}
          onCancel={() => setShowCreateModal(false)}
        />
      )}

      {/* Edit Wishlist Modal */}
      {editingWishlist && (
        <EditWishlistModal
          wishlist={editingWishlist}
          onSave={(newName) => handleEditWishlist(editingWishlist.id, editingWishlist.externalId, newName)}
          onCancel={() => setEditingWishlist(null)}
        />
      )}

      {/* Empty State - No Wishlists Found */}
      {wishlists.length === 0 && (
        <div className="text-center py-12 bg-white border rounded-lg">
          <Heart className="h-16 w-16 mx-auto text-gray-300 mb-4" />
          <p className="text-xl font-semibold text-muted-foreground mb-2">No Wishlists Found</p>
          <p className="text-sm text-muted-foreground mb-6">
            Create your first wishlist to start saving your favorite products
          </p>
          <button
            onClick={() => setShowCreateModal(true)}
            className="px-6 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90"
          >
            Create Wishlist
          </button>
        </div>
      )}

      {/* Wishlists Grid */}
      {wishlists.length > 0 && (
        // ✅ CRITICAL: Display wishlists as cards in responsive grid
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      {wishlists.map(wishlist => (
        // ✅ Equal height cards with flex layout
        <div key={wishlist.id} className="border rounded-lg p-6 flex flex-col h-full">
          {/* Wishlist Header */}
          <div className="mb-4">
            <div className="flex justify-between items-start mb-2">
              <h3 className="text-xl font-bold">{wishlist.name}</h3>
              <button
                onClick={() => setEditingWishlist(wishlist)}
                className="text-sm text-primary hover:underline"
                title="Edit wishlist name"
              >
                Edit
              </button>
            </div>
            <p className="text-sm text-muted-foreground">
              {wishlist.itemCount} {wishlist.itemCount === 1 ? 'item' : 'items'}
            </p>
          </div>
          
          {/* Wishlist Items */}
          {wishlist.items.length > 0 ? (
            <div className="flex-1 space-y-3 mb-4 max-h-96 overflow-y-auto">
              {wishlist.items.map(item => (
                <div key={item.id} className="flex gap-3 pb-3 border-b last:border-b-0">
                  <img
                    src={item.image}
                    alt={item.name}
                    className="w-16 h-16 object-cover rounded"
                  />
                  
                  <div className="flex-1 min-w-0">
                    <h4 className="font-semibold text-sm truncate">{item.name}</h4>
                    {item.manufacturer && (
                      <p className="text-xs text-muted-foreground">{item.manufacturer}</p>
                    )}
                    <p className="text-xs text-muted-foreground">SKU: {item.partNumber}</p>
                    {item.price && (
                      <p className="font-semibold text-sm mt-1">{formatPrice(item.price)}</p>
                    )}
                  </div>
                  
                  <div className="flex flex-col gap-1">
                    <button
                      onClick={() => handleMoveToCart(item)}
                      className="px-2 py-1 bg-primary text-primary-foreground rounded text-xs whitespace-nowrap"
                      title="Add to cart"
                    >
                      Add
                    </button>
                    <button
                      onClick={() => handleRemoveItem(wishlist.id, item.productId)}
                      className="px-2 py-1 border rounded text-xs hover:bg-gray-50"
                      title="Remove from wishlist"
                    >
                      Remove
                    </button>
                  </div>
                </div>
              ))}
            </div>
          ) : (
            <div className="flex-1 flex items-center justify-center py-8 text-muted-foreground text-sm">
              Empty wishlist
            </div>
          )}
          
          {/* Wishlist Actions */}
          <div className="mt-auto pt-4 border-t space-y-2">
            {wishlist.items.length > 0 && (
              <button
                onClick={() => handleMoveAllToCart(wishlist)}
                className="w-full px-4 py-2 bg-primary text-primary-foreground rounded hover:bg-primary/90"
              >
                Add All to Cart
              </button>
            )}
            <button
              onClick={() => handleDeleteWishlist(wishlist.id)}
              className="w-full px-4 py-2 border border-destructive text-destructive rounded hover:bg-destructive/10"
            >
              Delete Wishlist
            </button>
          </div>
        </div>
      ))}
        </div>
      )}
    </div>
  );
};

export { WishlistsSection };

// Create Wishlist Modal Component
function CreateWishlistModal({
  onSave,
  onCancel
}: {
  onSave: (name: string) => void;
  onCancel: () => void;
}) {
  const [name, setName] = useState('');
  const [creating, setCreating] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!name.trim()) return;
    
    setCreating(true);
    try {
      await onSave(name);
    } finally {
      setCreating(false);
    }
  };

  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg p-6 max-w-md w-full mx-4">
        <div className="flex justify-between items-center mb-4">
          <h2 className="text-xl font-bold">Create Wishlist</h2>
          <button
            onClick={onCancel}
            className="text-gray-500 hover:text-gray-700"
          >
            ×
          </button>
        </div>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-2">
              Wishlist Name *
            </label>
            <input
              type="text"
              value={name}
              onChange={(e) => setName(e.target.value)}
              placeholder="Enter wishlist name"
              required
              className="w-full px-3 py-2 border rounded-lg focus:outline-none focus:border-primary"
              autoFocus
            />
          </div>

          <div className="flex gap-2 pt-4">
            <button
              type="submit"
              disabled={creating || !name.trim()}
              className="flex-1 px-4 py-2 bg-primary text-primary-foreground rounded-lg disabled:opacity-50"
            >
              {creating ? 'Creating...' : 'Create Wishlist'}
            </button>
            <button
              type="button"
              onClick={onCancel}
              className="px-4 py-2 border rounded-lg hover:bg-muted"
            >
              Cancel
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}

// Edit Wishlist Modal Component
function EditWishlistModal({
  wishlist,
  onSave,
  onCancel
}: {
  wishlist: any;
  onSave: (name: string) => void;
  onCancel: () => void;
}) {
  const [name, setName] = useState(wishlist.name || '');
  const [updating, setUpdating] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!name.trim() || name.trim() === wishlist.name) {
      onCancel();
      return;
    }
    
    setUpdating(true);
    try {
      await onSave(name);
    } finally {
      setUpdating(false);
    }
  };

  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg p-6 max-w-md w-full mx-4">
        <div className="flex justify-between items-center mb-4">
          <h2 className="text-xl font-bold">Edit Wishlist</h2>
          <button
            onClick={onCancel}
            className="text-gray-500 hover:text-gray-700"
          >
            ×
          </button>
        </div>

        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-2">
              Wishlist Name *
            </label>
            <input
              type="text"
              value={name}
              onChange={(e) => setName(e.target.value)}
              placeholder="Enter wishlist name"
              required
              className="w-full px-3 py-2 border rounded-lg focus:outline-none focus:border-primary"
              autoFocus
            />
          </div>

          <div className="flex gap-2 pt-4">
            <button
              type="submit"
              disabled={updating || !name.trim() || name.trim() === wishlist.name}
              className="flex-1 px-4 py-2 bg-primary text-primary-foreground rounded-lg disabled:opacity-50"
            >
              {updating ? 'Updating...' : 'Update Wishlist'}
            </button>
            <button
              type="button"
              onClick={onCancel}
              className="px-4 py-2 border rounded-lg hover:bg-muted"
            >
              Cancel
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

## Step 4: Get or Create Default Wishlist Helper

**Helper function to ensure user has a wishlist:**

```typescript
const getOrCreateDefaultWishlist = async (): Promise<string> => {
  try {
    // Try to get default wishlist
    const defaultResponse = await commerceClient.orders.getDefaultWishlist({
      langId: '-1'
    });
    
    if (defaultResponse.GiftList && defaultResponse.GiftList.length > 0) {
      return defaultResponse.GiftList[0].uniqueID;  // ✅ Use uniqueID
    }
  } catch (error) {
    console.log('No default wishlist found, creating one');
  }
  
  // Create default wishlist if none exists
  const createResponse = await commerceClient.orders.createWishlist({
    description: 'My Wishlist',
    registry: false
  });
  
  return createResponse.uniqueID;  // ✅ Use uniqueID
};
```

## Step 5: Quick Add to Wishlist (Single-Click)

**For simple implementations, auto-add to default wishlist:**

```typescript
const handleQuickAddToWishlist = async (product: any) => {
  try {
    // Get or create default wishlist
    const wishlistId = await getOrCreateDefaultWishlist();
    
    // Add product to wishlist
    await commerceClient.orders.addToWishlist(wishlistId, {
      partNumber: product.partNumber,     // ✅ REQUIRED: SKU partNumber
      quantityRequested: 1,                // ✅ REQUIRED: String or number
      productId: product.productId || product.id  // Optional
    });
    
    toast({
      title: 'Added to wishlist',
      description: `${product.name} has been added to your wishlist`
    });
  } catch (error) {
    console.error('Failed to add to wishlist:', error);
    toast({
      title: 'Failed to add to wishlist',
      variant: 'destructive'
    });
  }
};
```

## Step 6: Key Wishlist Operations Summary

**Create Wishlist:**
```typescript
const response = await commerceClient.orders.createWishlist({
  description: 'My Wishlist',
  registry: false
});
```

**Get All Wishlists:**
```typescript
const response = await commerceClient.orders.getWishlists({ langId: '-1' });
// Returns GiftList array with item arrays included
```

**Get Default Wishlist:**
```typescript
const response = await commerceClient.orders.getDefaultWishlist({ langId: '-1' });
const defaultWishlist = response.GiftList?.[0];
```

**Add Product to Wishlist:**
```typescript
// ✅ API: PUT /wishlist/{wishlistId}?addItem=true
// ✅ Payload: {"item":[{"partNumber":"SKU123","quantityRequested":"1"}]}
await commerceClient.orders.addToWishlist(wishlistId, {
  partNumber: product.partNumber,     // ✅ REQUIRED: SKU partNumber
  quantityRequested: 1,                // ✅ REQUIRED: String or number (SDK converts to string)
  productId: product.productId         // Optional
});
```

**Remove Item from Wishlist:**
```typescript
// ⚠️ Pass productId (NOT giftListItemID!)
await commerceClient.orders.deleteWishlistItem(wishlistId, item.productId);
```

**Update Wishlist Name/Description:**
```typescript
// ✅ Use externalId (NOT uniqueID) for updateWishlist
await commerceClient.orders.updateWishlist(wishlist.externalId, {
  description: 'New Wishlist Name'
});
```

**Delete Entire Wishlist:**
```typescript
await commerceClient.orders.deleteWishlist(wishlistId);
```

**Move Single Item to Cart:**
```typescript
await commerceClient.cart.addOrderItem({
  orderId: '.',
  orderItem: [{
    partNumber: item.partNumber,
    quantity: String(item.quantityRequested)
  }]
});
```

**Move All Items to Cart:**
```typescript
await commerceClient.cart.addOrderItem({
  orderId: '.',
  orderItem: wishlist.items.map(item => ({
    partNumber: item.partNumber,
    quantity: String(item.quantityRequested || 1)
  }))
});
```

## Integration Checklist

**UI Requirements:**
- ✅ **CRITICAL:** Display wishlists as cards in grid: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`
- ✅ **CRITICAL:** Equal height cards with `flex flex-col h-full`
- ✅ **CRITICAL:** Action buttons at bottom using `mt-auto`
- ✅ **CRITICAL:** Use `list.description` for display name (NOT `descriptionName`)

**Functionality:**
- ✅ Add "Add to Wishlist" buttons/icons to product cards and PDP
- ✅ **CRITICAL:** Pass `isSKU={false}` on product listing pages (PLP)
- ✅ **CRITICAL:** Pass `isSKU={!!selectedSKU}` on product detail pages (PDP)
- ✅ Create wishlist selector dialog component with SKU resolution
- ✅ **CRITICAL:** Dialog fetches product details to get SKU partNumber when `isSKU={false}`
- ✅ **CRITICAL:** Dialog uses resolved SKU partNumber for API call (NOT product partNumber!)
- ✅ **CRITICAL:** Show loading state while fetching SKU details
- ✅ Support selecting existing wishlist or creating new one
- ✅ Use `getWishlists()` to load user's wishlists (includes `item` array)
- ✅ **CRITICAL:** Handle 404 errors - display "No Wishlists Found" message
- ✅ **CRITICAL:** Add "Create Wishlist" button/modal on wishlist page
- ✅ Use `getDefaultWishlist()` for quick-add functionality
- ✅ Use `createWishlist()` to create new wishlists
- ✅ Use `updateWishlist()` to edit wishlist names (use externalId, not uniqueID)
- ✅ **CRITICAL:** SDK wraps payload - pass `{partNumber, quantityRequested}` NOT `{item: [...]}`
- ✅ **CRITICAL:** Pass SKU partNumber to `addToWishlist()` (NOT product partNumber!)
- ✅ **CRITICAL:** Use `list.uniqueID` for wishlist ID (NOT `giftListId`)
- ✅ **CRITICAL:** Use `item.productId` for deletion (NOT `giftListItemID`)
- ✅ Enrich wishlist items with product details using `getProductsByPartNumber()`
- ✅ Display wishlists in account page with product images and details
- ✅ **CRITICAL:** Support removing items with `deleteWishlistItem(wishlistId, item.productId)`
- ✅ Support editing wishlist names with `updateWishlist(externalId, { description })`
- ✅ Support deleting entire wishlists with `deleteWishlist(wishlistId)`
- ✅ **CRITICAL:** Handle 404 errors gracefully - show "No Wishlists Found" instead of error
- ✅ **CRITICAL:** Create wishlist button/modal on wishlist page (not just in dialog)
- ✅ **CRITICAL:** Support moving single items to cart using `cart.addOrderItem()`
- ✅ **CRITICAL:** Support moving all items to cart by passing multiple orderItems in one call
- ✅ Handle loading states and errors gracefully
- ✅ Show toast notifications for user feedback
- ✅ Refresh wishlists after add/remove/delete operations

## Wishlist Data Structure

**From `getWishlists()` response:**
```typescript
{
  GiftList: [
    {
      uniqueID: "10002",                // ✅ Use for API calls (NOT giftListId!)
      giftListId: "10002",              // Alternate field (use uniqueID instead)
      externalIdentifier: "10002",      // External ID
      description: "My Wishlist",       // ✅ Display name (use this field!)
      descriptionName: "My Wishlist",   // Alternate field (use description instead)
      state: "Default",                 // "Default" for primary wishlist
      accessSpecifier: "Private",       // "Private" or "Public"
      item: [                           // ✅ Items included in getWishlists()
        {
          giftListItemID: "10501",      // Item ID (for display only)
          productId: "14253",           // ✅ Use for deletion API!
          partNumber: "SKU123",         // SKU to add to cart
          quantityRequested: "1",
          quantityBought: "0",
          createDate: "2025-10-17T12:00:00Z"
        }
      ]
    }
  ]
}
```

**⚠️ CRITICAL:**
- **Use `list.uniqueID`** for wishlist ID (NOT `giftListId`)
- **Use `list.description`** for display name (NOT `descriptionName`)
- **Use `item.productId`** for deletion API (NOT `giftListItemID`)
- **Use SKU partNumber** for adding items (NOT product partNumber)
- **Product cards need SKU resolution** - fetch product details to get `items[0].partNumber`
- **PDP already has SKU** - use selected SKU partNumber directly
- **SDK wraps payload** - pass `{partNumber, quantityRequested}` NOT `{item: [...]}`
- **Display wishlists as cards** in a responsive grid layout (`grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3`)
- **Equal height cards** with `flex flex-col h-full` and actions at bottom using `mt-auto`
- Unlike order history, `getWishlists()` DOES include the `item` array!

## Common Issues & Solutions

**Issue**: Add to wishlist fails with "Invalid part number" 
**Solution**: Check that you're passing SKU partNumber (from product details `items[0]`) not product partNumber

**Issue**: Wishlist dialog shows loading forever on PLP
**Solution**: Implement SKU resolution by fetching product details when `isSKU={false}`

**Issue**: Remove item doesn't work
**Solution**: Use `item.productId` for deletion, not `giftListItemID`

**Issue**: Wishlists display IDs instead of names
**Solution**: Use `list.description` field for display name, not `descriptionName`

**Issue**: Wishlist cards are different heights
**Solution**: Use `flex flex-col h-full` and `mt-auto` for action buttons

**Issue**: API returns 404 when user has no wishlists
**Solution**: Handle 404 error specifically - check for `error?.status === 404` and display "No Wishlists Found" message instead of error. Set wishlists to empty array.

**Issue**: Cannot edit wishlist name
**Solution**: Use `updateWishlist(externalId, { description: newName })` with the wishlist's `externalIdentifier` (NOT `uniqueID`). The updateWishlist API uses externalId parameter.

**Issue**: Create wishlist button missing on wishlist page
**Solution**: Add a "Create Wishlist" button in the page header that opens a modal. The modal should call `createWishlist()` and refresh the list after creation.
