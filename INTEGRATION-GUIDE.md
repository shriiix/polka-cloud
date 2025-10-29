# 🔗 Contract Integration Guide

## Complete Flow: From Development to Production

This guide walks you through the entire process of building, deploying, and integrating the ink! smart contract with your ChainVault frontend.

---

## 📋 Prerequisites Checklist

### System Requirements

- [ ] **Rust installed** (`rustup --version`)
- [ ] **wasm32 target** (`rustup target list | grep wasm32-unknown-unknown`)
- [ ] **cargo-contract** (`cargo contract --version`)
- [ ] **Polkadot.js extension** installed in browser
- [ ] **Testnet tokens** (from faucet)

### Installation Commands

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Add wasm target
rustup target add wasm32-unknown-unknown

# Install cargo-contract
cargo install cargo-contract --force

# Verify installation
cargo contract --version
```

---

## 🏗️ Step 1: Build the Contract

### Option A: Windows

```powershell
.\scripts\build-contract.bat
```

### Option B: Linux/Mac

```bash
chmod +x scripts/build-contract.sh
./scripts/build-contract.sh
```

### Expected Output

```
✅ Build complete!

📄 Generated files:
  - target/ink/backup_registry.wasm (contract bytecode)
  - target/ink/backup_registry.json (contract metadata/ABI)

📊 Contract size: ~50KB
```

---

## 🚀 Step 2: Deploy to Canvas Testnet

### Get Testnet Tokens

1. **Visit**: https://faucet.polkadot.io/westend
2. **Select**: "Canvas" network
3. **Paste** your address
4. **Request** tokens

### Deploy via Contracts UI

1. **Open**: https://contracts-ui.substrate.io/

2. **Connect Wallet**:
   - Click "Connect" in top right
   - Select account with Canvas tokens
   - Approve connection

3. **Upload Contract**:
   - Click "+ Add New Contract"
   - Select "Upload New Contract Code"
   - Upload `contracts/target/ink/backup_registry.wasm`
   - Upload `contracts/target/ink/backup_registry.json`
   - Click "Next"

4. **Instantiate Contract**:
   - Constructor: Select `new()`
   - No parameters needed
   - Click "Instantiate"
   - Sign transaction in Polkadot.js popup

5. **Copy Contract Address**:
   ```
   Example: 5EYCAe5ijiYfyeZ2JJCGq56LmPyNRAKzpG4QkoQkkQNB5e6Z
   ```

### Deploy via CLI (Alternative)

```bash
cd contracts

# Deploy to Canvas
cargo contract instantiate \
  --constructor new \
  --suri "your seed phrase" \
  --url wss://canvas-rpc.parity.io

# Note the contract address from output
```

---

## ⚙️ Step 3: Configure Frontend

### Update Environment Variables

1. **Copy template**:
   ```bash
   cp .env.example .env.local
   ```

2. **Edit `.env.local`**:
   ```env
   # Network selection
   NEXT_PUBLIC_NETWORK=CANVAS

   # Add your deployed contract address
   NEXT_PUBLIC_CANVAS_CONTRACT_ADDRESS=5EYCAe5ijiYfyeZ2JJCGq56LmPyNRAKzpG4QkoQkkQNB5e6Z

   # Web3.Storage token (get from https://web3.storage)
   NEXT_PUBLIC_WEB3_STORAGE_TOKEN=eyJhbGc...
   ```

3. **Restart dev server**:
   ```bash
   npm run dev
   ```

---

## 🔧 Step 4: Integrate in Frontend

### Install Dependencies

```bash
npm install @polkadot/api @polkadot/api-contract @polkadot/extension-dapp
```

### Create Contract Instance

```typescript
// lib/backup-contract.ts
import { ApiPromise, WsProvider } from '@polkadot/api'
import { ACTIVE_CONTRACT_CONFIG } from '@/lib/constants'
import { BackupRegistryContract, initBackupContract } from '@/lib/contract'
import metadata from '@/contracts/target/ink/backup_registry.json'

let contractInstance: BackupRegistryContract | null = null

export async function getBackupContract(): Promise<BackupRegistryContract> {
  if (contractInstance) return contractInstance

  // Connect to Polkadot API
  const wsProvider = new WsProvider(ACTIVE_CONTRACT_CONFIG.RPC_URL)
  const api = await ApiPromise.create({ provider: wsProvider })

  // Initialize contract
  contractInstance = await initBackupContract(
    api,
    ACTIVE_CONTRACT_CONFIG.CONTRACT_ADDRESS,
    metadata
  )

  return contractInstance
}
```

### Use in Components

```typescript
// Example: Create backup
import { getBackupContract } from '@/lib/backup-contract'
import { usePolkadotWallet } from '@/contexts/polkadot-wallet-context'

export function UploadButton() {
  const { account } = usePolkadotWallet()

  const handleUpload = async (file: File) => {
    try {
      // 1. Encrypt file
      const encryptedChunks = await encryptFile(file)

      // 2. Upload to IPFS
      const chunkCIDs = await uploadChunksToIPFS(encryptedChunks)

      // 3. Create manifest
      const manifest = {
        filename: file.name,
        size: file.size,
        chunks: chunkCIDs,
        encryption: { algorithm: 'AES-GCM', keySize: 256 }
      }

      // 4. Upload manifest to IPFS
      const manifestCID = await uploadToIPFS(JSON.stringify(manifest))

      // 5. Register on-chain
      const contract = await getBackupContract()
      const backupId = await contract.createBackup(
        account!,
        manifestCID,
        undefined // No ACL yet
      )

      console.log('✅ Backup created with ID:', backupId)
    } catch (error) {
      console.error('❌ Upload failed:', error)
    }
  }

  return <button onClick={() => handleUpload(file)}>Upload</button>
}
```

---

## 📊 Step 5: Test Contract Functions

### Test Create Backup

```typescript
import { getBackupContract } from '@/lib/backup-contract'

// Create test backup
const contract = await getBackupContract()
const backupId = await contract.createBackup(
  account,
  'QmTestManifest123',
  null
)
console.log('Created backup:', backupId)
```

### Test Query Functions

```typescript
// Get user's backups
const backupIds = await contract.getBackupsByOwner(account.address)
console.log('User backups:', backupIds)

// Get backup details
for (const id of backupIds) {
  const backup = await contract.getBackup(id, account.address)
  console.log('Backup:', backup)
}
```

### Test Sharing

```typescript
// Encrypt key for recipient
const encryptedKey = await encryptForRecipient(fileKey, recipientPubKey)
const encKeyCID = await uploadToIPFS(encryptedKey)

// Share on-chain
await contract.shareBackup(
  account,
  backupId,
  recipientAddress,
  encKeyCID
)
console.log('✅ Backup shared')

// Recipient queries shared key
const keyCID = await contract.getSharedKeyCid(
  backupId,
  recipientAddress,
  recipientAddress
)
console.log('Shared key CID:', keyCID)
```

---

## 🔍 Step 6: Monitor Contract Events

### Subscribe to Events

```typescript
const contract = await getBackupContract()

const unsub = await contract.subscribeToEvents((event) => {
  console.log('Contract event:', event)

  // Handle different event types
  if (event.type === 'BackupCreated') {
    console.log('New backup created:', event.data)
  } else if (event.type === 'BackupShared') {
    console.log('Backup shared:', event.data)
  }
})

// Cleanup on unmount
return () => unsub()
```

### Use in React

```typescript
useEffect(() => {
  let unsub: (() => void) | null = null

  const setupListener = async () => {
    const contract = await getBackupContract()
    unsub = await contract.subscribeToEvents((event) => {
      // Update UI based on events
      if (event.type === 'BackupCreated') {
        refreshBackupList()
      }
    })
  }

  setupListener()

  return () => {
    if (unsub) unsub()
  }
}, [])
```

---

## 🧪 Step 7: Testing Checklist

### Manual Testing

- [ ] **Connect wallet** - Polkadot.js extension connects
- [ ] **Create backup** - Upload file, manifest registered on-chain
- [ ] **View backups** - Query returns user's backups
- [ ] **Update backup** - Update manifest CID successfully
- [ ] **Share backup** - Share with another address
- [ ] **Revoke share** - Revoke recipient's access
- [ ] **Delete backup** - Soft-delete marks inactive
- [ ] **Events fire** - Contract events appear in console

### Check Transactions

1. **Visit Block Explorer**:
   - Canvas: https://canvas.subscan.io/
   - Search your address
   - Verify transactions

2. **Check Contract State**:
   - Open Contracts UI
   - Connect to your contract
   - Call read-only queries
   - Verify state is correct

---

## 🐛 Troubleshooting

### Contract Build Issues

**Error**: `wasm32-unknown-unknown not installed`
```bash
rustup target add wasm32-unknown-unknown
```

**Error**: `cargo-contract: command not found`
```bash
cargo install cargo-contract --force
```

### Deployment Issues

**Error**: `Insufficient balance`
- Get testnet tokens from faucet
- Ensure you have enough for gas + storage deposit

**Error**: `Module not found`
- Verify you're deploying to a chain with contracts pallet
- Use Canvas, Westend Contracts, or local contracts node

### Integration Issues

**Error**: `Contract address not found`
- Check `.env.local` has correct address
- Verify `NEXT_PUBLIC_NETWORK` matches deployment
- Restart dev server after changing .env

**Error**: `Transaction failed`
- Check gas limits in contract queries
- Ensure account has enough tokens
- Verify contract address is correct

**Error**: `Cannot read properties of undefined`
- Ensure API is connected before calling contract
- Check metadata JSON is loaded correctly
- Verify contract was instantiated

---

## 📈 Production Deployment

### Deploy to Astar Network

1. **Get ASTR tokens**:
   - Bridge from Ethereum/Polkadot
   - Or buy on exchange

2. **Deploy contract**:
   ```bash
   cargo contract instantiate \
     --constructor new \
     --suri "your seed phrase" \
     --url wss://rpc.astar.network
   ```

3. **Update environment**:
   ```env
   NEXT_PUBLIC_NETWORK=ASTAR
   NEXT_PUBLIC_ASTAR_CONTRACT_ADDRESS=your_address
   ```

4. **Deploy frontend**:
   ```bash
   npm run build
   npm run start
   ```

### Security Considerations

- ✅ **Audit contract** before mainnet deployment
- ✅ **Test thoroughly** on testnet first
- ✅ **Use hardware wallet** for production keys
- ✅ **Monitor contract** for unusual activity
- ✅ **Set up alerts** for critical events

---

## 📚 Additional Resources

### Documentation

- **ink! Docs**: https://use.ink/
- **Polkadot.js API**: https://polkadot.js.org/docs/
- **Canvas Network**: https://canvas.polkadot.network/
- **Contracts UI**: https://contracts-ui.substrate.io/

### Community Support

- **Polkadot Discord**: https://discord.gg/polkadot
- **Substrate Stack Exchange**: https://substrate.stackexchange.com/
- **ink! Telegram**: https://t.me/inkathon

### Example Projects

- **ink! Examples**: https://github.com/paritytech/ink-examples
- **Astar Tutorials**: https://docs.astar.network/docs/build/

---

## ✅ Success Checklist

Before going live:

- [ ] Contract built successfully
- [ ] Contract deployed to testnet
- [ ] Contract address added to `.env.local`
- [ ] All contract functions tested
- [ ] Events are being emitted correctly
- [ ] Frontend integration working
- [ ] File upload → IPFS → Contract flow complete
- [ ] Share/revoke functions working
- [ ] Query functions returning correct data
- [ ] Error handling in place
- [ ] Production deployment planned

---

## 🎉 Next Steps

1. ✅ **Build contract**: `./scripts/build-contract.sh`
2. ✅ **Deploy to Canvas**: Use Contracts UI
3. ✅ **Configure frontend**: Update `.env.local`
4. ✅ **Test integration**: Upload a test file
5. ✅ **Monitor events**: Check contract events in console
6. ✅ **Share backup**: Test sharing with another account
7. ✅ **Production ready**: Deploy to Astar when ready

**Your ChainVault is now blockchain-powered! 🚀**
