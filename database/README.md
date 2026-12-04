# Database Schema & EER Audit Fix Notes

## Problems Identified

1. **Framework Tables Have No Foreign Keys (Why `cache`, `jobs`, etc. Float)**
   - In Laravel's default migrations, the **8 framework plumbing tables** (`cache`, `cache_locks`, `failed_jobs`, `job_batches`, `jobs`, `migrations`, `password_reset_tokens`, `sessions`) define **0 foreign key constraints** (`sessions.user_id` is an index only, not an FK).
   - Because they have no foreign keys, they will always appear unconnected in a complete-database EER diagram. Adding artificial FKs to these tables would break Laravel framework behavior, which is why `Main Business EER` must exclude them.

2. **Defects in `database/gym_supplement_inventory_defense.mwb`**
   - `Main Business EER` previously contained **6 tables** (`gym_settings` was included alongside the 5 business entities), violating the 5-entity Business EER requirement (`users`, `suppliers`, `categories`, `products`, `inventory_transactions`).
   - `Complete Database EER` was missing `admin_authorization_codes` and its 2 foreign keys (`created_by`, `used_by` → `users.id`) added in `2026_12_02_000001_create_admin_authorization_codes_table.php`.
   - `inventory_transactions_product_id_foreign` lacked a backing `<link key="index">` reference.
   - `db.mysql.Table` and `workbench.physical.Diagram` carried mismatched `struct-checksum="0x9934c694"` values from prior manual XML edits.

3. **Stale `.mwb` and `.sql` Snapshots**
   - `gym_supplement_inventory_eer.mwb` and `gym_supplement_inventory_defense_working.mwb` are identical Nov 23 snapshots (13 tables, 4 FKs) predating `categories`, `gym_settings.updated_by`, and `admin_authorization_codes`.
   - Existing `.sql` backups in `database/backups/` and `backups/` were from Nov 24–28.

4. **Missing Explicit Storage Engine in `config/database.php`**
   - `mysql.engine` and `mariadb.engine` defaulted to `null`. On MySQL installations whose `default_storage_engine` is `MyISAM`, `FOREIGN KEY` constraints are silently discarded, causing all reverse-engineered tables in MySQL Workbench to appear disconnected.

5. **Schema-to-Spec Note (`transaction_type`, Preserved Intentionally)**
   - Verified in MySQL 8.4 (`SHOW CREATE TABLE inventory_transactions`): `transaction_type` is `enum('stock_in','stock_out')`. Stock adjustments are handled by `App\Services\InventoryService::adjustStock()` using `stock_in`/`stock_out` with `[Adjustment: ...]` recorded in `remarks`. Left unchanged to avoid breaking existing reporting queries and tests.

---

## Fixes Applied

1. **Pinned `InnoDB` in [`config/database.php`](../config/database.php)**
   - Set `'engine' => 'InnoDB'` for both `mysql` and `mariadb` connections.

2. **Rebuilt [`database/gym_supplement_inventory_defense.mwb`](gym_supplement_inventory_defense.mwb)**
   - Generated directly from the verified MySQL 8.4 migrated schema (`15` `InnoDB` tables, `8` foreign keys, proper backing indexes, and valid GRT struct checksums):
     - **`Main Business EER`** (default open tab): strictly **5 entities** (`categories`, `products`, `inventory_transactions`, `users`, `suppliers`) and **5 Crow's Foot connections**, arranged left-to-right with zero overlapping lines.
     - **`Complete Database EER`**: all **15 tables** and **8 connections**, separated into connected app tables (`categories`, `products`, `inventory_transactions`, `users`, `suppliers`, `gym_settings`, `admin_authorization_codes`) at the top and the 8 FK-less Laravel framework tables cleanly grouped below.

3. **Saved Current MySQL 8.4 DDL Schema**
   - Exported [`database/backups/gym_supplement_inventory_schema_20261204.sql`](backups/gym_supplement_inventory_schema_20261204.sql) via `mysqldump --no-data` from MySQL 8.4 after running all 22 migrations cleanly.

---

## Verified Schema Summary (MySQL 8.4)

| Child Table | Column | Referenced Table | On Delete |
| :--- | :--- | :--- | :--- |
| `products` | `category_id` | `categories(id)` | `RESTRICT` |
| `products` | `supplier_id` | `suppliers(id)` | `SET NULL` |
| `inventory_transactions` | `product_id` | `products(id)` | `RESTRICT` |
| `inventory_transactions` | `user_id` | `users(id)` | `SET NULL` |
| `inventory_transactions` | `supplier_id` | `suppliers(id)` | `SET NULL` |
| `gym_settings` | `updated_by` | `users(id)` | `SET NULL` |
| `admin_authorization_codes` | `created_by` | `users(id)` | `CASCADE` |
| `admin_authorization_codes` | `used_by` | `users(id)` | `SET NULL` |

## Viewing in MySQL Workbench

- **Recommended:** Open `database/gym_supplement_inventory_defense.mwb` directly in MySQL Workbench (`Model → Relationship Notation → Crow's Foot (IE)`).
- **If reverse-engineering a live database:** Ensure `SHOW TABLE STATUS FROM gym_supplement_inventory` shows `Engine = InnoDB` on all 15 tables, check **Place imported objects on a diagram**, and keep only the 5 core entities on your Business EER diagram.
