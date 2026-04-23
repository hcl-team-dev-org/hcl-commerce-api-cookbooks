# Categories Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Image helper wrapper created (`src/lib/imageHelpers.ts`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about category transformation, ID vs name usage, and image handling.

## 📂 IMPLEMENT CATEGORIES

**User Command**: "implement categories" OR "replace mock categories with real API"

**What to Do**:
1. Find existing category navigation component(s)
2. Identify what props it expects
3. Fetch categories: `commerceClient.categories.getCategoryTree()` (or `getCategories()` with contractId for B2B)
4. Transform response to match component props:
   - Use `category.name` for display (NEVER uniqueID or identifier)
   - Use `category.seo?.href` for links (NEVER /category/{id})
   - Prefix images: `getCommerceImageUrl(category.thumbnail)`
   - Map children recursively for nested nav

⚠️ **B2B CONTRACT-AWARE CATEGORIES**:
- **Categories API automatically uses `config.contractId`** from your commerce client (same as Products API)
- **You can explicitly pass `contractId`** to override the default when switching contracts dynamically
- **For B2B stores**: Categories API ensures contract-specific category visibility and pricing by default
- **Authentication tokens are automatically included** when `contractId` is present - SDK handles WCToken/WCTrustedToken headers automatically (required for contract-aware calls)
- **On initial login**: Fetch categories with contractId from context data (see `docs/cookbooks/14-b2b-contracts-pricing-implementation.md`)
- **After contract switch**: Refresh categories with new contractId (see contract switching flow in B2B Contracts cookbook)
- **Example**: `commerceClient.categories.getCategories({ contractId: '4000000000000000005', langId: '-1' })` (contractId is optional if set in config)

⚠️ **CRITICAL NAVIGATION REQUIREMENT**: 
**You MUST display BOTH parent categories AND their child categories in the navigation menu.**
- Parent categories should be visible in the main navigation
- Child categories MUST be displayed under their parent categories
- **Desktop**: Use hover/dropdown menus to show child categories when hovering over parent categories
- **Desktop hover UX**: Keep the child menu open while the cursor moves into the submenu and until a child category is clicked (add a small mouseleave delay or focus trap so it doesn’t vanish on slight mouse movement)
- **Mobile**: Use expandable/collapsible sections to show child categories when parent is tapped
- **DO NOT** implement navigation that only shows parent categories - child categories are required!

## Data Transformation

⚠️ **CRITICAL**: You MUST preserve BOTH `id` AND `uniqueID` fields:
- `id: cat.uniqueID` - For React keys in .map() operations
- `uniqueID: cat.uniqueID` - For API calls (DO NOT OMIT THIS!)

**Why Both Are Needed:**
- React requires `id` for the `key` prop
- HCL Commerce APIs require the numeric `uniqueID` for categoryId parameters
- Navigation passes the transformed category object via state
- CategoryPage extracts `categoryFromState?.uniqueID` for API calls
- **Without `uniqueID` preserved, CategoryPage cannot make API calls!**

```typescript
const transformCategory = (cat: Category) => ({
  id: cat.uniqueID,                           // ✅ For React key
  uniqueID: cat.uniqueID,                     // ✅ CRITICAL: Preserve for API calls!
  label: cat.name,                            // ✅ Display text
  name: cat.name,                             // ✅ Alternate prop name
  title: cat.name,                            // ✅ Another alternate
  
  // ⚠️ CRITICAL: Always prefer SEO URL, fallback to ID route
  href: cat.seo?.href || `/category/${cat.uniqueID}`,    // ✅ SEO URL first
  link: cat.seo?.href || `/category/${cat.uniqueID}`,    // ✅ Alternate prop
  url: cat.seo?.href || `/category/${cat.uniqueID}`,     // ✅ Another alternate
  to: cat.seo?.href || `/category/${cat.uniqueID}`,      // ✅ For react-router
  
  image: getCommerceImageUrl(cat.thumbnail),  // ✅ Prefixed image
  imageUrl: getCommerceImageUrl(cat.thumbnail),
  thumbnail: getCommerceImageUrl(cat.thumbnail),
  children: cat.children?.map(transformCategory) || [],
  subcategories: cat.children?.map(transformCategory) || []
});

// Example output:
// id: "3074457345616677684"       ← For React keys
// uniqueID: "3074457345616677684" ← For API calls (REQUIRED!)
// name: "Living Room"             ← Display text
// href: "/living-room"            ← SEO URL (preferred)
// href: "/category/10501"         ← Fallback if no SEO URL
```

**WRONG** ❌ - Missing uniqueID field:
```typescript
const transformCategory = (cat: Category) => ({
  id: cat.uniqueID,  // Only id - uniqueID is lost!
  name: cat.name,
  href: cat.seo?.href
});
// Result: categoryFromState?.uniqueID = undefined ❌
// CategoryPage cannot call products API! ❌
```

## Complete Implementation Example

```typescript
// In your navigation component
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { getCommerceImageUrl } from '@/lib/imageHelpers';

export function CategoryNavigation() {
  const [categories, setCategories] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const loadCategories = async () => {
      try {
        // For B2B: Use contractId from context/config
        // For B2C: Use getCategoryTree() without contractId
        const config = commerceClient.getConfig();
        const response = config.contractId
          ? await commerceClient.categories.getCategories({
              contractId: config.contractId,
              langId: config.langId,
              depthAndLimit: '-1,-1',
            })
          : await commerceClient.categories.getCategoryTree();
        
        const transformedCategories = (response.contents || []).map(transformCategory);
        setCategories(transformedCategories);
      } catch (error) {
        console.error('Failed to load categories:', error);
      } finally {
        setLoading(false);
      }
    };

    loadCategories();
  }, []);

  const transformCategory = (cat: any) => ({
    id: cat.uniqueID,                           // ✅ For React key
    uniqueID: cat.uniqueID,                     // ✅ CRITICAL: Preserve for API calls!
    label: cat.name,                            
    name: cat.name,                             
    href: cat.seo?.href || `/category/${cat.uniqueID}`,    
    image: getCommerceImageUrl(cat.thumbnail),  
    children: cat.children?.map(transformCategory) || [],
  });

  if (loading) {
    return <div>Loading categories...</div>;
  }

  return (
    <nav>
      {categories.map(category => (
        <CategoryItem key={category.id} category={category} />
      ))}
    </nav>
  );
}

function CategoryItem({ category }: { category: any }) {
  const [isHovered, setIsHovered] = useState(false);  // For desktop hover
  const [isExpanded, setIsExpanded] = useState(false); // For mobile expand/collapse

  return (
    <div 
      className="category-item"
      onMouseEnter={() => setIsHovered(true)}   // Desktop: Show on hover
      onMouseLeave={() => setIsHovered(false)}  // Desktop: Hide on leave
    >
      <Link 
        to={category.href}
        state={{ categoryData: category }}  // ✅ CRITICAL: Pass category data!
      >
        {category.name}  {/* ✅ Name, not ID */}
      </Link>
      
      {/* ⚠️ CRITICAL: ALWAYS display child categories if they exist */}
      {category.children?.length > 0 && (
        <>
          {/* Mobile: Expandable button */}
          <button 
            className="mobile-expand"
            onClick={() => setIsExpanded(!isExpanded)}
            aria-expanded={isExpanded}
          >
            {isExpanded ? '−' : '+'}
          </button>
          
          {/* Desktop: Show on hover | Mobile: Show when expanded */}
          <div 
            className={`subcategories ${isHovered || isExpanded ? 'visible' : 'hidden'}`}
          >
            {category.children.map((child: any) => (
              <CategoryItem key={child.id} category={child} />
            ))}
          </div>
        </>
      )}
    </div>
  );
}
```

## Navigation Component Example

```typescript
// Your category navigation should look like:
{categories.map(cat => (
  <Link 
    key={cat.uniqueID}
    to={cat.seo?.href || `/category/${cat.uniqueID}`}  // ✅ SEO URL
    state={{ categoryData: cat }}  // ✅ CRITICAL: Pass category data via state!
  >
    {cat.name}  {/* ✅ Name, not ID */}
  </Link>
))}
```

## Find and Replace Checklist

- ✅ Locate mock category data arrays
- ✅ Replace with API fetch + transformation
- ✅ Update navigation components to use transformed data
- ✅ **CRITICAL**: Preserve both `id` AND `uniqueID` in transformation
- ✅ **CRITICAL**: Pass category data via React Router state
- ✅ **CRITICAL**: Display BOTH parent AND child categories in navigation menu
- ✅ **CRITICAL**: Implement hover menu for desktop (show child categories on parent hover)
- ✅ **CRITICAL**: Implement expandable menu for mobile (show child categories on parent tap)
- ✅ Use `category.name` for display (never uniqueID)
- ✅ Use `category.seo?.href` for navigation URLs
- ✅ Use `getCommerceImageUrl()` for category images
- ✅ Test that category names (not IDs) display everywhere
- ✅ Test that clicking categories navigates properly
- ✅ Test that child categories are visible in navigation menu
- ✅ Verify CategoryPage can access `categoryFromState?.uniqueID`

## TypeScript Interfaces

```typescript
interface Category {
  uniqueID: string;
  name: string;
  shortDescription?: string;
  longDescription?: string;
  thumbnail?: string;
  seo?: {
    href: string;
  };
  children?: Category[];
}

interface TransformedCategory {
  id: string;
  uniqueID: string;  // ✅ CRITICAL: Must preserve for API calls
  name: string;
  label: string;
  href: string;
  image: string;
  children: TransformedCategory[];
  subcategories: TransformedCategory[];
}
```

## Common Issues & Solutions

**Issue**: CategoryPage shows "No products found" even though category has products
**Solution**: Check that `uniqueID` is preserved in category transformation and passed via navigation state

**Issue**: Navigation shows category IDs instead of names
**Solution**: Use `cat.name` for display, never `cat.uniqueID` or `cat.identifier`

**Issue**: Category images don't load
**Solution**: Use `getCommerceImageUrl(cat.thumbnail)` to properly prefix image URLs

**Issue**: Clicking categories causes page not found
**Solution**: Prefer `cat.seo?.href` for URLs, fallback to `/category/${cat.uniqueID}` pattern

**Issue**: Only parent categories are visible in navigation, child categories are missing
**Solution**: 
- Ensure you check for `category.children?.length > 0` and render child categories
- Implement hover state for desktop navigation (onMouseEnter/onMouseLeave)
- Implement expand/collapse state for mobile navigation (onClick toggle)
- Child categories MUST be displayed - this is a required feature, not optional
