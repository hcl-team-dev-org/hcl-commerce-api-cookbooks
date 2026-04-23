# Store Locator Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - API endpoint patterns
> - Error handling
> - Image handling (if displaying store photos)

## 📍 IMPLEMENT STORE LOCATOR

**User Command**: "implement store locator" OR "add store finder" OR "create store locator page"

## ⚠️ CRITICAL - Store Locator Overview

The store locator feature allows users to:
- Find nearby stores by location (city, state, country)
- Find stores by GPS coordinates (latitude/longitude)
- View store details (address, hours, amenities)
- Filter stores by attributes (beauty center, store type, etc.)
- Navigate geographic hierarchies (countries → states → cities)

**Key Points:**
- Most store locator endpoints are **public** (no authentication required)
- Store search can be site-level or store-level (`siteLevelStoreSearch` parameter)
- Coordinate-based searches return stores sorted by distance
- Store attributes (hours, amenities) are in the `Attribute[]` array

## What to Do

1. Create store locator page with search interface
2. Implement location-based search (city, state, country)
3. Implement coordinate-based search (GPS/lat-long)
4. Display store results on map and in list
5. Show store details (address, hours, phone, amenities)
6. Add filtering by store attributes
7. Integrate with address forms (country/state dropdowns)

## Step 1: Create Store Locator Page Structure

**File: `src/pages/StoreLocatorPage.tsx`**

```typescript
import { useState, useEffect } from 'react';
import { commerceClient } from '@/lib/commerce';
import { MapPin, Phone, Clock, Navigation } from 'lucide-react';

interface Store {
  id: string;
  name: string;
  displayName: string;
  address: string;
  city: string;
  state: string;
  country: string;
  postalCode: string;
  phone: string;
  latitude: number;
  longitude: number;
  distance?: number;
  hours?: string;
  attributes: Record<string, string>;
}

export function StoreLocatorPage() {
  const [stores, setStores] = useState<Store[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  
  // Search by location
  const [searchCity, setSearchCity] = useState('');
  const [searchState, setSearchState] = useState('');
  const [searchCountry, setSearchCountry] = useState('');
  
  // Search by coordinates
  const [userLocation, setUserLocation] = useState<{ lat: number; lng: number } | null>(null);
  
  // Filters
  const [radius, setRadius] = useState(50);
  const [radiusUOM, setRadiusUOM] = useState<'km' | 'mi'>('km');
  const [storeType, setStoreType] = useState('');
  
  // Load stores on mount or when search changes
  useEffect(() => {
    if (searchCity || searchState || searchCountry || userLocation) {
      searchStores();
    }
  }, [searchCity, searchState, searchCountry, userLocation, radius, radiusUOM, storeType]);
  
  const searchStores = async () => {
    setLoading(true);
    setError('');
    
    try {
      let response;
      
      // Priority: Use coordinates if available (more accurate)
      if (userLocation) {
        response = await commerceClient.storeLocator.findStoresByCoordinates({
          latitude: userLocation.lat,
          longitude: userLocation.lng,
          maxItems: 20,
          radius,
          radiusUOM,
          Type: storeType || undefined,
          siteLevelStoreSearch: false
        });
      } else if (searchCity || searchState || searchCountry) {
        response = await commerceClient.storeLocator.findStoresByLocation({
          city: searchCity || undefined,
          state: searchState || undefined,
          country: searchCountry || undefined,
          radius,
          radiusUOM,
          Type: storeType || undefined,
          siteLevelStoreSearch: false,
          pageSize: 20
        });
      } else {
        return;
      }
      
      // Transform stores for display
      const transformedStores = (response.PhysicalStore || []).map((store: any) => ({
        id: store.uniqueID,
        name: store.storeName,
        displayName: store.Description?.[0]?.displayStoreName || store.storeName,
        address: store.addressLine?.[0] || '',
        city: store.city,
        state: store.stateOrProvinceName,
        country: store.country,
        postalCode: store.postalCode,
        phone: store.telephone1?.trim(),
        latitude: parseFloat(store.latitude),
        longitude: parseFloat(store.longitude),
        distance: store.distance ? parseFloat(store.distance) : undefined,
        hours: store.Attribute?.find((a: any) => a.name === 'StoreHours')?.value,
        attributes: (store.Attribute || []).reduce((acc: Record<string, string>, attr: any) => {
          acc[attr.name] = attr.value;
          return acc;
        }, {})
      }));
      
      setStores(transformedStores);
    } catch (err: any) {
      console.error('Store search failed:', err);
      setError('Failed to find stores. Please try again.');
      setStores([]);
    } finally {
      setLoading(false);
    }
  };
  
  // Get user's current location
  const handleUseMyLocation = () => {
    if (!navigator.geolocation) {
      setError('Geolocation is not supported by your browser');
      return;
    }
    
    setLoading(true);
    navigator.geolocation.getCurrentPosition(
      (position) => {
        setUserLocation({
          lat: position.coords.latitude,
          lng: position.coords.longitude
        });
        setLoading(false);
      },
      (error) => {
        console.error('Geolocation error:', error);
        setError('Unable to get your location. Please enter a location manually.');
        setLoading(false);
      }
    );
  };
  
  return (
    <div className="container py-8">
      <h1 className="text-3xl font-bold mb-8">Find a Store</h1>
      
      {/* Search Controls */}
      <div className="bg-muted p-6 rounded-lg mb-8 space-y-4">
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          <div>
            <label className="block text-sm font-medium mb-2">City</label>
            <input
              type="text"
              value={searchCity}
              onChange={(e) => setSearchCity(e.target.value)}
              placeholder="Enter city"
              className="w-full px-4 py-2 border rounded-lg"
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-2">State/Province</label>
            <input
              type="text"
              value={searchState}
              onChange={(e) => setSearchState(e.target.value)}
              placeholder="Enter state or province"
              className="w-full px-4 py-2 border rounded-lg"
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-2">Country</label>
            <input
              type="text"
              value={searchCountry}
              onChange={(e) => setSearchCountry(e.target.value)}
              placeholder="Enter country"
              className="w-full px-4 py-2 border rounded-lg"
            />
          </div>
        </div>
        
        <div className="flex items-center gap-4">
          <button
            onClick={handleUseMyLocation}
            className="flex items-center gap-2 px-4 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90"
          >
            <Navigation className="h-4 w-4" />
            Use My Location
          </button>
          
          <div className="flex items-center gap-2">
            <label className="text-sm">Radius:</label>
            <input
              type="number"
              value={radius}
              onChange={(e) => setRadius(Number(e.target.value))}
              min="1"
              max="500"
              className="w-20 px-2 py-1 border rounded"
            />
            <select
              value={radiusUOM}
              onChange={(e) => setRadiusUOM(e.target.value as 'km' | 'mi')}
              className="px-2 py-1 border rounded"
            >
              <option value="km">km</option>
              <option value="mi">mi</option>
            </select>
          </div>
        </div>
      </div>
      
      {error && (
        <div className="bg-destructive/10 text-destructive p-4 rounded mb-4">
          {error}
        </div>
      )}
      
      {loading && <div className="text-center py-8">Searching for stores...</div>}
      
      {/* Store Results */}
      {!loading && stores.length > 0 && (
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          {stores.map(store => (
            <StoreCard key={store.id} store={store} />
          ))}
        </div>
      )}
      
      {!loading && stores.length === 0 && (searchCity || searchState || searchCountry || userLocation) && (
        <div className="text-center py-8 text-muted-foreground">
          No stores found. Try adjusting your search criteria.
        </div>
      )}
    </div>
  );
}

// Store Card Component
function StoreCard({ store }: { store: Store }) {
  return (
    <div className="border rounded-lg p-6 hover:shadow-lg transition-shadow">
      <h3 className="text-xl font-bold mb-2">{store.displayName}</h3>
      
      <div className="space-y-2 text-sm text-muted-foreground">
        <div className="flex items-start gap-2">
          <MapPin className="h-4 w-4 mt-0.5 flex-shrink-0" />
          <div>
            <p>{store.address}</p>
            <p>{store.city}, {store.state} {store.postalCode}</p>
            <p>{store.country}</p>
          </div>
        </div>
        
        {store.phone && (
          <div className="flex items-center gap-2">
            <Phone className="h-4 w-4" />
            <a href={`tel:${store.phone}`} className="hover:underline">
              {store.phone}
            </a>
          </div>
        )}
        
        {store.hours && (
          <div className="flex items-start gap-2">
            <Clock className="h-4 w-4 mt-0.5 flex-shrink-0" />
            <div 
              dangerouslySetInnerHTML={{ __html: store.hours }}
              className="text-sm"
            />
          </div>
        )}
        
        {store.distance !== undefined && (
          <p className="text-primary font-semibold">
            {store.distance.toFixed(2)} {store.radiusUOM || 'km'} away
          </p>
        )}
      </div>
      
      {/* Store Attributes */}
      {Object.keys(store.attributes).length > 0 && (
        <div className="mt-4 pt-4 border-t">
          <div className="flex flex-wrap gap-2">
            {store.attributes.BeautyCenter === 'true' && (
              <span className="px-2 py-1 bg-primary/10 text-primary rounded text-xs">
                Beauty Center
              </span>
            )}
            {store.attributes.CappuccinoBar === 'true' && (
              <span className="px-2 py-1 bg-primary/10 text-primary rounded text-xs">
                Café
              </span>
            )}
            {store.attributes.Type && (
              <span className="px-2 py-1 bg-muted rounded text-xs">
                {store.attributes.Type}
              </span>
            )}
          </div>
        </div>
      )}
      
      {/* Map Link */}
      <a
        href={`https://www.google.com/maps/search/?api=1&query=${store.latitude},${store.longitude}`}
        target="_blank"
        rel="noopener noreferrer"
        className="mt-4 inline-block text-sm text-primary hover:underline"
      >
        View on Map →
      </a>
    </div>
  );
}
```

## Step 2: Integrate with Address Forms (Country/State Dropdowns)

**File: `src/components/AddressForm.tsx`**

```typescript
import { useState, useEffect } from 'react';
import { commerceClient } from '@/lib/commerce';

interface Country {
  code: string;
  name: string;
  states: Array<{ code: string; name: string }>;
}

export function AddressForm() {
  const [countries, setCountries] = useState<Country[]>([]);
  const [selectedCountry, setSelectedCountry] = useState('');
  const [selectedState, setSelectedState] = useState('');
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    loadCountries();
  }, []);
  
  const loadCountries = async () => {
    try {
      // Option 1: Use SDK method (if available)
      // const response = await commerceClient.storeLocator.getCountries();
      
      // Option 2: Call endpoint directly for country_state_list format
      const response = await fetch(
        `/wcs/resources/store/${import.meta.env.VITE_STOREID}/country/country_state_list?responseFormat=json`
      );
      const data = await response.json();
      
      const countriesData = (data.countries || []).map((country: any) => ({
        code: country.code,
        name: country.displayName,
        states: (country.states || []).map((state: any) => ({
          code: state.code,
          name: state.displayName
        }))
      }));
      
      setCountries(countriesData);
    } catch (error) {
      console.error('Failed to load countries:', error);
    } finally {
      setLoading(false);
    }
  };
  
  const selectedCountryData = countries.find(c => c.code === selectedCountry);
  
  return (
    <form className="space-y-4">
      <div>
        <label className="block text-sm font-medium mb-2">Country</label>
        <select
          value={selectedCountry}
          onChange={(e) => {
            setSelectedCountry(e.target.value);
            setSelectedState(''); // Reset state when country changes
          }}
          className="w-full px-4 py-2 border rounded-lg"
          disabled={loading}
        >
          <option value="">Select a country</option>
          {countries.map(country => (
            <option key={country.code} value={country.code}>
              {country.name}
            </option>
          ))}
        </select>
      </div>
      
      {selectedCountryData && selectedCountryData.states.length > 0 && (
        <div>
          <label className="block text-sm font-medium mb-2">State/Province</label>
          <select
            value={selectedState}
            onChange={(e) => setSelectedState(e.target.value)}
            className="w-full px-4 py-2 border rounded-lg"
          >
            <option value="">Select a state/province</option>
            {selectedCountryData.states.map(state => (
              <option key={state.code} value={state.code}>
                {state.name}
              </option>
            ))}
          </select>
        </div>
      )}
      
      {/* Other address fields */}
    </form>
  );
}
```

## Step 3: Store Detail Page

**File: `src/pages/StoreDetailPage.tsx`**

```typescript
import { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import { commerceClient } from '@/lib/commerce';
import { MapPin, Phone, Clock } from 'lucide-react';

export function StoreDetailPage() {
  const { storeId } = useParams<{ storeId: string }>();
  const [store, setStore] = useState<any>(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    if (storeId) {
      loadStoreDetails(storeId);
    }
  }, [storeId]);
  
  const loadStoreDetails = async (storeUniqueId: string) => {
    try {
      const response = await commerceClient.storeLocator.findStoresByIds({
        physicalStoreId: storeUniqueId
      });
      
      const storeData = response.PhysicalStore?.[0];
      if (storeData) {
        setStore({
          id: storeData.uniqueID,
          name: storeData.storeName,
          displayName: storeData.Description?.[0]?.displayStoreName || storeData.storeName,
          address: storeData.addressLine?.[0] || '',
          city: storeData.city,
          state: storeData.stateOrProvinceName,
          country: storeData.country,
          postalCode: storeData.postalCode,
          phone: storeData.telephone1?.trim(),
          latitude: parseFloat(storeData.latitude),
          longitude: parseFloat(storeData.longitude),
          hours: storeData.Attribute?.find((a: any) => a.name === 'StoreHours')?.value,
          attributes: (storeData.Attribute || []).reduce((acc: Record<string, string>, attr: any) => {
            acc[attr.name] = attr.value;
            return acc;
          }, {})
        });
      }
    } catch (error) {
      console.error('Failed to load store details:', error);
    } finally {
      setLoading(false);
    }
  };
  
  if (loading) {
    return <div className="container py-8">Loading store details...</div>;
  }
  
  if (!store) {
    return <div className="container py-8">Store not found</div>;
  }
  
  return (
    <div className="container py-8">
      <h1 className="text-3xl font-bold mb-8">{store.displayName}</h1>
      
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
        <div>
          <div className="space-y-4">
            <div className="flex items-start gap-3">
              <MapPin className="h-5 w-5 mt-1 text-primary" />
              <div>
                <p className="font-semibold">Address</p>
                <p className="text-muted-foreground">
                  {store.address}<br />
                  {store.city}, {store.state} {store.postalCode}<br />
                  {store.country}
                </p>
              </div>
            </div>
            
            {store.phone && (
              <div className="flex items-center gap-3">
                <Phone className="h-5 w-5 text-primary" />
                <div>
                  <p className="font-semibold">Phone</p>
                  <a href={`tel:${store.phone}`} className="text-primary hover:underline">
                    {store.phone}
                  </a>
                </div>
              </div>
            )}
            
            {store.hours && (
              <div className="flex items-start gap-3">
                <Clock className="h-5 w-5 mt-1 text-primary" />
                <div>
                  <p className="font-semibold">Store Hours</p>
                  <div 
                    dangerouslySetInnerHTML={{ __html: store.hours }}
                    className="text-muted-foreground"
                  />
                </div>
              </div>
            )}
          </div>
          
          {/* Store Attributes */}
          {Object.keys(store.attributes).length > 0 && (
            <div className="mt-6">
              <h2 className="text-xl font-bold mb-4">Store Features</h2>
              <div className="flex flex-wrap gap-2">
                {store.attributes.BeautyCenter === 'true' && (
                  <span className="px-3 py-1 bg-primary/10 text-primary rounded">
                    Beauty Center
                  </span>
                )}
                {store.attributes.CappuccinoBar === 'true' && (
                  <span className="px-3 py-1 bg-primary/10 text-primary rounded">
                    Café
                  </span>
                )}
                {store.attributes.DesignerStudio === 'true' && (
                  <span className="px-3 py-1 bg-primary/10 text-primary rounded">
                    Designer Studio
                  </span>
                )}
                {store.attributes.Type && (
                  <span className="px-3 py-1 bg-muted rounded">
                    {store.attributes.Type}
                  </span>
                )}
              </div>
            </div>
          )}
        </div>
        
        {/* Map Embed */}
        <div>
          <iframe
            width="100%"
            height="400"
            style={{ border: 0 }}
            loading="lazy"
            allowFullScreen
            src={`https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY&q=${store.latitude},${store.longitude}`}
          />
        </div>
      </div>
    </div>
  );
}
```

## Step 4: Geographic Hierarchy Navigation (B2B Stores)

For B2B stores that display countries where stores are located:

```typescript
import { useState, useEffect } from 'react';
import { commerceClient } from '@/lib/commerce';

interface GeoNode {
  id: string;
  name: string;
  type: string;
  description: string;
}

export function StoreLocatorHierarchy() {
  const [topNodes, setTopNodes] = useState<GeoNode[]>([]);
  const [selectedNode, setSelectedNode] = useState<GeoNode | null>(null);
  const [childNodes, setChildNodes] = useState<GeoNode[]>([]);
  
  useEffect(() => {
    loadTopNodes();
  }, []);
  
  useEffect(() => {
    if (selectedNode) {
      loadChildNodes(selectedNode.id);
    }
  }, [selectedNode]);
  
  const loadTopNodes = async () => {
    try {
      // Note: Geo node methods may not be in SDK yet
      // You may need to call the endpoint directly:
      // GET /store/{storeId}/geonode/byTopGeoNode?siteLevelSearch=false
      const response = await fetch(
        `/wcs/resources/store/${import.meta.env.VITE_STOREID}/geonode/byTopGeoNode?siteLevelSearch=false&responseFormat=json`
      );
      const data = await response.json();
      
      const nodes = (data.GeoNode || []).map((node: any) => ({
        id: node.uniqueID,
        name: node.name,
        type: node.type,
        description: node.Description?.[0]?.shortDescription || node.name
      }));
      
      setTopNodes(nodes);
    } catch (error) {
      console.error('Failed to load top geo nodes:', error);
    }
  };
  
  const loadChildNodes = async (parentGeoId: string) => {
    try {
      // Note: Geo node methods may not be in SDK yet
      // You may need to call the endpoint directly:
      // GET /store/{storeId}/geonode/byParentGeoNode/{parentgeoid}
      const response = await fetch(
        `/wcs/resources/store/${import.meta.env.VITE_STOREID}/geonode/byParentGeoNode/${parentGeoId}?responseFormat=json`
      );
      const data = await response.json();
      
      const nodes = (data.GeoNode || []).map((node: any) => ({
        id: node.uniqueID,
        name: node.name,
        type: node.type,
        description: node.Description?.[0]?.shortDescription || node.name
      }));
      
      setChildNodes(nodes);
    } catch (error) {
      console.error('Failed to load child nodes:', error);
    }
  };
  
  return (
    <div className="container py-8">
      <h1 className="text-3xl font-bold mb-8">Find Stores by Location</h1>
      
      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        {/* Top Level (Countries) */}
        <div>
          <h2 className="text-xl font-bold mb-4">Countries</h2>
          <div className="space-y-2">
            {topNodes.map(node => (
              <button
                key={node.id}
                onClick={() => setSelectedNode(node)}
                className={`w-full text-left p-3 border rounded-lg hover:bg-muted ${
                  selectedNode?.id === node.id ? 'border-primary bg-primary/5' : ''
                }`}
              >
                {node.name}
              </button>
            ))}
          </div>
        </div>
        
        {/* Child Level (States/Provinces) */}
        {selectedNode && (
          <div>
            <h2 className="text-xl font-bold mb-4">
              {selectedNode.type === 'CNTY' ? 'States/Provinces' : 'Cities'}
            </h2>
            <div className="space-y-2">
              {childNodes.map(node => (
                <button
                  key={node.id}
                  onClick={() => {
                    // Load stores for this geo node
                    // Or navigate to next level if it's a state/province
                  }}
                  className="w-full text-left p-3 border rounded-lg hover:bg-muted"
                >
                  {node.name}
                </button>
              ))}
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
```

## Step 5: Map Integration (Optional)

For displaying stores on an interactive map, integrate with Google Maps, Mapbox, or similar:

```typescript
import { useEffect, useRef } from 'react';

interface Store {
  id: string;
  name: string;
  latitude: number;
  longitude: number;
  distance?: number;
}

export function StoreMap({ stores }: { stores: Store[] }) {
  const mapRef = useRef<HTMLDivElement>(null);
  const mapInstanceRef = useRef<any>(null);
  
  useEffect(() => {
    if (!mapRef.current || stores.length === 0) return;
    
    // Initialize map (example with Google Maps)
    if (!mapInstanceRef.current) {
      mapInstanceRef.current = new window.google.maps.Map(mapRef.current, {
        center: { lat: stores[0].latitude, lng: stores[0].longitude },
        zoom: 12
      });
    }
    
    // Clear existing markers
    // Add markers for each store
    stores.forEach(store => {
      new window.google.maps.Marker({
        position: { lat: store.latitude, lng: store.longitude },
        map: mapInstanceRef.current,
        title: store.name
      });
    });
    
    // Fit bounds to show all stores
    if (stores.length > 1) {
      const bounds = new window.google.maps.LatLngBounds();
      stores.forEach(store => {
        bounds.extend({ lat: store.latitude, lng: store.longitude });
      });
      mapInstanceRef.current.fitBounds(bounds);
    }
  }, [stores]);
  
  return <div ref={mapRef} className="w-full h-96 rounded-lg" />;
}
```

## Integration Checklist

- ✅ **Store Locator Page** created with search interface
- ✅ **Location search** implemented (city, state, country)
- ✅ **Coordinate search** implemented (GPS/lat-long)
- ✅ **"Use My Location"** button with geolocation API
- ✅ **Store results** displayed in cards with key information
- ✅ **Store details** shown (address, phone, hours, attributes)
- ✅ **Distance displayed** for coordinate-based searches
- ✅ **Store attributes** displayed (beauty center, café, store type)
- ✅ **Country/State dropdowns** integrated in address forms
- ✅ **Store detail page** for individual store views
- ✅ **Map integration** (optional) for visual store locations
- ✅ **Error handling** for failed searches and geolocation
- ✅ **Loading states** during search operations
- ✅ **Empty states** when no stores found
- ✅ **Filtering** by radius, store type, and attributes
- ✅ **Geographic hierarchy** navigation (for B2B stores)

## Common Issues & Solutions

**Issue**: Stores not found when searching
**Solution**: 
- Verify `siteLevelStoreSearch` parameter (try both `true` and `false`)
- Check that location parameters match store data exactly (case-sensitive)
- Ensure stores are configured in Commerce Management Center

**Issue**: Geolocation not working
**Solution**: 
- Check browser permissions for location access
- Provide fallback to manual location entry
- Handle geolocation errors gracefully

**Issue**: Distance not showing in results
**Solution**: 
- Distance is only returned when searching by coordinates
- Ensure `findStoresByCoordinates()` is used for GPS-based searches
- Parse `distance` field as number (may be string)

**Issue**: Store hours showing HTML tags
**Solution**: 
- Store hours may contain HTML (`<br />` tags)
- Use `dangerouslySetInnerHTML` to render HTML content
- Or parse and convert to plain text if needed

**Issue**: Country/State dropdown not populating
**Solution**: 
- Verify `getCountries()` API call is successful
- Check that countries have states configured in Commerce
- Handle empty state arrays gracefully

**Issue**: Store attributes not displaying
**Solution**: 
- Store attributes are in `Attribute[]` array
- Each attribute has `name`, `value`, `displayName`, `displayValue`
- Filter attributes by `name` to find specific ones (e.g., `StoreHours`, `BeautyCenter`)

**Issue**: Multiple stores with same name
**Solution**: 
- Use `uniqueID` as the key for React lists
- Display additional identifying information (address, city) to differentiate
- Link to store detail page using `uniqueID`

**Issue**: Map not showing stores
**Solution**: 
- Verify latitude/longitude are valid numbers
- Check map API key is configured correctly
- Ensure map library is loaded before rendering

**Issue**: Search too slow
**Solution**: 
- Add debouncing to search input
- Limit results with `maxItems` or `pageSize`
- Cache country/state data (rarely changes)
- Use coordinate search when possible (faster than location search)

**Issue**: Store locator requires authentication
**Solution**: 
- Most endpoints are public, but some store configurations may require tokens
- Check your Commerce configuration
- If needed, include `WCToken` and `WCTrustedToken` headers
