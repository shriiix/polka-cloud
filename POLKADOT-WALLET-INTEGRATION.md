# 🔐 Polkadot Wallet Integration Guide

## Overview
ChainVault now features complete Polkadot wallet integration for secure, decentralized authentication and file storage.

## Features Implemented ✅

### 1. **Polkadot.js Extension Support**
- Full integration with Polkadot.js browser extension
- Support for Talisman wallet
- Automatic detection of installed wallets
- Multi-account management

### 2. **Wallet Connection Flow**
- Beautiful modal UI for wallet connection
- Step-by-step connection process
- Account selection interface
- Persistent connection across sessions
- Error handling with user-friendly messages

### 3. **Authentication System**
- Connect wallet to sign up/login
- Account address as user identifier
- Secure message signing
- Session persistence with localStorage
- Disconnect functionality

### 4. **UI Components**

#### **Landing Page Integration**
- "Connect Wallet" button in navigation
- Shows connected address when authenticated
- Quick disconnect option
- Responsive mobile menu with wallet status
- Dynamic CTA based on connection state

#### **Wallet Connect Modal**
- Extension detection and installation links
- Connection status indicators
- Account list with avatars
- Address copying functionality
- Success/error messages
- Smooth animations with Framer Motion

### 5. **Context Management**
- `PolkadotWalletProvider` for global state
- `usePolkadotWallet()` hook for components
- Real-time connection status
- Account selection and switching
- Error state management

## File Structure

```
lib/
  polkadot.ts                          # Polkadot utilities and wallet functions

contexts/
  polkadot-wallet-context.tsx          # Global wallet state management

components/
  wallet-connect-modal.tsx             # Wallet connection UI modal

app/
  layout.tsx                           # Updated with PolkadotWalletProvider
  page.tsx                             # Landing page with wallet integration
```

## Installation Requirements

### Browser Extensions
Users need one of these Polkadot wallet extensions:

1. **Polkadot.js Extension** (Recommended)
   - Download: https://polkadot.js.org/extension/
   - Chrome, Firefox, Brave compatible
   - Official Polkadot wallet

2. **Talisman Wallet**
   - Download: https://talisman.xyz/
   - Modern UI with advanced features
   - Multi-chain support

## How It Works

### Connection Process

1. **User clicks "Connect Wallet"**
   ```
   Landing Page → Opens WalletConnectModal
   ```

2. **Extension Detection**
   ```
   Check for window.injectedWeb3
   → Show installation links if not found
   → List available extensions if found
   ```

3. **Authorization Request**
   ```
   User approves connection in extension
   → Extension returns accounts
   → Display account selection
   ```

4. **Account Selection**
   ```
   User selects account
   → Save to localStorage
   → Set global state
   → Redirect to dashboard
   ```

### Authentication Flow

```typescript
// Check if wallet is connected
const { account, isConnected } = usePolkadotWallet()

// Connect wallet
await connect()

// Disconnect wallet
disconnect()

// Sign message
const signature = await signMessage(message, address)
```

## Usage Examples

### In Components

```typescript
import { usePolkadotWallet } from '@/contexts/polkadot-wallet-context'

function MyComponent() {
  const { 
    account,          // Current account object
    accounts,         // All available accounts
    isConnected,      // Connection status
    isConnecting,     // Loading state
    error,            // Error message
    connect,          // Connect function
    disconnect,       // Disconnect function
    selectAccount,    // Switch account
    hasExtension      // Extension availability
  } = usePolkadotWallet()

  return (
    <div>
      {isConnected ? (
        <p>Connected: {account?.address}</p>
      ) : (
        <button onClick={connect}>Connect</button>
      )}
    </div>
  )
}
```

### Landing Page

```typescript
// Show wallet status in navigation
{isConnected && account ? (
  <div>
    <span>{shortenAddress(account.address, 4)}</span>
    <button onClick={disconnect}>Disconnect</button>
    <button onClick={() => router.push("/dashboard")}>Dashboard</button>
  </div>
) : (
  <button onClick={() => setWalletModalOpen(true)}>
    Connect Wallet
  </button>
)}
```

## API Reference

### `polkadot.ts` Utilities

#### `connectWallet(extensionName?: string)`
Connects to a Polkadot wallet extension.

**Parameters:**
- `extensionName` (optional): Name of extension (default: 'polkadot-js')

**Returns:** `Promise<PolkadotAccount[]>` - Array of wallet accounts

**Throws:** Error if no extension found or connection fails

#### `disconnectWallet()`
Disconnects wallet and clears localStorage.

**Returns:** `Promise<void>`

#### `signMessage(message: string, address: string)`
Signs a message with the specified account.

**Parameters:**
- `message`: Message to sign
- `address`: Account address for signing

**Returns:** `Promise<string>` - Signature

#### `getInjectedExtensions()`
Gets list of installed Polkadot extensions.

**Returns:** `Promise<string[]>` - Array of extension names

#### `shortenAddress(address: string, chars?: number)`
Shortens a Polkadot address for display.

**Parameters:**
- `address`: Full address
- `chars`: Number of chars to show (default: 4)

**Returns:** `string` - Shortened address (e.g., "5GrN...7x4Q")

### `usePolkadotWallet()` Hook

#### State Properties

```typescript
{
  account: PolkadotAccount | null      // Current selected account
  accounts: PolkadotAccount[]          // All available accounts
  isConnected: boolean                 // Connection status
  isConnecting: boolean                // Loading state
  error: string | null                 // Error message
  hasExtension: boolean                // Extension availability
}
```

#### Methods

```typescript
{
  connect: () => Promise<void>         // Connect wallet
  disconnect: () => void               // Disconnect wallet
  selectAccount: (address: string) => void  // Switch account
}
```

## Security Features

1. **No Private Key Storage**
   - All keys remain in browser extension
   - Never transmitted to server
   - User maintains full control

2. **Message Signing**
   - Cryptographic proof of ownership
   - Extension popup for user approval
   - Secure authentication method

3. **Session Persistence**
   - Stores only public address
   - No sensitive data in localStorage
   - Easy to revoke access

4. **Extension Isolation**
   - Wallet runs in separate extension
   - Protected by browser security
   - Isolated from web page context

## User Flow

### First Time User
1. Visit landing page
2. Click "Connect Wallet"
3. See installation prompt (if no extension)
4. Install Polkadot.js extension
5. Create/import wallet in extension
6. Return to site and click "Connect Wallet"
7. Approve connection in extension popup
8. Select account from list
9. Redirected to dashboard

### Returning User
1. Visit landing page
2. Auto-connect if previously connected
3. See connected address in navigation
4. Click "Dashboard" to continue
5. Or click disconnect to logout

## Troubleshooting

### "No Polkadot wallet extension found"
**Solution:** Install Polkadot.js extension or Talisman wallet

### "No accounts found in wallet"
**Solution:** Create or import accounts in the extension first

### Connection keeps failing
**Solution:** 
1. Refresh the page
2. Check extension is enabled
3. Try disconnecting and reconnecting
4. Clear localStorage and try again

### Account not showing
**Solution:** Make sure account exists in extension and is not locked

## Testing Checklist

- [ ] Install Polkadot.js extension
- [ ] Create test account in extension
- [ ] Visit landing page
- [ ] Click "Connect Wallet" button
- [ ] Approve connection in extension popup
- [ ] Verify account appears in modal
- [ ] Select account
- [ ] Verify redirect to dashboard
- [ ] Check address shown in navigation
- [ ] Test disconnect button
- [ ] Refresh page - should auto-connect
- [ ] Test mobile menu wallet display
- [ ] Test account switching
- [ ] Test with multiple accounts

## Next Steps

- [ ] Integrate with file upload/download
- [ ] Add blockchain transaction signing
- [ ] Implement on-chain metadata storage
- [ ] Add wallet balance display
- [ ] Create wallet settings page
- [ ] Add transaction history

## Resources

- [Polkadot.js Extension](https://polkadot.js.org/extension/)
- [Talisman Wallet](https://talisman.xyz/)
- [Polkadot Wiki](https://wiki.polkadot.network/)
- [Web3 Authentication Guide](https://wiki.polkadot.network/docs/build-dapp)

---

**Status:** ✅ Fully Implemented and Ready for Testing

**Server:** Running on http://localhost:3000

**Next Action:** Install Polkadot.js extension and test the wallet connection flow!
