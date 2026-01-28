# VaultSync
VaultSync is a specialized ETL pipeline designed to bridge the gap between local unstructured data (Obsidian Vaults) and remote AI retrieval systems (Vector DBs).

Unlike standard RAG ingestors which perform costly full re-indexing, VaultSync uses a **stateful diff engine** backed by Redis to detect file changes (via MD5 hashing) and apply updates incrementally. It also enforces enterprise-grade security by mapping Obsidian YAML frontmatter (tags) to vector metadata permissions.

## Key Features
### **A. Incremental Sync**

Instead of re-embedding every file on every run (which burns, VaultSync identifies only changed files.

### **Core Components**

1. **Source Parser:** Recursively walks the file system, handling Markdown parsing and YAML Frontmatter extraction.
2. **Identity & Hashing:** Generates a deterministic MD5 hash of the _content body_ to serve as the freshness signal
3. **State Manager (Redis):** Persists the `{filepath: content_hash}` map to track the "known state" of the vault.
4. **Sync Worker:** The logic core that calculates the delta (Diff) between the Filesystem and Redis.

- **Logic:**
    
    - If `current_hash == stored_hash` → **SKIP** (0ms latency, $0 cost).
        
    - If `current_hash != stored_hash` → **UPDATE** (Re-embed & Upsert).
        
    - If `file_exists_in_redis` but `not_on_disk` → **DELETE** (Cleanup stale vectors).
        

### **B. Permission-Aware Ingestion (ACLs)**

Security is handled at the _data layer_, not just the application layer. Permissions are derived from Obsidian tags and baked into the vector metadata.

- **Mapping Strategy:**
    
    - `#public` (Obsidian) → `allowed_groups: ["everyone"]` (Vector DB)
        
    - `#private` (Obsidian) → `allowed_groups: ["admin"]` (Vector DB)
        
    - `#finance` (Obsidian) → `allowed_groups: ["finance_team", "admin"]` (Vector DB)
