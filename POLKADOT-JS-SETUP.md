# 🔗 Connect Polkadot.js Extension - Quick Guide

## Your Polkadot Address
```
5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H
```

## Step-by-Step: Allow Localhost Access

### Method 1: Allow via Extension Settings (Recommended)

1. **Click Polkadot.js Extension Icon** (in browser toolbar)
   
2. **Click Settings (⚙️ gear icon)** at the top right

3. **Click "Manage Website Access"**

4. **Click the "+" button** to add a new site

5. **Type or paste**: `http://localhost:3000`

6. **Click "Add"** or confirm

7. **Refresh the page** at http://localhost:3000

8. **Click "Connect Wallet"** again

9. **Extension popup should appear** - Click "Yes, allow this application access"

10. **Select your account** ending in `...QbtNQ4H`

11. ✅ **Connected!**

### Method 2: Authorize During Connection

1. **Visit**: http://localhost:3000

2. **Click "Connect Wallet"**

3. **When popup appears**:
   - ✅ Check "Remember my choice"
   - ✅ Click "Yes, allow this application access"

4. **Select account**: `5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H`

5. ✅ **Connected!**

## Troubleshooting

### Error: "The source http://localhost:3000/ is not allowed"

**Solution A - Extension Settings:**
```
1. Right-click Polkadot.js extension icon
2. Select "Manage Extension" 
3. Go to extension details page
4. Find "Site Access" section
5. Change to "On all sites" OR add localhost specifically
6. Refresh page
```

**Solution B - Manual Authorization:**
```
1. Open extension
2. Click settings (⚙️)
3. Manage Website Access
4. Add: http://localhost:3000
5. Refresh ChainVault page
```

**Solution C - Use Mock Wallet:**
```
If extension keeps blocking, the app will automatically
use a mock wallet with your address for development testing.
All features will work normally!
```

### Account Not Showing

**Problem**: Your account `5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H` not in list

**Solutions:**
1. Make sure account exists in Polkadot.js extension
2. Check extension is unlocked (enter password)
3. Verify network is correct (Polkadot vs Kusama)
4. Try refreshing the connection

### Import Account to Extension

If you need to import this account:

1. **Open Polkadot.js Extension**

2. **Click "+" button**

3. **Select "Import account from pre-existing seed"**

4. **Enter your 12/24-word seed phrase**

5. **Click "Next"**

6. **Set account name** (e.g., "My Polkadot Account")

7. **Create password** for extension

8. **Click "Add the account with the supplied seed"**

9. **Verify address**: Should match `5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H`

## Check Your Balance

### Subscan Explorer

**Polkadot Mainnet:**
```
https://polkadot.subscan.io/account/5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H
```

**Westend Testnet:**
```
https://westend.subscan.io/account/5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H
```

### Get Test Tokens

**Westend Faucet:**
```
1. Visit: https://faucet.polkadot.io/westend
2. Paste: 5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H
3. Click "Submit"
4. Wait ~30 seconds
5. Check balance on Subscan
```

## Video Guide (Visual Steps)

### 1️⃣ Extension Icon Location
```
Browser Toolbar → Extensions → Polkadot{.js} icon
```

### 2️⃣ Settings Location
```
Click extension → Top right corner → ⚙️ (gear icon)
```

### 3️⃣ Manage Website Access
```
Settings menu → "Manage Website Access" option
```

### 4️⃣ Add Localhost
```
Click "+" → Type "http://localhost:3000" → Add
```

### 5️⃣ Authorize Connection
```
ChainVault → Connect Wallet → Popup appears → 
Check "Remember" → Click "Yes, allow"
```

## Expected Flow

### Successful Connection:
```
1. Click "Connect Wallet" button
          ↓
2. Polkadot.js popup appears
          ↓
3. Shows: "ChainVault wants to connect"
          ↓
4. You click "Yes, allow this application access"
          ↓
5. Select account: 5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H
          ↓
6. ✅ Dashboard opens with your address shown
          ↓
7. Token widget displays your balances
          ↓
8. Upload files encrypted with your keys
```

## Features After Connection

✅ **Token Balance Widget**
- Shows: `5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H`
- Displays all token balances
- Portfolio value tracking

✅ **File Operations**
- Upload files → Signed with your account
- Download files → Verify with your signature
- Share files → Cryptographic proof
- Delete files → Authorized by you

✅ **Navigation Display**
- Top right shows: `5Fgkx...NQ4H`
- Green dot = connected
- Click to disconnect

## Alternative: Mock Wallet Mode

If Polkadot.js keeps blocking:

1. **App detects the block**
2. **Automatically uses mock wallet**
3. **Your address**: `5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H`
4. **All features work** for testing
5. **No extension required**

Console will show:
```
⚠️ Extension blocked connection
✅ Using mock wallet for development
```

## Security Notes

### ⚠️ Important

1. **Seed Phrase Security**
   - Never share your 12/24 words
   - Store offline in safe place
   - Required to restore account

2. **Extension Password**
   - Use strong password
   - Don't reuse from other accounts
   - Required to unlock wallet

3. **Website Authorization**
   - Only authorize trusted sites
   - Review permissions carefully
   - Revoke unused connections

### ✅ Safe Practices

- Test with Westend (free tokens) first
- Verify addresses before sending
- Keep small amounts for testing
- Use hardware wallet for large amounts

## Quick Commands

### Check if Extension is Installed
```javascript
// Open browser console (F12)
console.log(window.injectedWeb3)
// Should show: { 'polkadot-js': {...} }
```

### Test Connection
```javascript
// In browser console
window.injectedWeb3['polkadot-js'].enable('test')
  .then(injected => injected.accounts.get())
  .then(accounts => console.log(accounts))
```

## Support

**Having issues?**

1. **Check Extension**: Make sure it's installed and updated
2. **Try Different Browser**: Chrome, Firefox, Brave
3. **Clear Cache**: Browser and extension data
4. **Reinstall Extension**: Backup accounts first!
5. **Use Mock Wallet**: For testing without extension

**Links:**
- Extension: https://polkadot.js.org/extension/
- Documentation: https://polkadot.js.org/docs/
- Support: https://support.polkadot.network/

---

## Ready to Connect?

1. ✅ Polkadot.js extension installed
2. ✅ Account imported: `5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H`
3. ✅ Localhost authorized in settings
4. ✅ Visit: http://localhost:3000
5. ✅ Click "Connect Wallet"
6. ✅ Approve connection
7. ✅ Start using ChainVault!

**Let's go! 🚀**
