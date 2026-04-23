# Authentication Implementation Guide

> **📋 Before You Start**: Ensure you have completed the setup steps in `FRONTEND_CURSORRULES`:
> - Commerce client initialized (`src/lib/commerce.ts`)
> - Environment variables configured
> - Vite proxy configured
> 
> **🔗 General Rules**: See `FRONTEND_CURSORRULES` for critical rules about:
> - Session persistence (localStorage tokens)
> - Token restoration on app mount
> - Guest vs registered sessions

## 🔐 IMPLEMENT AUTHENTICATION

**User Command**: "implement login" OR "add authentication"

## ⚠️ CRITICAL - Session Persistence

- Commerce tokens (WCToken, WCTrustedToken) MUST persist across page refreshes
- Store tokens in localStorage IMMEDIATELY after login/guest session creation
- Restore tokens on app initialization and VALIDATE they're still valid
- Validate tokens by making a lightweight API call (e.g., getCart) to ensure server recognizes them
- Use `isInitializing` state to prevent race conditions during session restoration
- Always call `commerceClient.setTokens()` after restoring from localStorage
- Clear invalid/expired tokens automatically if validation fails

## What to Do

1. Create AuthContext with token persistence
2. Find login form component
3. Wire submit handler to API
4. Handle errors and show user feedback
5. Redirect on success
6. Implement logout button with token cleanup
7. Initialize guest session if no user logged in

## Step 1: Create Auth Context with Token Persistence

**File: `src/contexts/AuthContext.tsx`**

```typescript
import { createContext, useContext, useState, useCallback, useEffect, ReactNode } from 'react';
import { commerceClient } from '@/lib/commerce';

interface AuthContextType {
  isLoggedIn: boolean;
  userId: string | null;
  isGuest: boolean;
  isInitializing: boolean;
  login: (username: string, password: string) => Promise<void>;
  logout: () => Promise<void>;
  initializeSession: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}

export function AuthProvider({ children }: { children: ReactNode }) {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [userId, setUserId] = useState<string | null>(null);
  const [isGuest, setIsGuest] = useState(false);
  const [isInitializing, setIsInitializing] = useState(true);
  
  // ✅ CRITICAL: Restore session from localStorage on mount and validate tokens
  useEffect(() => {
    const restoreSession = async () => {
      setIsInitializing(true);
      
      const tokens = {
        WCToken: localStorage.getItem('WCToken'),
        WCTrustedToken: localStorage.getItem('WCTrustedToken'),
      };
      
      const storedUserId = localStorage.getItem('userId');
      const storedIsGuest = localStorage.getItem('isGuest') === 'true';
      
      // If we have tokens, restore them and validate
      if (tokens.WCToken && tokens.WCTrustedToken) {
        // Restore tokens to SDK immediately
        commerceClient.setTokens(tokens);
        
        // Validate tokens by making a lightweight API call
        // This ensures the session is still valid on the server
        try {
          // Use a simple API call to validate tokens
          // Try getCart first (works for both guest and registered users)
          // If it fails with 401/403, tokens are invalid
          // If it fails for other reasons (no cart), tokens might still be valid
          try {
            await commerceClient.cart.getCart({
              currency: 'USD',
              langId: '-1',
            });
          } catch (cartError: any) {
            // If it's an authentication error (401/403), tokens are invalid
            if (cartError?.message?.includes('401') || cartError?.message?.includes('403')) {
              throw cartError; // Re-throw to trigger token cleanup
            }
            // Otherwise, cart might just not exist - tokens are still valid
            // Continue to restore session
          }
          
          // Tokens are valid - restore session state
          setUserId(storedUserId);
          setIsGuest(storedIsGuest);
          setIsLoggedIn(true);
        } catch (error: any) {
          // Tokens are invalid or expired - clear them
          // Only clear if it's an authentication error
          const isAuthError = error?.message?.includes('401') || 
                            error?.message?.includes('403') ||
                            error?.message?.includes('Unauthorized');
          
          if (isAuthError) {
            console.warn('Session tokens invalid, clearing session:', error);
            localStorage.removeItem('WCToken');
            localStorage.removeItem('WCTrustedToken');
            localStorage.removeItem('userId');
            localStorage.removeItem('isGuest');
            commerceClient.setTokens({});
            setIsLoggedIn(false);
            setUserId(null);
            setIsGuest(false);
          } else {
            // Non-auth error - assume tokens are valid and restore session
            setUserId(storedUserId);
            setIsGuest(storedIsGuest);
            setIsLoggedIn(true);
          }
        }
      }
      
      setIsInitializing(false);
    };
    
    void restoreSession();
  }, []);
  
  const login = useCallback(async (username: string, password: string) => {
    const response = await commerceClient.auth.loginRegisteredUser(username, password);
    
    // ✅ CRITICAL: Persist tokens to localStorage IMMEDIATELY after login
    // This ensures tokens are saved even if the component unmounts
    localStorage.setItem('WCToken', response.WCToken);
    localStorage.setItem('WCTrustedToken', response.WCTrustedToken);
    localStorage.setItem('userId', response.userId);
    localStorage.setItem('isGuest', 'false');
    
    // Update state
    setIsLoggedIn(true);
    setUserId(response.userId);
    setIsGuest(false);
    
    // ✅ CRITICAL: Ensure SDK has the tokens for immediate use
    commerceClient.setTokens({
      WCToken: response.WCToken,
      WCTrustedToken: response.WCTrustedToken,
    });
  }, []);
  
  const logout = useCallback(async () => {
    try {
      if (isGuest) {
        await commerceClient.auth.logoutGuest();
      } else {
        await commerceClient.auth.logoutRegisteredUser();
      }
    } catch (error) {
      console.error('Logout API error:', error);
    }
    
    // ✅ CRITICAL: Clear all session data
    localStorage.removeItem('WCToken');
    localStorage.removeItem('WCTrustedToken');
    localStorage.removeItem('userId');
    localStorage.removeItem('isGuest');
    
    setIsLoggedIn(false);
    setUserId(null);
    setIsGuest(false);
  }, [isGuest]);
  
  const initializeSession = useCallback(async () => {
    // ✅ CRITICAL: Only create guest session if:
    // 1. Not already logged in
    // 2. Not currently initializing (to avoid race conditions)
    // 3. No tokens exist in localStorage
    if (!isLoggedIn && !isInitializing) {
      const hasTokens = localStorage.getItem('WCToken') && localStorage.getItem('WCTrustedToken');
      
      if (!hasTokens) {
        try {
          const response = await commerceClient.auth.createGuestSession();
          
          // ✅ CRITICAL: Persist guest tokens immediately
          localStorage.setItem('WCToken', response.WCToken);
          localStorage.setItem('WCTrustedToken', response.WCTrustedToken);
          localStorage.setItem('userId', response.userId);
          localStorage.setItem('isGuest', 'true');
          
          // Update state
          setIsLoggedIn(true);
          setUserId(response.userId);
          setIsGuest(true);
          
          // ✅ CRITICAL: Ensure SDK has the tokens
          commerceClient.setTokens({
            WCToken: response.WCToken,
            WCTrustedToken: response.WCTrustedToken,
          });
        } catch (error) {
          console.error('Failed to create guest session:', error);
        }
      }
    }
  }, [isLoggedIn, isInitializing]);
  
  return (
    <AuthContext.Provider value={{ 
      isLoggedIn, 
      userId, 
      isGuest, 
      isInitializing,
      login, 
      logout, 
      initializeSession 
    }}>
      {children}
    </AuthContext.Provider>
  );
}
```

**Wrap your app with AuthProvider:**
```typescript
// src/App.tsx or main.tsx
import { AuthProvider } from '@/contexts/AuthContext';
import { CartProvider } from '@/contexts/CartProvider';

function App() {
  return (
    <AuthProvider>
      <CartProvider>
        {/* Your app routes */}
      </CartProvider>
    </AuthProvider>
  );
}
```

## Step 2: Initialize Session on App Mount

```typescript
// In your main App component or layout
import { useAuth } from '@/contexts/AuthContext';
import { useEffect } from 'react';

function Layout() {
  const { initializeSession, isInitializing } = useAuth();
  
  useEffect(() => {
    // ✅ CRITICAL: Wait for session restoration to complete before initializing
    // The restoreSession in AuthProvider runs first, then we initialize guest if needed
    if (!isInitializing) {
      initializeSession();
    }
  }, [initializeSession, isInitializing]);
  
  // Show loading state while restoring session
  if (isInitializing) {
    return <div>Loading...</div>; // Or your loading component
  }
  
  return (
    // Your layout JSX
  );
}
```

## Step 3: Login Form Implementation

```typescript
import { useState } from 'react';
import { useAuth } from '@/contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import { useToast } from '@/hooks/use-toast';

export function LoginForm() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const { toast } = useToast();
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  
  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!username.trim() || !password.trim()) {
      setError('Please enter both username and password');
      return;
    }
    
    setLoading(true);
    setError('');
    
    try {
      // ✅ Tokens automatically stored in localStorage
      await login(username, password);
      
      toast({ title: 'Login successful' });
      navigate('/account');
    } catch (error) {
      console.error('Login failed:', error);
      setError('Invalid username or password. Please try again.');
    } finally {
      setLoading(false);
    }
  };
  
  return (
    <form onSubmit={handleLogin} className="space-y-4 max-w-md mx-auto">
      <h2 className="text-2xl font-bold text-center">Sign In</h2>
      
      {error && (
        <div className="p-3 bg-destructive/10 text-destructive rounded-lg text-sm">
          {error}
        </div>
      )}
      
      <div>
        <label htmlFor="username" className="block text-sm font-medium mb-2">
          Username or Email
        </label>
        <input
          id="username"
          type="text"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
          placeholder="Enter your username or email"
          className="w-full px-3 py-2 border rounded-lg focus:outline-none focus:border-primary"
          disabled={loading}
        />
      </div>
      
      <div>
        <label htmlFor="password" className="block text-sm font-medium mb-2">
          Password
        </label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Enter your password"
          className="w-full px-3 py-2 border rounded-lg focus:outline-none focus:border-primary"
          disabled={loading}
        />
      </div>
      
      <button
        type="submit"
        disabled={loading || !username.trim() || !password.trim()}
        className="w-full py-2 bg-primary text-primary-foreground rounded-lg font-semibold disabled:opacity-50"
      >
        {loading ? 'Signing In...' : 'Sign In'}
      </button>
      
      <div className="text-center text-sm text-muted-foreground">
        Don't have an account? <a href="/register" className="text-primary hover:underline">Sign up</a>
      </div>
    </form>
  );
}
```

## Step 4: User Menu with Logout

```typescript
import { useAuth } from '@/contexts/AuthContext';
import { useNavigate } from 'react-router-dom';
import { useToast } from '@/hooks/use-toast';

export function UserMenu() {
  const { logout, isLoggedIn, isGuest, userId } = useAuth();
  const navigate = useNavigate();
  const { toast } = useToast();
  
  const handleLogout = async () => {
    try {
      // ✅ Tokens automatically cleared from localStorage
      await logout();
      
      toast({ title: 'Logged out successfully' });
      navigate('/');
    } catch (error) {
      console.error('Logout failed:', error);
      toast({ 
        title: 'Logout failed', 
        description: 'Please try again',
        variant: 'destructive' 
      });
    }
  };
  
  if (!isLoggedIn || isGuest) {
    return (
      <div className="flex gap-2">
        <a href="/login" className="px-4 py-2 text-primary hover:underline">
          Sign In
        </a>
        <a href="/register" className="px-4 py-2 bg-primary text-primary-foreground rounded-lg">
          Sign Up
        </a>
      </div>
    );
  }
  
  return (
    <div className="relative group">
      <button className="flex items-center gap-2 px-4 py-2 hover:bg-muted rounded-lg">
        <span>My Account</span>
        <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M19 9l-7 7-7-7" />
        </svg>
      </button>
      
      {/* Dropdown menu */}
      <div className="absolute right-0 mt-2 w-48 bg-white border rounded-lg shadow-lg opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all">
        <div className="p-3 border-b">
          <p className="text-sm font-medium">Welcome!</p>
          <p className="text-xs text-muted-foreground">User ID: {userId}</p>
        </div>
        
        <div className="p-1">
          <a href="/account" className="block px-3 py-2 text-sm hover:bg-muted rounded">
            My Account
          </a>
          <a href="/account/orders" className="block px-3 py-2 text-sm hover:bg-muted rounded">
            Order History
          </a>
          <a href="/account/wishlists" className="block px-3 py-2 text-sm hover:bg-muted rounded">
            Wishlists
          </a>
          <button
            onClick={handleLogout}
            className="block w-full text-left px-3 py-2 text-sm hover:bg-muted rounded text-destructive"
          >
            Sign Out
          </button>
        </div>
      </div>
    </div>
  );
}
```

## Step 5: Protected Route Component

```typescript
import { useAuth } from '@/contexts/AuthContext';
import { Navigate, useLocation } from 'react-router-dom';

interface ProtectedRouteProps {
  children: React.ReactNode;
  requireAuth?: boolean;  // true = require registered user, false = allow guest
}

export function ProtectedRoute({ children, requireAuth = true }: ProtectedRouteProps) {
  const { isLoggedIn, isGuest } = useAuth();
  const location = useLocation();
  
  // Not logged in at all
  if (!isLoggedIn) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }
  
  // Guest user but registered user required
  if (requireAuth && isGuest) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }
  
  return <>{children}</>;
}

// Usage in router
<Route path="/account" element={
  <ProtectedRoute requireAuth={true}>
    <AccountPage />
  </ProtectedRoute>
} />

<Route path="/cart" element={
  <ProtectedRoute requireAuth={false}>  {/* Allow guest checkout */}
    <CartPage />
  </ProtectedRoute>
} />
```

## Step 6: Registration Form (Optional)

```typescript
import { useState } from 'react';
import { commerceClient } from '@/lib/commerce';
import { useNavigate } from 'react-router-dom';
import { useToast } from '@/hooks/use-toast';

export function RegisterForm() {
  const navigate = useNavigate();
  const { toast } = useToast();
  const [formData, setFormData] = useState({
    firstName: '',
    lastName: '',
    email: '',
    password: '',
    confirmPassword: ''
  });
  const [loading, setLoading] = useState(false);
  const [errors, setErrors] = useState<Record<string, string>>({});
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    // Validation
    const newErrors: Record<string, string> = {};
    
    if (!formData.firstName.trim()) newErrors.firstName = 'First name is required';
    if (!formData.lastName.trim()) newErrors.lastName = 'Last name is required';
    if (!formData.email.trim()) newErrors.email = 'Email is required';
    if (formData.password.length < 8) newErrors.password = 'Password must be at least 8 characters';
    if (formData.password !== formData.confirmPassword) {
      newErrors.confirmPassword = 'Passwords do not match';
    }
    
    setErrors(newErrors);
    if (Object.keys(newErrors).length > 0) return;
    
    setLoading(true);
    try {
      await commerceClient.auth.registerUser({
        firstName: formData.firstName,
        lastName: formData.lastName,
        email: formData.email,
        logonId: formData.email,
        logonPassword: formData.password,
        logonPasswordVerify: formData.confirmPassword
      });
      
      toast({ 
        title: 'Registration successful',
        description: 'You can now sign in with your credentials'
      });
      
      navigate('/login');
    } catch (error) {
      console.error('Registration failed:', error);
      setErrors({ general: 'Registration failed. Please try again.' });
    } finally {
      setLoading(false);
    }
  };
  
  const handleChange = (field: string, value: string) => {
    setFormData(prev => ({ ...prev, [field]: value }));
    if (errors[field]) {
      setErrors(prev => ({ ...prev, [field]: '' }));
    }
  };
  
  return (
    <form onSubmit={handleSubmit} className="space-y-4 max-w-md mx-auto">
      <h2 className="text-2xl font-bold text-center">Create Account</h2>
      
      {errors.general && (
        <div className="p-3 bg-destructive/10 text-destructive rounded-lg text-sm">
          {errors.general}
        </div>
      )}
      
      <div className="grid grid-cols-2 gap-4">
        <div>
          <label className="block text-sm font-medium mb-2">First Name</label>
          <input
            type="text"
            value={formData.firstName}
            onChange={(e) => handleChange('firstName', e.target.value)}
            className={`w-full px-3 py-2 border rounded-lg ${errors.firstName ? 'border-destructive' : ''}`}
          />
          {errors.firstName && <p className="text-sm text-destructive mt-1">{errors.firstName}</p>}
        </div>
        
        <div>
          <label className="block text-sm font-medium mb-2">Last Name</label>
          <input
            type="text"
            value={formData.lastName}
            onChange={(e) => handleChange('lastName', e.target.value)}
            className={`w-full px-3 py-2 border rounded-lg ${errors.lastName ? 'border-destructive' : ''}`}
          />
          {errors.lastName && <p className="text-sm text-destructive mt-1">{errors.lastName}</p>}
        </div>
      </div>
      
      <div>
        <label className="block text-sm font-medium mb-2">Email</label>
        <input
          type="email"
          value={formData.email}
          onChange={(e) => handleChange('email', e.target.value)}
          className={`w-full px-3 py-2 border rounded-lg ${errors.email ? 'border-destructive' : ''}`}
        />
        {errors.email && <p className="text-sm text-destructive mt-1">{errors.email}</p>}
      </div>
      
      <div>
        <label className="block text-sm font-medium mb-2">Password</label>
        <input
          type="password"
          value={formData.password}
          onChange={(e) => handleChange('password', e.target.value)}
          className={`w-full px-3 py-2 border rounded-lg ${errors.password ? 'border-destructive' : ''}`}
        />
        {errors.password && <p className="text-sm text-destructive mt-1">{errors.password}</p>}
      </div>
      
      <div>
        <label className="block text-sm font-medium mb-2">Confirm Password</label>
        <input
          type="password"
          value={formData.confirmPassword}
          onChange={(e) => handleChange('confirmPassword', e.target.value)}
          className={`w-full px-3 py-2 border rounded-lg ${errors.confirmPassword ? 'border-destructive' : ''}`}
        />
        {errors.confirmPassword && <p className="text-sm text-destructive mt-1">{errors.confirmPassword}</p>}
      </div>
      
      <button
        type="submit"
        disabled={loading}
        className="w-full py-2 bg-primary text-primary-foreground rounded-lg font-semibold disabled:opacity-50"
      >
        {loading ? 'Creating Account...' : 'Create Account'}
      </button>
    </form>
  );
}
```

## Session Persistence Benefits

- ✅ **Page refresh maintains login** - Tokens restored from localStorage
- ✅ **Cart persists** - User's cart available across sessions
- ✅ **Guest sessions persist** - Browse and add to cart without login
- ✅ **Automatic token management** - SDK handles token headers
- ✅ **Clean logout** - All session data cleared properly
- ✅ **Tab synchronization** - Login in one tab affects all tabs (via localStorage events)

## Integration Checklist

- ✅ **AuthContext created** with token persistence and validation
- ✅ **App wrapped** with AuthProvider
- ✅ **Session restoration** on app mount from localStorage with token validation
- ✅ **Token validation** using lightweight API call to verify tokens are still valid
- ✅ **isInitializing state** implemented to prevent race conditions
- ✅ **Guest session initialization** for anonymous users (only if no valid session exists)
- ✅ **Login form** with proper error handling
- ✅ **Tokens stored immediately** after login/guest session creation
- ✅ **SDK tokens set** with `commerceClient.setTokens()` after restoration and login
- ✅ **Logout functionality** with token cleanup
- ✅ **User menu** showing login state
- ✅ **Protected routes** for authenticated pages
- ✅ **Registration form** (optional)
- ✅ **Token persistence** across page refreshes and app reloads
- ✅ **Invalid token cleanup** - automatically clear expired/invalid tokens
- ✅ **Error handling** for API failures
- ✅ **Loading states** during authentication and session initialization

## Address Management (User Profile)

When managing addresses in user profiles (adding/editing addresses via `updateUser()`):

⚠️ **CRITICAL - Address ID Handling:**

- **For NEW addresses**: Omit `addressId` - the API generates it automatically
- **For EXISTING addresses**: Preserve the existing `addressId` from the API response

**Correct Pattern:**
```typescript
// Adding a new address - DO NOT include addressId
const newAddress = {
  // addressId: 'custom-id',  // ❌ DON'T include this for new addresses
  firstName: 'John',
  lastName: 'Doe',
  addressLine: ['123 Main St'],
  city: 'New York',
  state: 'NY',
  zipCode: '10001',
  country: 'US'
};

// Editing an existing address - MUST preserve addressId
const existingAddress = {
  addressId: '12345',  // ✅ MUST preserve from API response
  firstName: 'John',
  lastName: 'Doe',
  // ... other fields
};
```

**Why This Matters:**
- The API rejects custom `addressId` values for new addresses
- The API generates unique `addressId` values when creating addresses
- Preserving existing `addressId` values ensures updates work correctly

For complete address management implementation, see `docs/cookbooks/08d-address-book-implementation.md`.

## Common Issues & Solutions

**Issue**: User gets logged out on page refresh
**Solution**: 
- Ensure tokens are stored in localStorage immediately after login
- Verify `restoreSession` runs on app mount and validates tokens
- Check that `isInitializing` state prevents race conditions
- Ensure SDK tokens are set with `commerceClient.setTokens()` after restoration
- Validate tokens with a lightweight API call to ensure they're still valid

**Issue**: Guest session not created automatically
**Solution**: Call `initializeSession()` in main app component useEffect

**Issue**: Cart is lost after login
**Solution**: Refresh cart context after successful login to merge guest and user carts

**Issue**: Authentication state not updating across components
**Solution**: Ensure all components use `useAuth()` hook from AuthContext

**Issue**: Address not saving when adding new address
**Solution**: Ensure you omit `addressId` for new addresses - the API generates it. Only include `addressId` when editing existing addresses.
