# B2B Contracts & Contract-Aware Pricing Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`) with `VITE_CONTRACTID` configured
> - Categories, PLP, PDP, and Inventory implemented (`03–07` cookbooks)
> - Authentication, Cart, and Checkout implemented (`08–10` cookbooks)
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Using **entitled prices** (contract prices) vs **display prices** (list prices)
> - Never hardcoding prices in frontend components
> - Handling multiple contracts per user (B2B)

## 💼 IMPLEMENT CONTRACT-AWARE PRICING (B2B)

**User Command**:  
- "make PLP/PDP use contract pricing"  
- "support contract selection for B2B buyers"  
- "wire contractId into all price and cart calls"

### What You’ll Build

- A **contract-aware client configuration** that sets a default `contractId`  
- Optional **contract switcher UI** for B2B buyers with multiple contracts  
- Consistent use of `contractId` across:
  - Product pricing (PLP, PDP, search, recommendations)
  - Cart & checkout
  - Requisition lists (when copying to cart)

---

## 🔑 Critical Concepts (Contracts)

- **Entitled vs Display Prices**
  - `/price` (entitled prices) → contract-aware, user-specific pricing
  - `/display_price` → list prices based on price rules (not contract-specific)
- **Default Contract**
  - The SDK client supports `contractId` in `CommerceConfig`
  - All `PriceAPI` and `CartAPI` calls default to this `contractId` unless overridden
- **Multiple Contracts**
  - B2B buyers may have multiple contracts; you can override `contractId` per call
  - Switching contracts should trigger **re-pricing** across PLP, PDP, cart, checkout

---

## Step 1: Confirm Contract-Aware Client Configuration

Your commerce client should already include a `contractId` from environment variables.

```typescript
// src/lib/commerce.ts (excerpt)
import { createCommerceClient } from 'hcl-commerce-api-sdk';

export const commerceClient = createCommerceClient({
  hostUrl: import.meta.env.VITE_HOST_URL,
  transactionContext: import.meta.env.VITE_TRANSACTION_CONTEXT,
  searchContext: import.meta.env.VITE_SEARCH_CONTEXT,
  storeId: import.meta.env.VITE_STOREID,
  catalogId: import.meta.env.VITE_CATALOGID,
  contractId: import.meta.env.VITE_CONTRACTID, // ✅ Default contract
  langId: import.meta.env.VITE_LANGID || '-1',
  currency: 'USD',
  useProxy: true,
});
```

> **Rule**: For most storefronts, set `VITE_CONTRACTID` to the default B2B contract for the site (or the "Default Contract" for B2C).

---

## Step 1b: Initialize B2B Context After Login

When a B2B user logs in, you should fetch their context data, entitled organizations, and eligible contracts. This information is critical for:
- Understanding which organization the user belongs to
- Knowing which contracts they can use
- Setting up the correct contract context for pricing

### Fetch User Context Data

The context data API provides comprehensive information about the user's session, including entitlement information, active organization, and trading agreements.

```typescript
// After successful login
const contextData = await commerceClient.auth.getContextData();

// Access key information:
const activeOrgId = contextData.entitlement?.activeOrganizationId;
const eligibleContractIds = contextData.entitlement?.eligibleTradingAgreementIds || [];
const currentContractIds = contextData.entitlement?.currentTradingAgreementIds || [];
const catalogId = contextData.catalog?.catalogId;
const currency = contextData.globalization?.currency || contextData.globalization?.preferredCurrency;
```

**Response Structure:**
```typescript
{
  audit: { personalizationId: "..." },
  catalog: { catalogId: 10501, masterCatalog: false },
  globalization: {
    preferredCurrency: "USD",
    languageId: -1,
    currency: "USD",
    preferredLanguageId: -1
  },
  entitlement: {
    eligibleTradingAgreementIds: [4000000000000000006, 4000000000000000005],
    hostingContractId: -11006,
    currentTradingAgreementIds: [4000000000000000006, 4000000000000000005],
    activeOrganizationId: 7333333333333342336,
    sessionTradingAgreementIds: null
  },
  activityToken: { activityId: 59513 },
  isPartiallyAuthenticated: false,
  basicInfo: {
    runAsId: 60,
    callerId: 60,
    registerType: "R",
    storeId: 12,
    channelId: -4
  }
}
```

### Fetch Entitled Organizations

Get the list of organizations the buyer is entitled to access. This is useful for organization switching or displaying the user's organizational context.

```typescript
const entitledOrgsResponse = await commerceClient.organizations.getEntitledOrganizations({
  accountCheck: true,
  langId: '-1',
});

const entitledOrgs = entitledOrgsResponse.entitledOrganizations || [];
// Example: [{ organizationId: 7333333333333342336, organizationName: "rossidemo2", displayName: "rossidemo2", ... }]
```

**Response Structure:**
```typescript
{
  entitledOrganizations: [
    {
      organizationId: 7333333333333342336,
      organizationName: "rossidemo2",
      displayName: "rossidemo2",
      distinguishedName: "o=rossidemo2,o=root organization",
      memberId: 7333333333333342336
    }
  ],
  accountCheck: true
}
```

### Fetch Eligible Contracts

Get the contracts the buyer has available. This returns a map of contract IDs to contract names.

```typescript
const contractsResponse = await commerceClient.price.getEligibleContracts({
  langId: '-1',
});

const contracts = contractsResponse.contracts || {};
// Example: { "4000000000000000006": "Standard Lighting Contract", "4000000000000000005": "2025 Fasteners 15% Volume" }
```

**Response Structure:**
```typescript
{
  contracts: {
    "4000000000000000006": "Standard Lighting Contract",
    "4000000000000000005": "2025 Fasteners 15% Volume"
  }
}
```

### Complete Login Flow Example

Here's how to integrate all three APIs into your login flow:

```typescript
// src/hooks/useAuth.ts or similar
import { commerceClient } from '@/lib/commerce';

export async function handleB2BLogin(logonId: string, logonPassword: string) {
  // 1) Perform login
  const loginResponse = await commerceClient.auth.loginRegisteredUser(logonId, logonPassword);
  
  // 2) Fetch context data (includes entitlement info)
  const contextData = await commerceClient.auth.getContextData({
    langId: '-1',
  });
  
  // 3) Get current contract ID from context (first eligible contract or default)
  const currentContractId = 
    contextData.entitlement?.currentTradingAgreementIds?.[0] ||
    contextData.entitlement?.eligibleTradingAgreementIds?.[0] ||
    import.meta.env.VITE_CONTRACTID;
  
  // 4) Fetch context data WITH contract ID (ensures contract-specific context)
  const contextDataWithContract = await commerceClient.auth.getContextData({
    contractId: String(currentContractId),
    langId: '-1',
  });
  
  // 5) Fetch entitled organizations
  const entitledOrgsResponse = await commerceClient.organizations.getEntitledOrganizations({
    accountCheck: true,
    langId: '-1',
  });
  
  // 6) Fetch eligible contracts
  const contractsResponse = await commerceClient.price.getEligibleContracts({
    langId: '-1',
  });
  
  // 7) Fetch categories WITH contract ID (contract-aware categories)
  const categoriesResponse = await commerceClient.categories.getCategories({
    depthAndLimit: '11,11', // Adjust depth as needed
    contractId: String(currentContractId),
    langId: '-1',
  });
  
  // 8) Store in your auth context/state
  return {
    user: loginResponse,
    contextData: contextDataWithContract,
    organizations: entitledOrgsResponse.entitledOrganizations || [],
    contracts: contractsResponse.contracts || {},
    categories: categoriesResponse.contents || [],
    activeOrgId: contextDataWithContract.entitlement?.activeOrganizationId,
    currentContractId: String(currentContractId),
    eligibleContractIds: contextDataWithContract.entitlement?.eligibleTradingAgreementIds || [],
  };
}
```

> **Note**: These APIs require authentication (WCToken/WCTrustedToken), so they should be called **after** a successful login. The SDK automatically includes these tokens in authenticated requests.

> **Important**: The Categories API automatically uses `config.contractId` from your commerce client configuration (just like the Products API). You can still explicitly pass `contractId` to override the default. This ensures contract-aware category visibility and pricing by default.
> 
> **Authentication**: When `contractId` is present (either from config or explicitly passed), the SDK automatically includes authentication tokens (WCToken, WCTrustedToken) in the request headers. This is required by HCL Commerce for contract-aware API calls to search context endpoints. The SDK handles this automatically - you don't need to manually pass tokens.

---

## Step 2: Create a Contract Context (Optional but Recommended)

For B2B buyers with multiple contracts, expose a simple **ContractContext**.

```typescript
// src/contexts/ContractContext.tsx
import { createContext, useContext, useEffect, useState, ReactNode } from 'react';
import { commerceClient } from '@/lib/commerce';

interface ContractInfo {
  contractId: string;
  name?: string;
  description?: string;
  isDefault?: boolean;
}

interface ContractContextValue {
  currentContractId: string | null;
  contracts: ContractInfo[];
  loading: boolean;
  setContractId: (contractId: string) => void;
}

const ContractContext = createContext<ContractContextValue | undefined>(undefined);

export function useContract() {
  const context = useContext(ContractContext);
  if (!context) {
    throw new Error('useContract must be used within ContractProvider');
  }
  return context;
}

export function ContractProvider({ children }: { children: ReactNode }) {
  const [contracts, setContracts] = useState<ContractInfo[]>([]);
  const [currentContractId, setCurrentContractId] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const initContracts = async () => {
      try {
        setLoading(true);

        // 1) Load eligible contracts for current user
        const response = await commerceClient.price.getEligibleContracts({
          langId: '-1',
        });

        // Convert contracts map to array format
        const contractsMap = response.contracts || {};
        const list: ContractInfo[] = Object.entries(contractsMap).map(([contractId, name]) => ({
          contractId: String(contractId),
          name: String(name),
          isDefault: contractId === import.meta.env.VITE_CONTRACTID,
        }));

        setContracts(list);

        // 2) Pick initial contract
        // Prefer the first contract from context data if available, otherwise use env default
        const defaultContract =
          list.find((c) => c.isDefault) || 
          list.find((c) => c.contractId === import.meta.env.VITE_CONTRACTID) ||
          list[0];

        setCurrentContractId(defaultContract?.contractId ?? import.meta.env.VITE_CONTRACTID ?? null);
      } catch (error) {
        console.error('Failed to load contracts', error);
        setContracts([]);
        setCurrentContractId(import.meta.env.VITE_CONTRACTID ?? null);
      } finally {
        setLoading(false);
      }
    };

    initContracts();
  }, []);

  const setContractId = async (contractId: string) => {
    try {
      // 1) Switch contract on server
      await commerceClient.auth.switchContract({
        contractId,
        langId: '-1',
      });

      // 2) Refresh context data with new contract
      const contextData = await commerceClient.auth.getContextData({
        contractId,
        langId: '-1',
      });

      // 3) Update local state
      setCurrentContractId(contractId);
      
      // 4) Persist to localStorage for session continuity
      window.localStorage.setItem('commerce:contractId', contractId);

      // 5) Optionally refresh categories with new contract (if using contract-aware categories)
      // This ensures categories reflect contract-specific visibility/pricing
      // await commerceClient.categories.getCategories({ contractId, langId: '-1' });
    } catch (error) {
      console.error('Failed to switch contract', error);
      throw error; // Re-throw so UI can handle error
    }
  };

  const value: ContractContextValue = {
    currentContractId,
    contracts,
    loading,
    setContractId,
  };

  return <ContractContext.Provider value={value}>{children}</ContractContext.Provider>;
}
```

Wrap your app:

```typescript
// src/main.tsx or App.tsx
import { ContractProvider } from '@/contexts/ContractContext';

function App() {
  return (
    <ContractProvider>
      {/* existing providers: AuthProvider, CartProvider, Router, etc. */}
    </ContractProvider>
  );
}
```

---

## Step 3: Add a Contract Switcher UI

Expose a simple dropdown in the header so B2B buyers can switch contracts.

```typescript
// src/components/ContractSwitcher.tsx
import { useContract } from '@/contexts/ContractContext';

export function ContractSwitcher() {
  const { contracts, currentContractId, loading, setContractId } = useContract();

  if (loading || !contracts.length) return null;

  return (
    <div className="flex items-center gap-2 text-sm">
      <span className="text-muted-foreground">Contract:</span>
      <select
        className="border rounded-md px-2 py-1 bg-background text-sm"
        value={currentContractId ?? ''}
        onChange={(e) => setContractId(e.target.value)}
      >
        {contracts.map((c) => (
          <option key={c.contractId} value={c.contractId}>
            {c.name || c.contractId}
          </option>
        ))}
      </select>
    </div>
  );
}
```

Add to your header layout:

```tsx
// src/components/Header.tsx (excerpt)
import { ContractSwitcher } from '@/components/ContractSwitcher';

export function Header() {
  return (
    <header className="border-b bg-background">
      <div className="container mx-auto flex items-center justify-between py-4">
        {/* left: logo / nav */}
        <div className="flex items-center gap-4">{/* ... */}</div>

        {/* right: actions */}
        <div className="flex items-center gap-4">
          <ContractSwitcher />
          {/* CartIcon, Account menu, etc. */}
        </div>
      </div>
    </header>
  );
}
```

---

## Step 4: Make PLP & PDP Use Contract-Aware Pricing

For B2B stores, the Products API returns contract-aware pricing when you pass `contractId`. The response includes both:
- **Display prices** (`usage: "Display"`) - List prices
- **Offer prices** (`usage: "Offer"`, `contractId: "..."`) - Contract-specific prices

### Using Products API with ContractId

The Products API automatically includes `contractId` from your client config (as does the Categories API), but you can override it:

> **Important**: When `contractId` is present (either from config or explicitly passed), the SDK automatically includes authentication tokens (WCToken, WCTrustedToken) in the request headers. This is required by HCL Commerce for contract-aware API calls to search context endpoints (`/search/resources/api/v2/*`). The SDK handles this automatically - you don't need to manually pass tokens.

```typescript
// In PLP (Category Pages)
const productsResponse = await commerceClient.products.getProductsByCategory({
  categoryId: numericCategoryId,
  limit: 12,
  offset: (currentPage - 1) * 12,
  contractId: currentContractId ?? config.contractId,  // ✅ Pass contractId
  currency: config.currency,
  langId: config.langId,
  profileName: 'HCL_V2_findProductsByCategoryWithPriceRange',
});

// In PDP (Product Detail Pages)
const productResponse = await commerceClient.products.getProductsByPartNumber(partNumber, {
  contractId: currentContractId ?? config.contractId,  // ✅ Pass contractId
  currency: config.currency,
  langId: config.langId,
});
```

### Extracting Contract Prices from Products API Response

The Products API response includes prices in the `price` array:

```typescript
// Product price structure from Products API
product.price = [
  {
    "usage": "Display",
    "description": "L",
    "currency": "USD",
    "value": "25.0"  // List price
  },
  {
    "usage": "Offer",
    "contractId": "4000000000000000005",
    "description": "I",
    "currency": "USD",
    "value": "19.55"  // Contract price
  }
];

// Extract contract price (preferred for B2B)
const contractPrice = product.price?.find(
  (p) => p.usage === "Offer" && p.contractId === currentContractId
)?.value;

// Fallback to display price if no contract price
const displayPrice = product.price?.find((p) => p.usage === "Display")?.value;
const finalPrice = contractPrice || displayPrice;
```

### Alternative: Using Price API for Entitled Prices

You can also use the dedicated Price API for more detailed pricing information (see original Step 4 below).

```typescript
// src/services/pricing.ts
import { commerceClient } from '@/lib/commerce';
import { useContract } from '@/contexts/ContractContext';

export async function getEntitledPricesForPartNumbers(
  partNumbers: string[],
  options?: { contractId?: string; currency?: string }
) {
  const config = commerceClient.getConfig();

  const response = await commerceClient.price.getEntitledPricesByPartNumbers({
    partNumber: partNumbers,
    contractId: options?.contractId ?? config.contractId,
    currency: options?.currency ?? config.currency,
    checkEntitlement: true,
    profileName: 'IBM_Store_EntitledPrice_All',
  });

  const map = new Map<string, number>();

  (response.EntitledPrice || []).forEach((row: any) => {
    const pn = row.partNumber;
    const unit = Array.isArray(row.UnitPrice) ? row.UnitPrice[0] : row.UnitPrice?.['1.0'];
    const value = Number(unit?.price?.value ?? 0);
    if (pn && !Number.isNaN(value)) {
      map.set(pn, value);
    }
  });

  return map;
}
```

### Using Price API for Additional Pricing Details

If you need more detailed pricing information (quantity breaks, UOM, etc.), you can use the dedicated Price API:

```typescript
// src/services/pricing.ts
import { commerceClient } from '@/lib/commerce';
import { useContract } from '@/contexts/ContractContext';

export async function getEntitledPricesForPartNumbers(
  partNumbers: string[],
  options?: { contractId?: string; currency?: string }
) {
  const config = commerceClient.getConfig();

  const response = await commerceClient.price.getEntitledPricesByPartNumbers({
    partNumber: partNumbers,
    contractId: options?.contractId ?? config.contractId,
    currency: options?.currency ?? config.currency,
    checkEntitlement: true,
    profileName: 'IBM_Store_EntitledPrice_All',
  });

  const map = new Map<string, number>();

  (response.EntitledPrice || []).forEach((row: any) => {
    const pn = row.partNumber;
    const unit = Array.isArray(row.UnitPrice) ? row.UnitPrice[0] : row.UnitPrice?.['1.0'];
    const value = Number(unit?.price?.value ?? 0);
    if (pn && !Number.isNaN(value)) {
      map.set(pn, value);
    }
  });

  return map;
}
```

> **Note**: For most B2B implementations, using `contractId` with the Products API (as shown above) is sufficient and more efficient, as it returns contract prices directly in the product response. Use the Price API when you need additional pricing details like quantity breaks or UOM-specific pricing.

---

## Step 5: Ensure Cart & Checkout Respect Contract

Your cart and checkout cookbooks already show adding `contractId` when adding items to cart.

Confirm your **Add to Cart** hook includes `contractId`:

```typescript
// src/hooks/useAddToCart.ts (excerpt)
import { useContract } from '@/contexts/ContractContext';

export function useAddToCart() {
  const { currentContractId } = useContract();
  // ...

  const addToCart = async (skuPartNumber: string, quantity: number = 1) => {
    // ...
    await commerceClient.cart.addOrderItem({
      orderId: '.',
      x_calculateOrder: '1',
      x_calculationUsage: '-1,-2,-3,-4,-5,-6,-7',
      x_inventoryValidation: true,
      orderItem: [
        {
          partNumber: skuPartNumber,
          quantity: String(quantity),
          contractId: currentContractId ?? import.meta.env.VITE_CONTRACTID, // ✅ contract-aware
        },
      ],
    });
    // ...
  };
}
```

> **Rule**: Any API that accepts `contractId` (cart, price, requisition list → copyToCart) should use the **current** contract from context, with a safe fallback to the default `VITE_CONTRACTID`.

---

## Step 6: Contract Changes → Re-price Key Views

When the user changes contracts, you must refresh:

1. **Switch contract on server** – Call `auth.switchContract()` to update server-side contract context
2. **Refresh context data** – Call `auth.getContextData({ contractId })` to get updated entitlement info
3. **Refresh categories** – Call `categories.getCategories({ contractId })` to get contract-aware categories
4. **PLP / Category pages** – reload products + entitled prices  
5. **PDP** – reload product pricing for selected SKU  
6. **Cart** – call `getCartDirect()` again to get recalculated totals  
7. **Checkout** – re-run `getCartDirect()`, `getUsablePaymentInfo()`, `getUsableShippingModes()`

The `setContractId` function in `ContractContext` (Step 2) already handles steps 1-2. You should also refresh categories after contract switch:

```typescript
// In your ContractContext or after contract switch
const handleContractChange = async (contractId: string) => {
  // 1) Switch contract (already in setContractId)
  await setContractId(contractId);
  
  // 2) Refresh categories with new contract
  // Note: Categories API will automatically use config.contractId if you update the client config,
  // but explicitly passing contractId ensures the correct contract is used
  const categoriesResponse = await commerceClient.categories.getCategories({
    depthAndLimit: '11,11',
    contractId, // Explicitly pass to override config default
    langId: '-1',
  });
  
  // 3) Update categories in your navigation/state
  setCategories(categoriesResponse.contents || []);
  
  // 4) Other views will auto-refresh because currentContractId changed
};
```

> **Note**: The Categories API (like Products API) automatically defaults to `config.contractId` from your commerce client. You can explicitly pass `contractId` to override the default, which is recommended when switching contracts dynamically.

Because we used `currentContractId` in data fetch hooks, changing the contract in `ContractContext` will trigger those hooks to refetch automatically.

---

## ✅ Integration Checklist

- [ ] `VITE_CONTRACTID` is configured and wired into `commerceClient`  
- [ ] **B2B Login Context**: After login, fetch and store:
  - [ ] User context data (`auth.getContextData()`) - includes entitlement, active org, trading agreements
  - [ ] User context data WITH contractId (`auth.getContextData({ contractId })`) - contract-specific context
  - [ ] Entitled organizations (`organizations.getEntitledOrganizations()`) - orgs user can access
  - [ ] Eligible contracts (`price.getEligibleContracts()`) - contracts available to user
  - [ ] Categories WITH contractId (`categories.getCategories({ contractId })`) - contract-aware categories (Categories API automatically uses config.contractId if not explicitly passed)
- [ ] (Optional) `ContractProvider` wraps the app and exposes `currentContractId`  
- [ ] Header shows `ContractSwitcher` for B2B buyers with multiple contracts  
- [ ] **Contract Switching**: When user changes contract:
  - [ ] Call `auth.switchContract({ contractId })` to update server context
  - [ ] Refresh context data with `auth.getContextData({ contractId })`
  - [ ] Refresh categories with `categories.getCategories({ contractId })`
  - [ ] Other views auto-refresh via `currentContractId` dependency
- [ ] **Products API calls include `contractId`** - All `getProductsByCategory()`, `getProductsBySearchTerm()`, and `getProductsByPartNumber()` calls pass `contractId` (Products API automatically uses config.contractId if not explicitly passed, same as Categories API)
- [ ] **Contract prices extracted from Products API response** - Use `price` array entries with `usage: "Offer"` and matching `contractId`
- [ ] PLP and PDP display contract prices from Products API (or use Price API for additional details)
- [ ] `addOrderItem` and other cart operations pass `contractId` from context or config  
- [ ] Contract changes cause PLP/PDP/cart/checkout views to **re-price** (re-fetch with new `contractId`)  

For low-level price and contract API details, see:  
`docs/cheatsheets/price-api-cheatsheet.md` and `docs/cheatsheets/miscellaneous-api-cheatsheet.md` (Contracts section).

