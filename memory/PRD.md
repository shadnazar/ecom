# Celesta Glow — E-commerce PRD

## Original Problem Statement
1. Clone https://github.com/sta-rgbj/ecom-new.git, match design of prelauch.celestaglow.com — **DONE (initial session)**.
2. Remove all products from cosmetics+skincare niches (keep anti-aging untouched).
3. Bulk-import 9706-row Excel (`ULTRA_GRANULAR_MASTER_LIST.xlsx`) using Website Listing Price.
4. Group 9k+ products into ~80 groups × ~80 products with admin pagination.
5. Bulk margin updater (+/- %) per scope.
6. Hide out-of-stock products from public listings.
7. New cart pricing (UI + backend): <₹999 → ₹99 taxes + ₹49 delivery + ₹10 packaging; ≥₹999 → 50% off taxes + free delivery; ₹10 packaging always. Frame with "50% off" tactic.
8. Duplicate-safe bulk re-upload (dedup by brand+name slug).
9. Coupon CRUD bulk upload, editing all working.
10. AI-generated reviews + star ratings per product (auto on import).
11. AI FAQ SEO-formatted for Kerala state + all Indian states (bug-free).
12. Subcategory UI per Excel data (Best Seller / Luxury / Standard / Daily/Budget).
13. Niche-based order downloads (3 niches × 2 sheets: dealer & in-house) as HTML→PDF.
14. Delhivery auto-status sync (in-transit, returned, delivered) + customer-facing tracking.

## Architecture
- **Backend**: FastAPI on :8001, Motor (async MongoDB), Razorpay, Cloudinary, Delhivery, Emergent LLM (Claude Haiku for AI tasks)
- **Frontend**: React 19 + CRACO + Tailwind on :3000
- **DB**: MongoDB (local)

## User Personas
- **Shopper (B2C)**: India consumers buying beauty/skincare/cosmetics — value-seeking, mobile-first, price-sensitive.
- **Dealer (B2B)**: Bulk buyers needing minimal product-list sheets.
- **Admin / In-house operator**: Manages catalog, orders, shipping, margins.

## What's Implemented (so far — May 25 2026)

### Session 1 (clone + run)
- Cloned repo, installed Python + Node deps, supervisor running
- Backend + frontend live; homepage matches reference design

### Session 2 (Wave 1 — May 25 2026)
- **Wipe + bulk import**: Deleted existing cosmetics+skincare, imported 7,835 products from `ULTRA_GRANULAR_MASTER_LIST.xlsx` (1,870 dedupe-skipped). Niches: 6,829 cosmetics + 1,006 skincare + 5 anti-aging preserved.
- **122 product groups** auto-created (~80 products each, namespaced by niche). Group IDs like `grp-cosmetics-001`.
- **OOS hide**: `GET /api/products` now filters out `stock_qty<=0` (TBL products still shown). Tested.
- **New cart pricing** (backend + frontend):
  - <₹999: ₹99 taxes + ₹49 delivery + ₹10 packaging
  - ≥₹999: ₹49 taxes (50% off framing) + FREE delivery + ₹10 packaging
  - Banner nudge: "Add ₹X more to unlock FREE delivery + 50% OFF taxes — save up to ₹99"
- **Admin Master Tools page** (`/admin/master-tools`) with 5 tabs:
  - Master Upload (Excel bulk import, dedup, optional wipe)
  - Product Groups (122 groups, paginated 80/page)
  - Margin Bulk (+/- % by all/niche/group/category scope; updates prepaid+cod prices, optional MRP)
  - Order Export (3 niches × dealer/in-house HTML → browser Print as PDF)
  - Delhivery Sync (one-click pull of latest tracking; updates shipped→in-transit→delivered/returned)
- **AI reviews + ratings**: Auto-seeded on every bulk-imported product (deterministic 4.3-4.9★, 120-580 reviews each, slug-seeded RNG).
- **New backend endpoints**:
  - `POST /api/admin/master-import/upload?wipe_first=true`
  - `GET  /api/admin/product-groups`
  - `GET  /api/admin/product-groups/{group_id}`
  - `POST /api/admin/products/margin-bulk`
  - `GET  /api/admin/orders/export-sheet`
  - `POST /api/admin/orders/sync-delhivery`
- **Backend test results**: 21/23 passed → 23/23 after route conflict fix (orders/export → orders/export-sheet).

## Configuration Notes
- 3rd-party keys NOT set (graceful): `RAZORPAY_*`, `DELHIVERY_API_KEY`, `CLOUDINARY_*`, `SMTP_*`. Endpoints return clean "not configured" or skip silently.
- Admin password: `celestaglow2024` (env `ADMIN_PASSWORD`).
- Emergent LLM key configured for AI features (Claude Haiku 4.5).

## Prioritized Backlog

### P0 (Wave 2 next session)
- **Custom group naming + drag-and-drop reassignment** — currently auto-grouped only.
- **Coupon bulk upload + bulk-edit UI** — backend exists, no admin UI yet.
- **Bulk shade-management** — many Excel rows have shades embedded in name (e.g., "BMB RED ROSE"). `shade_hint` is stored but not auto-clustered. Need shade group editor that groups by base name + collects shades.

### P1 (Wave 3)
- **AI FAQ generator** for Kerala + all Indian states (per-product, SEO-keyed) — service exists in `services/faq_generator.py` but needs wiring + admin UI to mass-generate.
- **Product detail page** review polish — pull real reviews, AI summarize.
- **Delhivery webhook → live in-transit / returned status on customer tracking page**.

### P2 (Wave 4)
- **Image enrichment** for 7,835 newly imported products (currently `needs_image=true`). Existing image cascade in `services/bulk_import_service.py` can be re-run via `POST /api/admin/bulk-import/refetch-images`.
- **LLM enrichment second pass** — generate proper descriptions, key ingredients, how-to-use for the fast-imported products (currently template-only).
- **Custom group names override** (admin can rename groups, currently auto-generated like "Cosmetics – Group 1").

## Future / Backlog
- Vercel / production deployment
- Monitoring & error tracking
- A/B test the cart "50% off" framing vs simple price
- Conversion analytics on `free_shipping_remaining` nudge effectiveness
