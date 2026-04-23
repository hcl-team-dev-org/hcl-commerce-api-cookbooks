# B2B Address Book Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - AuthContext created (see `docs/cookbooks/08-authentication-implementation.md`)
> - Environment variables configured
> - Vite proxy configured
> - B2B authentication implemented (see `docs/cookbooks/08-authentication-implementation.md`)
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Session persistence
> - B2B contract-aware pricing

## 📍 IMPLEMENT B2B ADDRESS BOOK

**User Command**: "implement B2B address book" OR "add B2B address management" OR "manage saved addresses for B2B"

## Critical Requirements

- Create an AddressBookPage component for managing saved addresses
- Fetch current addresses using `getContacts()` or `getCurrentUser().contact` array
- **Add new addresses** using `addContact()` - POST `/person/@self/contact`
- **Delete addresses** using `deleteContact(nickName)` - DELETE `/person/@self/contact/{nickName}`
- **Edit existing addresses** by updating contact entry in user profile using `updateUser()`
- Set primary address (address with `primary: 'true'`)
- Handle loading and error states
- Refresh address list after add/edit/delete operations
- **Require nicknames** for addresses (required for delete operation)

## ⚠️ CRITICAL - B2B Address Book Differences

**B2B uses dedicated contact endpoints instead of updating the full user profile:**

- **For NEW addresses**: Use `addContact()` - POST `/person/@self/contact` (do NOT use `updateUser()`)
- **For DELETING addresses**: Use `deleteContact(nickName)` - DELETE `/person/@self/contact/{nickName}` (requires nickname)
- **For EDITING addresses**: Use `updateUser()` with full contact array (preserve addressId)
- **Nicknames are REQUIRED** for delete operations - recommend requiring them when adding addresses

**Why This Matters:**
- B2B address management uses dedicated endpoints for better performance
- Delete endpoint requires `nickName` - addresses without nicknames need fallback to `updateUser()`
- Add endpoint generates `addressId` automatically - do NOT include it
- Edit still uses `updateUser()` to preserve existing addressId

## ⚠️ CRITICAL - Address ID Handling

**The API does NOT accept custom `addressId` values for new addresses - it generates them automatically.**

- **For NEW addresses**: Omit `addressId` - the API generates it
- **For EXISTING addresses**: Preserve the existing `addressId` from the API response

## Step-by-Step Implementation

### Step 1: Create Address Book Page Route

```typescript
// In your router (e.g., App.tsx)
import { ProtectedRoute } from '@/components/ProtectedRoute';
import { AddressBookPage } from '@/pages/AddressBookPage';

<Route 
  path="/account/addresses" 
  element={
    <ProtectedRoute requireAuth={true}>
      <AddressBookPage />
    </ProtectedRoute>
  } 
/>
```

### Step 2: Create Address Book Page Component

```typescript
// src/pages/AddressBookPage.tsx
import { useEffect, useState } from 'react';
import { useAuth } from '@/contexts/AuthContext';
import { commerceClient } from '@/lib/commerce';

interface Address {
  addressId: string;
  nickName?: string;
  firstName?: string;
  lastName?: string;
  email1?: string;
  phone1?: string;
  addressLine?: string[];
  city?: string;
  state?: string;
  country?: string;
  zipCode?: string;
  addressType?: string;
  primary?: string;
}

export function AddressBookPage() {
  const { userId, isLoggedIn } = useAuth();
  const [addresses, setAddresses] = useState<Address[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [showAddForm, setShowAddForm] = useState(false);
  const [editingAddress, setEditingAddress] = useState<Address | null>(null);

  useEffect(() => {
    loadAddresses();
  }, [isLoggedIn, userId]);

  const loadAddresses = async () => {
    if (!isLoggedIn || !userId) {
      setError('Please log in to manage addresses');
      setLoading(false);
      return;
    }

    try {
      setLoading(true);
      setError(null);
      
      // ✅ Option 1: Use dedicated getContacts() endpoint (B2B)
      try {
        const contactsResponse = await commerceClient.organizations.getContacts({
          langId: '-1'
        });
        setAddresses(contactsResponse.contact || []);
      } catch (err) {
        // ✅ Fallback: Use getCurrentUser() if getContacts() not available
        const userProfile = await commerceClient.organizations.getCurrentUser({
          langId: '-1'
        });
        setAddresses(userProfile.contact || []);
      }
    } catch (err) {
      console.error('Failed to load addresses:', err);
      setError('Failed to load addresses. Please try again.');
    } finally {
      setLoading(false);
    }
  };

  const handleAddAddress = async (addressData: Omit<Address, 'addressId'>) => {
    try {
      // ✅ B2B: Use addContact() endpoint instead of updateUser()
      // ⚠️ CRITICAL: Do NOT include addressId - the API generates it automatically
      // ⚠️ CRITICAL: Include empty strings for optional fields like phone1: ""
      const newAddressData: Omit<Address, 'addressId'> = {
        ...addressData,
        phone1: addressData.phone1 || '', // Ensure empty string if not provided
        email1: addressData.email1 || '', // Ensure empty string if not provided
      };

      // ✅ POST to /person/@self/contact
      await commerceClient.organizations.addContact(newAddressData);

      // ✅ Refresh address list
      await loadAddresses();
      setShowAddForm(false);
    } catch (err) {
      console.error('Failed to add address:', err);
      setError('Failed to add address. Please try again.');
    }
  };

  const handleEditAddress = async (addressId: string, addressData: Partial<Address>) => {
    try {
      // ✅ B2B: Still use updateUser() for editing (preserves addressId)
      // Get current user profile
      const userProfile = await commerceClient.organizations.getCurrentUser({
        langId: '-1'
      });

      // ✅ Update address in contact array
      // ⚠️ CRITICAL: Preserve the existing addressId when editing
      const updatedContact = (userProfile.contact || []).map(addr =>
        addr.addressId === addressId
          ? { ...addr, ...addressData, addressId: addr.addressId }  // ✅ Preserve existing addressId
          : addr
      );

      // ✅ Update user profile with updated contact array
      await commerceClient.organizations.updateUser({
        contact: updatedContact
      });

      // ✅ Refresh address list
      await loadAddresses();
      setEditingAddress(null);
    } catch (err) {
      console.error('Failed to update address:', err);
      setError('Failed to update address. Please try again.');
    }
  };

  const handleDeleteAddress = async (addressId: string) => {
    if (!confirm('Are you sure you want to delete this address?')) {
      return;
    }

    try {
      // ✅ Find address by addressId to get its nickName
      const addressToDelete = addresses.find(addr => addr.addressId === addressId);
      
      if (!addressToDelete) {
        setError('Address not found');
        return;
      }

      // ✅ B2B: Use deleteContact() if nickname exists
      if (addressToDelete.nickName) {
        try {
          await commerceClient.organizations.deleteContact(addressToDelete.nickName);
        } catch (err) {
          // If deleteContact fails, fall back to updateUser()
          console.warn('deleteContact failed, falling back to updateUser:', err);
          await handleDeleteAddressFallback(addressId);
        }
      } else {
        // ✅ Fallback: Use updateUser() if no nickname exists
        await handleDeleteAddressFallback(addressId);
      }

      // ✅ Refresh address list
      await loadAddresses();
    } catch (err) {
      console.error('Failed to delete address:', err);
      setError('Failed to delete address. Please try again.');
    }
  };

  const handleDeleteAddressFallback = async (addressId: string) => {
    // ✅ Fallback method: Use updateUser() when no nickname exists
    const userProfile = await commerceClient.organizations.getCurrentUser({
      langId: '-1'
    });

    // ✅ Remove address from contact array
    const updatedContact = (userProfile.contact || []).filter(
      addr => addr.addressId !== addressId
    );

    // ✅ Update user profile with updated contact array
    await commerceClient.organizations.updateUser({
      contact: updatedContact
    });
  };

  const handleSetPrimary = async (addressId: string) => {
    try {
      // ✅ Get current user profile
      const userProfile = await commerceClient.organizations.getCurrentUser({
        langId: '-1'
      });

      // ✅ Set all addresses to non-primary, then set selected one as primary
      const updatedContact = (userProfile.contact || []).map(addr => ({
        ...addr,
        primary: addr.addressId === addressId ? 'true' : 'false'
      }));

      // ✅ Update user profile
      await commerceClient.organizations.updateUser({
        contact: updatedContact
      });

      // ✅ Refresh address list
      await loadAddresses();
    } catch (err) {
      console.error('Failed to set primary address:', err);
      setError('Failed to set primary address. Please try again.');
    }
  };

  if (loading) {
    return (
      <div className="container mx-auto py-8">
        <div className="text-center">Loading addresses...</div>
      </div>
    );
  }

  return (
    <div className="container mx-auto py-8">
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-3xl font-bold">Address Book</h1>
        <button
          onClick={() => setShowAddForm(true)}
          className="px-4 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90"
        >
          Add New Address
        </button>
      </div>

      {error && (
        <div className="bg-destructive/10 text-destructive p-4 rounded-lg mb-6">
          {error}
        </div>
      )}

      {showAddForm && (
        <AddressForm
          onSave={handleAddAddress}
          onCancel={() => setShowAddForm(false)}
        />
      )}

      {editingAddress && (
        <AddressForm
          address={editingAddress}
          onSave={(data) => handleEditAddress(editingAddress.addressId, data)}
          onCancel={() => setEditingAddress(null)}
        />
      )}

      {addresses.length === 0 ? (
        <div className="bg-white border rounded-lg p-8 text-center">
          <p className="text-muted-foreground mb-4">No saved addresses</p>
          <button
            onClick={() => setShowAddForm(true)}
            className="px-4 py-2 bg-primary text-primary-foreground rounded-lg"
          >
            Add Your First Address
          </button>
        </div>
      ) : (
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          {addresses.map((address) => (
            <AddressCard
              key={address.addressId}
              address={address}
              onEdit={() => setEditingAddress(address)}
              onDelete={() => handleDeleteAddress(address.addressId)}
              onSetPrimary={() => handleSetPrimary(address.addressId)}
            />
          ))}
        </div>
      )}
    </div>
  );
}
```

### Step 3: Create Address Card Component

```typescript
// Address card component
function AddressCard({
  address,
  onEdit,
  onDelete,
  onSetPrimary
}: {
  address: Address;
  onEdit: () => void;
  onDelete: () => void;
  onSetPrimary: () => void;
}) {
  const isPrimary = address.primary === 'true';

  return (
    <div className="bg-white border rounded-lg p-4 space-y-2">
      {isPrimary && (
        <span className="inline-block px-2 py-1 text-xs bg-primary/10 text-primary rounded">
          Primary
        </span>
      )}

      <h3 className="font-semibold">
        {address.nickName || 
         `${address.firstName || ''} ${address.lastName || ''}`.trim() ||
         'Address'}
      </h3>

      {address.addressLine && address.addressLine.length > 0 && (
        <p className="text-sm text-muted-foreground">
          {address.addressLine.join(', ')}
        </p>
      )}

      <p className="text-sm text-muted-foreground">
        {[address.city, address.state, address.zipCode]
          .filter(Boolean)
          .join(', ')}
      </p>

      {address.country && (
        <p className="text-sm text-muted-foreground">{address.country}</p>
      )}

      {address.email1 && (
        <p className="text-sm text-muted-foreground">Email: {address.email1}</p>
      )}

      {address.phone1 && (
        <p className="text-sm text-muted-foreground">Phone: {address.phone1}</p>
      )}

      <div className="pt-2 flex gap-2">
        {!isPrimary && (
          <button
            onClick={onSetPrimary}
            className="text-sm text-primary hover:underline"
          >
            Set as Primary
          </button>
        )}
        <button
          onClick={onEdit}
          className="text-sm text-primary hover:underline"
        >
          Edit
        </button>
        <button
          onClick={onDelete}
          className="text-sm text-destructive hover:underline"
        >
          Delete
        </button>
      </div>
    </div>
  );
}
```

### Step 4: Create Address Form Component

```typescript
// Address form component for add/edit
function AddressForm({
  address,
  onSave,
  onCancel
}: {
  address?: Address;
  onSave: (data: Omit<Address, 'addressId'>) => void;
  onCancel: () => void;
}) {
  const [formData, setFormData] = useState({
    nickName: address?.nickName || '',
    firstName: address?.firstName || '',
    lastName: address?.lastName || '',
    email1: address?.email1 || '',
    phone1: address?.phone1 || '',
    addressLine: address?.addressLine?.[0] || '',
    addressLine2: address?.addressLine?.[1] || '',
    city: address?.city || '',
    state: address?.state || '',
    country: address?.country || 'US',
    zipCode: address?.zipCode || '',
    addressType: address?.addressType || 'Shipping',
    primary: address?.primary === 'true' ? 'true' : 'false'
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    
    const addressData: Omit<Address, 'addressId'> = {
      nickName: formData.nickName || undefined,
      firstName: formData.firstName || undefined,
      lastName: formData.lastName || undefined,
      email1: formData.email1 || '', // Empty string for optional fields
      phone1: formData.phone1 || '', // Empty string for optional fields
      addressLine: [formData.addressLine, formData.addressLine2].filter(Boolean),
      city: formData.city || undefined,
      state: formData.state || undefined,
      country: formData.country || undefined,
      zipCode: formData.zipCode || undefined,
      addressType: formData.addressType || undefined,
      primary: formData.primary
    };

    onSave(addressData);
  };

  return (
    <div className="bg-white border rounded-lg p-6 mb-6">
      <h2 className="text-xl font-semibold mb-4">
        {address ? 'Edit Address' : 'Add New Address'}
      </h2>

      <form onSubmit={handleSubmit} className="space-y-4">
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label className="block text-sm font-medium mb-1">
              Nickname <span className="text-destructive">*</span>
            </label>
            <input
              type="text"
              value={formData.nickName}
              onChange={(e) => setFormData({ ...formData, nickName: e.target.value })}
              placeholder="Home, Work, etc."
              required
              className="w-full px-3 py-2 border rounded-lg"
            />
            <p className="text-xs text-muted-foreground mt-1">
              Required for B2B address management (used for delete operations)
            </p>
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">Address Type</label>
            <select
              value={formData.addressType}
              onChange={(e) => setFormData({ ...formData, addressType: e.target.value })}
              className="w-full px-3 py-2 border rounded-lg"
            >
              <option value="Shipping">Shipping</option>
              <option value="Billing">Billing</option>
              <option value="Both">Both</option>
            </select>
          </div>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label className="block text-sm font-medium mb-1">First Name *</label>
            <input
              type="text"
              value={formData.firstName}
              onChange={(e) => setFormData({ ...formData, firstName: e.target.value })}
              required
              className="w-full px-3 py-2 border rounded-lg"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">Last Name *</label>
            <input
              type="text"
              value={formData.lastName}
              onChange={(e) => setFormData({ ...formData, lastName: e.target.value })}
              required
              className="w-full px-3 py-2 border rounded-lg"
            />
          </div>
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">Street Address *</label>
          <input
            type="text"
            value={formData.addressLine}
            onChange={(e) => setFormData({ ...formData, addressLine: e.target.value })}
            required
            className="w-full px-3 py-2 border rounded-lg"
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">Address Line 2 (Optional)</label>
          <input
            type="text"
            value={formData.addressLine2}
            onChange={(e) => setFormData({ ...formData, addressLine2: e.target.value })}
            className="w-full px-3 py-2 border rounded-lg"
          />
        </div>

        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div>
            <label className="block text-sm font-medium mb-1">City *</label>
            <input
              type="text"
              value={formData.city}
              onChange={(e) => setFormData({ ...formData, city: e.target.value })}
              required
              className="w-full px-3 py-2 border rounded-lg"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">State/Province *</label>
            <input
              type="text"
              value={formData.state}
              onChange={(e) => setFormData({ ...formData, state: e.target.value })}
              required
              className="w-full px-3 py-2 border rounded-lg"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">ZIP/Postal Code *</label>
            <input
              type="text"
              value={formData.zipCode}
              onChange={(e) => setFormData({ ...formData, zipCode: e.target.value })}
              required
              className="w-full px-3 py-2 border rounded-lg"
            />
          </div>
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">Country *</label>
          <input
            type="text"
            value={formData.country}
            onChange={(e) => setFormData({ ...formData, country: e.target.value })}
            required
            className="w-full px-3 py-2 border rounded-lg"
          />
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label className="block text-sm font-medium mb-1">Email</label>
            <input
              type="email"
              value={formData.email1}
              onChange={(e) => setFormData({ ...formData, email1: e.target.value })}
              className="w-full px-3 py-2 border rounded-lg"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">Phone</label>
            <input
              type="tel"
              value={formData.phone1}
              onChange={(e) => setFormData({ ...formData, phone1: e.target.value })}
              className="w-full px-3 py-2 border rounded-lg"
            />
          </div>
        </div>

        {!address && (
          <div>
            <label className="flex items-center gap-2">
              <input
                type="checkbox"
                checked={formData.primary === 'true'}
                onChange={(e) => setFormData({ 
                  ...formData, 
                  primary: e.target.checked ? 'true' : 'false' 
                })}
              />
              <span className="text-sm">Set as primary address</span>
            </label>
          </div>
        )}

        <div className="flex gap-2 pt-4">
          <button
            type="submit"
            className="px-4 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90"
          >
            {address ? 'Update Address' : 'Save Address'}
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
  );
}
```

## Integration Checklist

- ✅ **Address book page route** created with ProtectedRoute wrapper
- ✅ **Addresses fetched** from `getContacts()` or `getCurrentUser().contact` array
- ✅ **Add address** implemented using `addContact()` - POST `/person/@self/contact`
- ✅ **Delete address** implemented using `deleteContact(nickName)` - DELETE `/person/@self/contact/{nickName}`
- ✅ **Fallback delete** implemented using `updateUser()` when no nickname exists
- ✅ **Edit address** implemented by updating contact entry in user profile using `updateUser()`
- ✅ **Set primary address** implemented by updating `primary` field
- ✅ **Nickname required** for addresses (required for delete operations)
- ✅ **Loading states** handled during fetch and update operations
- ✅ **Error handling** with user feedback
- ✅ **Address list refresh** after add/edit/delete operations
- ✅ **Address form** with validation for required fields (including nickname)
- ✅ **Address cards** display all address information

## Common Issues & Solutions

**Issue**: Addresses not saving after add
**Solution**: Ensure you're using `addContact()` instead of `updateUser()` for B2B. Include empty strings for optional fields like `phone1: ""` and `email1: ""`.

**Issue**: Cannot delete address
**Solution**: The `deleteContact()` endpoint requires a `nickName`. Ensure all addresses have nicknames when adding them. If an address doesn't have a nickname, the code will fall back to `updateUser()`.

**Issue**: Delete fails with "nickname not found"
**Solution**: Find the address by `addressId` first to get its `nickName`, then use that for deletion. If no nickname exists, use the fallback `updateUser()` method.

**Issue**: Primary address not updating
**Solution**: When setting a new primary address, set all other addresses to `primary: 'false'` first, then set the selected one to `primary: 'true'`.

**Issue**: Address not saving when adding new address
**Solution**: ⚠️ **CRITICAL**: Do NOT include `addressId` when adding new addresses - the API generates it automatically. Only include `addressId` when editing existing addresses (preserve the existing value from the API response).

**Issue**: Address updates not reflecting immediately
**Solution**: Call `loadAddresses()` after every add/edit/delete operation to refresh the list from the server.

**Issue**: Contact array is undefined
**Solution**: Check that `getCurrentUser()` or `getContacts()` returns a valid user profile. Some users may not have a `contact` array initially - initialize it as an empty array if needed.

**Issue**: Cannot delete primary address
**Solution**: Before deleting a primary address, either set another address as primary first, or prevent deletion of the primary address with a user message.

## B2B vs B2C Address Book Differences

| Operation | B2C | B2B |
|-----------|-----|-----|
| **Add Address** | `updateUser()` with full contact array | `addContact()` - POST `/person/@self/contact` |
| **Delete Address** | `updateUser()` with filtered contact array | `deleteContact(nickName)` - DELETE `/person/@self/contact/{nickName}` |
| **Edit Address** | `updateUser()` with updated contact array | `updateUser()` with updated contact array (same) |
| **Get Addresses** | `getCurrentUser().contact` | `getContacts()` or `getCurrentUser().contact` |
| **Nickname** | Optional | **Required** (for delete operations) |

## TypeScript Interfaces

```typescript
interface Address {
  addressId: string;
  nickName?: string;  // Required for B2B delete operations
  firstName?: string;
  lastName?: string;
  email1?: string;
  phone1?: string;
  addressLine?: string[];
  city?: string;
  state?: string;
  country?: string;
  zipCode?: string;
  addressType?: string;  // 'Shipping', 'Billing', 'Both'
  primary?: string;      // 'true' or 'false'
}
```

## Next Steps

After implementing B2B address book:

1. **Add Address Validation**: Validate address format and required fields
2. **Add Country/State Dropdowns**: Use country/state APIs for better UX
3. **Add Address Autocomplete**: Integrate with address autocomplete services
4. **Add Bulk Operations**: Allow setting multiple addresses as primary (if supported)
5. **Enforce Nickname Requirement**: Make nickname field required in the form
