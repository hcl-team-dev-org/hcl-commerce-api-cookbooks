# B2B Organizations & User Management Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Authentication and session persistence implemented (`docs/cookbooks/08-authentication-implementation.md`)
> - Account/Profile and Address Book implemented (`docs/cookbooks/08b-account-profile-implementation.md`, `08d-address-book-implementation.md`)
> - Cart & Checkout implemented (`09-cart-implementation.md`, `10-checkout-implementation.md`)  
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Token handling (`WCToken` / `WCTrustedToken`)
> - Protected routes & role‑based access
> - Contract‑aware pricing and inventory

## 🏢 IMPLEMENT B2B ORGANIZATION & USER ADMIN

**User Command**:  
- "implement B2B org management"  
- "add buyer admin console"  
- "let org admins manage buyers and roles"

### What You’ll Build

- **Org-aware frontend** that understands the user’s current organization and entitlements  
- **Buyer Admin Console** page for Org Admins / CSRs to:
  - View the org hierarchy and entitled orgs
  - View detailed organization information (contact info, address, description, administrator)
  - Edit organization details (with proper role/permission checks)
  - See users in their organization
  - View and manage roles for users
  - (Optional) manage approval groups

---

## 🔑 Critical Concepts (B2B)

- **Organization vs Buyer Organization**
  - Root org and seller orgs are configured in Commerce
  - Buyer organizations are created via `/organization/buyer` and represent customer companies
- **Roles drive entitlements**
  - Buyer roles (e.g. Buyer, Buyer Approver, Buyer Administrator) control what users can see/do
  - Many B2B flows (requisition lists, approvals, contracts) depend on correct roles
- **Entitled Orgs vs Hierarchy**
  - `/organization/@self/entitled_orgs` → which orgs this user can act within
  - `/organization?q=organizationHierarchy` → full org tree (typically for admin users)

---

## 📋 Role ID to Display Name Reference

When displaying roles in organization management or user management, you'll receive role IDs (e.g., `"-21"`, `"-24"`). Use the following reference to translate role IDs to their display names:

### Standard HCL Commerce Roles

| Role ID | Display Name | Name |
|---------|--------------|------|
| `-1` | Site Administrator | Site Administrator |
| `-3` | Customer Service Representative | Customer Service Representative |
| `-4` | Seller | Seller |
| `-8` | Product Manager | Product Manager |
| `-9` | Marketing Manager | Marketing Manager |
| `-10` | Receiver | Receiver |
| `-11` | Pick Packer | Pick Packer |
| `-12` | Operations Manager | Operations Manager |
| `-13` | Buyer (sell-side) | Buyer (sell-side) |
| `-14` | Customer Service Supervisor | Customer Service Supervisor |
| `-15` | Returns Administrator | Returns Administrator |
| `-16` | Category Manager | Category Manager |
| `-17` | Logistics Manager | Logistics Manager |
| `-18` | Sales Manager | Sales Manager |
| `-19` | Account Representative | Account Representative |
| `-20` | Seller Administrator | Seller Administrator |
| `-21` | Buyer Administrator | Buyer Administrator |
| `-22` | Buyer Approver | Buyer Approver |
| `-24` | Buyer (buy-side) | Buyer (buy-side) |
| `-25` | Procurement Buyer Administrator | Procurement Buyer Administrator |
| `-26` | Procurement Buyer | Procurement Buyer |
| `-27` | Channel Manager | Channel Manager |
| `-29` | Registered Customer | Registered Customer |
| `-30` | Attachment Manager | Attachment Manager |
| `-31` | Organization Participant | Organization Participant |
| `-32` | Workspace Task Group Approver | Workspace Taskgroup Approver |
| `-33` | Workspace Content Contributor | Workspace Content Contributor |
| `-34` | Workspace Manager | Workspace Manager |
| `-35` | Marketing Director | Marketing Director |
| `-36` | Catalog Exporter | Catalog Exporter |
| `-37` | Marketplace Operator | Marketplace Operator |
| `-38` | Marketplace Seller Administrator | Marketplace Seller Administrator |
| `-39` | Marketplace Seller | Marketplace Seller |

### Helper Function for Role Translation

**Recommended Approach**: Use role definitions from login response (stored in AuthContext) as shown in Step 0. However, if you need a fallback or static reference, you can create a helper function:

```typescript
// src/utils/roleHelpers.ts

export interface RoleDefinition {
  roleId: string;
  displayName: string;
  name: string;
  description?: string | null;
}

/**
 * Standard HCL Commerce role definitions
 * This matches the parentRolesWithDetails from organization API
 */
export const STANDARD_ROLES: RoleDefinition[] = [
  { roleId: '-1', displayName: 'Site Administrator', name: 'Site Administrator', description: null },
  { roleId: '-3', displayName: 'Customer Service Representative', name: 'Customer Service Representative', description: null },
  { roleId: '-4', displayName: 'Seller', name: 'Seller', description: null },
  { roleId: '-8', displayName: 'Product Manager', name: 'Product Manager', description: null },
  { roleId: '-9', displayName: 'Marketing Manager', name: 'Marketing Manager', description: null },
  { roleId: '-10', displayName: 'Receiver', name: 'Receiver', description: null },
  { roleId: '-11', displayName: 'Pick Packer', name: 'Pick Packer', description: null },
  { roleId: '-12', displayName: 'Operations Manager', name: 'Operations Manager', description: null },
  { roleId: '-13', displayName: 'Buyer (sell-side)', name: 'Buyer (sell-side)', description: null },
  { roleId: '-14', displayName: 'Customer Service Supervisor', name: 'Customer Service Supervisor', description: null },
  { roleId: '-15', displayName: 'Returns Administrator', name: 'Returns Administrator', description: null },
  { roleId: '-16', displayName: 'Category Manager', name: 'Category Manager', description: null },
  { roleId: '-17', displayName: 'Logistics Manager', name: 'Logistics Manager', description: null },
  { roleId: '-18', displayName: 'Sales Manager', name: 'Sales Manager', description: null },
  { roleId: '-19', displayName: 'Account Representative', name: 'Account Representative', description: null },
  { roleId: '-20', displayName: 'Seller Administrator', name: 'Seller Administrator', description: null },
  { roleId: '-21', displayName: 'Buyer Administrator', name: 'Buyer Administrator', description: null },
  { roleId: '-22', displayName: 'Buyer Approver', name: 'Buyer Approver', description: null },
  { roleId: '-24', displayName: 'Buyer (buy-side)', name: 'Buyer (buy-side)', description: null },
  { roleId: '-25', displayName: 'Procurement Buyer Administrator', name: 'Procurement Buyer Administrator', description: null },
  { roleId: '-26', displayName: 'Procurement Buyer', name: 'Procurement Buyer', description: null },
  { roleId: '-27', displayName: 'Channel Manager', name: 'Channel Manager', description: null },
  { roleId: '-29', displayName: 'Registered Customer', name: 'Registered Customer', description: null },
  { roleId: '-30', displayName: 'Attachment Manager', name: 'Attachment Manager', description: null },
  { roleId: '-31', displayName: 'Organization Participant', name: 'Organization Participant', description: null },
  { roleId: '-32', displayName: 'Workspace Task Group Approver', name: 'Workspace Taskgroup Approver', description: null },
  { roleId: '-33', displayName: 'Workspace Content Contributor', name: 'Workspace Content Contributor', description: null },
  { roleId: '-34', displayName: 'Workspace Manager', name: 'Workspace Manager', description: null },
  { roleId: '-35', displayName: 'Marketing Director', name: 'Marketing Director', description: null },
  { roleId: '-36', displayName: 'Catalog Exporter', name: 'Catalog Exporter', description: null },
  { roleId: '-37', displayName: 'Marketplace Operator', name: 'Marketplace Operator', description: null },
  { roleId: '-38', displayName: 'Marketplace Seller Administrator', name: 'Marketplace Seller Administrator', description: null },
  { roleId: '-39', displayName: 'Marketplace Seller', name: 'Marketplace Seller', description: null },
];

/**
 * Get role display name by role ID
 * @param roleId - The role ID (e.g., "-21", "-24")
 * @param userRoles - Optional: Array of roles from AuthContext (preferred)
 * @returns The display name for the role, or the roleId if not found
 */
export function getRoleDisplayName(
  roleId: string,
  userRoles?: RoleDefinition[]
): string {
  // First, try to find in userRoles from AuthContext (preferred)
  if (userRoles) {
    const role = userRoles.find((r) => r.roleId === roleId);
    if (role) {
      return role.displayName || role.name || roleId;
    }
  }

  // Fallback to standard roles
  const standardRole = STANDARD_ROLES.find((r) => r.roleId === roleId);
  if (standardRole) {
    return standardRole.displayName || standardRole.name;
  }

  // Last resort: return the roleId
  return roleId;
}

/**
 * Get full role definition by role ID
 * @param roleId - The role ID (e.g., "-21", "-24")
 * @param userRoles - Optional: Array of roles from AuthContext (preferred)
 * @returns The role definition, or null if not found
 */
export function getRoleDefinition(
  roleId: string,
  userRoles?: RoleDefinition[]
): RoleDefinition | null {
  // First, try to find in userRoles from AuthContext (preferred)
  if (userRoles) {
    const role = userRoles.find((r) => r.roleId === roleId);
    if (role) {
      return role;
    }
  }

  // Fallback to standard roles
  const standardRole = STANDARD_ROLES.find((r) => r.roleId === roleId);
  return standardRole || null;
}
```

**Usage Example**:

```typescript
// In your component
import { getRoleDisplayName } from '@/utils/roleHelpers';
import { useAuth } from '@/contexts/AuthContext';

function RoleDisplay({ roleId }: { roleId: string }) {
  const { userRoles } = useAuth(); // Get roles from login response

  // Preferred: Use roles from AuthContext
  const displayName = getRoleDisplayName(roleId, userRoles);

  return <span>{displayName}</span>;
}
```

**⚠️ Important Notes**:
- **Always prefer using role definitions from login response** (stored in AuthContext) as shown in Step 0
- The static `STANDARD_ROLES` array is provided as a fallback only
- Role definitions from the API may include custom roles not in the standard list
- Use `getRoleDisplayName()` helper function for consistent role display across your app

---

## Step 0: Fetch User Roles During Login

**⚠️ CRITICAL**: Fetch user roles immediately after login and store in AuthContext. This is required for role-based access control and displaying roles in organization user management.

```typescript
// In AuthContext login function, after getContextData():
// Fetch user roles with IBM_Assigned_Roles_Details profile
try {
  // ⚠️ SDK LIMITATION: getUserById() with profileName parameter may not work correctly
  // Use direct fetch as workaround
  const config = commerceClient.getConfig();
  const transactionContext = config.transactionContext || import.meta.env.VITE_TRANSACTION_CONTEXT;
  const storeId = config.storeId || import.meta.env.VITE_STOREID;
  const langId = config.langId || '-1';
  
  const rolesUrl = `${transactionContext}/store/${storeId}/person/${response.userId}?profileName=IBM_Assigned_Roles_Details&langId=${langId}`;
  
  // Get tokens for the request
  const tokens = commerceClient.getTokens();
  const headers: HeadersInit = {
    'Accept': 'application/json',
  };
  
  if (tokens.WCToken) {
    headers['WCToken'] = tokens.WCToken;
  }
  if (tokens.WCTrustedToken) {
    headers['WCTrustedToken'] = tokens.WCTrustedToken;
  }
  
  const rolesResponse = await fetch(rolesUrl, {
    method: 'GET',
    headers,
    credentials: 'include',
  });
  
  if (rolesResponse.ok) {
    const userRolesResponse = await rolesResponse.json();
    
    // Extract roles from response
    const roles: UserRole[] = ((userRolesResponse as any).rolesWithDetails || []).map((role: any) => ({
      roleId: String(role.roleId),
      name: role.name || '',
      displayName: role.displayName || role.name || '',
      description: role.description || null,
    }));
    
    setUserRoles(roles);
    localStorage.setItem('commerce:userRoles', JSON.stringify(roles));
  }
} catch (rolesError) {
  console.error('Failed to fetch user roles during login:', rolesError);
  // Continue - roles are not critical for login
}
```

**Response Structure**:
```json
{
  "rolesWithDetails": [
    {
      "displayName": "Registered Customer",
      "roleId": "-29",
      "name": "Registered Customer",
      "description": null
    },
    {
      "displayName": "Buyer Administrator",
      "roleId": "-21",
      "name": "Buyer Administrator",
      "description": null
    },
    {
      "displayName": "Buyer Approver",
      "roleId": "-22",
      "name": "Buyer Approver",
      "description": null
    },
    {
      "displayName": "Buyer (buy-side)",
      "roleId": "-24",
      "name": "Buyer (buy-side)",
      "description": null
    }
  ],
  "displayName": "",
  "userId": "33"
}
```

**⚠️ CRITICAL: Using Roles for Display in Organization User Management**

When displaying roles for users in the organization (e.g., in `OrgUserRow` component), use the role definitions from the login response stored in AuthContext:

```typescript
// In OrgUserRow component
import { useAuth } from '@/contexts/AuthContext';
import { getRoleDisplayName } from '@/utils/roleHelpers'; // Optional: Use helper function

export function OrgUserRow({ user, organizationId }: OrgUserRowProps) {
  const { userRoles } = useAuth(); // Get roles from login response
  
  // When fetching assigned roles for a user, map roleIds to role definitions
  // from userRoles (login response) for display
  // Option 1: Use helper function (recommended)
  const displayName = getRoleDisplayName(roleId, userRoles);
  
  // Option 2: Manual lookup
  const getRoleDisplayNameManual = (roleId: string): string => {
    const role = userRoles.find(r => r.roleId === roleId);
    return role?.displayName || role?.name || roleId;
  };
  
  // Use userRoles array for role definitions instead of fetching separately
  // Still need to fetch which roles are assigned to each user, but use
  // userRoles for display names
  // See "Role ID to Display Name Reference" section above for complete role mapping
}
```

**Benefits**:
- Consistent role display names across the app
- No need to fetch role definitions multiple times
- Uses the same role data structure as login response
- More efficient (fewer API calls)

---

## Step 1: Add Org Admin Route & Guard

Create a protected route that only Org Admin–level users can access.

```typescript
// src/routes/OrgAdminRoutes.tsx
import { Navigate, Outlet } from 'react-router-dom';
import { useAuth } from '@/contexts/AuthContext';

// Simple role check – adapt to your app's role model
function useIsOrgAdmin() {
  const { user } = useAuth(); // assumes user.roles or similar
  const roles = user?.roles || [];
  return roles.includes('BuyerAdmin') || roles.includes('OrganizationAdministrator');
}

export function OrgAdminRoute() {
  const { isLoggedIn } = useAuth();
  const isOrgAdmin = useIsOrgAdmin();

  if (!isLoggedIn) {
    return <Navigate to="/login" replace />;
  }

  if (!isOrgAdmin) {
    return <Navigate to="/account" replace />;
  }

  return <Outlet />;
}
```

Register the route in your router:

```typescript
// In App router config
import { OrgAdminRoute } from '@/routes/OrgAdminRoutes';
import { OrgAdminPage } from '@/pages/OrgAdminPage';

<Route
  path="/org-admin"
  element={
    <OrgAdminRoute>
      <OrgAdminPage />
    </OrgAdminRoute>
  }
/>
```

> **Tip**: If your app already has a generic `ProtectedRoute`, you can extend it with a `requiredRoles` prop instead of a separate `OrgAdminRoute`.

---

## Step 2: Load Current User & Organizations User Can Administer

**⚠️ CRITICAL**: Use `organizationsICanAdmin` query instead of `getEntitledOrganizations()`. The `getEntitledOrganizations()` method may return 500 errors for some users. Use `organizationsICanAdmin` query which is more reliable.

**Organization ID Source**: Use `activeOrganizationId` from context data (fetched during login) as the source of truth. Store it in AuthContext during login.

```typescript
// src/pages/OrgAdminPage.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';

interface EntitledOrg {
  organizationId: string;
  organizationName: string;
  displayName?: string;
}

interface OrgAdminState {
  currentOrgId?: string;
  entitledOrgs: EntitledOrg[];
}

export function OrgAdminPage() {
  const { isLoggedIn, activeOrganizationId } = useAuth(); // Get activeOrganizationId from AuthContext
  const [state, setState] = useState<OrgAdminState>({ entitledOrgs: [] });
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (!isLoggedIn) return;

    const loadOrgContext = async () => {
      try {
        setLoading(true);
        setError(null);

        // 1) Get current user profile (includes default organization)
        const me = await commerceClient.organizations.getCurrentUser({ langId: '-1' });

        // 2) Get organizations this user is entitled to administer
        // ✅ Use organizationsICanAdmin query (matches HAR file pattern)
        const orgsResponse = await commerceClient.organizations.getOrganizations({
          q: 'organizationsICanAdmin',
          profileName: 'IBM_Organization_List_Summary',
          orgName: '',
          parentOrgName: '',
          orgNameSearchType: 3,
          parentOrgNameSearchType: 3,
          startIndex: 0,
          maxResults: 10,
        });

        // Extract organizations from organizationDataBeans array
        const entitledOrgs: EntitledOrg[] =
          (orgsResponse.organizationDataBeans || []).map((org: any) => ({
            organizationId: String(org.organizationId),
            organizationName: org.organizationName,
            displayName: org.displayName || org.organizationName,
          }));

        // Use activeOrganizationId from context data (stored during login) as default
        const defaultOrgId = activeOrganizationId 
          || String(me.organizationId) 
          || entitledOrgs[0]?.organizationId;

        setState({
          currentOrgId: defaultOrgId,
          entitledOrgs,
        });
      } catch (err) {
        console.error('Failed to load org context', err);
        setError('Unable to load organization context. Please try again or contact support.');
      } finally {
        setLoading(false);
      }
    };

    loadOrgContext();
  }, [isLoggedIn, activeOrganizationId]);

  if (!isLoggedIn) {
    return <div className="container mx-auto py-8">Please sign in to manage organizations.</div>;
  }

  if (loading) {
    return <div className="container mx-auto py-8">Loading organization data…</div>;
  }

  if (error) {
    return (
      <div className="container mx-auto py-8">
        <div className="bg-destructive/10 text-destructive p-4 rounded-lg">{error}</div>
      </div>
    );
  }

  return (
    <div className="container mx-auto py-8 space-y-6">
      <h1 className="text-3xl font-bold">Organization Administration</h1>
      <OrgSelector
        orgs={state.entitledOrgs}
        currentOrgId={state.currentOrgId}
        onChange={(orgId) => setState((prev) => ({ ...prev, currentOrgId: orgId }))}
      />
      {state.currentOrgId && <OrgUsersSection organizationId={state.currentOrgId} />}
    </div>
  );
}
```

```typescript
// Simple org switcher
function OrgSelector({
  orgs,
  currentOrgId,
  onChange,
}: {
  orgs: EntitledOrg[];
  currentOrgId?: string;
  onChange: (orgId: string) => void;
}) {
  if (!orgs.length) return null;

  return (
    <div className="bg-muted/40 border rounded-lg p-4 flex flex-col md:flex-row gap-4 items-start md:items-center justify-between">
      <div>
        <div className="text-sm font-semibold text-muted-foreground">Current Organization</div>
        <div className="text-lg font-medium">
          {orgs.find((o) => o.organizationId === currentOrgId)?.displayName ||
            orgs[0].displayName ||
            orgs[0].organizationName}
        </div>
      </div>
      <select
        className="border rounded-md px-3 py-2 bg-background"
        value={currentOrgId}
        onChange={(e) => onChange(e.target.value)}
      >
        {orgs.map((org) => (
          <option key={org.organizationId} value={org.organizationId}>
            {org.displayName || org.organizationName} ({org.organizationId})
          </option>
        ))}
      </select>
    </div>
  );
}
```

---

## Step 2a: Display Organization in Dashboard (OrganizationOverview)

For displaying organization information in the account dashboard (non-admin view):

```typescript
// Use organizationsICanAdmin query to get organization data
const orgsResponse = await commerceClient.organizations.getOrganizations({
  q: 'organizationsICanAdmin',
  profileName: 'IBM_Organization_List_Summary',
  orgName: '',
  parentOrgName: '',
  orgNameSearchType: 3,
  parentOrgNameSearchType: 3,
  startIndex: 0,
  maxResults: 10,
});

// Get the first organization from the list (user's organization)
const orgs = orgsResponse.organizationDataBeans || [];
if (orgs.length > 0) {
  const org = orgs[0];
  // Use org data directly - summary data may not have contactInfo
  // Display: org.organizationName, org.displayName, org.description, org.organizationId
}
```

**⚠️ CRITICAL**: 
- Do NOT fetch organization by ID separately
- Use the data directly from `organizationsICanAdmin` query
- Summary data (`IBM_Organization_List_Summary`) may not include `contactInfo` - handle missing fields gracefully

**Response Structure**:
```json
{
  "organizationDataBeans": [
    {
      "organizationId": "7333333333333342335",
      "organizationName": "demoorg_rossi",
      "displayName": "demoorg_rossi",
      "description": "My demo org2",
      "parentMemberId": "-2001",
      "orgEntityType": "O",
      "state": "1"
    }
  ],
  "recordSetTotal": 1
}
```

---

## Step 3: View & Edit Organization Details

View and edit detailed organization information including contact info, address, description, and administrator details.

### View Organization Details

Use `getOrganizationById` with `profileName=IBM_Organization_Details` to get comprehensive organization information.

```typescript
// src/components/org/OrganizationDetails.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';
import { getRoleDisplayName } from '@/utils/roleHelpers';
import type { Organization } from '@hcl-commerce/api';

interface OrganizationDetailsProps {
  organizationId: string;
  onEdit?: () => void;
}

interface OrgDetailsData {
  organizationId: string;
  organizationName: string;
  displayName?: string;
  description?: string;
  contactInfo?: {
    address1?: string;
    address2?: string;
    city?: string;
    state?: string;
    country?: string;
    zipCode?: string;
    email1?: string;
    phone1?: string;
    [key: string]: any;
  };
  roles?: number[];
  administratorFirstName?: string;
  administratorLastName?: string;
  parentMemberId?: string;
  orgEntityType?: string;
  [key: string]: any;
}

export function OrganizationDetails({ organizationId, onEdit }: OrganizationDetailsProps) {
  const { userRoles } = useAuth(); // Get roles from login response for role display
  const [orgDetails, setOrgDetails] = useState<OrgDetailsData | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadOrgDetails = async () => {
      try {
        setLoading(true);
        setError(null);

        // Use IBM_Organization_Details profile for comprehensive data
        const org = await commerceClient.organizations.getOrganizationById(
          organizationId,
          'IBM_Organization_Details'
        );

        setOrgDetails(org as OrgDetailsData);
      } catch (err) {
        console.error('Failed to load organization details', err);
        setError('Unable to load organization details. Please try again.');
      } finally {
        setLoading(false);
      }
    };

    loadOrgDetails();
  }, [organizationId]);

  if (loading) {
    return <div className="text-sm text-muted-foreground">Loading organization details…</div>;
  }

  if (error) {
    return <div className="text-destructive text-sm">{error}</div>;
  }

  if (!orgDetails) {
    return <div className="text-sm text-muted-foreground">No organization details found.</div>;
  }

  const contactInfo = orgDetails.contactInfo || {};

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <div className="flex items-center justify-between mb-4">
        <h2 className="text-2xl font-semibold">Organization Details</h2>
        {onEdit && (
          <button
            onClick={onEdit}
            className="px-4 py-2 text-sm rounded-md bg-primary text-primary-foreground hover:bg-primary/90"
          >
            Edit Organization
          </button>
        )}
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div>
          <h3 className="text-sm font-semibold text-muted-foreground mb-2">Basic Information</h3>
          <dl className="space-y-2 text-sm">
            <div>
              <dt className="font-medium">Organization Name</dt>
              <dd className="text-muted-foreground">{orgDetails.displayName || orgDetails.organizationName}</dd>
            </div>
            {orgDetails.description && (
              <div>
                <dt className="font-medium">Description</dt>
                <dd className="text-muted-foreground">{orgDetails.description}</dd>
              </div>
            )}
            {orgDetails.orgEntityType && (
              <div>
                <dt className="font-medium">Type</dt>
                <dd className="text-muted-foreground">{orgDetails.orgEntityType}</dd>
              </div>
            )}
            {orgDetails.organizationId && (
              <div>
                <dt className="font-medium">Organization ID</dt>
                <dd className="text-muted-foreground font-mono text-xs">{orgDetails.organizationId}</dd>
              </div>
            )}
          </dl>
        </div>

        <div>
          <h3 className="text-sm font-semibold text-muted-foreground mb-2">Contact Information</h3>
          <dl className="space-y-2 text-sm">
            {contactInfo.address1 && (
              <div>
                <dt className="font-medium">Address</dt>
                <dd className="text-muted-foreground">
                  {contactInfo.address1}
                  {contactInfo.address2 && `, ${contactInfo.address2}`}
                </dd>
              </div>
            )}
            {(contactInfo.city || contactInfo.state || contactInfo.zipCode) && (
              <div>
                <dt className="font-medium">City, State ZIP</dt>
                <dd className="text-muted-foreground">
                  {[contactInfo.city, contactInfo.state, contactInfo.zipCode]
                    .filter(Boolean)
                    .join(', ')}
                </dd>
              </div>
            )}
            {contactInfo.country && (
              <div>
                <dt className="font-medium">Country</dt>
                <dd className="text-muted-foreground">{contactInfo.country}</dd>
              </div>
            )}
            {contactInfo.email1 && (
              <div>
                <dt className="font-medium">Email</dt>
                <dd className="text-muted-foreground">{contactInfo.email1}</dd>
              </div>
            )}
            {contactInfo.phone1 && (
              <div>
                <dt className="font-medium">Phone</dt>
                <dd className="text-muted-foreground">{contactInfo.phone1}</dd>
              </div>
            )}
          </dl>
        </div>

        {(orgDetails.administratorFirstName || orgDetails.administratorLastName) && (
          <div>
            <h3 className="text-sm font-semibold text-muted-foreground mb-2">Administrator</h3>
            <dl className="space-y-2 text-sm">
              <div>
                <dt className="font-medium">Name</dt>
                <dd className="text-muted-foreground">
                  {[orgDetails.administratorFirstName, orgDetails.administratorLastName]
                    .filter(Boolean)
                    .join(' ')}
                </dd>
              </div>
            </dl>
          </div>
        )}

        {orgDetails.roles && orgDetails.roles.length > 0 && (
          <div>
            <h3 className="text-sm font-semibold text-muted-foreground mb-2">Assigned Roles</h3>
            <div className="flex flex-wrap gap-2">
              {orgDetails.roles.map((roleId) => {
                // Use helper function to get display name (see "Role ID to Display Name Reference" section)
                const displayName = getRoleDisplayName(String(roleId), userRoles);
                return (
                  <span
                    key={roleId}
                    className="px-2 py-1 text-xs rounded-full bg-muted text-muted-foreground"
                    title={`Role ID: ${roleId}`}
                  >
                    {displayName}
                  </span>
                );
              })}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
```

### Edit Organization Details

Create an edit form that allows updating organization information. The update request should include all fields that can be modified.

```typescript
// src/components/org/EditOrganizationForm.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import type { Organization } from '@hcl-commerce/api';

interface EditOrganizationFormProps {
  organizationId: string;
  onCancel: () => void;
  onSuccess: () => void;
}

interface OrgFormData {
  orgEntityName: string;
  organizationName: string;
  description?: string;
  address1?: string;
  address2?: string;
  city?: string;
  state?: string;
  country?: string;
  zipCode?: string;
  email1?: string;
  phone1?: string;
  administratorFirstName?: string;
  administratorLastName?: string;
  parentMemberId?: string;
  orgEntityType?: string;
  selectedRoles?: Record<string, boolean>;
}

export function EditOrganizationForm({
  organizationId,
  onCancel,
  onSuccess,
}: EditOrganizationFormProps) {
  const [formData, setFormData] = useState<OrgFormData>({
    orgEntityName: '',
    organizationName: '',
  });
  const [loading, setLoading] = useState(true);
  const [saving, setSaving] = useState(false);
  const [error, setError] = useState<string | null>(null);

  // Load existing organization data
  useEffect(() => {
    const loadOrgData = async () => {
      try {
        setLoading(true);
        const org = await commerceClient.organizations.getOrganizationById(
          organizationId,
          'IBM_Organization_Details'
        );

        const contactInfo = org.contactInfo || {};
        const roles = (org.roles || []) as number[];

        // Convert roles array to selectedRoles object format
        const selectedRoles: Record<string, boolean> = {};
        roles.forEach((roleId) => {
          selectedRoles[String(roleId)] = true;
        });

        setFormData({
          orgEntityName: org.organizationName || '',
          organizationName: org.displayName || org.organizationName || '',
          description: org.description || '',
          address1: contactInfo.address1 || '',
          address2: contactInfo.address2 || '',
          city: contactInfo.city || '',
          state: contactInfo.state || '',
          country: contactInfo.country || '',
          zipCode: contactInfo.zipCode || '',
          email1: contactInfo.email1 || '',
          phone1: contactInfo.phone1 || '',
          administratorFirstName: (org as any).administratorFirstName || '',
          administratorLastName: (org as any).administratorLastName || '',
          parentMemberId: (org as any).parentMemberId || '',
          orgEntityType: (org as any).orgEntityType || 'O',
          selectedRoles,
        });
      } catch (err) {
        console.error('Failed to load organization data', err);
        setError('Unable to load organization data. Please try again.');
      } finally {
        setLoading(false);
      }
    };

    loadOrgData();
  }, [organizationId]);

  const handleSubmit = async (event: React.FormEvent) => {
    event.preventDefault();
    setSaving(true);
    setError(null);

    try {
      // Prepare update request matching HAR file pattern
      // ⚠️ CRITICAL: The PUT request body should NOT include `organizationName` - only `orgEntityName`
      // HAR file shows PUT request does NOT include organizationName, only orgEntityName
      const updateRequest: any = {
        orgEntityName: formData.orgEntityName,  // ✅ Required
        // organizationName: formData.organizationName,  // ❌ DO NOT INCLUDE
        description: formData.description || '',
        address1: formData.address1 || '',
        address2: formData.address2 || '',
        city: formData.city || '',
        state: formData.state || '',
        country: formData.country || '',
        zipCode: formData.zipCode || '',
        email1: formData.email1 || '',
        phone1: formData.phone1 || '',
        administratorFirstName: formData.administratorFirstName || '',
        administratorLastName: formData.administratorLastName || '',
        parentMemberId: formData.parentMemberId || '',
        orgEntityType: formData.orgEntityType || 'O',
        selectedRoles: formData.selectedRoles || {},
        isEdit: true,
        addToRegisteredCustomersGroup: 'true',
      };

      await commerceClient.organizations.updateOrganization(organizationId, updateRequest);

      onSuccess();
    } catch (err) {
      console.error('Failed to update organization', err);
      setError('Unable to update organization. Please check your input and try again.');
    } finally {
      setSaving(false);
    }
  };

  if (loading) {
    return <div className="text-sm text-muted-foreground">Loading organization data…</div>;
  }

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <h2 className="text-2xl font-semibold mb-6">Edit Organization</h2>

      {error && (
        <div className="mb-4 rounded-md bg-destructive/10 text-destructive px-4 py-3 text-sm">
          {error}
        </div>
      )}

      <form onSubmit={handleSubmit} className="space-y-6">
        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <label className="block text-sm font-medium mb-1">
              Organization Name <span className="text-destructive">*</span>
            </label>
            <input
              type="text"
              required
              className="w-full border rounded-md px-3 py-2"
              value={formData.organizationName}
              onChange={(e) => {
                const value = e.target.value;
                // Synchronize both fields - updating Organization Name also updates Entity Name
                setFormData((prev) => ({
                  ...prev,
                  organizationName: value,
                  orgEntityName: value, // Keep in sync
                }));
              }}
            />
            <p className="text-xs text-muted-foreground mt-1">
              This updates both Organization Name and Entity Name
            </p>
          </div>

          <div>
            <label className="block text-sm font-medium mb-1">
              Entity Name <span className="text-destructive">*</span>
            </label>
            <input
              type="text"
              required
              className="w-full border rounded-md px-3 py-2"
              value={formData.orgEntityName}
              onChange={(e) => {
                const value = e.target.value;
                // Synchronize both fields - updating Entity Name also updates Organization Name
                setFormData((prev) => ({
                  ...prev,
                  orgEntityName: value,
                  organizationName: value, // Keep in sync
                }));
              }}
            />
            <p className="text-xs text-muted-foreground mt-1">
              This is what gets sent to the API (orgEntityName)
            </p>
          </div>

          <div className="md:col-span-2">
            <label className="block text-sm font-medium mb-1">Description</label>
            <textarea
              className="w-full border rounded-md px-3 py-2"
              rows={3}
              value={formData.description}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, description: e.target.value }))
              }
            />
          </div>
        </div>

        <div className="border-t pt-6">
          <h3 className="text-lg font-semibold mb-4">Contact Information</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-sm font-medium mb-1">Address Line 1</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.address1}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, address1: e.target.value }))
                }
              />
            </div>

            <div>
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
              <label className="block text-sm font-medium mb-1">City</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.city}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, city: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">State/Province</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.state}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, state: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">ZIP/Postal Code</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.zipCode}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, zipCode: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">Country</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.country}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, country: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">Email</label>
              <input
                type="email"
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
          </div>
        </div>

        <div className="border-t pt-6">
          <h3 className="text-lg font-semibold mb-4">Administrator</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-sm font-medium mb-1">First Name</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.administratorFirstName}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, administratorFirstName: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">Last Name</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.administratorLastName}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, administratorLastName: e.target.value }))
                }
              />
            </div>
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

### Integration Example

Add organization details viewing and editing to your org admin page:

```typescript
// Update src/pages/OrgAdminPage.tsx
import { useState } from 'react';
import { OrganizationDetails } from '@/components/org/OrganizationDetails';
import { EditOrganizationForm } from '@/components/org/EditOrganizationForm';

export function OrgAdminPage() {
  // ... existing state ...
  const [viewMode, setViewMode] = useState<'view' | 'edit'>('view');

  return (
    <div className="container mx-auto py-8 space-y-6">
      <h1 className="text-3xl font-bold">Organization Administration</h1>
      <OrgSelector
        orgs={state.entitledOrgs}
        currentOrgId={state.currentOrgId}
        onChange={(orgId) => {
          setState((prev) => ({ ...prev, currentOrgId: orgId }));
          setViewMode('view'); // Reset to view mode when org changes
        }}
      />
      {state.currentOrgId && (
        <>
          {viewMode === 'view' ? (
            <OrganizationDetails
              organizationId={state.currentOrgId}
              onEdit={() => setViewMode('edit')}
            />
          ) : (
            <EditOrganizationForm
              organizationId={state.currentOrgId}
              onCancel={() => setViewMode('view')}
              onSuccess={() => {
                setViewMode('view');
                // Optionally refresh org list or show success message
              }}
            />
          )}
        </>
      )}
      {state.currentOrgId && <OrgUsersSection organizationId={state.currentOrgId} />}
    </div>
  );
}
```

> **Important Notes:**
> - Use `profileName=IBM_Organization_Details` when loading organization data for editing to get all available fields
> - The `updateOrganization` method accepts a flexible request object - include all fields you want to update
> - **⚠️ CRITICAL**: The PUT request body should NOT include `organizationName` - only `orgEntityName`
> - The `selectedRoles` field should be an object with role IDs as keys and boolean values (e.g., `{"-24": true, "-22": true}`)
> - Always include `isEdit: true` in the update request to indicate this is an edit operation
> - Permission checks are enforced by the backend - ensure users have appropriate roles (e.g., Organization Administrator) before allowing edits
> 
> **Form Field Notes**:
> - "Organization Name" field updates both `organizationName` (for display) and `orgEntityName` (for API)
> - "Entity Name" field also updates both fields to keep them in sync
> - Only `orgEntityName` is sent in the PUT request (not `organizationName`)
> - `organizationName` in form is for user-friendly display, but `orgEntityName` is what gets saved

---

## Step 4: List Users in an Organization

Use the Organizations API to find users in the selected org.

**⚠️ PERFORMANCE TIP:** If you need to display roles in the user list, use 
`HCL_User_List_For_Admin` profile instead of `IBM_User_List_Summary`. This 
includes roles in the response, eliminating the need for separate API calls 
per user (see Step 5 alternative approach below).

```typescript
// src/components/org/OrgUsersSection.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';

interface OrgUser {
  userId: string;
  logonId: string;
  firstName?: string;
  lastName?: string;
  email1?: string;
  state?: string;
}

interface OrgUsersSectionProps {
  organizationId: string;
}

export function OrgUsersSection({ organizationId }: OrgUsersSectionProps) {
  const [users, setUsers] = useState<OrgUser[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadUsers = async () => {
      try {
        setLoading(true);
        setError(null);

        // Use getUsers() with organization filter
        const response = await commerceClient.organizations.getUsers({
          q: 'usersICanAdmin',
          profileName: 'IBM_User_List_Summary',
          parentOrgId: organizationId,
          startIndex: 0,
          maxResults: 50,
        });

        // Extract users from userDataBeans array
        const userList: OrgUser[] = (response.userDataBeans || []).map((user: any) => ({
          userId: String(user.userId),
          logonId: user.logonId,
          firstName: user.firstName,
          lastName: user.lastName,
          email1: user.email1,
          state: user.state,
        }));

        setUsers(userList);
      } catch (err) {
        console.error('Failed to load org users', err);
        setError('Unable to load users for this organization.');
      } finally {
        setLoading(false);
      }
    };

    loadUsers();
  }, [organizationId]);

  if (loading) {
    return <div>Loading users…</div>;
  }

  if (error) {
    return <div className="text-destructive text-sm">{error}</div>;
  }

  if (!users.length) {
    return <div className="text-sm text-muted-foreground">No users found for this organization.</div>;
  }

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <h2 className="text-2xl font-semibold mb-4">Users in Organization</h2>
      <div className="overflow-x-auto">
        <table className="min-w-full text-sm">
          <thead>
            <tr className="border-b text-left text-muted-foreground">
              <th className="py-2 pr-4">User ID</th>
              <th className="py-2 pr-4">Logon ID</th>
              <th className="py-2 pr-4">Name</th>
              <th className="py-2 pr-4">Email</th>
              <th className="py-2 pr-4">Status</th>
              <th className="py-2 pr-4">Actions</th>
            </tr>
          </thead>
          <tbody>
            {users.map((user) => (
              <OrgUserRow key={user.userId} user={user} organizationId={organizationId} />
            ))}
          </tbody>
        </table>
      </div>
    </div>
  );
}
```

---

## Step 5 (Alternative): List Users with Roles Included

If you're displaying a user list that includes roles, use `HCL_User_List_For_Admin` 
profile to get roles in a single API call instead of fetching them separately.

```typescript
// Use HCL_User_List_For_Admin to get users with roles included
const response = await commerceClient.organizations.getUsers({
  q: 'usersICanAdmin',
  profileName: 'HCL_User_List_For_Admin',
  orderByFieldName: 'logonId',
  parentOrgId: organizationId,
  startIndex: 0,
  maxResults: 50,
});

// Extract users with roles already included
const users = (response.userDataBeans || []).map((user: any) => {
  // Roles are already in the response!
  const roleIds: string[] = (user.userRoles || []).map((role: any) => 
    String(role.roleId)
  );
  
  return {
    userId: String(user.userId),
    logonId: user.logonId,
    firstName: user.firstName,
    lastName: user.lastName,
    state: user.state,
    organizationId: user.parentMemberId ? String(user.parentMemberId) : undefined,
    roleIds, // Already extracted from response
  };
});
```

**When to Use:**
- ✅ Displaying user lists with roles (Buyer Management, User Management)
- ✅ Need to sort users by a field (`orderByFieldName`)
- ✅ Want to minimize API calls for better performance

**When NOT to Use:**
- ❌ Only need basic user info without roles
- ❌ Need to manage/assign roles (use Step 5 original approach)

---

## Step 5: View & Manage User Roles

**⚠️ CRITICAL**: Use role definitions from login response (stored in AuthContext) for displaying roles. Only fetch which roles are assigned to each user, not the role definitions themselves.

**✅ NEW SDK METHODS**: The SDK now includes dedicated methods for role management:
- `getAvailableRoles(orgId)` - Get available roles for an organization (uses `roleDataBeans`)
- `getUserRoles(userId)` - Get user roles grouped by organization (uses `orgIdRoleDataBeans`)
- `assignRoleToUser(userId, request)` - Assign role using person endpoint
- `unassignRoleFromUser(userId, request)` - Unassign role using person endpoint

```typescript
// src/components/org/OrgUserRow.tsx
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';

interface OrgUserRowProps {
  user: OrgUser;
  organizationId: string;
}

interface OrgRole {
  roleId: string;
  roleName: string;
  displayName?: string;
}

export function OrgUserRow({ user, organizationId }: OrgUserRowProps) {
  const { userRoles } = useAuth(); // Get roles from login response (rolesWithDetails)
  const [roles, setRoles] = useState<OrgRole[]>([]);
  const [assignedRoleIds, setAssignedRoleIds] = useState<string[]>([]);
  const [loadingRoles, setLoadingRoles] = useState(false);
  const [updating, setUpdating] = useState(false);

  useEffect(() => {
    const loadRoles = async () => {
      try {
        setLoadingRoles(true);

        // 1) Roles admin can assign in this org
        // Use getAvailableRoles() which uses IBM_Roles_To_Assign_Details profile
        // Returns roleDataBeans array (not memberGroup like other queries)
        const availableRolesResponse = await commerceClient.organizations.getAvailableRoles(organizationId, {
          langId: '-1',
        });

        const availableRoles: OrgRole[] = (availableRolesResponse.roleDataBeans || []).map((role: any) => ({
          roleId: String(role.roleId),
          roleName: role.name || role.displayName,
          displayName: role.displayName || role.name,
        }));

        // 2) Roles currently assigned to this user
        // Use getUserRoles() which returns orgIdRoleDataBeans object
        const userRolesResponse = await commerceClient.organizations.getUserRoles(user.userId, {
          langId: '-1',
        });
        
        // Extract role IDs for this organization
        const orgRoles = userRolesResponse.orgIdRoleDataBeans?.[organizationId] || [];
        const currentRoles: string[] = orgRoles.map((r: any) => String(r.roleId));

        setRoles(availableRoles);
        setAssignedRoleIds(currentRoles);
      } catch (err) {
        console.error('Failed to load roles for user', user.userId, err);
      } finally {
        setLoadingRoles(false);
      }
    };

    loadRoles();
  }, [organizationId, user.userId]);

  // Helper to get role display name from login response (AuthContext)
  // See "Role ID to Display Name Reference" section above for complete role mapping
  const getRoleDisplayName = (roleId: string): string => {
    const role = userRoles.find(r => r.roleId === roleId);
    return role?.displayName || role?.name || roleId;
  };
  
  // Alternative: Use the helper function from utils/roleHelpers.ts
  // import { getRoleDisplayName } from '@/utils/roleHelpers';
  // const displayName = getRoleDisplayName(roleId, userRoles);

  const toggleRole = async (roleId: string, isAssigned: boolean) => {
    try {
      setUpdating(true);

      if (isAssigned) {
        // Unassign role using person endpoint
        await commerceClient.organizations.unassignRoleFromUser(user.userId, {
          orgEntityId1: organizationId,
          roleId1: roleId,
        });
        setAssignedRoleIds((prev) => prev.filter((id) => id !== roleId));
      } else {
        // Assign role using person endpoint
        await commerceClient.organizations.assignRoleToUser(user.userId, {
          orgEntityId1: organizationId,
          roleId1: roleId,
        });
        setAssignedRoleIds((prev) => [...prev, roleId]);
      }
    } catch (err) {
      console.error('Failed to update role', roleId, 'for user', user.userId, err);
      // TODO: surface toast/error UI
    } finally {
      setUpdating(false);
    }
  };

  return (
    <tr className="border-b last:border-b-0">
      <td className="py-2 pr-4">{user.userId}</td>
      <td className="py-2 pr-4">{user.logonId}</td>
      <td className="py-2 pr-4">
        {[user.firstName, user.lastName].filter(Boolean).join(' ') || '—'}
      </td>
      <td className="py-2 pr-4">{user.email1 || '—'}</td>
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
        {loadingRoles ? (
          <span className="text-xs text-muted-foreground">Loading roles…</span>
        ) : (
          <div className="flex flex-wrap gap-2">
            {/* Display assigned roles using role definitions from AuthContext */}
            {assignedRoleIds.map((roleId) => (
              <span
                key={roleId}
                className="px-2 py-1 text-xs rounded-full bg-primary text-primary-foreground"
              >
                {getRoleDisplayName(roleId)}
              </span>
            ))}
            {/* Display available roles that can be assigned */}
            {roles
              .filter((role) => !assignedRoleIds.includes(role.roleId))
              .map((role) => (
                <button
                  key={role.roleId}
                  type="button"
                  disabled={updating}
                  onClick={() => toggleRole(role.roleId, false)}
                  className="inline-flex items-center rounded-full border px-2 py-1 text-xs bg-background text-foreground hover:bg-muted"
                >
                  {getRoleDisplayName(role.roleId)}
                </button>
              ))}
          </div>
        )}
      </td>
    </tr>
  );
}
```

> **Security Reminder:** Only expose role assignment UI to users with appropriate admin roles. The backend still enforces authorization, but your UI should avoid presenting actions the current user cannot perform.

---

## Step 6: Create Child Organizations

Create child organizations under a parent organization. This is useful for B2B scenarios where organizations have subsidiaries or departments.

### Complete Child Organization Creation Flow

```typescript
// src/components/org/CreateChildOrganizationForm.tsx
import { useState, useEffect } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useAuth } from '@/contexts/AuthContext';

interface CreateChildOrganizationFormProps {
  parentOrganizationId: string;
  onCancel: () => void;
  onSuccess: (organizationId: string) => void;
}

interface OrgFormData {
  orgEntityName: string;
  description?: string;
  address1?: string;
  address2?: string;
  city?: string;
  state?: string;
  country?: string;
  zipCode?: string;
  email1?: string;
  phone1?: string;
  administratorFirstName?: string;
  administratorLastName?: string;
  selectedRoles: Record<string, boolean>;
}

export function CreateChildOrganizationForm({
  parentOrganizationId,
  onCancel,
  onSuccess,
}: CreateChildOrganizationFormProps) {
  const { activeOrganizationId } = useAuth();
  const [formData, setFormData] = useState<OrgFormData>({
    orgEntityName: '',
    selectedRoles: {},
  });
  const [availableRoles, setAvailableRoles] = useState<any[]>([]);
  const [creating, setCreating] = useState(false);
  const [error, setError] = useState<string | null>(null);

  // Load available roles for the parent organization
  useEffect(() => {
    const loadRoles = async () => {
      try {
        const roles = await commerceClient.organizations.getAvailableRoles(parentOrganizationId, {
          langId: '-1',
        });
        setAvailableRoles(roles.roleDataBeans || []);
      } catch (err) {
        console.error('Failed to load available roles', err);
      }
    };
    loadRoles();
  }, [parentOrganizationId]);

  const handleSubmit = async (event: React.FormEvent) => {
    event.preventDefault();
    setCreating(true);
    setError(null);

    try {
      // Create the child organization
      const response = await commerceClient.organizations.registerOrganization({
        orgEntityName: formData.orgEntityName,
        description: formData.description || '',
        parentMemberId: parentOrganizationId, // ✅ Required for child organizations
        orgEntityType: 'O', // "O" = Organization
        administratorFirstName: formData.administratorFirstName || '',
        administratorLastName: formData.administratorLastName || '',
        email1: formData.email1 || '',
        address1: formData.address1 || '',
        address2: formData.address2 || '',
        city: formData.city || '',
        state: formData.state || '',
        country: formData.country || '',
        zipCode: formData.zipCode || '',
        phone1: formData.phone1 || '',
        addToRegisteredCustomersGroup: 'true',
        selectedRoles: formData.selectedRoles,
      });

      // Response includes orgEntityId (the new organization's ID)
      onSuccess(response.orgEntityId);
    } catch (err: any) {
      console.error('Failed to create child organization', err);
      setError(
        err?.message || 'Unable to create child organization. Please check your input and try again.'
      );
    } finally {
      setCreating(false);
    }
  };

  const toggleRole = (roleId: string) => {
    setFormData((prev) => ({
      ...prev,
      selectedRoles: {
        ...prev.selectedRoles,
        [roleId]: !prev.selectedRoles[roleId],
      },
    }));
  };

  return (
    <div className="bg-white border rounded-lg p-6 shadow-sm">
      <h2 className="text-2xl font-semibold mb-6">Create Child Organization</h2>

      {error && (
        <div className="mb-4 rounded-md bg-destructive/10 text-destructive px-4 py-3 text-sm">
          {error}
        </div>
      )}

      <form onSubmit={handleSubmit} className="space-y-6">
        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div className="md:col-span-2">
            <label className="block text-sm font-medium mb-1">
              Organization Name <span className="text-destructive">*</span>
            </label>
            <input
              type="text"
              required
              className="w-full border rounded-md px-3 py-2"
              value={formData.orgEntityName}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, orgEntityName: e.target.value }))
              }
              placeholder="Enter organization name"
            />
          </div>

          <div className="md:col-span-2">
            <label className="block text-sm font-medium mb-1">Description</label>
            <textarea
              className="w-full border rounded-md px-3 py-2"
              rows={3}
              value={formData.description}
              onChange={(e) =>
                setFormData((prev) => ({ ...prev, description: e.target.value }))
              }
              placeholder="Organization description"
            />
          </div>
        </div>

        <div className="border-t pt-6">
          <h3 className="text-lg font-semibold mb-4">Contact Information</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-sm font-medium mb-1">Address Line 1</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.address1}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, address1: e.target.value }))
                }
              />
            </div>

            <div>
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
              <label className="block text-sm font-medium mb-1">City</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.city}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, city: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">State/Province</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.state}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, state: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">ZIP/Postal Code</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.zipCode}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, zipCode: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">Country</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.country}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, country: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">Email</label>
              <input
                type="email"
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
          </div>
        </div>

        <div className="border-t pt-6">
          <h3 className="text-lg font-semibold mb-4">Administrator</h3>
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-sm font-medium mb-1">First Name</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.administratorFirstName}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, administratorFirstName: e.target.value }))
                }
              />
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">Last Name</label>
              <input
                type="text"
                className="w-full border rounded-md px-3 py-2"
                value={formData.administratorLastName}
                onChange={(e) =>
                  setFormData((prev) => ({ ...prev, administratorLastName: e.target.value }))
                }
              />
            </div>
          </div>
        </div>

        <div className="border-t pt-6">
          <h3 className="text-lg font-semibold mb-4">Assign Roles</h3>
          <p className="text-sm text-muted-foreground mb-4">
            Select roles to assign to this organization. Roles can be managed after creation.
          </p>
          <div className="space-y-2">
            {availableRoles.map((role) => (
              <label
                key={role.roleId}
                className="flex items-center gap-3 p-3 border rounded-lg cursor-pointer hover:bg-muted/50"
              >
                <input
                  type="checkbox"
                  checked={formData.selectedRoles[String(role.roleId)] || false}
                  onChange={() => toggleRole(String(role.roleId))}
                  className="rounded"
                />
                <div>
                  <div className="font-medium">{role.displayName || role.name}</div>
                  {role.description && (
                    <div className="text-xs text-muted-foreground">{role.description}</div>
                  )}
                </div>
              </label>
            ))}
            {availableRoles.length === 0 && (
              <p className="text-sm text-muted-foreground">No roles available for assignment.</p>
            )}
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
            disabled={creating || !formData.orgEntityName}
            className="px-4 py-2 text-sm rounded-md bg-primary text-primary-foreground hover:bg-primary/90 disabled:opacity-60"
          >
            {creating ? 'Creating…' : 'Create Organization'}
          </button>
        </div>
      </form>
    </div>
  );
}
```

### Integration Example

Add child organization creation to your organization management page:

```typescript
// Update src/pages/OrgAdminPage.tsx
import { useState } from 'react';
import { OrganizationDetails } from '@/components/org/OrganizationDetails';
import { EditOrganizationForm } from '@/components/org/EditOrganizationForm';
import { CreateChildOrganizationForm } from '@/components/org/CreateChildOrganizationForm';

export function OrgAdminPage() {
  // ... existing state ...
  const [viewMode, setViewMode] = useState<'view' | 'edit' | 'create'>('view');

  return (
    <div className="container mx-auto py-8 space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-3xl font-bold">Organization Administration</h1>
        {viewMode === 'view' && state.currentOrgId && (
          <button
            onClick={() => setViewMode('create')}
            className="px-4 py-2 text-sm rounded-md bg-primary text-primary-foreground hover:bg-primary/90"
          >
            Create Child Organization
          </button>
        )}
      </div>
      
      <OrgSelector
        orgs={state.entitledOrgs}
        currentOrgId={state.currentOrgId}
        onChange={(orgId) => {
          setState((prev) => ({ ...prev, currentOrgId: orgId }));
          setViewMode('view'); // Reset to view mode when org changes
        }}
      />
      
      {state.currentOrgId && (
        <>
          {viewMode === 'view' && (
            <OrganizationDetails
              organizationId={state.currentOrgId}
              onEdit={() => setViewMode('edit')}
            />
          )}
          {viewMode === 'edit' && (
            <EditOrganizationForm
              organizationId={state.currentOrgId}
              onCancel={() => setViewMode('view')}
              onSuccess={() => {
                setViewMode('view');
                // Optionally refresh org list
              }}
            />
          )}
          {viewMode === 'create' && (
            <CreateChildOrganizationForm
              parentOrganizationId={state.currentOrgId}
              onCancel={() => setViewMode('view')}
              onSuccess={(newOrgId) => {
                setViewMode('view');
                // Optionally switch to the new organization or refresh the list
                setState((prev) => ({ ...prev, currentOrgId: newOrgId }));
              }}
            />
          )}
        </>
      )}
      {state.currentOrgId && <OrgUsersSection organizationId={state.currentOrgId} />}
    </div>
  );
}
```

### Key Points for Child Organization Creation

1. **Parent Organization ID**: Always include `parentMemberId` in the request to create a child organization
2. **Role Assignment**: Use `selectedRoles` object with role IDs as keys and `true` values (e.g., `{"-31": true, "-24": true}`)
3. **Organization Type**: Set `orgEntityType: "O"` for standard organizations
4. **Response**: The response includes `orgEntityId` which is the new organization's ID
5. **Address Creation**: The API automatically creates an address record and returns `addressId`

### Creating Root Organizations

To create a root organization (not a child), simply omit the `parentMemberId` field:

```typescript
const response = await commerceClient.organizations.registerOrganization({
  orgEntityName: 'Root Organization',
  description: 'Top-level organization',
  // parentMemberId: undefined, // ✅ Omit for root organizations
  orgEntityType: 'O',
  // ... other fields
});
```

> **Note**: Root organizations are typically created via Commerce administration tools. Child organizations can be created by organization administrators through the storefront.

---

## ✅ Integration Checklist

- [ ] **Step 0**: User roles are fetched and stored during login using direct fetch (SDK workaround)
- [ ] **Step 0**: Roles are stored in AuthContext and available throughout the app
- [ ] **Step 2**: AuthContext stores `activeOrganizationId` from context data after login
- [ ] **Step 2**: `OrgAdminPage` uses `organizationsICanAdmin` query (NOT `getEntitledOrganizations()`)
- [ ] **Step 2**: Organization ID is stored in AuthContext and available throughout app
- [ ] **Step 2a**: OrganizationOverview uses `organizationsICanAdmin` query (not fetch by ID)
- [ ] Org Admin route is protected and only visible to admin roles  
- [ ] Org selector allows admins to switch between organizations they can manage  
- [ ] Organization details view loads with `IBM_Organization_Details` profile and displays all relevant fields  
- [ ] **Step 3**: Organization edit form does NOT send `organizationName` in PUT request (only `orgEntityName`)
- [ ] **Step 3**: Form fields are synchronized (Organization Name and Entity Name)
- [ ] Organization edit form loads existing data and successfully updates via `updateOrganization`  
- [ ] Users list for selected org loads correctly and handles empty/large orgs  
- [ ] **Step 5**: Role display in organization user management uses role definitions from login response (AuthContext)
- [ ] **Step 5**: RoleIds are mapped to role definitions from `rolesWithDetails` for consistent display names
- [ ] **Role Helper**: `getRoleDisplayName()` helper function is implemented or role mapping is handled consistently
- [ ] **Role Display**: All role displays use display names (not role IDs) - see "Role ID to Display Name Reference" section
- [ ] Role assignment UI uses `assignRole` / `unassignRole` actions and surfaces errors  
- [ ] **Step 6**: Child organization creation form uses `registerOrganization()` with `parentMemberId`
- [ ] **Step 6**: Child organization creation includes role assignment via `selectedRoles` object
- [ ] **Step 6**: Available roles are loaded using `getAvailableRoles()` before organization creation
- [ ] **Step 6**: Organization creation response is handled correctly (orgEntityId, addressId)
- [ ] (Optional) Root organization creation is implemented or intentionally omitted  
- [ ] All B2B org actions are behind proper auth/role checks and follow `FRONTEND_CURSORRULES`  

For low‑level API details (query params, request/response samples), see:  
`docs/cheatsheets/user-org-api-cheatsheet.md`.

