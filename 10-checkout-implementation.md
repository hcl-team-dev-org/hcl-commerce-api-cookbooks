# Checkout Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - AuthContext created (see `docs/cookbooks/08-authentication-implementation.md`)
> - CartContext created (see `docs/cookbooks/09-cart-implementation.md`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Payment methods (dynamic API, never hardcode)
> - Order submission patterns

## ✅ IMPLEMENT CHECKOUT FLOW

**User Command**: "implement checkout" OR "add checkout flow"

## ⚠️ ACTUAL CHECKOUT WORKFLOW (from HAR analysis)

The complete checkout flow based on real HCL Commerce implementation:

1. **Load cart**: `getCartDirect()` - Get current cart with items
2. **Get shipping options**: `getUsableShippingModes()` OR `getUsableShippingInfo()` - Available shipping methods
3. **Get payment methods**: `getUsablePaymentInfo()` - Returns store-configured payment methods (dynamic from API)
4. **Get user addresses**: `getCurrentUser()` - Extract contact addresses from user profile
5. **User selects** shipping address, shipping method, payment method
6. **Update shipping**: `updateShippingInfo({ orderItem: [...] })` with shipModeId and addressId
7. **Add payment**: `addPaymentInstruction({ piAmount, billing_address_id, payMethodId })`
8. **Optional precheckout**: `precheckout()` - Validates cart state before final submission
9. **Final checkout**: `checkout({ notifyOrderSubmitted: '1', notifyMerchant: '1', notifyShopper: '1' })`

## ⚠️ CRITICAL - Checkout Multi-Step Workflow

The checkout process requires multiple API calls in sequence:
1. Load available shipping methods (`getUsableShippingModes`)
2. Load available payment methods (`getUsablePaymentInfo`) - Dynamic from store configuration
3. Load user's addresses (from user profile contact list)
4. User selects shipping address, method, and payment method
5. Update shipping info with selections
6. Add payment instruction
7. Optional precheckout validation
8. Submit checkout with notification flags

## What to Do

1. Create checkout page with multi-step form
2. Fetch and display shipping methods from API (`getUsableShippingModes`)
3. Fetch and display payment methods from API (`getUsablePaymentInfo`) - Dynamic from store
4. Load user addresses from profile (`getCurrentUser`)
5. Handle address, shipping, and payment selection
6. Display order review with totals
7. Submit checkout with proper error handling and notifications

## Step 1: Load Payment Methods from API

**✅ CORRECTED:** HCL Commerce DOES provide an API to retrieve payment methods dynamically.
Use `getUsablePaymentInfo()` to fetch store-configured payment methods.

```typescript
const [paymentMethods, setPaymentMethods] = useState<any[]>([]);

// Load payment methods from API during checkout initialization
const loadCheckoutData = async () => {
  try {
    // ... load cart ...
    
    // ✅ Load payment methods from API (dynamic from store configuration)
    const paymentResponse = await commerceClient.cart.getUsablePaymentInfo({
      langId: '-1'
    });
    
    const methods = (paymentResponse.usablePaymentInformation || []).map(method => ({
      id: method.paymentMethodName,           // e.g., "COD", "VISA", "ApplePay"
      value: method.paymentMethodName,
      label: method.description,              // "Cash on delivery", "Visa"
      name: method.description,
      usableBillingAddress: method.usableBillingAddress || [],
      policyId: method.xumet_policyId
    }));
    
    setPaymentMethods(methods);
    if (methods.length > 0) {
      setSelectedPaymentMethod(methods[0].id);
    }
    
    // ... continue with shipping modes and addresses ...
  } catch (error) {
    console.error('Failed to load checkout data:', error);
  }
};
```

**Benefits of Dynamic Payment API:**
- ✅ No hardcoded configuration files needed
- ✅ Automatically reflects store's enabled payment processors
- ✅ Returns usable billing addresses per payment method
- ✅ Includes all metadata (policy IDs, page types, etc.)
- ✅ Changes in store configuration automatically reflected in frontend

## Step 2: Load Shipping Methods and Addresses

```typescript
import { useEffect, useState } from 'react';
import { commerceClient } from '@/lib/commerce';

export function CheckoutPage() {
  const [cart, setCart] = useState<any>(null);
  const [cartItems, setCartItems] = useState<any[]>([]);
  
  // Shipping
  const [shippingMethods, setShippingMethods] = useState<any[]>([]);
  const [selectedShippingMethod, setSelectedShippingMethod] = useState('');
  const [userAddresses, setUserAddresses] = useState<any[]>([]);
  const [selectedShippingAddress, setSelectedShippingAddress] = useState('');
  
  // Payment
  const [paymentMethods, setPaymentMethods] = useState<any[]>([]);
  const [selectedPaymentMethod, setSelectedPaymentMethod] = useState('');
  
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    loadCheckoutData();
  }, []);
  
  const loadCheckoutData = async () => {
    setLoading(true);
    try {
      // Load cart
      const cartData = await commerceClient.cart.getCartDirect({
        langId: '-1',
        currency: 'USD'
      });
      setCart(cartData);
      setCartItems(cartData.orderItem || []);
      
      // Load available shipping methods
      const shippingResponse = await commerceClient.cart.getUsableShippingModes();
      const methods = (shippingResponse.usableShippingMode || []).map(mode => ({
        id: mode.shipModeId,               // ✅ Use for API calls
        value: mode.shipModeId,
        label: mode.shipModeDescription,   // ✅ Display name ("Pickup in store", "Standard Shipping")
        code: mode.shipModeCode,           // ✅ Internal code ("PickupInStore", "Mail")
        carrier: mode.carrier,
        description: mode.shipModeDescription,
      }));
      
      setShippingMethods(methods);
      if (methods.length > 0) {
        setSelectedShippingMethod(methods[0].id);
      }
      
      // Load user's saved addresses (from contact list)
      const userProfile = await commerceClient.organizations.getCurrentUser({
        langId: '-1'
      });
      
      const addresses = (userProfile.contact || []).map(addr => ({
        id: addr.addressId,
        value: addr.addressId,
        label: `${addr.nickName || addr.firstName + ' ' + addr.lastName}`,
        firstName: addr.firstName,
        lastName: addr.lastName,
        addressLine: addr.addressLine || [],
        city: addr.city,
        state: addr.state,
        zipCode: addr.zipCode,
        country: addr.country,
        email: addr.email1,
        phone: addr.phone1,
        type: addr.addressType,
        isPrimary: addr.primary === 'true'
      }));
      
      setUserAddresses(addresses);
      
      // Auto-select primary address
      const primaryAddress = addresses.find(a => a.isPrimary);
      if (primaryAddress) {
        setSelectedShippingAddress(primaryAddress.id);
      } else if (addresses.length > 0) {
        setSelectedShippingAddress(addresses[0].id);
      }
      
      // Load payment methods from API
      const paymentResponse = await commerceClient.cart.getUsablePaymentInfo({
        langId: '-1'
      });
      
      const paymentMethodsData = (paymentResponse.usablePaymentInformation || []).map(method => ({
        id: method.paymentMethodName,
        value: method.paymentMethodName,
        label: method.description,
        name: method.description,
        usableBillingAddress: method.usableBillingAddress || [],
        policyId: method.xumet_policyId
      }));
      
      setPaymentMethods(paymentMethodsData);
      if (paymentMethodsData.length > 0) {
        setSelectedPaymentMethod(paymentMethodsData[0].id);
      }
      
    } catch (error) {
      console.error('Failed to load checkout data:', error);
    } finally {
      setLoading(false);
    }
  };
  
  // ... continue with checkout handler below
}
```

## Step 3: Display Shipping Method Options

```typescript
<div className="shipping-section space-y-4">
  <h2 className="text-2xl font-bold">Shipping Method</h2>
  
  <div className="space-y-2">
    {shippingMethods.map(method => (
      <label 
        key={method.id} 
        className="flex items-center gap-3 p-4 border rounded-lg cursor-pointer hover:border-primary"
      >
        <input
          type="radio"
          name="shipping"
          value={method.id}
          checked={selectedShippingMethod === method.id}
          onChange={() => setSelectedShippingMethod(method.id)}
          className="h-4 w-4"
        />
        <div className="flex-1">
          <p className="font-semibold">{method.label}</p>
          <p className="text-sm text-muted-foreground">{method.code}</p>
        </div>
        {/* Optional: Display shipping cost if available */}
        {method.cost && (
          <span className="font-semibold">{formatPrice(method.cost)}</span>
        )}
      </label>
    ))}
  </div>
</div>
```

## Step 4: Display Payment Method Options

```typescript
<div className="payment-section space-y-4">
  <h2 className="text-2xl font-bold">Payment Method</h2>
  
  <div className="space-y-2">
    {paymentMethods.map(method => (
      <label 
        key={method.id} 
        className="flex items-center gap-4 p-4 border rounded-lg cursor-pointer hover:border-primary"
      >
        <input
          type="radio"
          name="payment"
          value={method.id}
          checked={selectedPaymentMethod === method.id}
          onChange={() => setSelectedPaymentMethod(method.id)}
          className="h-4 w-4"
        />
        {method.icon && (
          <img src={method.icon} alt={method.label} className="h-8 w-12 object-contain" />
        )}
        <div className="flex-1">
          <p className="font-semibold">{method.label}</p>
          {method.description && (
            <p className="text-sm text-muted-foreground">{method.description}</p>
          )}
        </div>
      </label>
    ))}
  </div>
</div>
```

## Step 5: Display Address Selection

```typescript
<div className="address-section space-y-4">
  <h2 className="text-2xl font-bold">Shipping Address</h2>
  
  {userAddresses.length > 0 ? (
    <div className="space-y-2">
      {userAddresses.map(address => (
        <label 
          key={address.id} 
          className="flex items-start gap-3 p-4 border rounded-lg cursor-pointer hover:border-primary"
        >
          <input
            type="radio"
            name="address"
            value={address.id}
            checked={selectedShippingAddress === address.id}
            onChange={() => setSelectedShippingAddress(address.id)}
            className="h-4 w-4 mt-1"
          />
          <div className="flex-1">
            <p className="font-semibold">{address.label}</p>
            <p className="text-sm">
              {address.addressLine.join(', ')}<br />
              {address.city}, {address.state} {address.zipCode}<br />
              {address.country}
            </p>
            <p className="text-sm text-muted-foreground mt-1">
              {address.phone}
            </p>
          </div>
          {address.isPrimary && (
            <span className="text-xs bg-primary text-primary-foreground px-2 py-1 rounded">
              Default
            </span>
          )}
        </label>
      ))}
    </div>
  ) : (
    <p>No saved addresses. <a href="/account/addresses">Add an address</a></p>
  )}
</div>
```

## Step 6: Complete Checkout Handler

```typescript
const handleCheckout = async () => {
  setProcessing(true);
  setError('');
  
  try {
    // Validation
    if (!selectedShippingAddress) {
      setError('Please select a shipping address');
      return;
    }
    
    if (!selectedShippingMethod) {
      setError('Please select a shipping method');
      return;
    }
    
    if (!selectedPaymentMethod) {
      setError('Please select a payment method');
      return;
    }
    
    // ✅ B2B: Check if purchase order number is required
    const isPORequired = cart?.x_isPurchaseOrderNumberRequired === 'true' || 
                         cart?.x_isPurchaseOrderNumberRequired === true;
    if (isPORequired && !purchaseOrderNumber) {
      setError('Purchase order number is required');
      return;
    }
    
    // Step 1: Update shipping info for all cart items
    await commerceClient.cart.updateShippingInfo({
      orderItem: cartItems.map(item => ({
        orderItemId: item.orderItemId,
        shipModeId: selectedShippingMethod,  // ✅ From getUsableShippingModes
        addressId: selectedShippingAddress    // ✅ From user's address book
      }))
    });
    
    // Step 2: Add payment instruction
    await commerceClient.cart.addPaymentInstruction({
      piAmount: cart.grandTotal,              // ✅ Use piAmount (not amount)
      billing_address_id: selectedShippingAddress,  // ✅ billing_address_id
      payMethodId: selectedPaymentMethod      // ✅ From getUsablePaymentInfo()
    });
    
    // Step 3 (Optional): Precheckout validation
    await commerceClient.cart.precheckout();
    
    // Step 4: Submit checkout with notifications
    const response = await commerceClient.cart.checkout({
      notifyOrderSubmitted: '1',
      notifyMerchant: '1',
      notifyShopper: '1',
      // ✅ B2B: Include purchase order number if required
      ...(isPORequired && purchaseOrderNumber && { 
        purchaseorder_id: purchaseOrderNumber 
      })
    });
    
    toast({ 
      title: 'Order placed successfully!',
      description: `Order #${response.orderId}` 
    });
    
    // Clear cart and navigate
    await refreshCart();
    navigate(`/order-confirmation/${response.orderId}`);
    
  } catch (error) {
    console.error('Checkout failed:', error);
    setError('Failed to complete checkout. Please try again.');
    toast({
      title: 'Checkout failed',
      description: 'Please review your information and try again.',
      variant: 'destructive'
    });
  } finally {
    setProcessing(false);
  }
};
```

## Complete Checkout Page Example

**File: `src/pages/CheckoutPage.tsx`**

```typescript
import { useEffect, useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { useCart } from '@/contexts/CartContext';
import { commerceClient } from '@/lib/commerce';
import { formatPrice } from 'hcl-commerce-api-sdk';
import { useToast } from '@/hooks/use-toast';

export function CheckoutPage() {
  const navigate = useNavigate();
  const { refreshCart } = useCart();
  const { toast } = useToast();
  
  // Cart data
  const [cart, setCart] = useState<any>(null);
  const [cartItems, setCartItems] = useState<any[]>([]);
  
  // Shipping
  const [shippingMethods, setShippingMethods] = useState<any[]>([]);
  const [selectedShippingMethod, setSelectedShippingMethod] = useState('');
  const [userAddresses, setUserAddresses] = useState<any[]>([]);
  const [selectedShippingAddress, setSelectedShippingAddress] = useState('');
  
  // Payment
  const [paymentMethods, setPaymentMethods] = useState<any[]>([]);
  const [selectedPaymentMethod, setSelectedPaymentMethod] = useState('');
  
  // B2B: Purchase Order Number
  const [purchaseOrderNumber, setPurchaseOrderNumber] = useState('');
  
  // UI State
  const [loading, setLoading] = useState(true);
  const [processing, setProcessing] = useState(false);
  const [error, setError] = useState('');
  
  useEffect(() => {
    loadCheckoutData();
  }, []);
  
  const loadCheckoutData = async () => {
    setLoading(true);
    try {
      // 1. Load cart
      const cartData = await commerceClient.cart.getCartDirect({
        langId: '-1',
        currency: 'USD',
        sortOrderItemBy: 'orderItemID'
      });
      
      setCart(cartData);
      setCartItems(cartData.orderItem || []);
      
      if (!cartData.orderItem || cartData.orderItem.length === 0) {
        toast({ 
          title: 'Cart is empty', 
          description: 'Add items before checkout' 
        });
        navigate('/cart');
        return;
      }
      
      // 2. Load shipping methods
      const shippingResponse = await commerceClient.cart.getUsableShippingModes();
      const methods = (shippingResponse.usableShippingMode || []).map(mode => ({
        id: mode.shipModeId,
        value: mode.shipModeId,
        label: mode.shipModeDescription,   // "Standard Shipping", "Express", "Pickup in Store"
        code: mode.shipModeCode,
        carrier: mode.carrier,
      }));
      
      setShippingMethods(methods);
      if (methods.length > 0) {
        setSelectedShippingMethod(methods[0].id);
      }
      
      // 3. Load user's addresses
      const userProfile = await commerceClient.organizations.getCurrentUser({
        langId: '-1'
      });
      
      const addresses = (userProfile.contact || []).map(addr => ({
        id: addr.addressId,
        value: addr.addressId,
        label: addr.nickName || `${addr.firstName} ${addr.lastName}`,
        firstName: addr.firstName,
        lastName: addr.lastName,
        addressLine: addr.addressLine || [],
        city: addr.city,
        state: addr.state,
        zipCode: addr.zipCode,
        country: addr.country,
        email: addr.email1,
        phone: addr.phone1,
        isPrimary: addr.primary === 'true'
      }));
      
      setUserAddresses(addresses);
      
      // Auto-select primary or first address
      const primaryAddr = addresses.find(a => a.isPrimary);
      setSelectedShippingAddress(primaryAddr?.id || addresses[0]?.id || '');
      
      // 4. Load payment methods from API
      const paymentResponse = await commerceClient.cart.getUsablePaymentInfo({
        langId: '-1'
      });
      
      const paymentMethodsData = (paymentResponse.usablePaymentInformation || []).map(method => ({
        id: method.paymentMethodName,
        value: method.paymentMethodName,
        label: method.description,
        name: method.description,
        usableBillingAddress: method.usableBillingAddress || [],
        policyId: method.xumet_policyId
      }));
      
      setPaymentMethods(paymentMethodsData);
      if (paymentMethodsData.length > 0) {
        setSelectedPaymentMethod(paymentMethodsData[0].id);
      }
      
    } catch (error) {
      console.error('Failed to load checkout data:', error);
      setError('Failed to load checkout information');
    } finally {
      setLoading(false);
    }
  };
  
  const handleCheckout = async () => {
    setProcessing(true);
    setError('');
    
    try {
      // Validation
      if (!selectedShippingAddress) {
        setError('Please select a shipping address');
        return;
      }
      
      if (!selectedShippingMethod) {
        setError('Please select a shipping method');
        return;
      }
      
      // Step 1: Update shipping info
      await commerceClient.cart.updateShippingInfo({
        orderItem: cartItems.map(item => ({
          orderItemId: item.orderItemId,
          shipModeId: selectedShippingMethod,
          addressId: selectedShippingAddress
        }))
      });
      
      // ✅ B2B: Check if purchase order number is required
      const isPORequired = cart?.x_isPurchaseOrderNumberRequired === 'true' || 
                           cart?.x_isPurchaseOrderNumberRequired === true;
      if (isPORequired && !purchaseOrderNumber) {
        setError('Purchase order number is required');
        return;
      }
      
      // Step 2: Add payment instruction
      await commerceClient.cart.addPaymentInstruction({
        piAmount: cart.grandTotal,
        billing_address_id: selectedShippingAddress,
        payMethodId: selectedPaymentMethod
      });
      
      // Step 3 (Optional): Precheckout validation
      await commerceClient.cart.precheckout();
      
      // Step 4: Submit checkout with notifications
      const response = await commerceClient.cart.checkout({
        notifyOrderSubmitted: '1',
        notifyMerchant: '1',
        notifyShopper: '1',
        // ✅ B2B: Include purchase order number if required
        ...(isPORequired && purchaseOrderNumber && { 
          purchaseorder_id: purchaseOrderNumber 
        })
      });
      
      toast({ 
        title: 'Order placed successfully!',
        description: `Order #${response.orderId}` 
      });
      
      await refreshCart();
      navigate(`/order-confirmation/${response.orderId}`);
      
    } catch (error) {
      console.error('Checkout failed:', error);
      setError('Failed to complete checkout. Please try again.');
      toast({
        title: 'Checkout failed',
        description: 'Please review your information and try again.',
        variant: 'destructive'
      });
    } finally {
      setProcessing(false);
    }
  };
  
  if (loading) {
    return <div>Loading checkout...</div>;
  }
  
  return (
    <div className="checkout-page container py-8">
      <h1 className="text-3xl font-bold mb-8">Checkout</h1>
      
      {error && (
        <div className="bg-destructive/10 text-destructive p-4 rounded mb-6">
          {error}
        </div>
      )}
      
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2 space-y-8">
          {/* Shipping Address */}
          <section>
            <h2 className="text-xl font-bold mb-4">Shipping Address</h2>
            {userAddresses.length > 0 ? (
              <div className="space-y-2">
                {userAddresses.map(address => (
                  <label 
                    key={address.id}
                    className={`flex items-start gap-3 p-4 border rounded-lg cursor-pointer ${
                      selectedShippingAddress === address.id ? 'border-primary bg-primary/5' : ''
                    }`}
                  >
                    <input
                      type="radio"
                      name="address"
                      value={address.id}
                      checked={selectedShippingAddress === address.id}
                      onChange={() => setSelectedShippingAddress(address.id)}
                      className="mt-1"
                    />
                    <div className="flex-1">
                      <p className="font-semibold">{address.label}</p>
                      <p className="text-sm text-muted-foreground">
                        {address.addressLine.join(', ')}<br />
                        {address.city}, {address.state} {address.zipCode}<br />
                        {address.country}
                      </p>
                    </div>
                    {address.isPrimary && (
                      <span className="text-xs bg-primary text-primary-foreground px-2 py-1 rounded">
                        Default
                      </span>
                    )}
                  </label>
                ))}
              </div>
            ) : (
              <p>No saved addresses.</p>
            )}
          </section>
          
          {/* Shipping Method */}
          <section>
            <h2 className="text-xl font-bold mb-4">Shipping Method</h2>
            <div className="space-y-2">
              {shippingMethods.map(method => (
                <label 
                  key={method.id}
                  className={`flex items-center gap-3 p-4 border rounded-lg cursor-pointer ${
                    selectedShippingMethod === method.id ? 'border-primary bg-primary/5' : ''
                  }`}
                >
                  <input
                    type="radio"
                    name="shipping"
                    value={method.id}
                    checked={selectedShippingMethod === method.id}
                    onChange={() => setSelectedShippingMethod(method.id)}
                  />
                  <div className="flex-1">
                    <p className="font-semibold">{method.label}</p>
                    <p className="text-sm text-muted-foreground">{method.code}</p>
                  </div>
                </label>
              ))}
            </div>
          </section>
          
          {/* Payment Method */}
          <section>
            <h2 className="text-xl font-bold mb-4">Payment Method</h2>
            <div className="space-y-2">
              {paymentMethods.map(method => (
                <label 
                  key={method.id}
                  className={`flex items-center gap-4 p-4 border rounded-lg cursor-pointer ${
                    selectedPaymentMethod === method.id ? 'border-primary bg-primary/5' : ''
                  }`}
                >
                  <input
                    type="radio"
                    name="payment"
                    value={method.id}
                    checked={selectedPaymentMethod === method.id}
                    onChange={() => setSelectedPaymentMethod(method.id)}
                  />
                  {method.icon && (
                    <img src={method.icon} alt={method.label} className="h-8 w-12" />
                  )}
                  <div className="flex-1">
                    <p className="font-semibold">{method.label}</p>
                    {method.description && (
                      <p className="text-sm text-muted-foreground">{method.description}</p>
                    )}
                  </div>
                </label>
              ))}
            </div>
          </section>
          
          {/* B2B: Purchase Order Number */}
          {(cart?.x_isPurchaseOrderNumberRequired === 'true' || 
            cart?.x_isPurchaseOrderNumberRequired === true) && (
            <section>
              <h2 className="text-xl font-bold mb-4">Purchase Order Information</h2>
              <div className="p-4 bg-yellow-50 border border-yellow-200 rounded-lg mb-4">
                <p className="text-sm font-semibold text-yellow-800 mb-1">
                  ⚠️ Purchase Order Number Required
                </p>
                <p className="text-xs text-yellow-700">
                  Your organization requires a purchase order number for this order.
                </p>
              </div>
              <div>
                <label htmlFor="purchaseOrderNumber" className="block text-sm font-medium text-gray-700 mb-2">
                  Purchase Order Number *
                </label>
                <input
                  type="text"
                  id="purchaseOrderNumber"
                  value={purchaseOrderNumber}
                  onChange={(e) => setPurchaseOrderNumber(e.target.value)}
                  required
                  className="w-full px-4 py-2 border border-gray-300 rounded-md shadow-sm focus:ring-primary focus:border-primary"
                  placeholder="Enter purchase order number"
                />
              </div>
            </section>
          )}
        </div>
        
        {/* Order Summary */}
        <div className="lg:col-span-1">
          <div className="bg-muted p-6 rounded-lg sticky top-4">
            <h2 className="text-xl font-bold mb-4">Order Summary</h2>
            
            <div className="space-y-2 mb-4">
              <div className="flex justify-between">
                <span>Subtotal</span>
                <span>{formatPrice(cart?.totalProductPrice)}</span>
              </div>
              
              {cart?.totalAdjustment && Number(cart.totalAdjustment) !== 0 && (
                <div className="flex justify-between text-green-600">
                  <span>Discount</span>
                  <span>{formatPrice(cart.totalAdjustment)}</span>
                </div>
              )}
              
              <div className="flex justify-between">
                <span>Shipping</span>
                <span>{formatPrice(cart?.totalShippingCharge || '0')}</span>
              </div>
              
              <div className="flex justify-between">
                <span>Tax</span>
                <span>{formatPrice(cart?.totalSalesTax || '0')}</span>
              </div>
              
              <div className="border-t pt-2">
                <div className="flex justify-between font-bold text-lg">
                  <span>Total</span>
                  <span>{formatPrice(cart?.grandTotal)}</span>
                </div>
              </div>
            </div>
            
            <button 
              onClick={handleCheckout}
              disabled={processing || !selectedShippingAddress || !selectedShippingMethod}
              className="w-full bg-primary text-primary-foreground py-3 rounded-lg font-semibold disabled:opacity-50"
            >
              {processing ? 'Processing...' : 'Place Order'}
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

## Integration Checklist

- ✅ **Payment methods fetched dynamically** using `getUsablePaymentInfo()` API
- ✅ **Shipping methods fetched** using `getUsableShippingModes()`
- ✅ **User addresses loaded** from `getCurrentUser()` contact list
- ✅ **Shipping method displayed** with `shipModeDescription` for user-friendly names
- ✅ **Payment method displayed** with description from API
- ✅ **Address selection** with primary address auto-selected
- ✅ **Validation** before checkout submission
- ✅ **Order summary** shows all totals (subtotal, discount, shipping, tax, grand total)
- ✅ **Error handling** with user feedback via toast notifications
- ✅ **Cart refresh** after successful checkout
- ✅ **Redirect** to order confirmation page

## Shipping Method Data Structure

From `getUsableShippingModes()` response:
```typescript
{
  usableShippingMode: [
    {
      shipModeId: "10001",              // ✅ Use this for updateShippingInfo
      shipModeCode: "PickupInStore",     // Internal code
      shipModeDescription: "Pickup in store",  // ✅ Display this to user
      carrier: "Store",                  // Optional
      field1: "0.00"                    // May contain cost
    },
    {
      shipModeId: "14501",
      shipModeCode: "Mail",
      shipModeDescription: "Standard Mail",
      carrier: "USPS"
    }
  ]
}
```

**Transformation:**
- Use `shipModeDescription` for display labels (user-friendly)
- Use `shipModeId` for API calls
- Optionally show `carrier` name
- Display shipping cost if available in `field1` or custom fields

## Payment Method API Notes

**✅ Dynamic Payment Methods from Store:**

Payment methods are retrieved dynamically from `getUsablePaymentInfo()` API:
- Returns only methods enabled in: HCL Commerce Management Center → Store → Payment Methods
- Each payment method includes:
  - `paymentMethodName`: The method ID (e.g., "VISA", "COD", "ApplePay")
  - `description`: User-friendly display name (e.g., "Cash on delivery")
  - `usableBillingAddress`: Array of addresses that can be used with this method
  - `xumet_policyId`: Policy ID for the payment method
- The API automatically filters based on store configuration
- No need to hardcode or manually configure payment methods
- Case-sensitive IDs match exactly what's in store configuration

**Common Payment Method Examples (returned by API):**
- Credit Cards: `VISA`, `MasterCard`, `AMEX`, `Discover`
- Digital Wallets: `PayPal`, `ApplePay`, `GooglePay`
- Alternative: `COD` (Cash on Delivery), `BankTransfer`, `PurchaseOrder`

**For B2B Stores:**
- May include: `PurchaseOrder`, `Invoice`, `LineOfCredit`, `PaymentOnAccount`
- API returns methods appropriate for the logged-in user's organization and role

## Common Issues & Solutions

**Issue**: Payment methods not loading or showing generic options
**Solution**: Use `getUsablePaymentInfo()` API to fetch store-configured payment methods dynamically

**Issue**: Shipping methods not available
**Solution**: Check that shipping methods are properly configured in Commerce Management Center

**Issue**: No addresses available for user
**Solution**: Implement address management or allow address entry during checkout

**Issue**: Checkout fails after all steps completed
**Solution**: Ensure all required fields are included in `addPaymentInstruction()` and `updateShippingInfo()` calls

---

## B2B Checkout Implementation

### Purchase Order Number Handling

B2B organizations often require purchase order numbers for order processing. The cart response includes a flag indicating if a PO number is required.

#### Checking PO Number Requirement

```typescript
const cart = await commerceClient.cart.getCartDirect();

// Check if PO number is required
const isPORequired = cart?.x_isPurchaseOrderNumberRequired === 'true' || 
                     cart?.x_isPurchaseOrderNumberRequired === true;
```

#### Collecting PO Number in Checkout

1. **Display PO Number Field**: Show the input field when `x_isPurchaseOrderNumberRequired` is true
2. **Validate Before Checkout**: Ensure PO number is provided if required
3. **Include in Checkout Request**: Pass `purchaseorder_id` in the checkout call

**Example Implementation:**

```typescript
// In your checkout component
const [purchaseOrderNumber, setPurchaseOrderNumber] = useState('');
const isPORequired = cart?.x_isPurchaseOrderNumberRequired === 'true' || 
                     cart?.x_isPurchaseOrderNumberRequired === true;

// In checkout handler
const handleCheckout = async () => {
  // Validate PO number if required
  if (isPORequired && !purchaseOrderNumber) {
    setError('Purchase order number is required');
    return;
  }
  
  // ... other checkout steps ...
  
  // Include PO number in checkout request
  const response = await commerceClient.cart.checkout({
    notifyOrderSubmitted: '1',
    notifyMerchant: '1',
    notifyShopper: '1',
    ...(isPORequired && purchaseOrderNumber && { 
      purchaseorder_id: purchaseOrderNumber 
    })
  });
};
```

#### UI Example for PO Number Field

```typescript
{isPORequired && (
  <section className="mb-6">
    <h2 className="text-xl font-bold mb-4">Purchase Order Information</h2>
    
    {/* Warning banner */}
    <div className="p-4 bg-yellow-50 border border-yellow-200 rounded-lg mb-4">
      <p className="text-sm font-semibold text-yellow-800 mb-1">
        ⚠️ Purchase Order Number Required
      </p>
      <p className="text-xs text-yellow-700">
        Your organization requires a purchase order number for this order.
      </p>
    </div>
    
    {/* PO Number input */}
    <div>
      <label 
        htmlFor="purchaseOrderNumber" 
        className="block text-sm font-medium text-gray-700 mb-2"
      >
        Purchase Order Number *
      </label>
      <input
        type="text"
        id="purchaseOrderNumber"
        value={purchaseOrderNumber}
        onChange={(e) => setPurchaseOrderNumber(e.target.value)}
        required
        className="w-full px-4 py-2 border border-gray-300 rounded-md shadow-sm focus:ring-primary focus:border-primary"
        placeholder="Enter purchase order number"
      />
    </div>
  </section>
)}
```

### B2B Organization Context in Checkout

The cart response includes organization information that can be displayed during checkout:

```typescript
const cart = await commerceClient.cart.getCartDirect();

// Organization context
const orgId = cart.orgUniqueID;                    // "7333333333333342335"
const orgName = cart.orgDistinguishedName;         // "o=demoorg_rossi,o=root organization"
const buyerId = cart.buyerId;                      // "33"
const buyerDN = cart.buyerDistinguishedName;       // "uid=rossidemo,o=demoorg_rossi,o=root organization"

// Display organization context in checkout UI
{orgId && (
  <div className="mb-4 p-3 bg-blue-50 rounded">
    <p className="text-sm">
      <strong>Organization:</strong> {orgName}
    </p>
    {buyerId && (
      <p className="text-sm">
        <strong>Buyer ID:</strong> {buyerId}
      </p>
    )}
  </div>
)}
```

### B2B Address Handling

B2B carts support both personal and organization addresses. The `getUsableShippingInfo()` response includes both types:

```typescript
const shippingInfo = await commerceClient.cart.getUsableShippingInfo();

// Addresses include both personal and organization addresses
shippingInfo.usableShippingAddress?.forEach((addr: any) => {
  console.log(addr.nickName);  // Could be personal nickname or organization name
  console.log(addr.addressId);
  
  // Distinguish between personal and organization addresses
  const isOrgAddress = addr.nickName === cart?.orgDistinguishedName?.split(',')[0]?.replace('o=', '') ||
                       addr.nickName?.includes('org');
});
```

### B2B Checkout Integration Checklist

- ✅ Check `x_isPurchaseOrderNumberRequired` flag from cart
- ✅ Display PO number input field when required
- ✅ Validate PO number before submitting checkout
- ✅ Include `purchaseorder_id` in checkout request if required
- ✅ Display organization context information (org name, buyer ID)
- ✅ Support both personal and organization addresses in shipping selection
- ✅ Show appropriate warnings/notifications for B2B-specific requirements
