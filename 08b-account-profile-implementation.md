# Account & Profile Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - AuthContext created (see `docs/cookbooks/08-authentication-implementation.md`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Session persistence
> - Protected routes

## 👤 IMPLEMENT ACCOUNT & PROFILE PAGE

**User Command**: "implement account page" OR "add user profile page" OR "implement my account"

## Critical Requirements

- Create a protected AccountPage component that displays user profile information
- Fetch user data using `commerceClient.organizations.getCurrentUser()`
- Display user information: name, email, phone, addresses
- Support tabs/sections for: Profile, Orders, Wishlists, Addresses
- Handle loading and error states
- Update user information (if edit functionality is needed)

## Step-by-Step Implementation

### Step 1: Create Protected Account Page Route

```typescript
// In your router (e.g., App.tsx)
import { ProtectedRoute } from '@/components/ProtectedRoute';
import { AccountPage } from '@/pages/AccountPage';

<Route 
  path="/account" 
  element={
    <ProtectedRoute requireAuth={true}>
      <AccountPage />
    </ProtectedRoute>
  } 
/>
```

### Step 2: Create Account Page Component

```typescript
// src/pages/AccountPage.tsx
import { useEffect, useState } from 'react';
import { useAuth } from '@/contexts/AuthContext';
import { commerceClient } from '@/lib/commerce';

interface UserProfile {
  userId: string;
  logonId: string;
  firstName?: string;
  lastName?: string;
  email1?: string;
  phone1?: string;
  organizationId?: string;
  organizationName?: string;
  contact?: Array<{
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
  }>;
}

export function AccountPage() {
  const { userId, isLoggedIn } = useAuth();
  const [userProfile, setUserProfile] = useState<UserProfile | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [activeTab, setActiveTab] = useState<'profile' | 'orders' | 'wishlists' | 'addresses'>('profile');

  useEffect(() => {
    const loadUserProfile = async () => {
      if (!isLoggedIn || !userId) {
        setError('Please log in to view your account');
        setLoading(false);
        return;
      }

      try {
        setLoading(true);
        setError(null);
        
        // ✅ Fetch current user profile data
        const profile = await commerceClient.organizations.getCurrentUser({
          langId: '-1'
        });
        
        setUserProfile(profile);
      } catch (err) {
        console.error('Failed to load user profile:', err);
        setError('Failed to load profile information. Please try again.');
      } finally {
        setLoading(false);
      }
    };

    loadUserProfile();
  }, [isLoggedIn, userId]);

  if (loading) {
    return (
      <div className="container mx-auto py-8">
        <div className="text-center">Loading profile...</div>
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

  if (!userProfile) {
    return (
      <div className="container mx-auto py-8">
        <div>No profile data available</div>
      </div>
    );
  }

  return (
    <div className="container mx-auto py-8">
      <h1 className="text-3xl font-bold mb-6">My Account</h1>

      {/* Tab Navigation */}
      <div className="border-b mb-6">
        <nav className="flex gap-4">
          <button
            onClick={() => setActiveTab('profile')}
            className={`pb-3 px-4 border-b-2 transition-colors ${
              activeTab === 'profile'
                ? 'border-primary text-primary font-semibold'
                : 'border-transparent text-muted-foreground hover:text-foreground'
            }`}
          >
            Profile
          </button>
          <button
            onClick={() => setActiveTab('orders')}
            className={`pb-3 px-4 border-b-2 transition-colors ${
              activeTab === 'orders'
                ? 'border-primary text-primary font-semibold'
                : 'border-transparent text-muted-foreground hover:text-foreground'
            }`}
          >
            Orders
          </button>
          <button
            onClick={() => setActiveTab('wishlists')}
            className={`pb-3 px-4 border-b-2 transition-colors ${
              activeTab === 'wishlists'
                ? 'border-primary text-primary font-semibold'
                : 'border-transparent text-muted-foreground hover:text-foreground'
            }`}
          >
            Wishlists
          </button>
          <button
            onClick={() => setActiveTab('addresses')}
            className={`pb-3 px-4 border-b-2 transition-colors ${
              activeTab === 'addresses'
                ? 'border-primary text-primary font-semibold'
                : 'border-transparent text-muted-foreground hover:text-foreground'
            }`}
          >
            Addresses
          </button>
        </nav>
      </div>

      {/* Tab Content */}
      <div className="mt-6">
        {activeTab === 'profile' && <ProfileTab userProfile={userProfile} />}
        {activeTab === 'orders' && <OrdersTab />}
        {activeTab === 'wishlists' && <WishlistsTab />}
        {activeTab === 'addresses' && <AddressesTab userProfile={userProfile} />}
      </div>
    </div>
  );
}
```

### Step 3: Create Profile Tab Component

```typescript
// Profile tab showing user information
function ProfileTab({ userProfile }: { userProfile: UserProfile }) {
  const fullName = [userProfile.firstName, userProfile.lastName]
    .filter(Boolean)
    .join(' ') || 'Not provided';

  return (
    <div className="bg-white border rounded-lg p-6 space-y-6">
      <h2 className="text-2xl font-semibold mb-4">Profile Information</h2>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        {/* User ID */}
        <div>
          <label className="block text-sm font-medium text-muted-foreground mb-1">
            User ID
          </label>
          <p className="text-base">{userProfile.userId}</p>
        </div>

        {/* Logon ID (Email/Username) */}
        <div>
          <label className="block text-sm font-medium text-muted-foreground mb-1">
            Email / Username
          </label>
          <p className="text-base">{userProfile.logonId}</p>
        </div>

        {/* Full Name */}
        <div>
          <label className="block text-sm font-medium text-muted-foreground mb-1">
            Full Name
          </label>
          <p className="text-base">{fullName}</p>
        </div>

        {/* First Name */}
        {userProfile.firstName && (
          <div>
            <label className="block text-sm font-medium text-muted-foreground mb-1">
              First Name
            </label>
            <p className="text-base">{userProfile.firstName}</p>
          </div>
        )}

        {/* Last Name */}
        {userProfile.lastName && (
          <div>
            <label className="block text-sm font-medium text-muted-foreground mb-1">
              Last Name
            </label>
            <p className="text-base">{userProfile.lastName}</p>
          </div>
        )}

        {/* Email */}
        {userProfile.email1 && (
          <div>
            <label className="block text-sm font-medium text-muted-foreground mb-1">
              Email
            </label>
            <p className="text-base">{userProfile.email1}</p>
          </div>
        )}

        {/* Phone */}
        {userProfile.phone1 && (
          <div>
            <label className="block text-sm font-medium text-muted-foreground mb-1">
              Phone
            </label>
            <p className="text-base">{userProfile.phone1}</p>
          </div>
        )}

        {/* Organization (B2B) */}
        {userProfile.organizationName && (
          <div>
            <label className="block text-sm font-medium text-muted-foreground mb-1">
              Organization
            </label>
            <p className="text-base">{userProfile.organizationName}</p>
          </div>
        )}
      </div>

      {/* Edit Profile Button (Optional) */}
      <div className="pt-4 border-t">
        <button className="px-4 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90">
          Edit Profile
        </button>
      </div>
    </div>
  );
}
```

### Step 4: Create Addresses Tab Component

```typescript
// Addresses tab showing saved addresses from contact list
// Note: This shows READ-ONLY addresses. For full address management (add/edit/delete),
// see docs/cookbooks/08d-address-book-implementation.md

function AddressesTab({ userProfile }: { userProfile: UserProfile }) {
  const addresses = userProfile.contact || [];

  if (addresses.length === 0) {
    return (
      <div className="bg-white border rounded-lg p-6 text-center">
        <p className="text-muted-foreground mb-4">No saved addresses</p>
        <button className="px-4 py-2 bg-primary text-primary-foreground rounded-lg">
          Add Address
        </button>
      </div>
    );
  }

  return (
    <div className="space-y-4">
      <div className="flex justify-between items-center mb-4">
        <h2 className="text-2xl font-semibold">Saved Addresses</h2>
        <button className="px-4 py-2 bg-primary text-primary-foreground rounded-lg">
          Add New Address
        </button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        {addresses.map((address) => (
          <div
            key={address.addressId}
            className="bg-white border rounded-lg p-4 space-y-2"
          >
            {address.primary === 'true' && (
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
              <p className="text-sm text-muted-foreground">
                Email: {address.email1}
              </p>
            )}

            {address.phone1 && (
              <p className="text-sm text-muted-foreground">
                Phone: {address.phone1}
              </p>
            )}

            <div className="pt-2 flex gap-2">
              <button className="text-sm text-primary hover:underline">
                Edit
              </button>
              <button className="text-sm text-destructive hover:underline">
                Delete
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Step 5: Create Orders Tab Component

```typescript
// Orders tab - integrate with order history implementation
function OrdersTab() {
  // This should integrate with order history functionality
  // See docs/cookbooks/08c-order-history-implementation.md for complete implementation
  // The order history cookbook provides the 2-step pattern for fetching orders with item details
  
  // For a simple integration, you can import and use the OrderHistoryPage component:
  // import { OrderHistoryPage } from '@/pages/OrderHistoryPage';
  // return <OrderHistoryPage />;
  
  // Or implement inline using the patterns from the order history cookbook
  return (
    <div className="bg-white border rounded-lg p-6">
      <h2 className="text-2xl font-semibold mb-4">Order History</h2>
      <p className="text-muted-foreground mb-4">
        See <a href="08c-order-history-implementation.md" className="text-primary hover:underline">
          Order History Implementation Guide
        </a> for complete implementation with 2-step pattern.
      </p>
      {/* Implement order history here using patterns from order history cookbook */}
    </div>
  );
}
```

### Step 6: Create Wishlists Tab Component

```typescript
// Wishlists tab - see wishlists cookbook for implementation
function WishlistsTab() {
  // This should integrate with wishlists functionality
  // See docs/cookbooks/08e-wishlists-implementation.md for wishlist patterns
  return (
    <div className="bg-white border rounded-lg p-6">
      <h2 className="text-2xl font-semibold mb-4">My Wishlists</h2>
      <p className="text-muted-foreground">
        See wishlists cookbook for wishlist implementation.
      </p>
      {/* Implement wishlists here using patterns from wishlists cookbook */}
    </div>
  );
}
```

## Integration Checklist

- ✅ **Account page route** created with ProtectedRoute wrapper
- ✅ **User profile data** fetched using `getCurrentUser()`
- ✅ **Loading states** handled during data fetch
- ✅ **Error states** handled for API failures
- ✅ **Profile tab** displays user information (name, email, phone, organization)
- ✅ **Addresses tab** displays saved addresses from contact list
- ✅ **Orders tab** placeholder (integrate with order history)
- ✅ **Wishlists tab** placeholder (integrate with wishlists)
- ✅ **Tab navigation** implemented for switching between sections
- ✅ **Protected route** ensures only authenticated users can access

## Common Issues & Solutions

**Issue**: User profile returns empty or null
**Solution**: Ensure user is logged in and tokens are valid. Check that `getCurrentUser()` is called after authentication is complete.

**Issue**: Contact addresses not showing
**Solution**: Verify that `userProfile.contact` array exists and contains address objects. Some users may not have saved addresses.

**Issue**: Organization information missing
**Solution**: Organization data is only available for B2B users. Regular B2C users may not have `organizationName` or `organizationId`.

**Issue**: Page shows "Please log in" even when logged in
**Solution**: Check that AuthContext is properly initialized and `isLoggedIn` state is true. Verify tokens are restored from localStorage.

**Issue**: Profile data doesn't update after editing
**Solution**: After updating user profile, call `getCurrentUser()` again to refresh the displayed data.

## TypeScript Interfaces

```typescript
interface UserProfile {
  userId: string;
  logonId: string;
  firstName?: string;
  lastName?: string;
  email1?: string;
  phone1?: string;
  organizationId?: string;
  organizationName?: string;
  contact?: Array<{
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
  }>;
  roles?: Array<{
    roleId: string;
    name: string;
    displayName?: string;
  }>;
  [key: string]: any;
}
```

## Next Steps

After implementing the account page:

1. **Integrate Order History**: See `docs/cookbooks/08c-order-history-implementation.md` for order history implementation with 2-step pattern
2. **Integrate Address Management**: See `docs/cookbooks/08d-address-book-implementation.md` for add/edit/delete address functionality
3. **Integrate Wishlists**: See `docs/cookbooks/08e-wishlists-implementation.md` for wishlist display
4. **Add Edit Profile**: Implement user profile update functionality using `updateUser()` API (if needed)
