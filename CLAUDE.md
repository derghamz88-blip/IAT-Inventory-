# CLAUDE.md — IAT-Inventory- (تطبيق الجرد / Chicken Inventory)

> **Read first:** the private repo `derghamz88-blip/iat-hub` (CLAUDE.md there) is the entry point and full map of all IAT apps; then come back here.

Single large `index.html` (~780 KB), GitHub Pages: derghamz88-blip.github.io/IAT-Inventory-/. Firebase backend, data behind sign-in (details in private repo iat-hub). Live on merge. Not IAT Orders.

## What it does
Tabs: inventory count, receivables (supplier receipts), orders, frozen, returns, waste. Exports Excel/JSON (Menu export JSON; ☁️ cloud backup to OneDrive).

## Rules that matter
- Al Ghurair basket receipt = view `barir` in Receivables (`brr*` functions). Net = Gross − n × (basket kg `BRR.bw` + k × one-bag kg `BRR.kw`), each row picks 1/2/3 bags (`row.k`); old receipts without `bw` keep the old tare/tare2 calc. Totals recalc live on input. Receipt data: `r.basket.decl[{key,kg}]`, rows `[{key,n,gross,net}]`, key `sz:900` = whole chicken size, `p:Name` = cut.
- Frozen goods are counted in CTN/PCS, kg calculated (count × carton weight `r.frozenW`, editable), Odoo gets KG. Names in `FROZEN_PRODUCTS` = Odoo names. OPTIBIND (Odoo product 85, kg, tender additive) is in the list in KG (`noChicken`: sent to Odoo, left out of the frozen chicken KG total); `ensureOptibind()` adds/renames it in old saved lists.
- Same-day customer returns are added to the count qty sent to Odoo (`r.withReturns`). Credit notes for returns are future work.
- Odoo upload: ⬆️ Odoo button -> Odoo- phone page `#inventory`; the app publishes the count for the phone page.
- LESSON: a past PR broke `saveRec` (records saved without products). After touching saveRec always run a save test for inventory / returns / waste / frozen.
- Cloud save merges, never overwrites (owner 12-26): `_fbSaveNow` runs in a Firestore transaction, reads the cloud copy and merges the record lists by `id` (record this device did not change = cloud copy; changed here = ours, stamped `_u`; same record on two devices = later save wins). A delete (`delRec`) is remembered in `DEL` (also `chk-del-v1`) so an old copy cannot bring it back. Config (products, mappings, frozen list, settings) is only written when this device changed it. The page still loads the cloud copy once at sign-in; a device open on the old version keeps overwriting until it is reloaded. A failed cloud save shows a red bar (`#save-fail-banner`, retries every 20 s, Retry now button; a save with no answer in 25 s counts as failed) and the browser warns before closing the page while a save is pending (`_cloudDirty`).
- Nothing saved here may vanish (owner 1-2, an Al Ghurair receipt showed "saved" and was gone after reopening): a record the cloud does not have yet is kept on the device in `chk-pend-v1` (`_pendUpdate`, in `save()`) until the cloud save is confirmed ("☁️ Saved to the cloud"). At sign-in `_recoverLocal` puts it back by itself; older leftovers (in the local copy, not in the cloud, not deleted, made in the last 7 days) and records typed in a view-only account are listed and asked first (Cancel = `chk-pend-skip-v1`, never asked again). A view-only account shows a red NOT SAVED bar when something is saved; a failed cloud read at opening shows a red bar with Reload. Saves run one at a time and never replace what was typed while a save was on its way (`sentL`, `_late`; `merged` must stay a copy). Save delay 0.4 s, at once when the page is hidden.
- Fast opening (owner 1-2): the Excel / PDF / image libraries are NOT in `<head>` any more (the unused Microsoft one is gone). `needLib(s)` loads them from cdnjs in the background 4 s after the page loads, or at once when needed: a block at the end of the file wraps every function that uses `XLSX` / `html2canvas` / `jspdf` (list `M`). A NEW function that uses one of them must be added to `M`. Cloud boot reads main, orders and settings together, and the `config/admin` write is not waited for.
- Headless test: remove `#fb-login-screen`, set `S.tab="receivables"` before `brrStart()`; serve xlsx 0.18.5 from npm (CDN blocked here).

## Rules (قواعد ثابتة)
- Before any change read `IAT_APPS_MAP.md` (OneDrive `IAT_backup\`) and open the latest real file; never rely on an old chat or memory. After a change, update its change log (سجل التعديلات) and tell Dergham where the new file goes.
- Never move or rename files in the map section 3 "الملفات اللي الشغل معتمد عليها" (production.xlsm, print stickers.xlsx, iat_learn.json, iat_learn_drop.json, names_book.json, products_book.json, signal files, IAT_archive/, IAT_tender_days/, Desktop date/print folders).
- Never commit, print or show `odoo_key.txt` or any key, password, PIN, token, `config.json`, WhatsApp link folder. Settings, state, books and logs stay out of git.
- Odoo: show Dergham any change before doing it. The Odoo MCP connector is read-only.
- Dubai time (UTC+4). Next Day orders/quotations arriving after ~10:00 Dubai belong to the NEXT production day; Tender goes to a later day too. Only Fresh can be same-day.
- Breast stays kg (never turn "kg breast" into trays/Breast 500).
- Cancelling in the quotations app (wa_app) removes it from quotations ONLY, never from IAT Orders. Cancels from WhatsApp X / reply / deleted message still sync.
- WhatsApp message formats (orders, date message, alerts, replies like "S05340 HABIB") must not change: bots and parsers depend on them.
- Driver names have one source: production.xlsm sheet DAta O4:O14.
- Reply to Dergham in Levantine Arabic; code and files in English.

## Workflow
Change = branch + pull request. Dergham approves the merge. Never push to main. PR body starts with the attribution lines required by the project.

## Keep this file current
Any PR that changes how this app works, a rule, a file location or a definition must update this file in the same PR, and add a one-line dated entry to "Recent changes" below. Keep it short: no keys, passwords, PINs or tokens, and no details that are already clear from the code.

A GitHub check (`CLAUDE.md check`, `.github/workflows/docs-check.yml`) fails a PR that changes code without also changing this file; docs-only PRs pass, and the label `no-docs-needed` skips it for a tiny fix.

After a merge, a GitHub Action (`.github/workflows/log-merged-pr.yml`) adds one `(auto-logged)` line (date, PR number, title) to "Recent changes" by itself when the PR did not touch this file; label `no-auto-log` skips it. It never replaces updating this file by hand when behaviour, a rule or a file location changes. Keep the list at most 25 lines (the Action trims older ones).

## Recent changes
- 2027-01-02: A saved receipt/count that did not reach the cloud is kept on the device and put back at the next opening; view-only accounts are told NOT SAVED; a record saved while another save was running is no longer lost; receipts always start with today's date (device clock) and need a date.
- 2027-01-02: Faster opening: export libraries load after the page (or when first used), cloud reads run together, unused Microsoft library removed.
- 2026-12-27: Failed cloud save shows a red "NOT saved" bar with auto-retry; leaving the page while a save is pending asks first.
- 2026-12-26: Cloud save is now a merge (transaction, per-record by id, deletes remembered): a phone left open no longer wipes a count saved on the laptop.
- 2026-12-23: Frozen list gets OPTIBIND (kg, matches Odoo name) so it is counted and uploaded with the rest; not added to the chicken KG totals.
- 2026-12-20: Added the auto-log Action (`log-merged-pr.yml`): after each merged PR it adds a line to this list.
- 2026-12-20: Added the CLAUDE.md check (GitHub Action) that fails PRs changing code without CLAUDE.md.
- 2026-12-20: Cleaned the text (stray escape marks, spacing); added "Keep this file current" and this log.
- 2026-12-20: Added the "Read first" pointer to the private iat-hub repo (map of all apps).
- 2026-12-20: Internal details (paths, backend names, PIN scheme) moved to the private iat-hub; this file keeps only generic text.
