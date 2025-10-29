# 🎯 ChainVault MVP - Theory & Architecture

## 📋 Executive Summary

**ChainVault** is a decentralized cloud storage platform that combines:
- **IPFS** for distributed file storage
- **Polkadot blockchain** for metadata verification
- **Client-side AES-256 encryption** for security
- **Smart contracts** for access control & file management

---

## 🏗️ MVP Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                     USER INTERFACE (Next.js)                │
│  - File Upload/Download UI                                  │
│  - Wallet Connection (Polkadot.js)                          │
│  - Encryption Controls                                       │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                 CLIENT-SIDE ENCRYPTION                       │
│  - AES-256-CBC encryption                                   │
│  - Password-based key derivation (PBKDF2)                   │
│  - Encrypt BEFORE upload                                    │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                    IPFS STORAGE LAYER                        │
│  - Upload encrypted files                                   │
│  - Get Content ID (CID)                                     │
│  - Distributed storage                                       │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│           POLKADOT BLOCKCHAIN (ink! Smart Contract)         │
│  - Store file metadata (CID, owner, timestamp)              │
│  - Access control lists                                      │
│  - File sharing permissions                                  │
│  - Storage quota management                                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 MVP Core Features

### 1. **File Upload Flow**

```
User Action → Client-side Encryption → IPFS Upload → Blockchain Record
```

**Steps:**
1. User selects file in browser
2. **Encryption happens locally** (AES-256)
3. Encrypted file uploaded to IPFS
4. IPFS returns Content ID (CID)
5. Smart contract stores metadata:
   - IPFS CID
   - File owner (wallet address)
   - File name (encrypted)
   - File size
   - Upload timestamp
   - Encryption flag
   - Access control list
6. User gets transaction hash confirmation

### 2. **File Download Flow**

```
User Request → Blockchain Verification → IPFS Retrieval → Local Decryption
```

**Steps:**
1. User clicks download on their file
2. Smart contract verifies ownership/permissions
3. Retrieve encrypted file from IPFS using CID
4. **Decrypt locally** with user's password
5. Download decrypted file to user's device

### 3. **File Sharing Flow**

```
Owner Grants Access → Blockchain Update → Recipient Can Download
```

**Steps:**
1. Owner calls `share_file()` with recipient address
2. Smart contract updates access control list
3. Recipient can now download (still encrypted)
4. Owner shares decryption password off-chain (or uses hybrid encryption)

---

## 🔐 Security Architecture

### Zero-Knowledge Design

```
┌─────────────────────────────────────────────────────────────┐
│  WHAT THE USER HAS                                          │
│  ✅ Original file                                            │
│  ✅ Encryption password                                      │
│  ✅ Private wallet key                                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  WHAT'S ON IPFS                                             │
│  ✅ Encrypted file blob (unreadable without password)        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  WHAT'S ON BLOCKCHAIN                                       │
│  ✅ IPFS CID                                                 │
│  ✅ File metadata (size, type, timestamp)                   │
│  ✅ Owner wallet address                                     │
│  ✅ Access control list                                      │
│  ❌ NO encryption keys                                       │
│  ❌ NO file content                                          │
└─────────────────────────────────────────────────────────────┘
```

### Encryption Layers

1. **AES-256-CBC** - Symmetric encryption for file content
2. **PBKDF2** - Password-based key derivation (100,000 iterations)
3. **Optional RSA-2048** - For sharing files with multiple users

---

## 📊 Data Models

### File Metadata (On-Chain)

```rust
pub struct FileMetadata {
    // Unique file identifier
    file_id: u64,
    
    // IPFS content identifier
    ipfs_cid: String,
    
    // Owner's wallet address
    owner: AccountId,
    
    // Encrypted file name (only owner can decrypt)
    encrypted_name: String,
    
    // File size in bytes
    file_size: u64,
    
    // Upload timestamp
    uploaded_at: u64,
    
    // Is file encrypted?
    is_encrypted: bool,
    
    // Is file soft-deleted?
    is_deleted: bool,
    
    // File type/MIME (optional)
    file_type: Option<String>,
    
    // Access control
    shared_with: Vec<AccountId>,
    
    // Public or private?
    is_public: bool,
}
```

### User Storage Quota

```rust
pub struct UserStorage {
    // Storage plan type
    plan: StoragePlan,
    
    // Used storage in bytes
    used_storage: u64,
    
    // Maximum storage allowed
    max_storage: u64,
    
    // Total files uploaded
    files_count: u32,
    
    // Plan expiry (for paid plans)
    plan_expiry: Option<u64>,
}
```

### Storage Plans

```rust
pub enum StoragePlan {
    Free,       // 5 GB
    Basic,      // 50 GB - 0.01 ETH/year
    Pro,        // 500 GB - 0.05 ETH/year
    Enterprise, // 5 TB - 0.2 ETH/year
}
```

---

## 🔄 State Transitions

### File Lifecycle

```
┌──────────┐
│  Upload  │ → File encrypted locally
└────┬─────┘
     ↓
┌──────────┐
│   IPFS   │ → Get CID, distributed storage
└────┬─────┘
     ↓
┌──────────┐
│ On-Chain │ → Metadata stored, owner recorded
└────┬─────┘
     ↓
┌──────────┐     ┌──────────┐
│  Active  │ ←→  │  Shared  │ → Can be shared/unshared
└────┬─────┘     └──────────┘
     ↓
┌──────────┐
│ Deleted  │ → Soft delete (metadata preserved)
└──────────┘
```

---

## 💰 Economics & Incentives

### Storage Pricing

| Plan | Storage | Price/Year | DOT Equivalent |
|------|---------|------------|----------------|
| FREE | 5 GB | $0 | 0 DOT |
| BASIC | 50 GB | $10 | ~2 DOT |
| PRO | 500 GB | $50 | ~10 DOT |
| ENTERPRISE | 5 TB | $200 | ~40 DOT |

### Transaction Costs

- **Upload file**: ~0.001 DOT (metadata storage)
- **Share file**: ~0.0005 DOT (ACL update)
- **Delete file**: ~0.0003 DOT (status update)
- **Upgrade plan**: Plan price + 0.001 DOT (gas)

---

## 🎯 MVP User Stories

### As a User, I want to:

1. ✅ **Upload encrypted files**
   - "I want to securely upload my tax documents"
   - Acceptance: File encrypted locally, uploaded to IPFS, metadata on-chain

2. ✅ **Download my files**
   - "I want to retrieve my files anytime"
   - Acceptance: Download from IPFS, decrypt locally, verify ownership

3. ✅ **Share files with others**
   - "I want to share my project files with my team"
   - Acceptance: Grant access via wallet address, recipient can download

4. ✅ **Manage storage quota**
   - "I want to see how much storage I'm using"
   - Acceptance: View used/available storage, upgrade plan option

5. ✅ **Delete files**
   - "I want to remove old files"
   - Acceptance: Soft delete (metadata preserved), storage freed

6. ✅ **Track my files**
   - "I want to see all my uploaded files"
   - Acceptance: List all files, filter by date/type/size

---

## 🔧 Technical Requirements

### Smart Contract Functions (Minimum)

1. **upload_file()** - Store file metadata
2. **get_file()** - Retrieve file metadata
3. **list_user_files()** - Get all files for a user
4. **share_file()** - Grant access to another user
5. **revoke_access()** - Remove access
6. **delete_file()** - Soft delete file
7. **check_access()** - Verify user has permission
8. **upgrade_storage_plan()** - Purchase bigger plan
9. **get_user_storage()** - Get storage quota info

### Frontend Requirements

1. **Wallet Integration** - Connect Polkadot.js extension
2. **File Upload UI** - Drag & drop, encryption toggle
3. **File Manager** - Grid/list view, sort/filter
4. **Encryption Module** - AES-256 implementation
5. **IPFS Integration** - Upload/download via gateway
6. **Progress Tracking** - Upload/download status

---

## 📈 Success Metrics

### MVP Launch Goals

- ✅ 100+ files uploaded in first week
- ✅ 50+ active users
- ✅ 99% upload success rate
- ✅ <5 second average upload time
- ✅ Zero security incidents
- ✅ 95% user satisfaction

### Technical KPIs

- **Encryption Speed**: <100ms for 10MB files
- **IPFS Upload**: <3 seconds for 10MB files
- **Blockchain Confirmation**: <6 seconds
- **Download Speed**: >5 MB/s average
- **Smart Contract Gas**: <0.001 DOT per transaction

---

## 🚀 Deployment Strategy

### Phase 1: MVP (Week 1-2)
- ✅ Basic upload/download
- ✅ Simple encryption
- ✅ Polkadot testnet deployment
- ✅ Free storage tier only

### Phase 2: Enhanced Features (Week 3-4)
- ✅ File sharing
- ✅ Storage plans
- ✅ Better UI/UX
- ✅ Mobile responsive

### Phase 3: Advanced (Week 5-6)
- ✅ AI analysis
- ✅ NFT minting
- ✅ Real-time analytics
- ✅ Mainnet deployment

---

## 🔒 Security Considerations

### Threat Model

| Threat | Mitigation |
|--------|-----------|
| **Password compromise** | Strong password policy, 2FA option |
| **IPFS data exposure** | Encrypted files, CID obfuscation |
| **Smart contract exploit** | Audit by Certik/OpenZeppelin |
| **Replay attacks** | Nonce-based transactions |
| **Front-running** | Commit-reveal scheme for sensitive ops |
| **DDoS on IPFS gateway** | Multiple gateway fallbacks |

### Best Practices

1. ✅ Never store encryption keys on-chain
2. ✅ Always encrypt before IPFS upload
3. ✅ Use access control for all operations
4. ✅ Implement rate limiting
5. ✅ Regular security audits
6. ✅ Bug bounty program

---

## 📚 Technology Stack Summary

### Frontend
- **Next.js 16** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Polkadot.js** - Wallet integration

### Storage
- **IPFS** - Decentralized file storage
- **Web3.Storage** - IPFS pinning service

### Blockchain
- **Polkadot Parachain** - Substrate-based chain
- **ink! 4.x** - Rust smart contracts
- **Substrate** - Blockchain framework

### Encryption
- **CryptoJS** - AES-256 implementation
- **PBKDF2** - Key derivation
- **Node Crypto** - RSA operations

---

## 🎯 Minimum Viable Product Checklist

### Must-Have Features ✅

- [x] User can connect Polkadot wallet
- [x] User can upload encrypted file
- [x] File stored on IPFS
- [x] Metadata stored on blockchain
- [x] User can download their files
- [x] User can see list of files
- [x] Basic access control

### Nice-to-Have Features 🎨

- [ ] File sharing with expiry
- [ ] Storage quota management
- [ ] File versioning
- [ ] Search and filters
- [ ] Batch operations
- [ ] Mobile app

---

## 💡 Innovation Highlights

### Why This Wins Hackathons

1. **🔗 Multi-Chain Architecture**
   - Polkadot for metadata
   - IPFS for storage
   - True decentralization

2. **🔐 Security-First Design**
   - Zero-knowledge architecture
   - Military-grade encryption
   - Non-custodial

3. **🤖 AI Integration**
   - Smart file analysis
   - Security scoring
   - Optimization suggestions

4. **🎨 NFT Capabilities**
   - Convert files to assets
   - Proof of ownership
   - Marketplace ready

5. **📊 Real-Time Analytics**
   - Multi-chain stats
   - Performance tracking
   - User insights

---

## 📝 Summary

ChainVault MVP provides:

✅ **Core Problem Solved**: Secure, decentralized file storage with true ownership

✅ **Target Users**: Privacy-conscious individuals, crypto enthusiasts, Web3 builders

✅ **Unique Value**: Combines encryption, blockchain, IPFS, AI in one platform

✅ **Hackathon Appeal**: Cutting-edge tech stack, working demo, real use case

✅ **Scalability**: Can grow from MVP to enterprise solution

✅ **Business Model**: Freemium with storage plans, sustainable economics

---

**Ready for smart contract implementation in Rust (ink!)** 🚀

See `SMART-CONTRACT-RUST.md` for complete Polkadot smart contract code.
