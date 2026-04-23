# HCL Commerce Frontend Implementation Cookbook

This cookbook provides step-by-step guides for implementing HCL Commerce features in frontend applications. Each guide includes complete code examples, critical requirements, and common issue solutions.

> **📋 Important**: These cookbooks are designed to work with `FRONTEND_CURSORRULES`, which contains general setup instructions and critical rules that apply across all features. Each cookbook focuses on feature-specific implementation details.
> 
> **Before starting any implementation:**
> 1. Review `FRONTEND_CURSORRULES` for general setup (commerce client, image helper, proxy configuration)
> 2. Complete the setup steps in `FRONTEND_CURSORRULES`
> 3. Then follow the specific cookbook for your feature

## 📚 Available Cookbooks

### 🚀 Foundation & Setup
1. **[Setup & Configuration](01-setup-and-configuration.md)** - Environment setup, SDK installation, proxy configuration
2. **[Implementation Roadmap](02-implementation-roadmap.md)** - Recommended order, critical rules, mock data replacement

### 🛍️ Core Shopping Features  
3. **[Categories Implementation](03-categories-implementation.md)** - Navigation structure, category transformation
4. **[Category Pages (PLP)](04-category-pages-plp.md)** - Product listing with facets and pagination
5. **[Product Detail Pages (PDP)](05-product-detail-pages-pdp.md)** - Single product view with variants
6. **[Inventory Management](06-inventory-implementation.md)** - Stock status on PLP and PDP
7. **[Search Implementation](07-search-implementation.md)** - Product search with facets

### 👤 User & Cart Features
8. **[Authentication](08-authentication-implementation.md)** - Login/logout with session persistence
8b. **[Account & Profile](08b-account-profile-implementation.md)** - User profile and account page
8c. **[Order History](08c-order-history-implementation.md)** - Past orders with 2-step pattern
8d. **[Address Book](08d-address-book-implementation.md)** - Manage saved addresses (B2C)
8d. **[B2B Address Book](08d-b2b-address-book-implementation.md)** - Manage saved addresses for B2B (uses dedicated contact endpoints)
9. **[Cart & Add to Cart](09-cart-implementation.md)** - Shopping cart functionality
10. **[Checkout Flow](10-checkout-implementation.md)** - Complete order submission

### ❤️ Advanced & B2B Features
8e. **[Wishlists](08e-wishlists-implementation.md)** - Favorites/wishlist functionality
11. **[Store Locator](11-store-locator-implementation.md)** - Find stores by location, coordinates, and attributes
12. **[E-Spot Product Recommendations](12-espot-product-recommendations-implementation.md)** - Featured products, cross-sell, up-sell recommendations
13. **[Requisition Lists (B2B)](15-b2b-requisition-lists-implementation.md)** - Saved B2B shopping lists with private/shared status and copy-to-cart
14. **[B2B Contracts & Contract-Aware Pricing](14-b2b-contracts-pricing-implementation.md)** - B2B login context initialization (context data, entitled orgs, eligible contracts), contract selection & entitled pricing
15. **[B2B Organizations & User Management](13-b2b-organizations-implementation.md)** - Buyer org admin, users, and roles
15b. **[B2B Buyer/User Management](13b-b2b-buyer-management.md)** - Manage buyers/users in organizations (list, view, edit user details, manage roles)

## 🔄 Recommended Implementation Order

Follow this sequence for best results:

### Phase 1: Foundation (Required First)
1. **Setup & Configuration** - MUST complete before any integration
2. **Implementation Roadmap** - Review critical rules and patterns

### Phase 2: Browsing (No Authentication Required)
3. **Categories** - Navigation structure
4. **Category Pages** - Product listing with facets  
5. **Product Detail Pages** - Product view with variants
6. **Inventory** - Stock status integration
7. **Search** - Product search functionality

### Phase 3: User Features
8. **Authentication** - User login/session management
8b. **Account & Profile** - User profile and account page display
8c. **Order History** - Past orders view with 2-step pattern
8d. **Address Book** - Manage saved addresses (B2C) or **B2B Address Book** (B2B - uses dedicated contact endpoints)
9. **Cart & Add to Cart** - Shopping cart functionality

### Phase 4: Purchase Flow
10. **Checkout** - Order submission workflow

### Phase 5: B2B Features (Optional)
8d. **B2B Address Book** - Manage saved addresses using dedicated contact endpoints (addContact, deleteContact)
13. **Requisition Lists (B2B)** - Saved lists & copy-to-cart
14. **B2B Contracts & Contract-Aware Pricing** - B2B login context (context data, entitled orgs, eligible contracts), contract selection & entitled pricing
15. **Organizations & User Management (B2B)** - Buyer org admin & roles
15b. **Buyer/User Management (B2B)** - List, view, and edit users in organizations

### Phase 6: Enhanced Features
8e. **Wishlists** - Save favorites functionality
11. **Store Locator** - Find stores by location, coordinates, and attributes
12. **E-Spot Product Recommendations** - Featured products, cross-sell, up-sell recommendations

## ⚠️ Critical Success Factors

### Before You Start
- ✅ Review **FRONTEND_CURSORRULES** for general setup and critical rules
- ✅ Complete **Setup & Configuration** cookbook first
- ✅ Read **Implementation Roadmap** for implementation order
- ✅ Set up environment variables correctly
- ✅ Configure Vite proxy for development

### Key Integration Patterns
> **Note**: These are general patterns. See `FRONTEND_CURSORRULES` for complete rules and each cookbook for feature-specific details.

- **Image Handling**: Always use `getCommerceImageUrl()` helper (see `FRONTEND_CURSORRULES`)
- **Price Formatting**: Always use `formatPrice()` from SDK (see `FRONTEND_CURSORRULES`)
- **Category Data**: Preserve both `id` AND `uniqueID` fields (see Categories cookbook)
- **API Calls**: Use numeric `uniqueID` for commerce APIs, never names (see `FRONTEND_CURSORRULES`)
- **Navigation**: Pass category data via React Router state (see Categories cookbook)
- **Session**: Persist authentication tokens in localStorage (see `FRONTEND_CURSORRULES` and Auth cookbook)

### Common Pitfalls to Avoid
- ❌ Don't use category names in API calls (use uniqueID)
- ❌ Don't display raw price values (always format)
- ❌ Don't pass product partNumbers to wishlist APIs (use SKU partNumbers)
- ❌ Don't skip product details fetch for inventory (3-step process required)
- ❌ Don't hardcode facet values (use SDK utilities)
- ❌ Don't use eSpot prices directly (always enrich with Products API for contract pricing)

## 🛠️ SDK Features Used

Each cookbook leverages the HCL Commerce SDK:

- **Client Setup**: `createCommerceClient()`
- **Image URLs**: `getCommerceImageUrl()`
- **Price Formatting**: `formatPrice()`, `formatPriceValue()`
- **Facet Utilities**: `buildFacetParams()`, `formatPriceRangeLabel()`
- **API Methods**: Products, categories, cart, auth, orders, inventory, store locator, eSpot

## 📋 Integration Checklist Template

For each feature implementation:

- ✅ Read the specific cookbook guide
- ✅ Follow step-by-step instructions
- ✅ Complete integration checklist in guide
- ✅ Test common scenarios
- ✅ Handle error cases
- ✅ Review common issues section

## 🚨 Getting Help

If you encounter issues:

1. **Check the specific cookbook** for common issues & solutions
2. **Review critical rules** in `FRONTEND_CURSORRULES` (general rules) and Implementation Roadmap
3. **Verify environment setup** in Setup & Configuration guide and `FRONTEND_CURSORRULES`
4. **Check SDK documentation** for API details

## 🎯 Quick Start

**New to HCL Commerce integration?**

1. Start with [Setup & Configuration](01-setup-and-configuration.md)
2. Review [Implementation Roadmap](02-implementation-roadmap.md)  
3. Begin with [Categories Implementation](03-categories-implementation.md)
4. Follow the recommended order above

**Need a specific feature?**

Jump directly to the relevant cookbook guide, but ensure you have completed the setup and configuration first.

---

*This cookbook is designed for use with agent-assisted IDEs like GitHub Copilot, Google Duet AI, and Cursor. Each guide provides complete, copy-paste ready code examples with detailed explanations.*
