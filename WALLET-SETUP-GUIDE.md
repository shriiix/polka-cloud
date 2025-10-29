# 🚀 Quick Start Guide - Polkadot Wallet Setup

## Installation Steps

### 1. Install Polkadot.js Extension

#### For Chrome/Brave/Edge:
1. Visit: https://chrome.google.com/webstore/detail/polkadot%7Bjs%7D-extension/mopnmbcafieddcagagdcbnhejhlodfdd
2. Click "Add to Chrome"
3. Confirm installation
4. Extension icon appears in toolbar

#### For Firefox:
1. Visit: https://addons.mozilla.org/en-US/firefox/addon/polkadot-js-extension/
2. Click "Add to Firefox"
3. Confirm installation
4. Extension icon appears in toolbar

### 2. Create Your First Account

1. **Click the extension icon** in your browser toolbar
2. **Click the "+" button** to create new account
3. **Save your seed phrase** (12 words) - WRITE IT DOWN SECURELY!
4. **Set account name** (e.g., "My Polkadot Account")
5. **Set password** for extension
6. **Confirm creation**

### 3. Connect to ChainVault

1. Visit **http://localhost:3000** (or your deployed URL)
2. Click **"Connect Wallet"** button
3. Extension popup appears - **Click "Yes, allow this application access"**
4. Select your account from the list
5. **You're connected!** 🎉

## Account Types

### Polkadot Address Format
- Starts with "1" or "5"
- Example: `5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY`
- Each chain (Polkadot/Kusama) has different address format

### Test Account Setup (For Development)
If you want to test without real funds:
1. Create account as described above
2. Use it for ChainVault authentication
3. No real crypto needed for testing file storage!

## Using ChainVault

### First Login
1. **Landing Page** → Click "Connect Wallet"
2. **Modal Opens** → Shows wallet info
3. **Extension Popup** → Approve connection
4. **Select Account** → Choose from list
5. **Redirected** → Dashboard opens automatically

### Subsequent Visits
- Your connection is remembered
- Auto-login on page load
- Just click "Dashboard" to continue

### Disconnect
- Click your address in navigation
- Click "Disconnect" or logout icon
- Connection cleared from browser

## Troubleshooting

### Extension Not Detected
```
Error: "No Polkadot wallet extension found"
```
**Solution:**
- Refresh page after installing extension
- Check extension is enabled in browser
- Try different browser if issues persist

### No Accounts Found
```
Error: "No accounts found in wallet"
```
**Solution:**
- Create account in extension first
- Make sure extension is unlocked
- Check you're on correct browser profile

### Connection Keeps Failing
**Solutions:**
1. Clear browser cache
2. Disable other wallet extensions (MetaMask, etc.)
3. Try incognito/private mode
4. Update extension to latest version

### Can't Sign Transactions
**Solutions:**
- Unlock extension (enter password)
- Check extension popup isn't blocked
- Refresh and try again

## Security Best Practices

### ✅ DO:
- Save seed phrase offline (paper backup)
- Use strong extension password
- Lock extension when not in use
- Verify website URL before connecting
- Keep extension updated

### ❌ DON'T:
- Share seed phrase with anyone
- Store seed phrase digitally (photos, cloud)
- Use same password as other accounts
- Connect to untrusted websites
- Ignore security warnings

## Extension Features

### Account Management
- Create multiple accounts
- Import existing accounts
- Export accounts (backup)
- Rename accounts
- Derive child accounts

### Security Settings
- Auto-lock timer
- Password protection
- Website permissions
- Connection management

### Metadata
- View chain metadata
- Update metadata
- Clear cache

## Alternative Wallets

### Talisman Wallet
Modern alternative to Polkadot.js extension

**Install:**
- Visit: https://talisman.xyz/
- Download for your browser
- Similar setup process

**Features:**
- Modern UI
- Portfolio tracking
- Multi-chain support
- NFT gallery

### SubWallet
Mobile-first Polkadot wallet

**Install:**
- iOS: App Store
- Android: Google Play
- Browser: Chrome/Firefox extension

## Testing Checklist

Before using ChainVault, verify:

- [ ] Extension installed and visible in toolbar
- [ ] Account created with seed phrase backed up
- [ ] Extension unlocked (password entered)
- [ ] Can see account list in extension
- [ ] ChainVault website loads correctly
- [ ] "Connect Wallet" button visible
- [ ] Extension popup appears on click
- [ ] Can approve connection
- [ ] Account appears in ChainVault
- [ ] Can access dashboard

## Demo Video (Conceptual Flow)

```
1. Click extension → Create Account → Save Seed
                                         ↓
2. Visit ChainVault → Click "Connect Wallet"
                                         ↓
3. Extension Popup → Click "Allow"
                                         ↓
4. Select Account → Click account card
                                         ↓
5. Dashboard Opens → Start uploading files! 🎉
```

## Next Steps

After connecting your wallet:

1. **Upload your first file** → Dashboard → Add File button
2. **Explore AI Analysis** → Menu → AI Analysis
3. **Mint NFT Certificate** → Menu → NFT Mint
4. **View Analytics** → Menu → Analytics
5. **Share files** → Right-click file → Share

## Resources

- **Extension Homepage**: https://polkadot.js.org/extension/
- **Polkadot Wiki**: https://wiki.polkadot.network/
- **Support**: https://support.polkadot.network/
- **Testnet Faucet**: https://faucet.polkadot.io/ (for test tokens)

## Support

Having issues? Check:
1. **Browser Console** (F12) → Look for errors
2. **Extension Console** → Developer settings
3. **ChainVault Docs** → Full documentation
4. **GitHub Issues** → Report bugs

---

**Ready?** Install the extension and start using decentralized storage! 🚀

**Current Server:** http://localhost:3000
**Status:** ✅ Running and ready for connections
