# 🔷 SubWallet Integration Guide

## Why SubWallet?

SubWallet is the **recommended wallet** for ChainVault because:

✅ **Modern UI** - Beautiful, intuitive interface  
✅ **Mobile + Desktop** - iOS, Android, and browser extension  
✅ **Multi-chain** - Supports 150+ blockchain networks  
✅ **Built-in Features** - Staking, DeFi, NFTs, and more  
✅ **Better UX** - Faster, smoother experience  
✅ **Active Development** - Regular updates and improvements  

## Installation

### Browser Extension (Desktop)

#### Chrome / Brave / Edge
1. Visit: https://www.subwallet.app/download.html
2. Click **"Chrome Extension"**
3. Or direct: https://chrome.google.com/webstore/detail/subwallet-polkadot-wallet/onhogfjeacnfoofkfgppdlbmlmnplgbn
4. Click **"Add to Chrome"**
5. Pin to toolbar for easy access

#### Firefox
1. Visit: https://www.subwallet.app/download.html
2. Click **"Firefox Extension"**
3. Or direct: https://addons.mozilla.org/en-US/firefox/addon/subwallet/
4. Click **"Add to Firefox"**

### Mobile Apps

#### iOS (iPhone/iPad)
1. Open **App Store**
2. Search **"SubWallet"**
3. Or visit: https://apps.apple.com/us/app/subwallet-polkadot-wallet/id1633050285
4. Tap **"Get"** to install

#### Android
1. Open **Google Play Store**
2. Search **"SubWallet"**
3. Or visit: https://play.google.com/store/apps/details?id=app.subwallet.mobile
4. Tap **"Install"**

## Setup Guide

### First Time Setup (Browser Extension)

#### Step 1: Create New Wallet
```
1. Click SubWallet extension icon
2. Select "Create a new account"
3. Choose "Create with new seed phrase"
```

#### Step 2: Save Seed Phrase
```
⚠️ CRITICAL: Write down your 12 words!

Example:
abandon ability able about above absent absorb abstract absurd abuse access accident

✅ Write on paper
✅ Store in safe place
✅ Never share with anyone
✅ Keep offline
```

#### Step 3: Verify Seed Phrase
```
1. Confirm you've written it down
2. Select words in correct order
3. Create strong password
4. Click "Complete"
```

#### Step 4: Account Created! 🎉
```
Your wallet is ready:
- Default account created
- Address starts with "5" (Polkadot format)
- Can create more accounts anytime
```

### Import Existing Wallet

If you already have a Polkadot account:

```
1. Click SubWallet icon
2. Select "Import account"
3. Choose import method:
   - Import from seed phrase
   - Import from JSON file
   - Import from QR code
4. Follow prompts
5. Set password
```

## Connecting to ChainVault

### Desktop (Browser Extension)

#### Step 1: Visit ChainVault
```
Navigate to: http://localhost:3000
(or your deployed URL)
```

#### Step 2: Click "Connect Wallet"
```
Button locations:
- Top right navigation
- Hero section CTA
- Mobile menu
```

#### Step 3: Approve Connection
```
1. SubWallet popup appears
2. Shows "ChainVault wants to connect"
3. Review permissions:
   - View account addresses ✓
   - Request signatures ✓
4. Click "Connect"
```

#### Step 4: Select Account
```
1. Modal shows your accounts
2. Click account you want to use
3. See checkmark on selected
4. Click "Continue to Dashboard"
```

#### Step 5: You're Connected! ✅
```
- Dashboard opens automatically
- Address shown in navigation
- Green dot = connected
- Can now upload/manage files
```

### Mobile (App)

#### Using WalletConnect
```
Coming soon - ChainVault will support WalletConnect
for mobile wallet connections
```

## Features & Advantages

### Compared to Polkadot.js Extension

| Feature | SubWallet | Polkadot.js |
|---------|-----------|-------------|
| **UI/UX** | Modern, intuitive | Basic, technical |
| **Mobile App** | ✅ iOS + Android | ❌ Extension only |
| **Portfolio View** | ✅ Multi-chain | ❌ Limited |
| **Staking** | ✅ Built-in | ❌ External |
| **NFT Gallery** | ✅ Full support | ❌ None |
| **DeFi Integration** | ✅ Yes | ❌ No |
| **Speed** | ⚡ Fast | 🐌 Slower |
| **Multi-chain** | ✅ 150+ networks | ⚠️ Polkadot only |

### SubWallet Unique Features

1. **Portfolio Tracking**
   - See all token balances
   - Track value in USD/EUR
   - Transaction history
   - Charts and analytics

2. **Staking Dashboard**
   - Stake DOT/KSM easily
   - Track rewards
   - Validator selection
   - Auto-compound

3. **NFT Gallery**
   - View all your NFTs
   - Send/receive NFTs
   - Collection management
   - Marketplace integration

4. **DeFi Hub**
   - Swap tokens
   - Provide liquidity
   - Yield farming
   - Cross-chain bridges

5. **Address Book**
   - Save contacts
   - Quick send
   - Name aliases

## ChainVault Integration

### How It Works

```typescript
// SubWallet is auto-detected as priority wallet
const extensions = ['subwallet-js', 'polkadot-js', 'talisman']

// ChainVault checks in this order:
1. SubWallet (subwallet-js) ⭐ Preferred
2. Polkadot.js (polkadot-js)
3. Talisman (talisman)
4. Any other available wallet
```

### Auto-Selection
```
If you have multiple wallets installed:
- SubWallet is chosen automatically
- You can still use others if preferred
- Connection is remembered
```

### Account Management
```
Switch accounts anytime:
1. Click your address in navigation
2. Select different account
3. Connection updates instantly
```

## Use Cases with ChainVault

### Personal File Storage
```
Use SubWallet to:
✓ Sign in securely
✓ Encrypt files with your keys
✓ Prove ownership on-chain
✓ Share files via signatures
```

### Team Collaboration
```
Each team member:
1. Creates SubWallet account
2. Connects to ChainVault
3. Shares files securely
4. Verifies via blockchain
```

### NFT Storage
```
Store NFT metadata:
1. Connect SubWallet
2. Upload NFT files
3. Mint certificate on-chain
4. View NFTs in SubWallet gallery
```

## Troubleshooting

### Extension Not Detected

**Problem:** ChainVault says "No wallet found"

**Solutions:**
1. Refresh page after installing SubWallet
2. Check extension is enabled:
   - Chrome: `chrome://extensions`
   - Look for "SubWallet"
   - Toggle should be ON
3. Try different browser
4. Clear cache and cookies

### Connection Fails

**Problem:** Can't connect to ChainVallet

**Solutions:**
1. Unlock SubWallet (enter password)
2. Check you approved the connection
3. Look for popup blocker
4. Disable other wallet extensions temporarily
5. Update SubWallet to latest version

### No Accounts Found

**Problem:** "No accounts in wallet" error

**Solutions:**
1. Create account in SubWallet first
2. Make sure wallet is unlocked
3. Check you're on correct browser profile
4. Try importing existing account

### Wrong Network

**Problem:** Account not working

**Solutions:**
1. SubWallet supports all Polkadot chains
2. ChainVault works with any Polkadot address
3. Check address starts with "1" or "5"
4. No need to switch networks

## Security Best Practices

### ✅ DO:

1. **Backup Seed Phrase**
   - Write on paper immediately
   - Store in fireproof safe
   - Consider metal backup
   - Test restoration on new device

2. **Strong Password**
   - 12+ characters
   - Mix letters, numbers, symbols
   - Unique to SubWallet
   - Use password manager

3. **Verify Websites**
   - Check URL before connecting
   - Look for HTTPS lock icon
   - Bookmark trusted sites
   - Beware of phishing

4. **Regular Updates**
   - Update SubWallet extension
   - Update browser
   - Enable auto-updates
   - Check release notes

5. **Multiple Accounts**
   - Create separate accounts for:
     - Large holdings (cold storage)
     - Daily use (hot wallet)
     - Testing/development

### ❌ DON'T:

1. **Never Share Seed Phrase**
   - No screenshots
   - No cloud storage
   - No messaging apps
   - No email
   - Support never asks for it!

2. **Don't Reuse Password**
   - Don't use same password
   - Don't use simple passwords
   - Don't write password digitally

3. **Don't Trust Blindly**
   - Review transaction details
   - Verify contract addresses
   - Check website authenticity
   - Be skeptical of offers

4. **Don't Store Large Amounts**
   - Use hardware wallet for savings
   - Keep only needed amount in hot wallet
   - Consider multi-sig for large funds

## Advanced Features

### Custom Networks

Add custom Polkadot chains:
```
1. Open SubWallet
2. Settings → Manage Networks
3. Add Custom Network
4. Enter chain details
5. Save and connect
```

### Account Derivation

Create child accounts:
```
1. Select parent account
2. Derive new account
3. Set derivation path
4. Name child account
5. Use different address
```

### Hardware Wallet Integration

Connect Ledger/Trezor:
```
1. Settings → Accounts
2. Connect Hardware Device
3. Follow device prompts
4. Import accounts
5. Extra security layer
```

## Migration from Other Wallets

### From Polkadot.js Extension

```
Option 1: Import Seed
1. Export seed from Polkadot.js
2. Import to SubWallet
3. Same address maintained

Option 2: Fresh Start
1. Create new SubWallet account
2. Transfer assets
3. Update ChainVault connection
```

### From Talisman

```
Use same seed phrase:
1. Have Talisman seed ready
2. Import to SubWallet
3. Access same accounts
4. No asset transfer needed
```

## Support & Resources

### Official Links
- **Website**: https://www.subwallet.app/
- **Docs**: https://docs.subwallet.app/
- **Twitter**: https://twitter.com/subwalletapp
- **Discord**: https://discord.gg/CvVewvApry
- **Telegram**: https://t.me/subwallet
- **GitHub**: https://github.com/Koniverse/SubWallet-Extension

### Video Tutorials
- Setup Guide: https://www.youtube.com/watch?v=XXXXX
- First Transaction: https://www.youtube.com/watch?v=XXXXX
- Staking Tutorial: https://www.youtube.com/watch?v=XXXXX

### Help Center
- FAQ: https://docs.subwallet.app/faq
- Common Issues: https://docs.subwallet.app/troubleshooting
- Contact Support: support@subwallet.app

## ChainVault + SubWallet Demo

### Complete Workflow

```
1. Install SubWallet
   ↓
2. Create Account & Backup Seed
   ↓
3. Visit ChainVault (localhost:3000)
   ↓
4. Click "Connect Wallet"
   ↓
5. Approve in SubWallet Popup
   ↓
6. Select Account
   ↓
7. Access Dashboard
   ↓
8. Upload Files Securely
   ↓
9. Files Encrypted with Your Keys
   ↓
10. Share/Download Anytime 🎉
```

## Comparison: Mobile vs Desktop

### Desktop Extension
✅ Full featured  
✅ Fast connection  
✅ DApp browser  
✅ Better for development  

### Mobile App
✅ On-the-go access  
✅ Biometric unlock  
✅ QR code scanning  
✅ Push notifications  

**Recommendation:** Use both! Same account works on all devices.

## Testing Checklist

Before using with ChainVault:

- [ ] SubWallet installed and visible
- [ ] Account created with seed backed up
- [ ] Wallet unlocked (password entered)
- [ ] Can see account in SubWallet
- [ ] ChainVault opens correctly
- [ ] "Connect Wallet" button works
- [ ] SubWallet popup appears on click
- [ ] Connection approved successfully
- [ ] Account appears in ChainVault
- [ ] Dashboard accessible
- [ ] Can upload files
- [ ] Can download files
- [ ] Address shown correctly
- [ ] Disconnect works

---

## Ready to Start? 🚀

1. **Install SubWallet**: https://www.subwallet.app/download.html
2. **Create Account**: Follow setup wizard
3. **Backup Seed**: Write it down safely!
4. **Connect to ChainVault**: http://localhost:3000
5. **Start Uploading**: Secure your files!

**SubWallet + ChainVault = Best Web3 Storage Experience! 💜**
