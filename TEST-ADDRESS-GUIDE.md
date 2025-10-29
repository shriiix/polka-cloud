# 🔑 Test Address Configuration

## Your Test Polkadot Address

```
1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
```

## How to Use This Address

### Option 1: Import to SubWallet

1. **Open SubWallet Extension**
2. Click the **account menu** (top right)
3. Click **"Import account"**
4. Select **"Import from seed phrase"** or **"Import account via QR code"**
5. Enter your seed phrase or private key
6. Your address should appear

### Option 2: Import to Polkadot.js Extension

1. **Open Polkadot.js Extension**
2. Click the **"+" button**
3. Select **"Import account from pre-existing seed"**
4. Enter your 12-word seed phrase
5. Click **"Next"**
6. Set account name and password
7. Verify address matches: `1uYxAd8...Z2VCvG`

## Get Test Tokens for This Address

### Westend Testnet (WND)

1. **Visit Faucet**: https://faucet.polkadot.io/westend
2. **Paste Address**: 
   ```
   1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
   ```
3. **Request Tokens**: Click "Submit"
4. **Wait**: ~30 seconds for tokens to arrive
5. **Verify**: Check balance on Subscan

**Subscan Explorer**:
https://westend.subscan.io/account/1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG

### Rococo Testnet (ROC)

1. **Visit Faucet**: https://faucet.polkadot.io/rococo
2. **Paste Address**: 
   ```
   1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
   ```
3. **Request Tokens**: Click "Submit"
4. **Wait**: ~30 seconds
5. **Verify**: Check balance

**Subscan Explorer**:
https://rococo.subscan.io/account/1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG

### Polkadot Mainnet (DOT)

⚠️ **WARNING**: Mainnet tokens have REAL VALUE!

If you want real DOT tokens:
1. **Buy on Exchange**: Binance, Kraken, Coinbase
2. **Send to Address**: 
   ```
   1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
   ```
3. **Verify on Subscan**:
   https://polkadot.subscan.io/account/1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG

## Testing with ChainVault

### Quick Test Steps

1. **Import Account to Wallet**
   ```bash
   Address: 1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
   Network: Polkadot / Westend / Rococo
   ```

2. **Visit ChainVault**
   ```
   http://localhost:3000
   ```

3. **Connect Wallet**
   - Click "Connect Wallet"
   - Approve in extension
   - Select this account

4. **View Token Balances**
   - Dashboard opens automatically
   - Token widget shows at top
   - See all token balances

5. **Upload Test File**
   - Click "Add File"
   - Upload any file
   - Sign transaction with this address
   - File encrypted with your keys

## Address Details

### Format
- **Type**: Polkadot SS58 Address
- **Network**: Polkadot (prefix 0)
- **Length**: 48 characters
- **Starts with**: `1` (Polkadot format)

### Different Network Formats

The same account has different addresses on different networks:

```
Polkadot:  1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
Kusama:    (Different prefix - starts with different letter)
Westend:   (Same as Polkadot for testing)
Generic:   (Substrate generic format)
```

## Check Balance

### Using Subscan

**Polkadot Mainnet**:
```
https://polkadot.subscan.io/account/1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
```

**Westend Testnet**:
```
https://westend.subscan.io/account/1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG
```

### Using Polkadot.js Apps

1. **Visit**: https://polkadot.js.org/apps/
2. **Switch Network**: Select Polkadot or Westend
3. **Accounts**: Menu → Accounts
4. **Add Address**: Click "Add via address"
5. **Paste**: `1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG`
6. **View**: See balance and transactions

## Security Notes

### ⚠️ Important

1. **Never Share Seed Phrase**
   - This address is derived from a seed phrase
   - Never share the 12/24 words with anyone
   - Store seed phrase offline and secure

2. **Test with Caution**
   - Start with testnet tokens (free)
   - Test all features before using mainnet
   - Verify transactions before signing

3. **Backup Everything**
   - Export account from wallet
   - Save JSON backup file
   - Test restoration on different device

### ✅ Safe Practices

- Use testnet (Westend/Rococo) for development
- Keep small amounts for testing
- Use hardware wallet for large amounts
- Enable 2FA on exchanges
- Verify addresses before sending

## Transaction Examples

### Send Test Tokens

1. **Open Wallet** (SubWallet/Polkadot.js)
2. **Select Account**: `1uYxAd8...Z2VCvG`
3. **Click "Send"**
4. **Enter Recipient**: Another address
5. **Amount**: e.g., 1 WND
6. **Sign & Send**
7. **Verify on Subscan**

### Sign Message (for ChainVault)

1. **Upload File** in ChainVault
2. **Sign Prompt** appears
3. **Review Details**:
   - File hash
   - Your address
   - Network
4. **Approve** in wallet
5. **File Encrypted** with signature

## Troubleshooting

### Address Not Showing in Wallet

**Problem**: Can't find this address

**Solutions**:
1. Make sure you imported the correct seed phrase
2. Check you're on the correct network (Polkadot)
3. Try deriving account if using path
4. Verify checksum is correct

### Can't Get Test Tokens

**Problem**: Faucet not working

**Solutions**:
1. Check faucet is online
2. Make sure address format is correct
3. Try different browser
4. Wait a few minutes and retry
5. Join Polkadot Discord for help

### Balance Not Showing in ChainVault

**Problem**: Widget shows 0 balance

**Solutions**:
1. Click refresh button in widget
2. Reconnect wallet
3. Check you're connected with correct account
4. Verify tokens exist on blockchain
5. Clear browser cache

## Next Steps

1. ✅ Import address to wallet
2. ✅ Get testnet tokens from faucet
3. ✅ Connect to ChainVault
4. ✅ View balances in token widget
5. ✅ Upload test file
6. ✅ Test all features

## Support Links

- **Polkadot Support**: https://support.polkadot.network/
- **SubWallet Discord**: https://discord.gg/CvVewvApry
- **Polkadot.js Docs**: https://polkadot.js.org/docs/
- **Faucet Help**: https://wiki.polkadot.network/docs/learn-DOT#getting-tokens-on-the-westend-testnet

---

**Your Address**: `1uYxAd8k4u5uDXb4CP6MzXhRhdR3nr4m94qrrZRhTZ2VCvG`

**Ready to test ChainVault!** 🚀
