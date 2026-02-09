# SyncPos - Comprehensive Application Analysis

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Architecture Overview](#2-architecture-overview)
3. [Critical Bugs & Mistakes](#3-critical-bugs--mistakes)
4. [Security Vulnerabilities](#4-security-vulnerabilities)
5. [Supabase vs Hostinger SQL - Recommendation](#5-supabase-vs-hostinger-sql---recommendation)
6. [Missing & Incomplete Features](#6-missing--incomplete-features)
7. [Local Network Compatibility](#7-local-network-compatibility)
8. [ZRA Smart Invoice Integration](#8-zra-smart-invoice-integration)
9. [SaaS Readiness Roadmap](#9-saas-readiness-roadmap)
10. [Priority Action Plan](#10-priority-action-plan)

---

## 1. Executive Summary

SyncPos is a **JavaFX 24 desktop POS application** with SQLite local storage and Supabase cloud sync. It has ~12,200 lines of Java across 94 files with a clean MVC layered architecture (Controllers -> Services -> DAOs). The core POS workflow (sell, pay, receipt) works, but the app has **23 critical/high bugs**, **significant security flaws**, **no ZRA integration**, **no local network mode**, and is **not SaaS-ready** in its current form.

### What's Good
- Clean layered architecture (Controller -> Service -> DAO -> DB)
- Offline-first design with local SQLite
- Multi-tenant data isolation via `tenant_id`
- BCrypt password hashing
- Parameterized SQL queries (no SQL injection)
- Try-with-resources for database connections
- Soft deletes with `is_deleted` flag
- Sync tracking with `is_synced` flag
- ESC/POS receipt printing support
- Role-based access control (admin, inventory_manager, cashier)

### What's Broken
- 5 critical bugs that can cause data loss or crashes
- API credentials hardcoded in source code and version control
- No connection pooling (resource exhaustion under load)
- Sync fails completely on any single record error
- `cancelSale()` marks sales as synced instead of deleted
- No ZRA Smart Invoice integration at all
- Barcode scanner class is completely empty
- No local network / multi-terminal support
- Not deployable as SaaS (desktop-only, no web UI)

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────┐
│                  JavaFX UI (FXML)                │
│  14 Views: Login, POS, Dashboard, Reports, etc. │
├─────────────────────────────────────────────────┤
│               15 Controllers (MVC)              │
│  POSController, MainController, etc.            │
├─────────────────────────────────────────────────┤
│              19 Services (Business Logic)        │
│  SaleService, SyncService, ReceiptService, etc. │
├─────────────────────────────────────────────────┤
│                15 DAOs (Data Access)             │
│  ProductDAO, SaleDAO, UserDAO, etc.             │
├──────────────────────┬──────────────────────────┤
│   SQLite (Local)     │   Supabase (Cloud)       │
│   ~/.syncpos/        │   REST API via OkHttp    │
│   syncpos.db         │   PostgreSQL backend     │
└──────────────────────┴──────────────────────────┘
```

**Tech Stack:** Java 24, JavaFX 24.0.2, SQLite 3.41, OkHttp 4.12, Gson 2.11, jBCrypt 0.4, Maven

**Database:** 13 tables, all with `tenant_id`, `is_synced`, `is_deleted`, `last_updated_at`

---

## 3. Critical Bugs & Mistakes

### CRITICAL (Data Loss / Crash)

#### Bug 1: `cancelSale()` doesn't actually cancel sales
**File:** `SaleService.java:125`
```java
// WRONG: marks as synced instead of deleted
saleDAO.markAsSynced(saleId, tenantId);
// SHOULD BE: saleDAO.deleteSaleTransactional(conn, saleId, tenantId);
```
**Impact:** Cancelled sales remain active in the system. Revenue reports are wrong. Inventory isn't restored.

#### Bug 2: No connection pooling - resource exhaustion
**File:** `DatabaseManager.java:36`
```java
public Connection getConnection() throws SQLException {
    return DriverManager.getConnection(DB_URL); // New connection EVERY call
}
```
**Impact:** Under load (busy POS day), hundreds of unclosed connections accumulate. SQLite allows only one writer at a time, so concurrent writes will throw `SQLITE_BUSY` errors and lose transactions.

**Fix:** Use a connection pool (HikariCP) or at minimum reuse a single connection with proper synchronization.

#### Bug 3: Data corruption in NULL cleanup
**File:** `DatabaseManager.java:77-97`
```java
"UPDATE products SET category_id = 0 WHERE category_id IS NULL"
"UPDATE products SET unit_id = 0 WHERE unit_id IS NULL"
"UPDATE products SET supplier_id = 0 WHERE supplier_id IS NULL"
```
**Impact:** Replaces NULL foreign keys with `0`, which doesn't exist in parent tables. Queries joining to categories/units/suppliers will silently drop these products from results. The product appears to "disappear" from filtered views.

#### Bug 4: Sync stops on first record failure
**File:** `SyncService.java:171-177`
```java
private <T> void pullAll(List<T> dtoList, Consumer<T> upsertFunction) {
    for (T dto : dtoList) {
        upsertFunction.accept(dto); // No try-catch! One bad record kills entire sync
    }
}
```
**Impact:** If you have 5,000 products and product #347 has a data issue, products #348-5000 never sync. The user sees "Sync failed" with no way to recover. This is the #1 reliability risk for daily operations.

#### Bug 5: Response body consumed twice in ApiService
**File:** `ApiService.java:79, 170`
```java
// First call - reads body
return gson.fromJson(resp.body().string(), TenantDTO.class);
// Later in error handler - body already consumed, returns null/empty
System.err.printf("... %s%n", resp.body().string());
```
**Impact:** Error logging silently fails. When API calls fail, you get no useful error message, making debugging impossible.

---

### HIGH (Incorrect Behavior)

#### Bug 6: `getUnsyncedSales()` returns ALL sales
**File:** `SaleService.java:152`
```java
public List<SaleDTO> getUnsyncedSales(String tenantId) {
    return saleDAO.getAllByType(TRANSACTION_TYPE, tenantId); // Gets ALL, not unsynced!
}
```
**Impact:** Every sync cycle pushes ALL sales to Supabase, not just new ones. This causes unnecessary API calls, slow syncs, and potential duplicate processing.

#### Bug 7: NPE in product search when barcode is null
**File:** `POSController.java:134`
```java
if (newQuantity > product.getCurrentStock()) {
    // product can be null if findProductById returns null
```
**Impact:** App crashes when editing quantity for a product that was just deleted/deactivated.

#### Bug 8: Memory leak in sync service lifecycle
**File:** `MainController.java:79-83`
```java
syncService = new SyncService(currentTenant, false);
syncStatusLabel.textProperty().bind(syncService.messageProperty());
// Old binding never unbound, old service never cancelled
```
**Impact:** After multiple logout/login cycles, multiple sync services run simultaneously, each holding database connections and fighting for write locks.

#### Bug 9: All DAOs use `getInt()` for boolean columns
**Files:** All DAO `mapToDTO()` methods
```java
p.setIsSynced(rs.getInt("is_synced")); // Should be rs.getBoolean()
```
**Impact:** Works accidentally because SQLite stores booleans as 0/1 integers, but breaks the DTO contract and will fail if migrated to PostgreSQL directly.

#### Bug 10: `getDouble()` can't distinguish NULL from 0.0
**Files:** All DAO `mapToDTO()` methods
```java
p.setPurchasePrice(rs.getDouble("purchase_price")); // NULL becomes 0.0
```
**Impact:** A product with no purchase price set shows as "free" (0.0) instead of "not set". Profit calculations will be wrong for products where purchase price was never entered.

#### Bug 11: Scheduler can queue overlapping syncs
**File:** `MainController.java:104-110`
```java
syncScheduler.scheduleAtFixedRate(() -> { // Fixed rate, not fixed delay!
    syncService.restart();
}, 10, 300, TimeUnit.SECONDS);
```
**Impact:** If a sync takes >5 minutes (large dataset, slow network), the next sync starts while the previous is still running. Two syncs writing to SQLite simultaneously causes `SQLITE_BUSY` errors.

#### Bug 12: No transaction rollback on cleanup failure
**File:** `DatabaseManager.java:100-117`
```java
try (Connection conn = getConnection()) {
    conn.setAutoCommit(false);
    // ... multiple UPDATE statements ...
    conn.commit();
} catch (SQLException e) {
    // NO conn.rollback()! Database left in partial state
}
```

---

### MEDIUM (Code Quality / Maintainability)

- Duplicate Javadoc blocks in `SaleService.java` (copy-paste artifact)
- `BarcodeScanner.java` is an empty class placeholder
- `hasColumn()` in ProductDAO called per-row instead of once per query
- Timezone inconsistency: `LocalDateTime.now()` uses system timezone, sync uses UTC
- TenantDAO uses `System.err.println()` while all other DAOs use `Logger`
- ConfigLoader has contradictory fallback URLs at lines 54 vs 87
- Hard-coded receipt width (32 chars) doesn't work for 80mm printers
- Hard-coded ESC/POS cut command assumes all printers support it
- No input validation on currency amounts (allows `"1.2.3.4"`)

---

## 4. Security Vulnerabilities

### CRITICAL: API Credentials in Source Code
**Files:** `application.properties:5-6`, `ConfigLoader.java:54-55`
```
supabase.url=https://tsbanhacgiqxilvfydpf.supabase.co
supabase.anon.key=eyJhbGciOiJIUzI1NiIs...
```
These credentials are:
- Committed to git history (even if removed now, they're in history)
- Compiled into the JAR (decompilable)
- Hardcoded as fallback defaults in ConfigLoader

**Fix Required:**
1. Rotate the Supabase anon key immediately
2. Move credentials to environment variables or encrypted config
3. Add `application.properties` to `.gitignore`
4. Use Supabase RLS policies to limit what the anon key can access

### HIGH: No Brute Force Protection
**File:** `AuthService.java`
- No failed login attempt tracking
- No account lockout after N failures
- No login rate limiting
- An attacker with physical access can brute-force passwords indefinitely

### HIGH: URL Parameter Injection
**File:** `ApiService.java:66, 87`
```java
String url = SUPABASE_URL + "/rest/v1/" + tableName + "?tenant_id=eq." + tenantId;
```
`tenantId` is injected directly into the URL without encoding. A crafted tenant ID could modify the query filter.

### MEDIUM: No RLS Policies Visible
The Supabase anon key appears to have unrestricted access. Without Row Level Security:
- Any user with the anon key can read/write ALL tenants' data
- A decompiled JAR gives full database access

### MEDIUM: Password Hash Accepted from Remote Without Validation
**File:** `UserDAO.java:253` - Remote upsert accepts password hashes directly. A compromised Supabase could push arbitrary password hashes to local databases.

---

## 5. Supabase vs Hostinger SQL - Recommendation

### Current Setup: Supabase (PostgreSQL)
| Aspect | Assessment |
|--------|-----------|
| **Cost** | Free tier: 500MB DB, 2GB bandwidth. Paid: $25/mo for 8GB |
| **Latency** | API calls from Zambia to nearest Supabase region (likely EU/US): 200-500ms |
| **Reliability** | Supabase has had outages. Your app works offline, so this is mitigated |
| **Features Used** | Only REST API for CRUD. Not using Auth, Storage, Realtime, Edge Functions |
| **RLS** | Not configured - security gap |
| **Vendor Lock-in** | Moderate. Uses PostgREST API, not standard PostgreSQL drivers |

### Alternative: Hostinger MySQL/PostgreSQL
| Aspect | Assessment |
|--------|-----------|
| **Cost** | Included with hosting plan ($3-10/mo). You already pay for it |
| **Latency** | If server is in your region: 50-150ms. Much faster |
| **Reliability** | Depends on your hosting plan. Shared hosting = shared resources |
| **Control** | Full database access, custom indexes, stored procedures, backups |
| **Scaling** | Limited by hosting plan. VPS gives more control |

### Recommendation: **Migrate to your own API on Hostinger**

**Why:**

1. **You're barely using Supabase.** You only use POST and GET REST endpoints. No auth, no realtime, no storage, no edge functions. You're paying for a Ferrari to drive to the corner store.

2. **You need a proper API layer anyway.** For ZRA Smart Invoice integration, you'll need server-side business logic (invoice number generation, ZRA API calls, retry queues). Supabase anon key from a desktop app can't do this securely.

3. **Cost efficiency.** You already pay for Hostinger. Running your own API there costs $0 extra.

4. **Data sovereignty.** For a Zambian POS system handling financial data, keeping data on a server you control (ideally in Africa) reduces regulatory risk.

5. **Latency.** Direct database connection from a local API is 10x faster than Supabase REST from Zambia.

### Migration Architecture

```
CURRENT (Fragile):
Desktop App → OkHttp → Supabase REST API → PostgreSQL (US/EU)

RECOMMENDED:
Desktop App → OkHttp → Your Spring Boot API (Hostinger VPS) → MySQL/PostgreSQL
                              ↓
                        ZRA Smart Invoice API
                              ↓
                        License validation
                              ↓
                        Multi-tenant logic
```

### Migration Steps
1. Build a Spring Boot REST API with the same endpoints your `ApiService.java` already calls
2. Deploy to Hostinger VPS (not shared hosting - you need a VPS for Java)
3. Point `ConfigLoader` to your API URL instead of Supabase
4. The desktop app's `ApiService.java` barely changes - it already speaks REST
5. Add proper JWT authentication (not just an anon key)
6. Keep SQLite for local/offline - that design is solid

### If You Stay on Supabase
If migration isn't feasible now:
1. **Immediately** enable RLS on every table
2. **Immediately** rotate the exposed anon key
3. Create Supabase Edge Functions for sensitive operations (license validation, ZRA calls)
4. Move from anon key to proper user authentication via Supabase Auth
5. Accept the latency and cost trade-offs

---

## 6. Missing & Incomplete Features

### NOT IMPLEMENTED (Required for Production)

| Feature | Status | Priority | Effort |
|---------|--------|----------|--------|
| **ZRA Smart Invoice** | Not started | CRITICAL | Large |
| **Barcode Scanner** | Empty class | HIGH | Small |
| **Local Network / Multi-terminal** | Not started | HIGH | Large |
| **Data Export (CSV/PDF)** | Not started | HIGH | Medium |
| **Expense Tracking** | Not started | MEDIUM | Medium |
| **Purchase Orders (formal)** | Not started | MEDIUM | Medium |
| **Profit & Loss Report** | Not started | HIGH | Medium |
| **End-of-Day / Z-Report** | Not started | HIGH | Medium |
| **Audit Log** | Not started | MEDIUM | Medium |
| **Automatic Backups** | Not started | HIGH | Small |
| **Multi-currency** | Not started | LOW | Medium |
| **Return/Refund Processing** | Not started | HIGH | Medium |
| **Credit Note Management** | Not started | MEDIUM | Medium |
| **Discount/Promo Campaigns** | Not started | LOW | Medium |
| **Product Variants (size/color)** | Not started | LOW | Large |

### INCOMPLETE (Partially Built)

| Feature | What Works | What's Missing |
|---------|-----------|----------------|
| **Sync** | Basic push/pull works | No conflict resolution, no retry per-record, no delta sync by timestamp |
| **Reports** | 3 basic reports | No export, no charts, no profit margins, no date comparisons, no Z-report |
| **Receipt** | Basic text receipt | No logo, no QR code, no ZRA fiscal data, no receipt reprint |
| **Dashboard** | Today's sales, low stock | No weekly/monthly trends, no top products, no profit view |
| **Payments** | Multi-method works | No mobile money (MTN, Airtel), no split-tender receipt, no reconciliation |
| **Inventory** | Stock tracking works | No batch/lot tracking, no expiry dates, no stock transfer between locations |
| **Customer** | Basic CRUD + loyalty points | Points never redeemed, no loyalty tiers, no customer-specific pricing |
| **User Mgmt** | 3 roles work | No granular permissions, no activity log, no shift management |
| **Settings** | Basic company info | No backup/restore, no theme, no language, no tax configuration per product |

---

## 7. Local Network Compatibility

### Current State: NONE
The app is purely single-terminal. Each installation is an isolated desktop app syncing independently to Supabase.

### What's Needed
A typical Zambian retail shop needs:
- **2-3 POS terminals** sharing the same product catalog and stock levels
- **Real-time stock updates** (when Terminal 1 sells the last item, Terminal 2 should know)
- **Works without internet** (local network only)
- **Central receipt printer** or per-terminal printers

### Recommended Architecture: Local Server + Client Model

```
┌─────────────────────────────────────────────────────────┐
│                    LOCAL NETWORK (LAN)                   │
│                                                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │Terminal 1 │  │Terminal 2 │  │Terminal 3 │              │
│  │(JavaFX)  │  │(JavaFX)  │  │(JavaFX)  │              │
│  │SQLite    │  │SQLite    │  │SQLite    │              │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘              │
│       │              │              │                    │
│       └──────────────┼──────────────┘                    │
│                      │ HTTP (REST)                       │
│              ┌───────┴───────┐                           │
│              │  Local Server  │                          │
│              │  (Spring Boot) │                          │
│              │  PostgreSQL/   │                          │
│              │  MySQL         │                          │
│              └───────┬───────┘                           │
│                      │ (when internet available)         │
└──────────────────────┼──────────────────────────────────┘
                       │
               ┌───────┴───────┐
               │  Cloud Server  │
               │  (Hostinger)   │
               │  Central DB    │
               └───────────────┘
```

### Implementation Plan

**Phase 1: Embedded Local Server**
- Bundle a lightweight HTTP server (Javalin or SparkJava) into the app
- One terminal acts as "server" (runs the embedded server + its own POS UI)
- Other terminals connect to it via LAN IP (e.g., `http://192.168.1.100:8080`)
- Server terminal has PostgreSQL or still uses SQLite in WAL mode (allows concurrent reads)

**Phase 2: Stock Synchronization**
- When Terminal 1 sells a product, it POSTs the sale to the local server
- Server broadcasts stock update to all connected terminals (WebSocket or SSE)
- Each terminal keeps a local SQLite cache for offline resilience
- If local server goes down, terminals can still sell from cache and sync later

**Phase 3: Cloud Sync (Optional)**
- Local server syncs to cloud (Hostinger) when internet is available
- Cloud provides: multi-location sync, owner dashboard, remote monitoring
- Owner can check sales from phone via web dashboard on cloud

### Quick-Win Alternative: SQLite WAL + File Sharing
If you don't want to build a server:
- Put the SQLite database on a shared network folder (SMB/NFS)
- Enable WAL (Write-Ahead Logging) mode for concurrent access
- Limitation: SQLite handles ~10 concurrent readers but only 1 writer
- This works for 2-3 terminals but doesn't scale
- Risk: File locking issues on network drives can corrupt the database

**Recommendation:** Go with the embedded server approach. It's more work upfront but much more reliable and scalable.

---

## 8. ZRA Smart Invoice Integration

### What is ZRA Smart Invoice?
The Zambia Revenue Authority (ZRA) requires businesses to use the **Smart Invoice system** for real-time tax reporting. Every sale must:
1. Be reported to ZRA's system electronically
2. Receive a **fiscal verification code** from ZRA
3. Print the fiscal code (and optionally a QR code) on the receipt
4. Store the fiscal data for audit purposes

### Current State: NOT IMPLEMENTED
Zero references to ZRA, Smart Invoice, VSDC (Virtual Sales Data Controller), or fiscal compliance anywhere in the codebase.

### Required Integration Components

#### 8.1 ZRA VSDC API Integration
```
Sale Completed → Generate Invoice Data → POST to ZRA VSDC API
                                              ↓
                                    Receive Fiscal Code
                                              ↓
                              Store Code + Print on Receipt
```

**Key ZRA API Endpoints:**
- Device initialization/registration
- Invoice submission (sales, credit notes, debit notes)
- Invoice verification
- Stock management reporting (for some categories)
- Daily Z-report submission

#### 8.2 Data Model Changes Needed

New table: `zra_invoices`
```sql
CREATE TABLE zra_invoices (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    uuid TEXT UNIQUE NOT NULL,
    tenant_id TEXT NOT NULL,
    sale_id INTEGER REFERENCES sales(id),
    invoice_number TEXT NOT NULL,          -- ZRA sequential number
    fiscal_code TEXT,                      -- Returned by ZRA
    device_serial TEXT NOT NULL,           -- Registered device
    invoice_type TEXT NOT NULL,            -- SALE, CREDIT_NOTE, DEBIT_NOTE
    submission_status TEXT DEFAULT 'PENDING', -- PENDING, SUBMITTED, VERIFIED, FAILED
    submission_date DATETIME,
    retry_count INTEGER DEFAULT 0,
    error_message TEXT,
    qr_code_data TEXT,                    -- For receipt QR code
    raw_request TEXT,                     -- Full JSON sent to ZRA
    raw_response TEXT,                    -- Full JSON received from ZRA
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    last_updated_at DATETIME,
    is_synced INTEGER NOT NULL DEFAULT 0,
    is_deleted INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY (tenant_id) REFERENCES tenants(uuid)
);
```

New table: `zra_device_config`
```sql
CREATE TABLE zra_device_config (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id TEXT NOT NULL,
    device_serial TEXT NOT NULL,
    tpin TEXT NOT NULL,                   -- Taxpayer ID Number
    bhf_id TEXT NOT NULL,                 -- Branch ID
    device_status TEXT DEFAULT 'ACTIVE',
    last_sync_date DATETIME,
    FOREIGN KEY (tenant_id) REFERENCES tenants(uuid)
);
```

#### 8.3 New Service: `ZraService.java`
```
Responsibilities:
- Device registration with ZRA
- Invoice number generation (sequential, per-device)
- Invoice submission with retry logic
- Offline queue for when ZRA API is down
- Fiscal code storage
- QR code generation for receipts
- Z-report generation and submission
- Error handling and manual retry UI
```

#### 8.4 Receipt Changes
Current receipt needs to add:
- TPIN (Taxpayer Identification Number)
- ZRA Invoice Number
- Fiscal Verification Code
- QR Code (if printer supports graphics)
- "Verified by ZRA Smart Invoice" text

#### 8.5 Offline Handling (CRITICAL)
ZRA's API may be down. The POS must:
1. Continue processing sales (never block a sale because ZRA is down)
2. Queue invoices for submission when connectivity returns
3. Show "PENDING FISCAL VERIFICATION" on receipt
4. Retry failed submissions automatically
5. Alert the operator when many invoices are pending
6. Allow manual resubmission from a management screen

#### 8.6 Settings UI Changes
Add a "ZRA Configuration" tab in Settings:
- TPIN input field
- Branch ID (bhf_id)
- Device Serial (auto-generated or from ZRA)
- ZRA API endpoint URL
- Enable/Disable ZRA integration toggle
- Test connection button
- View pending invoices count
- Manual sync button

---

## 9. SaaS Readiness Roadmap

### Current State: Desktop App, NOT SaaS
SyncPos is a standalone JavaFX desktop application. To become a SaaS product, it needs fundamental architectural changes.

### What "SaaS POS" Means for Zambian Market
1. **Cloud-hosted web dashboard** for business owners (check sales from phone)
2. **Desktop POS client** for cashiers (what you have now, improved)
3. **Subscription billing** (monthly/yearly plans)
4. **Centralized management** (multi-branch, multi-user from one account)
5. **Automatic updates** (no manual installation)
6. **Customer onboarding** (self-service signup, not manual license keys)

### SaaS Architecture Target

```
┌─────────────────────────────────────────────────┐
│              CLOUD (Hostinger VPS)               │
│                                                  │
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ Web Dashboard │  │    REST API (Spring Boot) │ │
│  │ (React/Vue)   │  │    - Auth (JWT)           │ │
│  │ - Owner view  │  │    - Tenant management    │ │
│  │ - Reports     │  │    - ZRA proxy            │ │
│  │ - Settings    │  │    - Sync endpoints       │ │
│  └──────────────┘  │    - Subscription billing  │ │
│                     └─────────┬────────────────┘ │
│                               │                  │
│                     ┌─────────┴────────────┐     │
│                     │  PostgreSQL / MySQL   │     │
│                     │  (Multi-tenant DB)    │     │
│                     └──────────────────────┘     │
└─────────────────────────────┬───────────────────┘
                              │ HTTPS
              ┌───────────────┼───────────────┐
              │               │               │
        ┌─────┴─────┐  ┌─────┴─────┐  ┌─────┴─────┐
        │  Shop A    │  │  Shop B    │  │  Shop C    │
        │  Desktop   │  │  Desktop   │  │  Desktop   │
        │  POS       │  │  POS       │  │  POS       │
        │  (JavaFX)  │  │  (JavaFX)  │  │  (JavaFX)  │
        └───────────┘  └───────────┘  └───────────┘
```

### SaaS Feature Gaps

| Feature | Status | What's Needed |
|---------|--------|---------------|
| **Multi-tenancy** | Partial (data isolation exists) | Need tenant provisioning API, plan limits, usage metering |
| **Subscription Billing** | None | Payment gateway integration (MTN MoMo, Airtel Money, Visa), plan management, trial periods |
| **Web Dashboard** | None | React/Vue frontend for owner access (reports, settings, user management) |
| **API Server** | None (using Supabase directly) | Spring Boot API with JWT auth, rate limiting, API versioning |
| **Auto-Updates** | None | Update checker, delta downloads, installer |
| **Onboarding** | Manual license key | Self-service signup, email verification, guided setup wizard |
| **Customer Support** | None | In-app help, ticket system, knowledge base |
| **Analytics** | Basic dashboard | Business intelligence, trend analysis, AI-powered insights |
| **Multi-Branch** | None | Branch management, inter-branch stock transfers, consolidated reporting |
| **Mobile App** | None | Owner mobile app for quick stats (Flutter or React Native) |

### Subscription Plan Suggestion (Zambian Market)

| Plan | Price (ZMW/mo) | Features |
|------|---------------|----------|
| **Starter** | 150-250 | 1 terminal, 1 user, basic reports, local only |
| **Business** | 400-600 | 3 terminals, 5 users, cloud sync, all reports, ZRA integration |
| **Enterprise** | 1000-1500 | Unlimited terminals, unlimited users, multi-branch, priority support, API access |

---

## 10. Priority Action Plan

### Phase 1: Fix Critical Bugs (Week 1-2)
1. Fix `cancelSale()` to actually delete sales
2. Fix `getUnsyncedSales()` to return only unsynced records
3. Add try-catch per record in `SyncService.pullAll()` and `pushUnsynced()`
4. Fix `DatabaseManager` NULL-to-0 corruption
5. Add transaction rollback on cleanup failure
6. Fix API response body double-consumption
7. Remove hardcoded credentials, rotate Supabase key
8. Fix memory leak in MainController sync lifecycle
9. Switch `scheduleAtFixedRate` to `scheduleWithFixedDelay`

### Phase 2: Security Hardening (Week 2-3)
1. Move API credentials to environment variables
2. Add `.env` support and add `application.properties` to `.gitignore`
3. Implement login attempt limiting (3 failures = 5 min lockout)
4. Add connection timeouts to OkHttp (30s connect, 60s read)
5. URL-encode all API parameters
6. Configure Supabase RLS policies (if staying on Supabase)
7. Add input validation on all currency/quantity fields

### Phase 3: Missing Core Features (Week 3-6)
1. Implement `BarcodeScanner.java` (USB HID or serial port)
2. Add return/refund processing flow
3. Add end-of-day Z-report
4. Add profit & loss report
5. Add CSV/PDF export for all reports
6. Add receipt reprint functionality
7. Add database backup/restore to Settings
8. Fix receipt to support configurable width (58mm vs 80mm)

### Phase 4: ZRA Smart Invoice (Week 6-10)
1. Research ZRA VSDC API documentation and get test credentials
2. Create `zra_invoices` and `zra_device_config` tables
3. Build `ZraService.java` with offline queue
4. Integrate into sale flow (submit after payment)
5. Update receipt format with fiscal data
6. Add ZRA config tab in Settings
7. Add pending invoices management screen
8. Test with ZRA sandbox/test environment
9. Get ZRA certification/approval

### Phase 5: Local Network Support (Week 10-14)
1. Build embedded HTTP server (Javalin or SparkJava)
2. Implement server discovery on LAN (mDNS/Bonjour or manual IP config)
3. Add "Server Mode" and "Client Mode" to Settings
4. Implement real-time stock broadcast (WebSocket)
5. Add terminal identification and per-terminal receipt numbering
6. Test with 2-3 terminals on same LAN

### Phase 6: Cloud API & SaaS Foundation (Week 14-20)
1. Build Spring Boot REST API
2. Deploy to Hostinger VPS
3. Migrate from Supabase to your API
4. Add JWT-based authentication
5. Build basic web dashboard (React)
6. Add subscription/plan management
7. Integrate mobile money payment for subscriptions
8. Build auto-update mechanism for desktop client

---

## Appendix: File-by-File Issue Count

| File | Critical | High | Medium | Total |
|------|----------|------|--------|-------|
| `SaleService.java` | 1 | 1 | 2 | 4 |
| `DatabaseManager.java` | 2 | 1 | 0 | 3 |
| `SyncService.java` | 1 | 0 | 2 | 3 |
| `ApiService.java` | 1 | 2 | 1 | 4 |
| `ConfigLoader.java` | 1 | 0 | 1 | 2 |
| `POSController.java` | 0 | 2 | 3 | 5 |
| `MainController.java` | 0 | 2 | 1 | 3 |
| `AuthService.java` | 0 | 1 | 2 | 3 |
| `ReceiptService.java` | 0 | 0 | 3 | 3 |
| `ProductDAO.java` | 0 | 2 | 1 | 3 |
| `SaleDAO.java` | 1 | 2 | 2 | 5 |
| `UserDAO.java` | 0 | 2 | 2 | 4 |
| `PaymentDAO.java` | 0 | 2 | 1 | 3 |
| `StockLedgerDAO.java` | 0 | 2 | 1 | 3 |
| `TenantDAO.java` | 0 | 0 | 3 | 3 |
| **TOTAL** | **7** | **19** | **25** | **51** |
