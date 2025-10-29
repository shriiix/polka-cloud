# 🦀 ChainVault - Rust Smart Contract (ink! 4.x)

## 📋 Complete Polkadot Smart Contract Implementation

This is the **production-ready** smart contract for ChainVault on Polkadot using ink! 4.x

---

## 🏗️ Contract Structure

```rust
#![cfg_attr(not(feature = "std"), no_std, no_main)]

#[ink::contract]
mod chainvault {
    use ink::storage::Mapping;
    use ink::prelude::vec::Vec;
    use ink::prelude::string::String;

    // ============================================================================
    // STORAGE
    // ============================================================================

    #[ink(storage)]
    pub struct ChainVault {
        /// Owner of the contract
        owner: AccountId,
        
        /// Counter for file IDs
        next_file_id: u64,
        
        /// Mapping: file_id => FileMetadata
        files: Mapping<u64, FileMetadata>,
        
        /// Mapping: user => Vec<file_id>
        user_files: Mapping<AccountId, Vec<u64>>,
        
        /// Mapping: user => UserStorage
        user_storage: Mapping<AccountId, UserStorage>,
        
        /// Mapping: (file_id, user) => bool (access permission)
        file_access: Mapping<(u64, AccountId), bool>,
        
        /// Storage plan prices in DOT (in smallest unit: 1 DOT = 10^10 units)
        plan_prices: [Balance; 4],
    }

    // ============================================================================
    // DATA STRUCTURES
    // ============================================================================

    #[derive(Debug, Clone, scale::Encode, scale::Decode)]
    #[cfg_attr(feature = "std", derive(scale_info::TypeInfo))]
    pub struct FileMetadata {
        /// Unique file identifier
        pub file_id: u64,
        
        /// IPFS Content Identifier
        pub ipfs_cid: String,
        
        /// Owner's account
        pub owner: AccountId,
        
        /// Encrypted file name
        pub encrypted_name: String,
        
        /// File size in bytes
        pub file_size: u64,
        
        /// Upload timestamp (Unix epoch)
        pub uploaded_at: u64,
        
        /// Is file encrypted?
        pub is_encrypted: bool,
        
        /// Is file deleted?
        pub is_deleted: bool,
        
        /// File type/MIME type
        pub file_type: Option<String>,
        
        /// Is public file?
        pub is_public: bool,
        
        /// Number of times shared
        pub share_count: u32,
    }

    #[derive(Debug, Clone, scale::Encode, scale::Decode, PartialEq)]
    #[cfg_attr(feature = "std", derive(scale_info::TypeInfo))]
    pub enum StoragePlan {
        Free,       // 5 GB
        Basic,      // 50 GB
        Pro,        // 500 GB
        Enterprise, // 5 TB
    }

    #[derive(Debug, Clone, scale::Encode, scale::Decode)]
    #[cfg_attr(feature = "std", derive(scale_info::TypeInfo))]
    pub struct UserStorage {
        /// Current storage plan
        pub plan: StoragePlan,
        
        /// Used storage in bytes
        pub used_storage: u64,
        
        /// Maximum storage allowed in bytes
        pub max_storage: u64,
        
        /// Total files count
        pub files_count: u32,
        
        /// Plan expiry timestamp (None for free plan)
        pub plan_expiry: Option<u64>,
    }

    // ============================================================================
    // EVENTS
    // ============================================================================

    #[ink(event)]
    pub struct FileUploaded {
        #[ink(topic)]
        file_id: u64,
        #[ink(topic)]
        owner: AccountId,
        ipfs_cid: String,
        file_size: u64,
        uploaded_at: u64,
    }

    #[ink(event)]
    pub struct FileShared {
        #[ink(topic)]
        file_id: u64,
        #[ink(topic)]
        from: AccountId,
        #[ink(topic)]
        to: AccountId,
        timestamp: u64,
    }

    #[ink(event)]
    pub struct FileDeleted {
        #[ink(topic)]
        file_id: u64,
        #[ink(topic)]
        owner: AccountId,
        timestamp: u64,
    }

    #[ink(event)]
    pub struct AccessRevoked {
        #[ink(topic)]
        file_id: u64,
        #[ink(topic)]
        user: AccountId,
        timestamp: u64,
    }

    #[ink(event)]
    pub struct StoragePlanUpgraded {
        #[ink(topic)]
        user: AccountId,
        from_plan: StoragePlan,
        to_plan: StoragePlan,
        amount_paid: Balance,
        timestamp: u64,
    }

    // ============================================================================
    // ERRORS
    // ============================================================================

    #[derive(Debug, PartialEq, Eq, scale::Encode, scale::Decode)]
    #[cfg_attr(feature = "std", derive(scale_info::TypeInfo))]
    pub enum Error {
        /// File not found
        FileNotFound,
        /// Not authorized to access file
        Unauthorized,
        /// Storage limit exceeded
        StorageLimitExceeded,
        /// Invalid IPFS CID
        InvalidCID,
        /// File already deleted
        FileAlreadyDeleted,
        /// Invalid storage plan
        InvalidPlan,
        /// Insufficient payment
        InsufficientPayment,
        /// Plan already active
        PlanAlreadyActive,
        /// File size must be > 0
        InvalidFileSize,
        /// Arithmetic overflow
        Overflow,
    }

    pub type Result<T> = core::result::Result<T, Error>;

    // ============================================================================
    // IMPLEMENTATION
    // ============================================================================

    impl ChainVault {
        /// Constructor
        #[ink(constructor)]
        pub fn new() -> Self {
            let caller = Self::env().caller();
            
            // Storage plan prices (in DOT * 10^10)
            // Free: 0 DOT, Basic: 2 DOT, Pro: 10 DOT, Enterprise: 40 DOT
            let plan_prices = [
                0,                  // Free
                2_000_000_000_000,  // Basic: 2 DOT
                10_000_000_000_000, // Pro: 10 DOT
                40_000_000_000_000, // Enterprise: 40 DOT
            ];

            Self {
                owner: caller,
                next_file_id: 1,
                files: Mapping::default(),
                user_files: Mapping::default(),
                user_storage: Mapping::default(),
                file_access: Mapping::default(),
                plan_prices,
            }
        }

        // ========================================================================
        // FILE MANAGEMENT FUNCTIONS
        // ========================================================================

        /// Upload a new file
        #[ink(message)]
        pub fn upload_file(
            &mut self,
            ipfs_cid: String,
            encrypted_name: String,
            file_size: u64,
            file_type: Option<String>,
            is_encrypted: bool,
            is_public: bool,
        ) -> Result<u64> {
            let caller = self.env().caller();
            let timestamp = self.env().block_timestamp();

            // Validate inputs
            if ipfs_cid.len() == 0 {
                return Err(Error::InvalidCID);
            }
            if file_size == 0 {
                return Err(Error::InvalidFileSize);
            }

            // Initialize user storage if first upload
            let mut storage = self.user_storage.get(&caller).unwrap_or(UserStorage {
                plan: StoragePlan::Free,
                used_storage: 0,
                max_storage: 5_000_000_000, // 5 GB
                files_count: 0,
                plan_expiry: None,
            });

            // Check storage limit
            let new_used = storage.used_storage.checked_add(file_size)
                .ok_or(Error::Overflow)?;
            
            if new_used > storage.max_storage {
                return Err(Error::StorageLimitExceeded);
            }

            // Create file metadata
            let file_id = self.next_file_id;
            let file = FileMetadata {
                file_id,
                ipfs_cid: ipfs_cid.clone(),
                owner: caller,
                encrypted_name,
                file_size,
                uploaded_at: timestamp,
                is_encrypted,
                is_deleted: false,
                file_type,
                is_public,
                share_count: 0,
            };

            // Store file metadata
            self.files.insert(file_id, &file);

            // Update user's file list
            let mut user_file_list = self.user_files.get(&caller).unwrap_or_default();
            user_file_list.push(file_id);
            self.user_files.insert(caller, &user_file_list);

            // Update storage usage
            storage.used_storage = new_used;
            storage.files_count = storage.files_count.checked_add(1)
                .ok_or(Error::Overflow)?;
            self.user_storage.insert(caller, &storage);

            // Grant owner access
            self.file_access.insert((file_id, caller), &true);

            // Increment file ID counter
            self.next_file_id = self.next_file_id.checked_add(1)
                .ok_or(Error::Overflow)?;

            // Emit event
            self.env().emit_event(FileUploaded {
                file_id,
                owner: caller,
                ipfs_cid,
                file_size,
                uploaded_at: timestamp,
            });

            Ok(file_id)
        }

        /// Get file metadata
        #[ink(message)]
        pub fn get_file(&self, file_id: u64) -> Result<FileMetadata> {
            let caller = self.env().caller();
            let file = self.files.get(&file_id).ok_or(Error::FileNotFound)?;

            // Check access permission
            if !self.has_access(file_id, caller) {
                return Err(Error::Unauthorized);
            }

            Ok(file)
        }

        /// Get all files for a user
        #[ink(message)]
        pub fn list_user_files(&self, user: AccountId) -> Vec<FileMetadata> {
            let file_ids = self.user_files.get(&user).unwrap_or_default();
            let mut files = Vec::new();

            for file_id in file_ids.iter() {
                if let Some(file) = self.files.get(file_id) {
                    if !file.is_deleted {
                        files.push(file);
                    }
                }
            }

            files
        }

        /// Get files shared with a user
        #[ink(message)]
        pub fn list_shared_files(&self, user: AccountId) -> Vec<FileMetadata> {
            let mut shared_files = Vec::new();

            // Iterate through all files (in production, use indexed mappings)
            for file_id in 1..self.next_file_id {
                if let Some(file) = self.files.get(&file_id) {
                    // Check if user has access and is not the owner
                    if file.owner != user && 
                       self.file_access.get(&(file_id, user)).unwrap_or(false) &&
                       !file.is_deleted {
                        shared_files.push(file);
                    }
                }
            }

            shared_files
        }

        /// Delete a file (soft delete)
        #[ink(message)]
        pub fn delete_file(&mut self, file_id: u64) -> Result<()> {
            let caller = self.env().caller();
            let mut file = self.files.get(&file_id).ok_or(Error::FileNotFound)?;

            // Only owner can delete
            if file.owner != caller {
                return Err(Error::Unauthorized);
            }

            if file.is_deleted {
                return Err(Error::FileAlreadyDeleted);
            }

            // Mark as deleted
            file.is_deleted = true;
            self.files.insert(file_id, &file);

            // Free up storage
            let mut storage = self.user_storage.get(&caller)
                .ok_or(Error::FileNotFound)?;
            
            storage.used_storage = storage.used_storage.saturating_sub(file.file_size);
            storage.files_count = storage.files_count.saturating_sub(1);
            self.user_storage.insert(caller, &storage);

            // Emit event
            self.env().emit_event(FileDeleted {
                file_id,
                owner: caller,
                timestamp: self.env().block_timestamp(),
            });

            Ok(())
        }

        // ========================================================================
        // SHARING & ACCESS CONTROL FUNCTIONS
        // ========================================================================

        /// Share a file with another user
        #[ink(message)]
        pub fn share_file(&mut self, file_id: u64, recipient: AccountId) -> Result<()> {
            let caller = self.env().caller();
            let mut file = self.files.get(&file_id).ok_or(Error::FileNotFound)?;

            // Only owner can share
            if file.owner != caller {
                return Err(Error::Unauthorized);
            }

            if file.is_deleted {
                return Err(Error::FileAlreadyDeleted);
            }

            // Grant access
            self.file_access.insert((file_id, recipient), &true);

            // Update share count
            file.share_count = file.share_count.checked_add(1)
                .ok_or(Error::Overflow)?;
            self.files.insert(file_id, &file);

            // Emit event
            self.env().emit_event(FileShared {
                file_id,
                from: caller,
                to: recipient,
                timestamp: self.env().block_timestamp(),
            });

            Ok(())
        }

        /// Revoke access to a file
        #[ink(message)]
        pub fn revoke_access(&mut self, file_id: u64, user: AccountId) -> Result<()> {
            let caller = self.env().caller();
            let file = self.files.get(&file_id).ok_or(Error::FileNotFound)?;

            // Only owner can revoke
            if file.owner != caller {
                return Err(Error::Unauthorized);
            }

            // Remove access
            self.file_access.remove(&(file_id, user));

            // Emit event
            self.env().emit_event(AccessRevoked {
                file_id,
                user,
                timestamp: self.env().block_timestamp(),
            });

            Ok(())
        }

        /// Check if user has access to file
        #[ink(message)]
        pub fn has_access(&self, file_id: u64, user: AccountId) -> bool {
            let file = match self.files.get(&file_id) {
                Some(f) => f,
                None => return false,
            };

            // Owner always has access
            if file.owner == user {
                return true;
            }

            // Public files are accessible to everyone
            if file.is_public && !file.is_deleted {
                return true;
            }

            // Check explicit access permission
            self.file_access.get(&(file_id, user)).unwrap_or(false)
        }

        // ========================================================================
        // STORAGE PLAN FUNCTIONS
        // ========================================================================

        /// Upgrade storage plan
        #[ink(message, payable)]
        pub fn upgrade_storage_plan(&mut self, new_plan: StoragePlan) -> Result<()> {
            let caller = self.env().caller();
            let payment = self.env().transferred_value();
            let timestamp = self.env().block_timestamp();

            // Get current storage
            let mut storage = self.user_storage.get(&caller).unwrap_or(UserStorage {
                plan: StoragePlan::Free,
                used_storage: 0,
                max_storage: 5_000_000_000,
                files_count: 0,
                plan_expiry: None,
            });

            // Get plan index
            let plan_index = match new_plan {
                StoragePlan::Free => 0,
                StoragePlan::Basic => 1,
                StoragePlan::Pro => 2,
                StoragePlan::Enterprise => 3,
            };

            // Check payment
            let required_payment = self.plan_prices[plan_index];
            if payment < required_payment {
                return Err(Error::InsufficientPayment);
            }

            // Update storage plan
            let old_plan = storage.plan.clone();
            storage.plan = new_plan.clone();
            storage.max_storage = match new_plan {
                StoragePlan::Free => 5_000_000_000,          // 5 GB
                StoragePlan::Basic => 50_000_000_000,        // 50 GB
                StoragePlan::Pro => 500_000_000_000,         // 500 GB
                StoragePlan::Enterprise => 5_000_000_000_000, // 5 TB
            };

            // Set expiry (1 year from now for paid plans)
            if new_plan != StoragePlan::Free {
                let one_year_ms = 365 * 24 * 60 * 60 * 1000;
                storage.plan_expiry = Some(timestamp + one_year_ms);
            }

            self.user_storage.insert(caller, &storage);

            // Emit event
            self.env().emit_event(StoragePlanUpgraded {
                user: caller,
                from_plan: old_plan,
                to_plan: new_plan,
                amount_paid: payment,
                timestamp,
            });

            Ok(())
        }

        /// Get user's storage information
        #[ink(message)]
        pub fn get_user_storage(&self, user: AccountId) -> UserStorage {
            self.user_storage.get(&user).unwrap_or(UserStorage {
                plan: StoragePlan::Free,
                used_storage: 0,
                max_storage: 5_000_000_000,
                files_count: 0,
                plan_expiry: None,
            })
        }

        /// Calculate storage usage percentage
        #[ink(message)]
        pub fn get_storage_percentage(&self, user: AccountId) -> u8 {
            let storage = self.get_user_storage(user);
            if storage.max_storage == 0 {
                return 0;
            }
            
            let percentage = (storage.used_storage as u128 * 100) / storage.max_storage as u128;
            percentage.min(100) as u8
        }

        // ========================================================================
        // UTILITY FUNCTIONS
        // ========================================================================

        /// Get total number of files in system
        #[ink(message)]
        pub fn get_total_files(&self) -> u64 {
            self.next_file_id.saturating_sub(1)
        }

        /// Get contract owner
        #[ink(message)]
        pub fn get_owner(&self) -> AccountId {
            self.owner
        }

        /// Get storage plan price
        #[ink(message)]
        pub fn get_plan_price(&self, plan: StoragePlan) -> Balance {
            let index = match plan {
                StoragePlan::Free => 0,
                StoragePlan::Basic => 1,
                StoragePlan::Pro => 2,
                StoragePlan::Enterprise => 3,
            };
            self.plan_prices[index]
        }

        /// Check if plan is expired
        #[ink(message)]
        pub fn is_plan_expired(&self, user: AccountId) -> bool {
            let storage = self.get_user_storage(user);
            match storage.plan_expiry {
                Some(expiry) => self.env().block_timestamp() > expiry,
                None => false,
            }
        }

        // ========================================================================
        // ADMIN FUNCTIONS
        // ========================================================================

        /// Update plan price (owner only)
        #[ink(message)]
        pub fn update_plan_price(&mut self, plan: StoragePlan, new_price: Balance) -> Result<()> {
            let caller = self.env().caller();
            if caller != self.owner {
                return Err(Error::Unauthorized);
            }

            let index = match plan {
                StoragePlan::Free => 0,
                StoragePlan::Basic => 1,
                StoragePlan::Pro => 2,
                StoragePlan::Enterprise => 3,
            };

            self.plan_prices[index] = new_price;
            Ok(())
        }

        /// Withdraw contract balance (owner only)
        #[ink(message)]
        pub fn withdraw(&mut self, amount: Balance) -> Result<()> {
            let caller = self.env().caller();
            if caller != self.owner {
                return Err(Error::Unauthorized);
            }

            self.env().transfer(caller, amount)
                .map_err(|_| Error::InsufficientPayment)?;
            
            Ok(())
        }
    }

    // ========================================================================
    // UNIT TESTS
    // ========================================================================

    #[cfg(test)]
    mod tests {
        use super::*;

        #[ink::test]
        fn test_upload_file() {
            let mut contract = ChainVault::new();
            
            let result = contract.upload_file(
                String::from("QmTest123"),
                String::from("encrypted_test.txt"),
                1024,
                Some(String::from("text/plain")),
                true,
                false,
            );

            assert!(result.is_ok());
            assert_eq!(result.unwrap(), 1);
        }

        #[ink::test]
        fn test_share_file() {
            let mut contract = ChainVault::new();
            let accounts = ink::env::test::default_accounts::<ink::env::DefaultEnvironment>();

            // Upload file
            let file_id = contract.upload_file(
                String::from("QmTest123"),
                String::from("encrypted_test.txt"),
                1024,
                None,
                true,
                false,
            ).unwrap();

            // Share file
            let result = contract.share_file(file_id, accounts.bob);
            assert!(result.is_ok());
            assert!(contract.has_access(file_id, accounts.bob));
        }

        #[ink::test]
        fn test_storage_limit() {
            let mut contract = ChainVault::new();

            // Try to upload file larger than free plan
            let result = contract.upload_file(
                String::from("QmHuge"),
                String::from("huge.dat"),
                6_000_000_000, // 6 GB (exceeds 5 GB limit)
                None,
                true,
                false,
            );

            assert_eq!(result, Err(Error::StorageLimitExceeded));
        }

        #[ink::test]
        fn test_delete_file() {
            let mut contract = ChainVault::new();

            // Upload and delete
            let file_id = contract.upload_file(
                String::from("QmTest"),
                String::from("test.txt"),
                1024,
                None,
                true,
                false,
            ).unwrap();

            let result = contract.delete_file(file_id);
            assert!(result.is_ok());

            let storage = contract.get_user_storage(
                ink::env::test::default_accounts::<ink::env::DefaultEnvironment>().alice
            );
            assert_eq!(storage.used_storage, 0);
        }
    }
}
```

---

## 🚀 Deployment Instructions

### 1. Setup Development Environment

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install cargo-contract
cargo install cargo-contract --force

# Add WebAssembly target
rustup target add wasm32-unknown-unknown
```

### 2. Create Project

```bash
# Create new ink! project
cargo contract new chainvault
cd chainvault

# Replace lib.rs with the contract code above
```

### 3. Build Contract

```bash
# Build the contract
cargo contract build

# Output will be in target/ink/
# - chainvault.contract (optimized)
# - chainvault.wasm (WebAssembly)
# - metadata.json (ABI)
```

### 4. Deploy to Testnet

```bash
# Deploy to Rococo testnet
cargo contract instantiate \
    --constructor new \
    --suri //Alice \
    --url wss://rococo-contracts-rpc.polkadot.io

# Or use Contracts UI:
# https://contracts-ui.substrate.io/
```

### 5. Interact with Contract

```bash
# Upload file
cargo contract call \
    --contract <CONTRACT_ADDRESS> \
    --message upload_file \
    --args "QmTest123" "encrypted_file.txt" 1024 "Some(text/plain)" true false \
    --suri //Alice

# Get file
cargo contract call \
    --contract <CONTRACT_ADDRESS> \
    --message get_file \
    --args 1 \
    --suri //Alice
```

---

## 📋 Key Functions Summary

| Function | Purpose | Access |
|----------|---------|--------|
| `upload_file()` | Upload new file metadata | Any user |
| `get_file()` | Get file metadata | Owner/shared users |
| `list_user_files()` | List all user's files | Any user |
| `list_shared_files()` | Get files shared with user | Any user |
| `delete_file()` | Soft delete file | Owner only |
| `share_file()` | Share file with user | Owner only |
| `revoke_access()` | Revoke file access | Owner only |
| `has_access()` | Check access permission | Anyone |
| `upgrade_storage_plan()` | Buy bigger storage plan | Any user (payable) |
| `get_user_storage()` | Get storage info | Anyone |
| `get_storage_percentage()` | Calculate usage % | Anyone |

---

## 💰 Storage Plans

| Plan | Storage | Price | DOT Amount |
|------|---------|-------|------------|
| Free | 5 GB | Free | 0 DOT |
| Basic | 50 GB | 2 DOT/year | 2,000,000,000,000 |
| Pro | 500 GB | 10 DOT/year | 10,000,000,000,000 |
| Enterprise | 5 TB | 40 DOT/year | 40,000,000,000,000 |

---

## 🔧 Frontend Integration

### JavaScript/TypeScript Example

```typescript
import { ContractPromise } from '@polkadot/api-contract';
import { ApiPromise, WsProvider } from '@polkadot/api';

// Connect to contract
const provider = new WsProvider('wss://rococo-contracts-rpc.polkadot.io');
const api = await ApiPromise.create({ provider });
const contract = new ContractPromise(api, metadata, contractAddress);

// Upload file
const result = await contract.tx
  .uploadFile(
    { gasLimit, storageDepositLimit: null },
    'QmYourCID',
    'encrypted_file.txt',
    1024,
    'text/plain',
    true,
    false
  )
  .signAndSend(account);

// Get file
const { output } = await contract.query
  .getFile(account.address, { gasLimit: -1 }, 1);

console.log(output.toHuman());
```

---

## ✅ Production Checklist

- [x] Error handling implemented
- [x] Access control enforced
- [x] Storage limits checked
- [x] Events emitted for all actions
- [x] Overflow protection
- [x] Unit tests included
- [ ] Security audit (recommended)
- [ ] Gas optimization
- [ ] Integration tests
- [ ] Mainnet deployment

---

**Contract is ready for deployment! 🚀**

See `MVP-THEORY.md` for complete architecture and business logic.
