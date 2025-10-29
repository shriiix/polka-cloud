# 🎯 ChainVault - Quick Reference Card

## 📋 MVP Summary

**ChainVault** = Decentralized Cloud Storage on Polkadot

### Core Technology Stack
- **Frontend**: Next.js + TypeScript + Tailwind CSS
- **Blockchain**: Polkadot (ink! smart contracts in Rust)
- **Storage**: IPFS (Web3.Storage)
- **Encryption**: AES-256-CBC (client-side)

---

## 🔄 Complete File Flow

```
1. USER UPLOADS FILE
   ↓
2. ENCRYPT (AES-256) in browser
   ↓
3. UPLOAD to IPFS → Get CID
   ↓
4. STORE METADATA on Polkadot blockchain
   ↓
5. CONFIRMATION → File ready for download
```

---

## 📝 Essential Smart Contract Functions

### File Operations
```rust
upload_file()        // Store file metadata on-chain
get_file()           // Retrieve file metadata
list_user_files()    // Get all user's files
delete_file()        // Soft delete file
```

### Sharing
```rust
share_file()         // Grant access to another user
revoke_access()      // Remove access
has_access()         // Check permission
list_shared_files()  // Get files shared with user
```

### Storage
```rust
upgrade_storage_plan()    // Buy bigger plan (payable)
get_user_storage()        // Get usage info
get_storage_percentage()  // Calculate usage %
is_plan_expired()         // Check if plan expired
```

---

## 💾 Storage Plans

| Plan | Storage | Price/Year |
|------|---------|------------|
| **FREE** | 5 GB | $0 (0 DOT) |
| **BASIC** | 50 GB | $10 (2 DOT) |
| **PRO** | 500 GB | $50 (10 DOT) |
| **ENTERPRISE** | 5 TB | $200 (40 DOT) |

---

## 📊 Data Structures

### FileMetadata (On-Chain)
```rust
struct FileMetadata {
    file_id: u64,              // Unique ID
    ipfs_cid: String,          // IPFS content ID
    owner: AccountId,          // Owner address
    encrypted_name: String,    // Encrypted filename
    file_size: u64,            // Bytes
    uploaded_at: u64,          // Timestamp
    is_encrypted: bool,        // Encrypted?
    is_deleted: bool,          // Deleted?
    is_public: bool,           // Public?
    file_type: Option<String>, // MIME type
    share_count: u32,          // Times shared
}
```

### UserStorage
```rust
struct UserStorage {
    plan: StoragePlan,         // Current plan
    used_storage: u64,         // Bytes used
    max_storage: u64,          // Bytes allowed
    files_count: u32,          // Total files
    plan_expiry: Option<u64>,  // Expiry timestamp
}
```

---

## 🔐 Security Architecture

### What's Encrypted?
✅ **File content** (AES-256-CBC)
✅ **File name** (stored encrypted on-chain)

### What's NOT Encrypted?
❌ File size (visible on-chain)
❌ Upload timestamp (public)
❌ Owner address (public)

### Where Are Keys Stored?
🔑 **Browser memory only** - Never on blockchain or IPFS
🔑 **User's password** - Required for decryption
🔑 **Zero-knowledge** - We never see your keys

---

## 🚀 Quick Start Commands

### Frontend Development
```bash
# Install dependencies
npm install

# Run dev server
npm run dev

# Build for production
npm run build
```

### Smart Contract
```bash
# Install Rust + cargo-contract
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
cargo install cargo-contract --force

# Build contract
cargo contract build

# Deploy to testnet
cargo contract instantiate \
    --constructor new \
    --suri //Alice \
    --url wss://rococo-contracts-rpc.polkadot.io
```

---

## 📂 Key Files

### Frontend
```
lib/
  ├── encryption.ts      // AES-256 encrypt/decrypt
  ├── ipfs.ts            // IPFS upload/download
  ├── polkadot.ts        // Blockchain interaction
  └── types.ts           // TypeScript interfaces

app/
  ├── page.tsx           // Landing page
  └── dashboard/
      └── page.tsx       // File manager

components/
  ├── upload-modal.tsx   // Upload UI
  ├── file-card.tsx      // File display
  └── share-modal.tsx    // Sharing UI
```

### Smart Contract
```
lib.rs                   // Main contract code
Cargo.toml              // Rust dependencies
```

---

## 🎯 MVP Features Checklist

### Phase 1: Core (Week 1)
- [ ] Connect Polkadot wallet
- [ ] Upload encrypted file
- [ ] Store on IPFS
- [ ] Store metadata on-chain
- [ ] Download & decrypt file
- [ ] View file list

### Phase 2: Management (Week 2)
- [ ] Delete files
- [ ] Search & filter
- [ ] Storage quota display
- [ ] Grid/list views
- [ ] File details modal

### Phase 3: Sharing (Week 3)
- [ ] Share with address
- [ ] Revoke access
- [ ] View shared files
- [ ] Access control

### Phase 4: Advanced (Week 4)
- [ ] Storage plan upgrades
- [ ] AI analysis (optional)
- [ ] NFT minting (optional)
- [ ] Analytics (optional)

---

## 💡 Key Concepts

### IPFS Content ID (CID)
- Unique hash of file content
- Example: `QmYwAPJzv5CZsnA625s3Xf2nemtYgPpHdWEz79ojWnPbdG`
- Immutable (same content = same CID)
- Used to retrieve file from IPFS

### Polkadot AccountId
- SS58 address format
- Example: `5FgkxCkMg7jB3hB9p2XeAqtM1yShdtXUZSsMYz89mQbtNQ4H`
- Public key derived from wallet
- Used for ownership & access control

### AES-256-CBC Encryption
- Symmetric encryption (same key encrypts/decrypts)
- 256-bit key = very secure
- CBC mode = Cipher Block Chaining
- Requires password from user

---

## 🔧 Useful Code Snippets

### Encrypt File (TypeScript)
```typescript
import CryptoJS from 'crypto-js';

export async function encryptFile(
  file: File, 
  password: string
): Promise<ArrayBuffer> {
  const data = await file.arrayBuffer();
  const wordArray = CryptoJS.lib.WordArray.create(data);
  const encrypted = CryptoJS.AES.encrypt(wordArray, password);
  return encrypted.toString();
}
```

### Upload to IPFS (TypeScript)
```typescript
import { Web3Storage } from 'web3.storage';

const client = new Web3Storage({ token: API_KEY });

export async function uploadToIPFS(file: File) {
  const cid = await client.put([file]);
  return { cid, size: file.size };
}
```

### Upload to Blockchain (TypeScript)
```typescript
import { ContractPromise } from '@polkadot/api-contract';

const result = await contract.tx
  .uploadFile(
    { gasLimit, storageDepositLimit: null },
    ipfs_cid,
    encrypted_name,
    file_size,
    file_type,
    is_encrypted,
    is_public
  )
  .signAndSend(account);
```

---

## 📊 Gas Costs (Estimated)

| Operation | Gas Cost (DOT) |
|-----------|----------------|
| Upload file metadata | ~0.001 DOT |
| Share file | ~0.0005 DOT |
| Delete file | ~0.0003 DOT |
| Upgrade plan | Plan price + 0.001 DOT |
| Revoke access | ~0.0003 DOT |

---

## 🎓 Learning Resources

### Tutorials
- **ink! by Example**: https://ink-by-example.org/
- **Substrate Recipes**: https://substrate.io/recipes/
- **IPFS Docs**: https://docs.ipfs.tech/how-to/
- **Web Crypto API**: https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API

### Tools
- **Contracts UI**: https://contracts-ui.substrate.io/
- **Polkadot Apps**: https://polkadot.js.org/apps/
- **IPFS Gateway**: https://ipfs.io/
- **Substrate Node**: https://github.com/paritytech/substrate-contracts-node

---

## 🐛 Common Issues & Solutions

### Issue: "Extension blocked localhost"
**Solution**: 
```
1. Right-click extension icon
2. Manage Extension
3. Site Access → "On all sites"
4. Refresh page
```

### Issue: "Storage limit exceeded"
**Solution**:
```rust
// Check available space before upload
let storage = get_user_storage(user);
if file_size > (storage.max_storage - storage.used_storage) {
    return Err(Error::StorageLimitExceeded);
}
```

### Issue: "IPFS upload fails"
**Solution**:
```typescript
// Add retry logic
async function uploadWithRetry(file: File, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await uploadToIPFS(file);
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await delay(1000 * (i + 1));
    }
  }
}
```

---

## 📈 Success Metrics

### Technical KPIs
- ✅ Encryption: <100ms for 10MB files
- ✅ IPFS upload: <3 seconds for 10MB
- ✅ Blockchain confirmation: <6 seconds
- ✅ Download speed: >5 MB/s
- ✅ Gas costs: <0.001 DOT per transaction

### Business KPIs
- ✅ 100+ files uploaded (Week 1)
- ✅ 50+ active users
- ✅ 99% upload success rate
- ✅ Zero security incidents
- ✅ 95% user satisfaction

---

## 🎉 Next Steps

1. **Read MVP-THEORY.md** - Understand the architecture
2. **Read SMART-CONTRACT-RUST.md** - See complete contract code
3. **Read IMPLEMENTATION-GUIDE.md** - Follow step-by-step
4. **Deploy contract** to Rococo testnet
5. **Build frontend** with Next.js
6. **Test end-to-end** upload/download flow
7. **Add features** from checklist
8. **Deploy to mainnet** when ready

---

## 📞 Support

- **GitHub**: Open issue
- **Discord**: Join ink! community
- **Docs**: See IMPLEMENTATION-GUIDE.md
- **Contract**: See SMART-CONTRACT-RUST.md

---

**Ready to build? Let's go! 🚀**

**Your ChainVault MVP is waiting to be built!** 🏆
