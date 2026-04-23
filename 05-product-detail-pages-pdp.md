# Product Detail Pages (PDP) Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Image helper wrapper created (`src/lib/imageHelpers.ts`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Image handling (PDP uses `fullImage` with `VITE_HOST_URL`)
> - Price formatting
> - SKU display requirements
> - Variant selection patterns

## 📱 IMPLEMENT PRODUCT DETAIL PAGES

**User Command**: "implement product pages" OR "replace mock product details" OR "implement product detail pages"

## Critical Requirements

- Create a dynamic ProductDetailPage component that accepts partNumber from route parameters
- Support both single-SKU and multi-SKU products with variant selection
- On every variant change (color/size/etc.), you MUST find the matching SKU in `items[]` using defining attributes, set it as `selectedSKU`, update the gallery to that SKU’s images, and use that SKU for add to cart.
- Use `fullImage` property with `VITE_HOST_URL` for high-resolution images
- Display SKU number under product title
- Update ProductGrid to link to product detail pages

## Step-by-Step Implementation

### Step 1: Create Route
```typescript
// In your router (e.g., App.tsx)
<Route path="/product/:partNumber" element={<ProductDetailPage />} />
```

### Step 2: Update ProductGrid Links
```typescript
// In ProductGrid.tsx
import { Link } from "react-router-dom";

<Link to={`/product/${product.id}`}>
  <h3 className="font-playfair text-xl font-medium text-primary">
    {product.name}
  </h3>
</Link>
```

### Step 3: Fetch Product Data
```typescript
import { useParams } from 'react-router-dom';
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';

export function ProductDetailPage() {
  const { partNumber } = useParams();
  const [product, setProduct] = useState(null);
  const [selectedSKU, setSelectedSKU] = useState(null);
  const [selections, setSelections] = useState<Record<string, string>>({});
  const [currentImageIndex, setCurrentImageIndex] = useState(0);
  const [quantity, setQuantity] = useState(1);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    const loadProduct = async () => {
      try {
        // ⚠️ B2B: Pass contractId to get contract-aware pricing in response
        const config = commerceClient.getConfig();
        const response = await commerceClient.products.getProductsByPartNumber(partNumber, {
          contractId: config.contractId,
          currency: config.currency,
          langId: config.langId,
        });
        const productData = response.contents?.[0];
        setProduct(productData);
        
        // Initialize with first SKU if multi-SKU product
        if (productData.items && productData.items.length > 0) {
          const firstSKU = productData.items[0];
          setSelectedSKU(firstSKU);
          
          // Build initial selections from first SKU's defining attributes
          const initial: Record<string, string> = {};
          firstSKU.attributes
            ?.filter((a) => a.usage === "Defining")
            .forEach((attr) => {
              initial[attr.identifier] = attr.values?.[0]?.identifier || "";
            });
          setSelections(initial);
        }
      } catch (error) {
        console.error('Failed to load product:', error);
      } finally {
        setLoading(false);
      }
    };
    
    if (partNumber) {
      loadProduct();
    }
  }, [partNumber]);
  
  // ... rest of component
}
```

### Step 4: Build Variant Selectors (Multi-SKU Products)
```typescript
// Extract variant options from PRODUCT.attributes (usage === "Defining")
const variantOptions = product?.attributes
  ?.filter((attr) => attr.usage === "Defining")
  .map((attr) => ({
    id: attr.identifier,
    name: attr.identifier,              // e.g., "Color", "Size"
    label: attr.identifier,
    
    options: (attr.values || []).map((val) => ({
      id: val.identifier,               // e.g., "oak"
      value: val.identifier,
      label: val.value,                 // e.g., "Oak"
      // ⚠️ CRITICAL: Use VITE_HOST_URL for variant swatch images
      swatch: (() => {
        const swatchPath = val.image1path || val.image1;
        if (!swatchPath) return undefined;
        if (swatchPath.startsWith('http')) return swatchPath;
        return `${import.meta.env.VITE_HOST_URL}${swatchPath}`;
      })(),
    })),
  })) || [];
```

### Step 5: Handle Variant Selection
```typescript
const handleVariantChange = (attrName: string, attrValue: string) => {
  const newSelections = { ...selections, [attrName]: attrValue };
  setSelections(newSelections);

  // MUST: Find matching SKU based on ALL defining attribute selections
  const matchingSKU = product?.items?.find((sku) => {
    const skuDefiningAttrs = sku.attributes?.filter((a) => a.usage === "Defining") || [];
    return skuDefiningAttrs.every((attr) => {
      const skuValue = attr.values?.[0]?.identifier;
      return newSelections[attr.identifier] === skuValue;
    });
  });

  if (matchingSKU) {
    setSelectedSKU(matchingSKU);
    setCurrentImageIndex(0); // Reset to first image when variant changes
  }
};
```

### Step 6: Image Gallery with fullImage

**⚠️ CRITICAL: Use `fullImage` with `VITE_HOST_URL` for product detail images**

```typescript
// Sort and process images - use fullImage with VITE_HOST_URL prefix
const getImages = () => {
  // Use SKU images if available and selected, otherwise use product images
  const imageSource =
    selectedSKU?.images && selectedSKU.images.length > 0
      ? selectedSKU.images
      : product?.images || [];

  if (imageSource.length === 0) return [];

  // Sort by sequence number
  const sorted = [...imageSource].sort(
    (a, b) => Number(a.sequence) - Number(b.sequence)
  );

  // Main image has sequence -1000
  const mainImage = sorted.find((img) => Number(img.sequence) === -1000);
  const otherImages = sorted.filter((img) => Number(img.sequence) !== -1000);

  // Put main image first, then others
  const orderedImages = mainImage ? [mainImage, ...otherImages] : sorted;

  // ⚠️ CRITICAL: Use fullImage property with VITE_HOST_URL prefix for high-res images
  return orderedImages.map((img: any) => {
    const imagePath = img.fullImage || img.path;  // Prefer fullImage
    if (!imagePath) return '/placeholder.png';
    if (imagePath.startsWith('http')) return imagePath;
    return `${import.meta.env.VITE_HOST_URL}${imagePath}`;  // ⚠️ Use HOST_URL, not STORE_HOST
  });
};

const images = getImages();
const currentImage = images[currentImageIndex] || '/placeholder.png';
```

### Step 7: Display Product Information

```typescript
// Get display data from selected SKU or product
const displayData = {
  price:
    selectedSKU?.price?.find((p) => p.usage === "Offer")?.value ||
    product?.price?.find((p) => p.usage === "Offer")?.value ||
    "0",
  originalPrice:
    selectedSKU?.price?.find((p) => p.usage === "Display")?.value ||
    product?.price?.find((p) => p.usage === "Display")?.value,
  name: product?.name || "",
  manufacturer: product?.manufacturer || "Ruby Exclusive",
  shortDescription: product?.shortDescription || "",
  longDescription: product?.longDescription || "",
};

// Display in UI
<h1 className="font-playfair text-4xl font-medium text-primary">
  {displayData.name}
</h1>

{/* ⚠️ CRITICAL: Display SKU number under title - updates on variant change */}
<p className="font-inter text-sm text-muted-foreground">
  SKU: {selectedSKU?.partNumber || product?.partNumber}
</p>

<div className="space-y-4">
  <div className="flex items-center gap-4">
    <span className="text-3xl font-bold text-primary">
      {formatPrice(displayData.price)}
    </span>
    {displayData.originalPrice && displayData.originalPrice !== displayData.price && (
      <>
        <span className="text-xl text-muted-foreground line-through">
          {formatPrice(displayData.originalPrice)}
        </span>
        <span className="bg-destructive text-destructive-foreground px-2 py-1 rounded text-sm">
          Sale
        </span>
      </>
    )}
  </div>
</div>
```

### Step 8: Image Gallery Component

```typescript
// Image gallery with navigation
<div className="space-y-4">
  {/* Main image */}
  <div className="aspect-square overflow-hidden rounded-lg bg-muted">
    <img
      src={currentImage}
      alt={displayData.name}
      className="h-full w-full object-cover"
    />
  </div>
  
  {/* Thumbnail navigation */}
  {images.length > 1 && (
    <div className="flex gap-2 overflow-x-auto">
      {images.map((img, index) => (
        <button
          key={index}
          onClick={() => setCurrentImageIndex(index)}
          className={`flex-shrink-0 w-20 h-20 border-2 rounded-lg overflow-hidden ${
            currentImageIndex === index ? 'border-primary' : 'border-muted'
          }`}
        >
          <img
            src={img}
            alt={`${displayData.name} ${index + 1}`}
            className="w-full h-full object-cover"
          />
        </button>
      ))}
    </div>
  )}
</div>
```

### Step 9: Variant Selectors Component

```typescript
// Variant selection (for multi-SKU products)
{variantOptions.map((option) => (
  <div key={option.id} className="space-y-3">
    <label className="text-sm font-medium">{option.label}:</label>
    <div className="flex flex-wrap gap-2">
      {option.options.map((variant) => (
        <button
          key={variant.id}
          onClick={() => handleVariantChange(option.id, variant.value)}
          className={`px-4 py-2 border rounded-lg text-sm ${
            selections[option.id] === variant.value
              ? 'border-primary bg-primary text-primary-foreground'
              : 'border-muted hover:border-primary'
          }`}
        >
          {variant.swatch && (
            <img
              src={variant.swatch}
              alt={variant.label}
              className="w-6 h-6 rounded-full mr-2 inline-block"
            />
          )}
          {variant.label}
        </button>
      ))}
    </div>
  </div>
))}
```

### Step 10: Add to Cart Handler

```typescript
import { useAddToCart } from '@/hooks/useAddToCart';

const { addToCart, isAdding } = useAddToCart();

const handleAddToCart = async () => {
  // For multi-SKU products, ensure a SKU is selected
  if (product?.items && product.items.length > 0 && !selectedSKU) {
    toast({
      title: "Please select all options",
      description: "Choose all product options before adding to cart.",
      variant: "destructive",
    });
    return;
  }

  const skuToAdd = selectedSKU?.partNumber || product?.partNumber;  // ✅ Use SKU partNumber
  if (!skuToAdd) return;

  const success = await addToCart(skuToAdd, quantity);
  if (success) {
    // Optional: Show confirmation or redirect
  }
};

// Add to cart button
<div className="flex gap-4">
  <div className="flex items-center border rounded-lg">
    <button
      onClick={() => setQuantity(Math.max(1, quantity - 1))}
      className="px-3 py-2 hover:bg-muted"
    >
      -
    </button>
    <span className="px-4 py-2 min-w-[3rem] text-center">{quantity}</span>
    <button
      onClick={() => setQuantity(quantity + 1)}
      className="px-3 py-2 hover:bg-muted"
    >
      +
    </button>
  </div>
  
  <button
    onClick={handleAddToCart}
    disabled={isAdding}
    className="flex-1 bg-primary text-primary-foreground py-3 px-6 rounded-lg font-semibold disabled:opacity-50"
  >
    {isAdding ? 'Adding...' : 'Add to Cart'}
  </button>
</div>
```

## TypeScript Interfaces

```typescript
interface SKUAttribute {
  identifier: string;
  name?: string;
  usage?: string;
  values?: Array<{
    identifier: string;
    value: string;
    image1?: string;
    image1path?: string;
  }>;
}

interface SKUItem {
  partNumber: string;
  name?: string;
  price?: Array<{ usage: string; value: string }>;
  attributes?: SKUAttribute[];
  images?: Array<{ path: string; fullImage?: string; sequence: string }>;  // ✅ Include fullImage
}

interface Product {
  partNumber: string;
  name: string;
  manufacturer?: string;
  shortDescription?: string;
  longDescription?: string;
  price?: Array<{ usage: string; value: string }>;
  images?: Array<{ path: string; fullImage?: string; sequence: string }>;  // ✅ Include fullImage
  items?: SKUItem[];
  attributes?: SKUAttribute[];
  seo?: { href: string };
}
```

## Integration Checklist

- ✅ Component accepts partNumber from route params
- ✅ Fetch product details dynamically
- ✅ Support both single-SKU and multi-SKU products
- ✅ Build variant selectors from defining attributes
- ✅ **CRITICAL: Use `fullImage` with `VITE_HOST_URL` for images**
- ✅ **CRITICAL: Display SKU number under product title**
- ✅ Display prices (Offer = sale, Display = original)
- ✅ Show sale badge when prices differ
- ✅ Image gallery with main image (sequence -1000) first
- ✅ Navigate between images
- ✅ Update price/images when variant changes
- ✅ Validate variant selection before add to cart
- ✅ Use selectedSKU.partNumber for cart (not product.partNumber)
- ✅ Toast notifications for success/error feedback
- ✅ Breadcrumb navigation
- ✅ Responsive design

## Common Issues & Solutions

**Issue**: Images are low quality on product detail page
**Solution**: Use `fullImage` property with `VITE_HOST_URL` prefix, not `getCommerceImageUrl()` helper

**Issue**: Variant selection doesn't update SKU or price
**Solution**: Check that variant matching logic compares all defining attributes correctly

**Issue**: Add to cart uses wrong part number
**Solution**: Use `selectedSKU?.partNumber` for multi-SKU products, not `product.partNumber`

**Issue**: SKU number doesn't update when variant changes
**Solution**: Display `selectedSKU?.partNumber || product?.partNumber` in the SKU field

**Issue**: Main image is not first in gallery
**Solution**: Sort images by sequence, then put sequence -1000 (main image) first
