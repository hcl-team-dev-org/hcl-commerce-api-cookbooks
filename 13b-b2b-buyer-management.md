# B2B Buyer/User Management Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Authentication and session persistence implemented (`docs/cookbooks/08-authentication-implementation.md`)
> - B2B Organizations implementation completed (`docs/cookbooks/13-b2b-organizations-implementation.md`)
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Token handling (`WCToken` / `WCTrustedToken`)
> - Protected routes & role‑based access
> - Contract‑aware pricing and inventory

## 👥 IMPLEMENT B2B BUYER/USER MANAGEMENT

**User Command**:  
- "implement buyer management for org admins"  
- "add user management console"  
- "let org admins edit buyer accounts"

### What You'll Build

- **Buyer Management Console** for Org Admins / CSRs to:
  - List all users/buyers in their organization
  - View detailed user information
  - Edit user account details (name, email, phone, etc.)
  - Manage user roles and permissions
  - View user status and account information

---

## 🔑 Critical Concepts (B2B User Management)

- **Organization Context**
  - Users belong to organizations - filter users by `parentOrgId` or `organizationId`
  - Org admins can only manage users in organizations they administer
- **User Queries**
  - `usersICanAdmin` - Users the admin can manage in their organization(s)
  - `registeredUsersICanManage` - Registered users the admin can manage
- **Admin Permissions**
  - Admin user updates require appropriate roles (CSR, Site Administrator, or Organization Administrator)
  - Use `updateUserById()` for admin updates (not `updateUser()` which is for `@self`)
- **Role Management**
  - User roles are displayed using role definitions from login response (stored in AuthContext)
  - See `docs/cookbooks/13-b2b-organizations-implementation.md` "Role ID to Display Name Reference" section

---

## Step 1: List Users in an Organization

Use the Organizations API to find users in the selected organization. For buyer 
management views that display roles, use `HCL_User_List_For_Admin` profile to 
get roles included in the response.

```typescript
// src/components/buyer/UserList.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';
import { getRoleDisplayName } from '@/utils/roleHelpers';

interface BuyerUser {
  userId: string;
  logonId: string;
  firstName?: string;
  lastName?: string;
  email1?: string;
  phone1?: string;
  state?: string | number;
  organizationId?: string;
  organizationName?: string;
  roleIds?: string[];
}

interface UserListProps {
  organizationId: string;
  onUserSelect?: (user: BuyerUser) => void;
}

export function UserList({ organizationId, onUserSelect }: UserListProps) {
  const { userRoles } = useAuth(); // For role display names
  const [users, setUsers] = useState<BuyerUser[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [pagination, setPagination] = useState({
    startIndex: 0,
    maxResults: 50,
    total: 0,
  });

  useEffect(() => {
    const loadUsers = async () => {
      try {
        setLoading(true);
        setError(null);

        // Use HCL_User_List_For_Admin to get users with roles included
        const response = await commerceClient.organizations.getUsers({
          q: 'usersICanAdmin',
          profileName: 'HCL_User_List_For_Admin',
          orderByFieldName: 'logonId', // Sort by logon ID
          startIndex: pagination.startIndex,
          maxResults: pagination.maxResults,
        });

        // Extract users from userDataBeans array
        // userRoles array is included in the response
        const userList: BuyerUser[] = (response.userDataBeans || []).map((user: any) => {
          // Extract roleIds from userRoles array
          const roleIds: string[] = (user.userRoles || []).map((role: any) => 
            String(role.roleId)
          );
          
          return {
            userId: String(user.userId),
            logonId: user.logonId || user.displayName,
            firstName: user.firstName,
            lastName: user.lastName,
            email1: user.email1,
            phone1: user.phone1,
            state: user.state, // Can be string "1" or number 1
            organizationId: user.parentMemberId 
              ? String(user.parentMemberId) 
              : undefined,
            organizationName: user.organizationName,
            roleIds, // Already extracted from response
          };
        });

        setUsers(userList);
        setPagination((prev) => ({
          ...prev,
          total: response.recordSetTotal || 0,
        }));
      } catch (err) {
        console.error('Failed to load users', err);
        setError('Unable to load users for this organization.');
      } finally {
        setLoading(false);
      }
    };

    loadUsers();
  }, [organizationId, pagination.startIndex, pagination.maxResults]);

  if (loading) {
    return <div className="text-sm text-muted-foreground">Loading users…</div>;
  }

  if (error) {
    return <div className="text-destructive text-sm">{error}</div>;
  }

  if (!users.length) {
    return (
      <div className="text-sm text-muted-foreground">
        No users found for this organization.
      </div>
    );
  }

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <div className="flex items-center justify-between mb-4">
        <h2 className="text-2xl font-semibold">Users in Organization</h2>
        <div className="text-sm text-muted-foreground">
          {pagination.total} total users
        </div>
      </div>

      <div className="overflow-x-auto">
        <table className="min-w-full text-sm">
          <thead>
            <tr className="border-b text-left text-muted-foreground">
              <th className="py-2 pr-4">Logon ID</th>
              <th className="py-2 pr-4">Name</th>
              <th className="py-2 pr-4">Email</th>
              <th className="py-2 pr-4">Phone</th>
              <th className="py-2 pr-4">Status</th>
              <th className="py-2 pr-4">Actions</th>
            </tr>
          </thead>
          <tbody>
            {users.map((user) => (
              <tr
                key={user.userId}
                className="border-b last:border-b-0 hover:bg-muted/50 cursor-pointer"
                onClick={() => onUserSelect?.(user)}
              >
                <td className="py-2 pr-4 font-mono text-xs">{user.logonId}</td>
                <td className="py-2 pr-4">
                  {[user.firstName, user.lastName].filter(Boolean).join(' ') || '—'}
                </td>
                <td className="py-2 pr-4">{user.email1 || '—'}</td>
                <td className="py-2 pr-4">{user.phone1 || '—'}</td>
                <td className="py-2 pr-4">
                  {user.state === '1' ? (
                    <span className="px-2 py-1 text-xs rounded-full bg-emerald-50 text-emerald-700">
                      Active
                    </span>
                  ) : (
                    <span className="px-2 py-1 text-xs rounded-full bg-muted text-muted-foreground">
                      Inactive
                    </span>
                  )}
                </td>
                <td className="py-2 pr-4">
                  <button
                    onClick={(e) => {
                      e.stopPropagation();
                      onUserSelect?.(user);
                    }}
                    className="text-primary hover:underline text-sm"
                  >
                    View/Edit
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {/* Pagination */}
      {pagination.total > pagination.maxResults && (
        <div className="flex items-center justify-between mt-4 pt-4 border-t">
          <button
            onClick={() =>
              setPagination((prev) => ({
                ...prev,
                startIndex: Math.max(0, prev.startIndex - prev.maxResults),
              }))
            }
            disabled={pagination.startIndex === 0}
            className="px-4 py-2 text-sm rounded-md border hover:bg-muted disabled:opacity-50 disabled:cursor-not-allowed"
          >
            Previous
          </button>
          <div className="text-sm text-muted-foreground">
            Showing {pagination.startIndex + 1}-
            {Math.min(pagination.startIndex + pagination.maxResults, pagination.total)} of{' '}
            {pagination.total}
          </div>
          <button
            onClick={() =>
              setPagination((prev) => ({
                ...prev,
                startIndex: prev.startIndex + prev.maxResults,
              }))
            }
            disabled={pagination.startIndex + pagination.maxResults >= pagination.total}
            className="px-4 py-2 text-sm rounded-md border hover:bg-muted disabled:opacity-50 disabled:cursor-not-allowed"
          >
            Next
          </button>
        </div>
      )}
    </div>
  );
}
```

**Response Structure (HCL_User_List_For_Admin):**
```json
{
  "recordSetCount": 1,
  "pageNumber": 1,
  "pageSize": "50",
  "recordSetTotal": 25,
  "recordSetCompleteIndicator": true,
  "userDataBeans": [
    {
      "userId": "33",
      "logonId": "rossidemo",
      "firstName": "Rossi",
      "lastName": "Demo",
      "email1": "rossi@example.com",
      "phone1": "555-0123",
      "state": 1,
      "parentMemberId": "7333333333333342335",
      "userRoles": [
        {
          "roleId": "-29",
          "orgId": "-41001"
        },
        {
          "roleId": "-21",
          "orgId": "7333333333333342335"
        }
      ]
    }
  ]
}
```

**Key Differences from IBM_User_List_Summary:**
- ✅ Includes `userRoles` array with `{ roleId, orgId }` structure
- ✅ Uses `parentMemberId` instead of `businessProfile.organizationId`
- ✅ Includes additional fields: `distinguishedName`, `registerType`, `profileType`, etc.
- ✅ Supports `orderByFieldName` parameter for sorting

---

## Step 2: View User Details

Load detailed user information using `getUserById()`.

```typescript
// src/components/buyer/UserDetails.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import type { User } from '@hcl-commerce/api';

interface UserDetailsProps {
  userId: string;
  onEdit?: () => void;
}

export function UserDetails({ userId, onEdit }: UserDetailsProps) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadUserDetails = async () => {
      try {
        setLoading(true);
        setError(null);

        // Get detailed user information
        // Use IBM_User_Display_Details profile for comprehensive data
        const userData = await commerceClient.organizations.getUserById(
          userId,
          'IBM_User_Display_Details'
        );

        setUser(userData);
      } catch (err) {
        console.error('Failed to load user details', err);
        setError('Unable to load user details. Please try again.');
      } finally {
        setLoading(false);
      }
    };

    loadUserDetails();
  }, [userId]);

  if (loading) {
    return <div className="text-sm text-muted-foreground">Loading user details…</div>;
  }

  if (error) {
    return <div className="text-destructive text-sm">{error}</div>;
  }

  if (!user) {
    return <div className="text-sm text-muted-foreground">User not found.</div>;
  }

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <div className="flex items-center justify-between mb-4">
        <h2 className="text-2xl font-semibold">User Details</h2>
        {onEdit && (
          <button
            onClick={onEdit}
            className="px-4 py-2 text-sm rounded-md bg-primary text-primary-foreground hover:bg-primary/90"
          >
            Edit User
          </button>
        )}
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div>
          <h3 className="text-sm font-semibold text-muted-foreground mb-2">
            Account Information
          </h3>
          <dl className="space-y-2 text-sm">
            <div>
              <dt className="font-medium">User ID</dt>
              <dd className="text-muted-foreground font-mono text-xs">{user.userId}</dd>
            </div>
            <div>
              <dt className="font-medium">Logon ID</dt>
              <dd className="text-muted-foreground">{user.logonId}</dd>
            </div>
            <div>
              <dt className="font-medium">Status</dt>
              <dd className="text-muted-foreground">
                {user.state === '1' ? (
                  <span className="px-2 py-1 text-xs rounded-full bg-emerald-50 text-emerald-700">
                    Active
                  </span>
                ) : (
                  <span className="px-2 py-1 text-xs rounded-full bg-muted text-muted-foreground">
                    Inactive
                  </span>
                )}
              </dd>
            </div>
            {user.organizationId && (
              <div>
                <dt className="font-medium">Organization ID</dt>
                <dd className="text-muted-foreground font-mono text-xs">
                  {user.organizationId}
                </dd>
              </div>
            )}
            {user.organizationName && (
              <div>
                <dt className="font-medium">Organization</dt>
                <dd className="text-muted-foreground">{user.organizationName}</dd>
              </div>
            )}
          </dl>
        </div>

        <div>
          <h3 className="text-sm font-semibold text-muted-foreground mb-2">
            Contact Information
          </h3>
          <dl className="space-y-2 text-sm">
            <div>
              <dt className="font-medium">First Name</dt>
              <dd className="text-muted-foreground">{user.firstName || '—'}</dd>
            </div>
            <div>
              <dt className="font-medium">Last Name</dt>
              <dd className="text-muted-foreground">{user.lastName || '—'}</dd>
            </div>
            <div>
              <dt className="font-medium">Email</dt>
              <dd className="text-muted-foreground">{user.email1 || '—'}</dd>
            </div>
            <div>
              <dt className="font-medium">Phone</dt>
              <dd className="text-muted-foreground">{user.phone1 || '—'}</dd>
            </div>
            {user.preferredCurrency && (
              <div>
                <dt className="font-medium">Preferred Currency</dt>
                <dd className="text-muted-foreground">{user.preferredCurrency}</dd>
              </div>
            )}
            {user.preferredLanguage && (
              <div>
                <dt className="font-medium">Preferred Language</dt>
                <dd className="text-muted-foreground">{user.preferredLanguage}</dd>
              </div>
            )}
          </dl>
        </div>

        {user.roles && user.roles.length > 0 && (
          <div className="md:col-span-2">
            <h3 className="text-sm font-semibold text-muted-foreground mb-2">Assigned Roles</h3>
            <div className="flex flex-wrap gap-2">
              {user.roles.map((role: any) => (
                <span
                  key={role.roleId}
                  className="px-2 py-1 text-xs rounded-full bg-muted text-muted-foreground"
                >
                  Role {role.roleId}
                </span>
              ))}
            </div>
            <p className="text-xs text-muted-foreground mt-2">
              Use role helper function to display role names (see role management section)
            </p>
          </div>
        )}
      </div>
    </div>
  );
}
```

---

## Step 3: Edit User Details

Create an edit form that allows updating user account information. Use `updateUserById()` for admin updates.

```typescript
// src/components/buyer/EditUserForm.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import type { User } from '@hcl-commerce/api';

interface EditUserFormProps {
  userId: string;
  onCancel: () => void;
  onSuccess: () => void;
}

interface UserFormData {
  firstName: string;
  lastName: string;
  email1: string;
  phone1?: string;
  preferredCurrency?: string;
  preferredLanguage?: string;
  userStatus?: string;
}

export function EditUserForm({ userId, onCancel, onSuccess }: EditUserFormProps) {
  const [formData, setFormData] = useState<UserFormData>({
    firstName: '',
    lastName: '',
    email1: '',
    phone1: '',
    preferredCurrency: '',
    preferredLanguage: '',
    userStatus: '1',
  });
  const [loading, setLoading] = useState(true);
  const [saving, setSaving] = useState(false);
  const [error, setError] = useState<string | null>(null);

  // Load existing user data
  useEffect(() => {
    const loadUserData = async () => {
      try {
        setLoading(true);
        const user = await commerceClient.organizations.getUserById(
          userId,
          'IBM_User_Display_Details'
        );

        setFormData({
          firstName: user.firstName || '',
          lastName: user.lastName || '',
          email1: user.email1 || '',
          phone1: user.phone1 || '',
          preferredCurrency: user.preferredCurrency || '',
          preferredLanguage: user.preferredLanguage || '',
          userStatus: user.state || '1',
        });
      } catch (err) {
        console.error('Failed to load user data', err);
        setError('Unable to load user data. Please try again.');
      } finally {
        setLoading(false);
      }
    };

    loadUserData();
  }, [userId]);

  const handleSubmit = async (event: React.FormEvent) => {
    event.preventDefault();
    setSaving(true);
    setError(null);

    try {
      // Use updateUserById() for admin updates (not updateUser() which is for @self)
      // UpdateUserRequest type includes: firstName, lastName, email1, phone1, 
      // preferredCurrency, preferredLanguage, userStatus
      const updateRequest = {
        firstName: formData.firstName,
        lastName: formData.lastName,
        email1: formData.email1,
        phone1: formData.phone1 || '',
        preferredCurrency: formData.preferredCurrency || '',
        preferredLanguage: formData.preferredLanguage || '',
        userStatus: formData.userStatus || '1', // "1" = Active, "0" = Inactive
      };

      await commerceClient.organizations.updateUserById(userId, updateRequest);

      onSuccess();
    } catch (err) {
      console.error('Failed to update user', err);
      setError('Unable to update user. Please check your input and try again.');
    } finally {
      setSaving(false);
    }
  };

  if (loading) {
    return <div className="text-sm text-muted-foreground">Loading user data…</div>;
  }

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <h2 className="text-2xl font-semibold mb-6">Edit User</h2>

      {error && (
        <div className="mb-4 rounded-md bg-destructive/10 text-destructive px-4 py-3 text-sm">
          {error}
        </div>
      )}

      <form onSubmit={handleSubmit} className="space-y-6">
        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label className="block text-sm font-medium mb-1">
              First Name <span className="text-destructive">*</span>
            </label>
            <input
              type="text"
              required
              className="w-full border rounded-md px-3 py-2"
              value={formData.firstName}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, firstName: e.target.value }))
              }
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">
              Last Name <span className="text-destructive">*</span>
            </label>
            <input
              type="text"
              required
              className="w-full border rounded-md px-3 py-2"
              value={formData.lastName}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, lastName: e.target.value }))
              }
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">
              Email <span className="text-destructive">*</span>
            </label>
            <input
              type="email"
              required
              className="w-full border rounded-md px-3 py-2"
              value={formData.email1}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, email1: e.target.value }))
              }
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">Phone</label>
            <input
              type="tel"
              className="w-full border rounded-md px-3 py-2"
              value={formData.phone1}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, phone1: e.target.value }))
              }
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">Preferred Currency</label>
            <input
              type="text"
              className="w-full border rounded-md px-3 py-2"
              value={formData.preferredCurrency}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, preferredCurrency: e.target.value }))
              }
              placeholder="USD"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">Preferred Language</label>
            <input
              type="text"
              className="w-full border rounded-md px-3 py-2"
              value={formData.preferredLanguage}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, preferredLanguage: e.target.value }))
              }
              placeholder="en_US"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">Account Status</label>
            <select
              className="w-full border rounded-md px-3 py-2"
              value={formData.userStatus}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, userStatus: e.target.value }))
              }
            >
              <option value="1">Active</option>
              <option value="0">Inactive</option>
            </select>
          </div>
        </div>

        <div className="flex items-center justify-end gap-4 pt-6 border-t">
          <button
            type="button"
            onClick={onCancel}
            className="px-4 py-2 text-sm rounded-md border hover:bg-muted"
            disabled={saving}
          >
            Cancel
          </button>
          <button
            type="submit"
            disabled={saving}
            className="px-4 py-2 text-sm rounded-md bg-primary text-primary-foreground hover:bg-primary/90 disabled:opacity-60"
          >
            {saving ? 'Saving…' : 'Save Changes'}
          </button>
        </div>
      </form>
    </div>
  );
}
```

> **Important Notes:**
> - Use `updateUserById()` for admin updates (not `updateUser()` which is for `@self`)
> - The `updateUserById()` method requires appropriate admin roles (CSR, Site Administrator, or Organization Administrator)
> - Permission checks are enforced by the backend
> - User status values: `"1"` = Active, `"0"` = Inactive

---

## Step 4: Manage User Roles

Manage user roles using the SDK methods for assigning/unassigning roles and fetching available roles.

### Get Available Roles for Organization

Use `getAvailableRoles()` to fetch roles that can be assigned in an organization. This uses the `IBM_Roles_To_Assign_Details` profile which returns `roleDataBeans` array.

```typescript
// Get available roles for an organization
const availableRoles = await commerceClient.organizations.getAvailableRoles(organizationId, {
  langId: '-1',
});

// availableRoles.roleDataBeans contains array of AvailableRole objects
// Each role has: roleId, name, displayName, description
const roles = availableRoles.roleDataBeans || [];
```

**Response Structure:**
```json
{
  "roleDataBeans": [
    {
      "displayName": "Organization Participant",
      "roleId": "-31",
      "name": "Organization Participant",
      "description": null
    },
    {
      "displayName": "Buyer (buy-side)",
      "roleId": "-24",
      "name": "Buyer (buy-side)",
      "description": null
    }
  ]
}
```

**⚠️ CRITICAL**: This endpoint uses `roleDataBeans` array (not `memberGroup` like other organization queries).

### Get Current User Roles with Organization Context

Use `getUserRoles()` to get roles assigned to a user, grouped by organization. This uses the `IBM_Roles_Of_User_In_Orgs_I_Can_Admin` profile which returns `orgIdRoleDataBeans` object.

```typescript
// Get user roles grouped by organization
const userRoles = await commerceClient.organizations.getUserRoles(userId, {
  langId: '-1',
});

// userRoles.orgIdRoleDataBeans is an object where:
// - Keys are organization IDs (strings)
// - Values are arrays of role objects
const orgRoles = userRoles.orgIdRoleDataBeans || {};

// Access roles for a specific organization
const rolesForOrg = orgRoles[organizationId] || [];
```

**Response Structure:**
```json
{
  "orgIdRoleDataBeans": {
    "7333333333333342335": [
      {
        "displayName": "Organization Participant",
        "roleId": "-31",
        "name": "Organization Participant",
        "description": null
      }
    ],
    "7333333333333342336": [
      {
        "displayName": "Buyer Administrator",
        "roleId": "-21",
        "name": "Buyer Administrator",
        "description": null
      }
    ]
  }
}
```

### Assign Role to User

Use `assignRoleToUser()` to assign a role to a user in a specific organization.

```typescript
// Assign a role to a user
await commerceClient.organizations.assignRoleToUser(userId, {
  orgEntityId1: organizationId,
  roleId1: roleId, // e.g., '-24' for Buyer (buy-side)
});

// Response: { viewTaskName: "RedirectView" }
```

**⚠️ CRITICAL**: Role assignment/unassignment uses the **person endpoint**, not the organization endpoint.

### Unassign Role from User

Use `unassignRoleFromUser()` to remove a role from a user in a specific organization.

```typescript
// Unassign a role from a user
await commerceClient.organizations.unassignRoleFromUser(userId, {
  orgEntityId1: organizationId,
  roleId1: roleId, // e.g., '-24' for Buyer (buy-side)
});

// Response: { viewTaskName: "RedirectView" }
```

### Complete Role Management Example

```typescript
// src/components/buyer/UserRoleManagement.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';

interface UserRoleManagementProps {
  userId: string;
  organizationId: string;
}

export function UserRoleManagement({ userId, organizationId }: UserRoleManagementProps) {
  const { userRoles: roleDefinitions } = useAuth(); // For role display names
  const [availableRoles, setAvailableRoles] = useState<any[]>([]);
  const [assignedRoleIds, setAssignedRoleIds] = useState<string[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    const loadRoles = async () => {
      try {
        setLoading(true);

        // 1. Get available roles for this organization
        const available = await commerceClient.organizations.getAvailableRoles(organizationId, {
          langId: '-1',
        });
        setAvailableRoles(available.roleDataBeans || []);

        // 2. Get currently assigned roles for this user
        const userRoles = await commerceClient.organizations.getUserRoles(userId, {
          langId: '-1',
        });
        
        // Extract role IDs for this organization
        const orgRoles = userRoles.orgIdRoleDataBeans?.[organizationId] || [];
        const roleIds = orgRoles.map((role: any) => String(role.roleId));
        setAssignedRoleIds(roleIds);
      } catch (err) {
        console.error('Failed to load roles', err);
      } finally {
        setLoading(false);
      }
    };

    loadRoles();
  }, [userId, organizationId]);

  const handleToggleRole = async (roleId: string, isAssigned: boolean) => {
    try {
      if (isAssigned) {
        // Unassign role
        await commerceClient.organizations.unassignRoleFromUser(userId, {
          orgEntityId1: organizationId,
          roleId1: roleId,
        });
        setAssignedRoleIds((prev) => prev.filter((id) => id !== roleId));
      } else {
        // Assign role
        await commerceClient.organizations.assignRoleToUser(userId, {
          orgEntityId1: organizationId,
          roleId1: roleId,
        });
        setAssignedRoleIds((prev) => [...prev, roleId]);
      }
    } catch (err) {
      console.error('Failed to update role', err);
    }
  };

  // Helper to get role display name
  const getRoleDisplayName = (roleId: string): string => {
    const role = roleDefinitions?.find((r) => r.roleId === roleId);
    return role?.displayName || role?.name || roleId;
  };

  if (loading) {
    return <div>Loading roles…</div>;
  }

  return (
    <div className="space-y-4">
      <h3 className="text-lg font-semibold">Manage Roles</h3>
      
      {/* Show assigned roles */}
      <div className="flex flex-wrap gap-2">
        {assignedRoleIds.map((roleId) => (
          <button
            key={roleId}
            onClick={() => handleToggleRole(roleId, true)}
            className="px-3 py-1 text-sm rounded-full bg-primary text-primary-foreground hover:bg-primary/90"
          >
            {getRoleDisplayName(roleId)} ×
          </button>
        ))}
      </div>

      {/* Show available roles to assign */}
      <div className="flex flex-wrap gap-2">
        {availableRoles
          .filter((role) => !assignedRoleIds.includes(String(role.roleId)))
          .map((role) => (
            <button
              key={role.roleId}
              onClick={() => handleToggleRole(String(role.roleId), false)}
              className="px-3 py-1 text-sm rounded-full border hover:bg-muted"
            >
              + {role.name || role.displayName}
            </button>
          ))}
      </div>
    </div>
  );
}
```

> **Important Notes:**
> - Role assignment/unassignment uses the **person endpoint** (`/person/{userId}?action=assignRole|unassignRole`)
> - Available roles API uses `roleDataBeans` array (not `memberGroup` like other queries)
> - User roles API returns `orgIdRoleDataBeans` object with organization IDs as keys
> - Use role definitions from AuthContext for consistent role display names
> - See `docs/cookbooks/13-b2b-organizations-implementation.md` Step 5 for additional role management patterns

---

## Step 5: Create New Buyer (Admin)

Create a new buyer account from the admin dashboard. This flow uses `registerUserAsAdmin()` which includes address information and organization assignment.

### Complete Buyer Creation Flow

```typescript
// src/components/buyer/CreateBuyerForm.tsx
import { useState, useEffect } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';

interface CreateBuyerFormProps {
  organizationId: string;
  onCancel: () => void;
  onSuccess: (userId: string) => void;
}

interface BuyerFormData {
  // Account Information
  logonId: string;
  logonPassword: string;
  logonPasswordVerify: string;
  email1: string;
  
  // Personal Information
  firstName: string;
  lastName: string;
  phone1?: string;
  
  // Address Information
  address1: string;
  address2?: string;
  city: string;
  state: string;
  zipCode: string;
  country: string;
  
  // Preferences
  preferredCurrency?: string;
  preferredLanguage?: string;
  
  // Roles to assign
  roleIds: string[];
}

export function CreateBuyerForm({ organizationId, onCancel, onSuccess }: CreateBuyerFormProps) {
  const { userRoles: roleDefinitions } = useAuth();
  const [formData, setFormData] = useState<BuyerFormData>({
    logonId: '',
    logonPassword: '',
    logonPasswordVerify: '',
    email1: '',
    firstName: '',
    lastName: '',
    phone1: '',
    address1: '',
    address2: '',
    city: '',
    state: '',
    zipCode: '',
    country: 'United States',
    preferredCurrency: 'USD',
    preferredLanguage: '-1',
    roleIds: [],
  });
  const [availableRoles, setAvailableRoles] = useState<any[]>([]);
  const [loading, setLoading] = useState(false);
  const [creating, setCreating] = useState(false);
  const [error, setError] = useState<string | null>(null);

  // Load available roles for the organization
  useEffect(() => {
    const loadRoles = async () => {
      try {
        const roles = await commerceClient.organizations.getAvailableRoles(organizationId, {
          langId: '-1',
        });
        setAvailableRoles(roles.roleDataBeans || []);
      } catch (err) {
        console.error('Failed to load available roles', err);
      }
    };
    loadRoles();
  }, [organizationId]);

  const handleSubmit = async (event: React.FormEvent) => {
    event.preventDefault();
    setCreating(true);
    setError(null);

    try {
      // Step 1: Register the user as admin
      const registrationResponse = await commerceClient.organizations.registerUserAsAdmin({
        logonId: formData.logonId,
        logonPassword: formData.logonPassword,
        logonPasswordVerify: formData.logonPasswordVerify,
        firstName: formData.firstName,
        lastName: formData.lastName,
        email1: formData.email1,
        phone1: formData.phone1 || '',
        parentMemberId: organizationId,
        preferredCurrency: formData.preferredCurrency || 'USD',
        preferredLanguage: formData.preferredLanguage || '-1',
        address1: formData.address1,
        address2: formData.address2 || '',
        city: formData.city,
        state: formData.state,
        zipCode: formData.zipCode,
        country: formData.country,
        challengeQuestion: '-', // Admin-created users typically use "-"
        challengeAnswer: '-',
      });

      // Step 2: Assign roles to the newly created user
      if (formData.roleIds.length > 0) {
        // Assign multiple roles (up to 2 in a single call)
        const roleAssignments = formData.roleIds.slice(0, 2).map((roleId, index) => ({
          [`orgEntityId${index + 1}`]: organizationId,
          [`roleId${index + 1}`]: roleId,
        }));

        const assignRequest = roleAssignments.reduce((acc, assignment, index) => {
          return {
            ...acc,
            [`orgEntityId${index + 1}`]: assignment[`orgEntityId${index + 1}`],
            [`roleId${index + 1}`]: assignment[`roleId${index + 1}`],
          };
        }, {} as any);

        await commerceClient.organizations.assignRoleToUser(
          registrationResponse.userId,
          assignRequest
        );

        // Assign remaining roles if more than 2
        for (let i = 2; i < formData.roleIds.length; i++) {
          await commerceClient.organizations.assignRoleToUser(registrationResponse.userId, {
            orgEntityId1: organizationId,
            roleId1: formData.roleIds[i],
          });
        }
      }

      onSuccess(registrationResponse.userId);
    } catch (err: any) {
      console.error('Failed to create buyer', err);
      setError(
        err.message || 'Unable to create buyer. Please check your input and try again.'
      );
    } finally {
      setCreating(false);
    }
  };

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <h2 className="text-2xl font-semibold mb-6">Create New Buyer</h2>

      {error && (
        <div className="mb-4 rounded-md bg-destructive/10 text-destructive px-4 py-3 text-sm">
          {error}
        </div>
      )}

      <form onSubmit={handleSubmit} className="space-y-6">
        {/* Account Information */}
        <div>
          <h3 className="text-lg font-semibold mb-4">Account Information</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label className="block text-sm font-medium mb-1">
                Logon ID <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.logonId}
                onChange={(e) => setFormData((prev) => ({ ...prev, logonId: e.target.value }))}
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                Email <span className="text-destructive">*</span>
              </label>
              <input
                type="email"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.email1}
                onChange={(e) => setFormData((prev) => ({ ...prev, email1: e.target.value }))}
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                Password <span className="text-destructive">*</span>
              </label>
              <input
                type="password"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.logonPassword}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, logonPassword: e.target.value }))
                }
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                Verify Password <span className="text-destructive">*</span>
              </label>
              <input
                type="password"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.logonPasswordVerify}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, logonPasswordVerify: e.target.value }))
                }
              />
            </div>
          </div>
        </div>

        {/* Personal Information */}
        <div>
          <h3 className="text-lg font-semibold mb-4">Personal Information</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label className="block text-sm font-medium mb-1">
                First Name <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.firstName}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, firstName: e.target.value }))
                }
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                Last Name <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.lastName}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, lastName: e.target.value }))
                }
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">Phone</label>
              <input
                type="tel"
                className="w-full border rounded-md px-3 py-2"
                value={formData.phone1}
                onChange={(e) => setFormData((prev) => ({ ...prev, phone1: e.target.value }))}
              />
            </div>
          </div>
        </div>

        {/* Address Information */}
        <div>
          <h3 className="text-lg font-semibold mb-4">Address Information</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div className="md:col-span-2">
              <label className="block text-sm font-medium mb-1">
                Address Line 1 <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.address1}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, address1: e.target.value }))
                }
              />
            </div>
            <div className="md:col-span-2">
              <label className="block text-sm font-medium mb-1">Address Line 2</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.address2}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, address2: e.target.value }))
                }
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                City <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.city}
                onChange={(e) => setFormData((prev) => ({ ...prev, city: e.target.value }))}
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                State/Province <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.state}
                onChange={(e) => setFormData((prev) => ({ ...prev, state: e.target.value }))}
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                ZIP/Postal Code <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.zipCode}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, zipCode: e.target.value }))
                }
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">
                Country <span className="text-destructive">*</span>
              </label>
              <input
                type="text"
                required
                className="w-full border rounded-md px-3 py-2"
                value={formData.country}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, country: e.target.value }))
                }
              />
            </div>
          </div>
        </div>

        {/* Preferences */}
        <div>
          <h3 className="text-lg font-semibold mb-4">Preferences</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label className="block text-sm font-medium mb-1">Preferred Currency</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.preferredCurrency}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, preferredCurrency: e.target.value }))
                }
                placeholder="USD"
              />
            </div>
            <div>
              <label className="block text-sm font-medium mb-1">Preferred Language</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.preferredLanguage}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, preferredLanguage: e.target.value }))
                }
                placeholder="-1"
              />
            </div>
          </div>
        </div>

        {/* Role Assignment */}
        <div>
          <h3 className="text-lg font-semibold mb-4">Assign Roles</h3>
          <div className="space-y-2">
            {availableRoles.map((role) => (
              <label key={role.roleId} className="flex items-center space-x-2">
                <input
                  type="checkbox"
                  checked={formData.roleIds.includes(String(role.roleId))}
                  onChange={(e) => {
                    if (e.target.checked) {
                      setFormData((prev) => ({
                        ...prev,
                        roleIds: [...prev.roleIds, String(role.roleId)],
                      }));
                    } else {
                      setFormData((prev) => ({
                        ...prev,
                        roleIds: prev.roleIds.filter((id) => id !== String(role.roleId)),
                      }));
                    }
                  }}
                  className="rounded"
                />
                <span className="text-sm">{role.name || role.displayName}</span>
              </label>
            ))}
          </div>
        </div>

        <div className="flex items-center justify-end gap-4 pt-6 border-t">
          <button
            type="button"
            onClick={onCancel}
            className="px-4 py-2 text-sm rounded-md border hover:bg-muted"
            disabled={creating}
          >
            Cancel
          </button>
          <button
            type="submit"
            disabled={creating}
            className="px-4 py-2 text-sm rounded-md bg-primary text-primary-foreground hover:bg-primary/90 disabled:opacity-60"
          >
            {creating ? 'Creating…' : 'Create Buyer'}
          </button>
        </div>
      </form>
    </div>
  );
}
```

**Key Points:**
- Use `registerUserAsAdmin()` instead of `registerUser()` for admin-created buyers
- The `mode=admin` query parameter is automatically added by the SDK method
- Address fields are included in the registration request
- `parentMemberId` (organization ID) is required for admin registration
- Challenge question/answer are typically set to `"-"` for admin-created users
- Roles are assigned after user creation using `assignRoleToUser()`
- Multiple roles can be assigned in a single call (up to 2 roles per call)

**Response Structure:**
```json
{
  "userId": "129",
  "logonId": "demouser2",
  "addressId": "3074457362944768554",
  "redirecturl": "URL",
  "viewTaskName": "RedirectView"
}
```

> **Important Notes:**
> - Admin buyer creation requires appropriate admin roles (CSR, Site Administrator, or Organization Administrator)
> - The `registerUserAsAdmin()` method uses authentication tokens (unlike `registerUser()` which is for public registration)
> - Address information is created automatically during registration
> - Roles must be assigned after user creation (they cannot be included in the registration request)

---

## Step 6: Complete Buyer Management Page

Combine all components into a complete buyer management interface.

```typescript
// src/pages/BuyerManagementPage.tsx
import { useState } from 'react';
import { useAuth } from '@/contexts/AuthContext';
import { UserList } from '@/components/buyer/UserList';
import { UserDetails } from '@/components/buyer/UserDetails';
import { EditUserForm } from '@/components/buyer/EditUserForm';
import { CreateBuyerForm } from '@/components/buyer/CreateBuyerForm';

interface BuyerUser {
  userId: string;
  logonId: string;
  firstName?: string;
  lastName?: string;
  email1?: string;
  phone1?: string;
  state?: string;
  organizationId?: string;
}

export function BuyerManagementPage() {
  const { activeOrganizationId } = useAuth();
  const [selectedUser, setSelectedUser] = useState<BuyerUser | null>(null);
  const [viewMode, setViewMode] = useState<'list' | 'view' | 'edit' | 'create'>('list');

  if (!activeOrganizationId) {
    return (
      <div className="container mx-auto py-8">
        <div className="text-destructive">
          No organization selected. Please select an organization first.
        </div>
      </div>
    );
  }

  return (
    <div className="container mx-auto py-8 space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-3xl font-bold">Buyer Management</h1>
        {viewMode === 'list' && (
          <button
            onClick={() => setViewMode('create')}
            className="px-4 py-2 text-sm rounded-md bg-primary text-primary-foreground hover:bg-primary/90"
          >
            Create New Buyer
          </button>
        )}
      </div>

      {viewMode === 'list' && (
        <UserList
          organizationId={activeOrganizationId}
          onUserSelect={(user) => {
            setSelectedUser(user);
            setViewMode('view');
          }}
        />
      )}

      {viewMode === 'create' && (
        <>
          <button
            onClick={() => setViewMode('list')}
            className="mb-4 text-sm text-primary hover:underline"
          >
            ← Back to User List
          </button>
          <CreateBuyerForm
            organizationId={activeOrganizationId}
            onCancel={() => setViewMode('list')}
            onSuccess={(userId) => {
              // Optionally load the newly created user
              setViewMode('list');
              // Show success message or refresh user list
            }}
          />
        </>
      )}

      {viewMode === 'view' && selectedUser && (
        <>
          <button
            onClick={() => setViewMode('list')}
            className="mb-4 text-sm text-primary hover:underline"
          >
            ← Back to User List
          </button>
          <UserDetails
            userId={selectedUser.userId}
            onEdit={() => setViewMode('edit')}
          />
        </>
      )}

      {viewMode === 'edit' && selectedUser && (
        <>
          <button
            onClick={() => setViewMode('view')}
            className="mb-4 text-sm text-primary hover:underline"
          >
            ← Back to User Details
          </button>
          <EditUserForm
            userId={selectedUser.userId}
            onCancel={() => setViewMode('view')}
            onSuccess={() => {
              setViewMode('view');
              // Optionally refresh user list or show success message
            }}
          />
        </>
      )}
    </div>
  );
}
```

---

## ✅ Integration Checklist

- [ ] Buyer Management route is protected and only visible to admin roles
- [ ] User list loads correctly using `getUsers()` with `parentOrgId` filter
- [ ] User list handles pagination for large organizations
- [ ] **NEW**: Create buyer form loads available roles for the organization
- [ ] **NEW**: Create buyer form successfully creates users via `registerUserAsAdmin()`
- [ ] **NEW**: Roles are assigned to newly created buyers
- [ ] **NEW**: Address information is included in buyer creation
- [ ] User details view loads with `IBM_User_Display_Details` profile
- [ ] User edit form loads existing data and successfully updates via `updateUserById()`
- [ ] User status can be updated (Active/Inactive)
- [ ] All user management actions are behind proper auth/role checks
- [ ] Error handling is implemented for all API calls
- [ ] Loading states are displayed during API calls
- [ ] Success messages are shown after successful updates

For low‑level API details (query params, request/response samples), see:  
`docs/cheatsheets/user-org-api-cheatsheet.md`.

For role management, see:  
`docs/cookbooks/13-b2b-organizations-implementation.md` Step 5.
