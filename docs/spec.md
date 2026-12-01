# Rohlik replenishment skill — specification v1.19

Source of truth for the engine and the agent's contract. For the agent's working instructions and tagging examples, see [SKILL.md](../skills/rohlik-replenish/SKILL.md) and [tagging.md](../skills/rohlik-replenish/reference/tagging.md) (§10). The §15 dataset and reference script contain real purchase history and stay outside the repository.

**Conventions.**
- MUST / MUST NOT / SHOULD are used as in RFC 2119.
- *Engine* = the deterministic Python program.
- *Agent* = the LLM following `SKILL.md`.
- Dates are local calendar dates in Europe/Prague.

## 1. Purpose and scope

1.1 On demand, fill the user's Rohlik cart autonomously, without asking what to buy. Buy perishables one delivery at a time. For goods that keep, add the usual batch when due (`always`), or top up on a qualifying sale and suggest waiting when running low without one (`on_sale`). The tag's policy picks the products (§6.10–§6.14). Checkout approves the final quantities: learn from every placed order regardless of who filled the cart. The user corrects amounts in the cart, confirms or corrects the first run's mode guesses, and can stop proposals by removing an added tag twice.

1.2 Only the user reviews and checks out in Rohlik's e-shop (app or website). The skill never completes an order.

1.3 Explicit user instructions take precedence. One-offs ("I'm out of X", "skip Y this time", "add Z") are outside the engine: the agent carries them out separately, typically by editing the cart after a run. Those edits are the user's (§6.15).

1.4 Out of scope: checkout, payment, placing orders, timeslot reservation or any checkout setting; cancelling or modifying placed orders (including adding the cart to one, "doobjednávka", §6.6); per-run overrides, never-bought products, multi-buy offers, seasonality, vacations, party orders, an irregular-buyer guard or order-share threshold, price-spike or quality flags, suggest-only ("manual") tags, substitution guards beyond tags, meal planning and scheduled runs.

## 2. Glossary

| Term | Definition |
| --- | --- |
| SKU | Integer Rohlik product ID; JSON map keys are strings. |
| Product tag (or tag) | An interchangeable household need, e.g. "milk 1.5%", modelled as a unit even when it has just one SKU. Immutable `tag_id`, display name, policy and base unit (§5.3). |
| Storage tag | Per-SKU storage class from the fixed seeds of §11. Its editable `stockup_eligible` flag means the product keeps long enough to stock up. |
| Long-life / short-life | Long-life iff **every** SKU in the product tag is stock-up eligible; otherwise short-life. A SKU stored unlike the rest of its tag is a sign of a wrong merge. |
| Stock-up mode | Long-life buying rule: `always` or `on_sale` (§6.14); short-life tags have no active mode. |
| Tag classes; ignored SKU | Each non-ignored product is assigned one product and one storage tag. Add a class only when a rule uses it. Ignore non-products (catalogues, deposits, gifts); never model them. |
| Policy; preferred product | A tag's allocation preset (§6.13). A `solo` tag has one designated preferred SKU (§5.3). |
| Variety tag; type | A shared consumption slot; its SKUs are its types. `variety` and `assorted` both spread a tag's total. |
| Base unit; size | `kg`, `l`, `pcs`, or `m` for products priced per metre. Size = base units per sale unit, possibly unknown (§6.2). |
| Event; window; n | One tag in one placed order (§6.3); its lookback at evaluation (§6.0); count of positive delivered events in that window. |
| C, T, H | Delivery cadence (§6.4), planned delivery date (§6.5), coverage horizon (§6.10). |
| Cycle; origin; choice event | Runs between placements (§6.6). Origin (agent-only or user-initiated) governs resets, not rates/levels. Choice events measure the user's `variety` mix (§6.7). |
| Usual batch; MAX | Average and largest positive window purchase of a long-life tag, respectively (§6.10). |
| Qualifying sale; waiting | Marked discount deep enough for a top-up; the hold after a top-up order closes (§6.14). |
| Run state | `dry`; `writing` (persisted by the write-ahead commit, before the first cart write); `done`; or `failed` (failed before its write-ahead commit, kept for audit only). **Non-dry** means `writing` or `done`. §5.4 defines the transaction boundaries. |
| One-time notice | For a managed tag dropping out (§6.11) or a type ageing out of a `variety` mix (§6.13) on date d **after** setup day. Every run starting on/after d (dry included) shows it through the first such non-dry run to finish normally (`done` with `finished_at`; not a recovered crash), inclusive. A repurchase and later drop-out create a new notice. Derive it; store nothing. |
| Reminder | Same principle, through the **third** normally finished non-dry run started **after the triggering moment**: placement of the second-removal order for a pause/dropped type (latest drop when all types dropped), or start of the first overdue day. Earlier runs that day do not count. Suppress moments on/before setup day, except `solo` fallback: its moment is the first run's start in the streak (§6.13); include that run, counting only runs that bought without the preferred SKU or were `unavailable` for want of it. `status` always lists reminders. |
| Reason code | Why a plan row exists (§6.11). |
| Miss, paused | A **miss** is a line the agent added that the user removed before the order was placed; two misses **pause** the tag (§6.12). |
| Locked | A tag with an edit detected in the current cycle: a change to a line the agent owned, or a change, just before writing, to any line of a tag the run was about to write (§6.15). |

## 3. Architecture

3.1 Components: `SKILL.md` and `reference/tagging.md` (§10); a modular Python engine beside `replenish.py`. The PEP 723 entry script bounds `mcp` (official Python SDK), `keyring` and `platformdirs`; SQLite uses stdlib `sqlite3`. `requires-python` starts at 3.11 and is capped at the newest tested Python so uv provisions a managed interpreter on newer systems. Commit the `uv lock --script` lockfile. Run `uv run replenish.py <command>` without a build or `pyproject.toml`.

`platformdirs.user_data_dir("rohlik-replenish", appauthor=False)` holds `auth.json` (public registration: client ID, redirect URI, port, auth method; public server metadata including token endpoint; refresh-token-issued flag and last account ID; never secrets), `lock` (§5.1), optional `config.toml` (§11), and one directory per `get_user_info().id`. Open its `replenish.db` only after identifying the account. Its `setup-report.md` holds the full first-run report, overwritten if setup runs again.

3.2 The engine owns all Rohlik I/O and cart writes of a run, parsing (including pack sizes), computation, the ledger and summary rendering. The agent runs commands, tags listed SKUs (product, policy and storage), resolves unparsed sizes, translates user corrections/preferences into commands, and presents the summary verbatim. It MUST NOT do engine arithmetic or edit the cart on its own initiative (§1.3).

3.3 **Derived state is never persisted**, so that a stale derived value can't silently rewrite history.
- Recompute rates, balances, misses, pauses, dropped types, mixes, levels, eligibility and parsed sizes from durable inputs (§5), config, live reads and `now`. Stock-up mode is a stored tag attribute (§6.14).
- Identical inputs MUST produce byte-identical plan JSON. Every query used for planning has an explicit `ORDER BY`, and sorting is stable: by tag name, then `tag_id`, then SKU.

3.4 Raw tool responses are never persisted, because they contain address and payment data; only the normalised records of §5 are stored. Standard output is UTF-8 regardless of the console code page.

## 4. Rohlik MCP interface

4.1 Endpoint `https://mcp.rohlik.cz/mcp`, MCP Streamable HTTP transport. Every call passes the constant, non-personal `context` = "Automated grocery replenishment for the account owner."

4.2 Authentication
- Discover the authorization server through `https://mcp.rohlik.cz/.well-known/oauth-protected-resource/mcp`. Use confidential dynamic registration, so that Rohlik issues a refresh token (its authorization server appears to be Spring Authorization Server, whose defaults issue none to public clients), with authorization code + PKCE `S256` and a free loopback redirect `http://127.0.0.1:<port>/callback`; honor the registered secret method (`client_secret_basic` or `client_secret_post`). Record refresh-token issuance and token lifetimes where available. Prefer this flow over device authorization (RFC 8628); the SDK has no device provider and the working confidential flow needs none.
- To prevent an expired client secret from breaking login, **every `login` registers a new client**. First delete stored tokens and registration but keep server metadata; a token deletion failure is a keyring error before anything is sent. The old session is gone even if login is abandoned. Registration must work; try the other client authentication method only on registration refusal, before opening the browser.
- Open the system browser and also print the authorization URL (or device user code for a device flow) to stderr, flushed. Time out after 5 minutes. A rejected code exchange fails `login` after **one** browser visit, regardless of the error text. With no valid session, browser login is routine: the first refresh needing the expired 30-day registration secret requires `login`.
- Every other command MUST NOT start an interactive flow: the SDK's redirect handler raises an `AuthRequired` error, and the command returns status `auth_required`.
- Without a refresh token, a run checks the access token's remaining lifetime before its write phase. If fewer than 60 s remain, it returns `auth_required` without writing anything.
- **Refresh across processes:** save discovered public server metadata in `auth.json` at login and restore it before each command's first call; a fresh SDK process otherwise refreshes at the wrong endpoint. With a valid refresh token, silently refresh an expired access token. A rejected refresh returns `auth_required` without a browser. An old session missing metadata returns `auth_required` once; the next login repairs it. Keyring failures, including storing refreshed tokens, return an `error` envelope, not `auth_required`.
- **Storage:** keep refresh token, access token with expiry, and client secret under separate fixed OS-keyring names. Split secrets longer than Windows Credential Manager's 2,560-byte limit across numbered entries. Persist the access token even without a refresh token so it survives `login`. A refresh response without a replacement refresh token retains the old one (RFC 6749 §6); only a rejected refresh ends the session. Keep non-secret registration with the metadata in `auth.json` (§3.1). Never put secrets in files or logs. Legacy email/password headers MUST NOT be used.
- Pin the SDK major version: the 2.x provider is an HTTP-client auth object and the transport takes `http_client`.

4.3 **Allowlist.** The client wrapper rejects any other tool before sending. At the start of each live `run`, before any other tool call, confirm the names with `tools/list`; a missing name stops the run at stage `tools`, without writing.
- Read: `fetch_orders` (`delivered`, `upcoming`, `cancelled`), `get_product_details`, `get_cart`, `get_timeslots_checkout`, `get_user_info`, `get_checkout_link`.
- Write: only `add_items_to_cart` and `update_cart_item` as in §6.15; quantity 0 removes a line.
- Everything else is forbidden, including `clear_cart`, every checkout mutation (timeslot, suborder, packaging, payment, notes), `cancel_order`, `remove_order_items`, claims, shopping lists, favourites and scheduled tasks.

4.4 Calls and results
- Make calls sequentially, with a 30 s timeout. All reads of a run share a 10-minute budget; a read starting after it fails the run at its stage, so an outage can't hold the lock for hours. Retry reads up to 3 times with exponential backoff on network errors, 429 and 5xx. Never automatically retry writes; converge per §6.15.
- Exceptions and SDK `is_error = true` both fail the call. Prefer `structuredContent`; otherwise `raw_decode` only the first JSON value of the first text block (Rohlik repeats the payload). Unwrap a lone `{"result": …}`.
- Expect `orders` for `fetch_orders` (or `{"success": true, "data": null, "is_empty": true}` for an empty result); `data.items` for cart; a bare map of product IDs for details; `data.availabilityDays` for timeslots. Explicit `success: false` or a missing expected key fails the call with tool name and message; absent `success` alone does not. Fail a cart read if `items` isn't a map or any `quantity` is missing, non-finite or negative: never infer zero. Each `items_failed_to_add` SKU is a write failure even on `success: true`.
- Missing price, stock or individual details ID means non-candidate ("no live data"), not run failure. Retry a tool-failed details batch one ID at a time; fail the read on exhausted transport/429/5xx retries or if **no** requested ID returns details. Only log unknown extra fields (§3.4, §12).

4.5 **Rohlik input contract.** Recorded and live examples are in the [API notes](../skills/rohlik-replenish/reference/rohlik-api-notes.md); unresolved assumptions in §14.
- `fetch_orders(order_type, date_from, date_to, limit, order_id)` requires at least one selector besides `order_type`. Always pass `limit=15`. Limit-only returns newest first; date ranges return at most the **oldest** 15, oldest first, silently truncating newer matches. Date ranges filter on the order date; `date_to` is exclusive, cannot equal `date_from`, and alone looks back 6 months. Never use `both`: it can hide upcoming orders. `cancelled` lists all-time cancellations (ID, `orderTime`, `itemsCount`, `state: "CANCELLED"` and totals, without lines or slot).
- Delivered orders: `id`; `orderTime` with DST offset (no colon); `deliverySlot.type` and `.timeRange` (`YYYY-MM-DD HH:MM-HH:MM`, first date = delivery, not necessarily order date); `priceComposition` (goods, total **after credits**, creditsUsed, delivery, courierTip, fines, …). Ignore personal fields such as `address` in storage and logs.
- Delivered `items[]`: `id`, `name`, optional `quantity`, unreliable `unit` (`kg` can describe a pack), `totalPrice`, `textualAmount`. `warrantyInfo.enabledData[]` and `.disabledData[]` together list every product, with `productId`, `weighted`, nullable `totalWeight` (kg), `pieces`, `alreadyClaimedPieces`, `remainingPieces`, and monetary strings `pricePerPiece`, `total`. Merge duplicate SKU lines, adding quantities even for a free compensation line beside a paid one. Weighed goods are sold in **whole pieces**: a weighed line's `quantity` is its whole piece count and `totalWeight` its actual delivery weight; line text is that delivery's weight per piece, product details the current nominal size.
- Upcoming orders: `items[].amount` is exact sale units, with `priceComposition`; expect `deliverySlot.timeRange` and `deliveryAnnouncements[].isDelayed`. Don't assume `orderTime` (§6.6). The empty envelope (§4.4) is a valid "nothing on the way."
- Call `get_product_details(product_ids, include_description=false)` (default true). Entries have `name`, `brand`, `textualAmount`, `countriesOfOrigin`; `prices{originalPrice,salePrice,unitPrice,saleId,saleValidTill,saleText,currency}`; and possibly `stock{availabilityStatus,maxAvailableAmount,availabilityReason,maxBasketAmountReason,expectedReplenishment}`. `salePrice` is null off sale; regular price may be null even on sale; `unitPrice` is per kg or litre after sale. Sale end may be absent or far ahead. Use actual limits and status (`AVAILABLE`, `UNAVAILABLE`, `PREORDER`; §6.13), not a default cap; `expectedReplenishment` may accompany PREORDER. Don't infer categories, weighed status or multi-buys from details. Ignore `xtraMembershipRequired` and `prices.xtraMemberPrice`.
- Cart: `data.items` is keyed by product ID (`{}` when empty); lines have `productId`, `quantity` in sale units, `textualAmount`, `maxBasketAmount`, `maxBasketAmountReason`. `data` includes `totalPrice`, `totalSavings`, `minimalStandardOrderPrice`, `minimalDeliveryPointOrderPrice`, `minimalOrderPrice`, `submitConditionPassed`. Take **prices only from product details**: cart discounts are incomplete.
- `add_items_to_cart(items=[{productId,quantity,actionId?}])` increments; omission resolves the sale ID automatically. `update_cart_item(product_id, quantity: integer ≥ 0)` sets an existing line only; absent lines need an add. Never use `remove_cart_item`.
- `get_timeslots_checkout(timeslots_day ∈ "0".."3")`: each entry in `data.availabilityDays` has `date` and `slots`, hour keys mapping to lists of slot records (`slotId`, `timeWindow`, `slotType`, `capacityPercent`, `price`, …). A free slot has a `slotId`; a full one has none and `"NO CAPACITY"`. A day can fail with the tool's usage hint as its message and no `availabilityDays` (§6.5).
- Use only `id` and `xtra.limits.orders_without_min_remaining` from `get_user_info`; never store/log other profile fields. Cancellation outside the engine re-adds items to the cart by default (`readd_items_to_cart`).

## 5. Data model and storage (SQLite)

5.1 **Storage invariants**
- Per-account SQLite (§3.1), default rollback journal. Before any (even implicit) transaction set `PRAGMA foreign_keys = ON` and assert it reads back 1; toggling inside a transaction has no effect.
- `PRAGMA user_version` = 2. Migrate forward at startup, one transaction per step. Only **1 → 2** disables and verifies foreign keys before its transaction to rebuild the parent `product_tags` with §5.2's columns/CHECKs. Fill `solo` preferences (§5.3), add `run_plan.fallback_from`, require an empty `PRAGMA foreign_key_check`, set version 2 and, if any preferred SKU was filled, `meta.preferred_check` (§8.1). Commit, re-enable and assert foreign keys. Failure rolls back to version 1. Preserve all history, attributes, sources and preferences; reopening v2 does not rerun migration.
- Store durable inputs only (§3.3), including unrecoverable cart/upcoming observations and detected edits. Never prune history, runs or preferences (~20 k rows/year). ISO 8601 timestamps with offset; `YYYY-MM-DD` dates; no raw responses.
- Use only engine commands to change state: neither user nor agent runs SQL. Tests use the engine API on an in-memory database, never raw inserts.
- Hold an OS-exclusive open-handle lock (`<data>/lock`, `msvcrt.locking` / `fcntl.flock`) for the whole command. A concurrent command fails fast with a clear message; process death releases the lock.

5.2 Schema (normative: names may change, constraints may not be weakened)
```sql
CREATE TABLE meta (key TEXT PRIMARY KEY, value TEXT NOT NULL);
  -- keys: setup_completed_at, cadence_days (the user's override), preferred_check (set by the 1 → 2 migration, §8.1)

CREATE TABLE storage_tags (                             -- the fixed set, seeded by the migration (§11);
  name             TEXT PRIMARY KEY,                    -- never created, renamed or deleted afterwards
  stockup_eligible INTEGER NOT NULL CHECK (stockup_eligible IN (0,1)),
  updated_at       TEXT NOT NULL);

CREATE TABLE product_tags (
  tag_id     TEXT PRIMARY KEY,                          -- engine-assigned, immutable
  name       TEXT NOT NULL UNIQUE CHECK (name = lower(name) AND length(name) BETWEEN 2 AND 64),
  policy     TEXT NOT NULL CHECK (policy IN ('cheapest','assorted','solo','variety')),
  base_unit  TEXT NOT NULL CHECK (base_unit IN ('kg','l','pcs','m')),
  stockup_mode TEXT CHECK (stockup_mode IN ('always','on_sale')),   -- long-life tags; NULL = no mode yet, planned as always (§6.14)
  note       TEXT,                                      -- the user's reason, e.g. why `solo` or `variety`
  source     TEXT NOT NULL CHECK (source IN ('agent','user')),
  preferred_sku    INTEGER REFERENCES skus(sku),      -- `solo` tags: the product the tag buys (§5.3, §6.13)
  preferred_source TEXT CHECK (preferred_source IN ('agent','user')),
  updated_at TEXT NOT NULL,
  CHECK ((policy = 'solo') = (preferred_sku IS NOT NULL)),
  CHECK ((preferred_sku IS NULL) = (preferred_source IS NULL)));

CREATE TABLE skus (                                     -- every SKU seen in orders, upcoming orders or the cart
  sku            INTEGER PRIMARY KEY,
  name           TEXT NOT NULL,
  textual_amount TEXT,                                  -- the latest text seen anywhere
  weighted       INTEGER NOT NULL DEFAULT 0 CHECK (weighted IN (0,1)),     -- from order lines
  ignored        INTEGER NOT NULL DEFAULT 0 CHECK (ignored IN (0,1)),
  product_tag_id TEXT REFERENCES product_tags(tag_id) ON DELETE RESTRICT,
  storage_tag    TEXT REFERENCES storage_tags(name) ON DELETE RESTRICT,
  assigned_by    TEXT CHECK (assigned_by IN ('engine','agent','user')),  -- NULL = waiting for tags
  upp_override   REAL CHECK (upp_override > 0),         -- a size given by the agent or user
  upp_unit       TEXT CHECK (upp_unit IN ('kg','l','pcs','m')),  -- the base unit upp_override was given in
  upp_source     TEXT CHECK (upp_source IN ('agent','user')),
  updated_at     TEXT NOT NULL,
  CHECK ((product_tag_id IS NULL) = (storage_tag IS NULL)),                -- both tags or neither
  CHECK (ignored = 0 OR product_tag_id IS NULL),                           -- ignored ⇒ untagged
  CHECK ((assigned_by IS NULL) = (ignored = 0 AND product_tag_id IS NULL)),
  CHECK (assigned_by <> 'engine' OR ignored = 1),                          -- the engine only auto-ignores
  CHECK ((upp_override IS NULL) = (upp_source IS NULL) AND (upp_override IS NULL) = (upp_unit IS NULL)));

CREATE TABLE orders (                                   -- delivered orders
  order_id      INTEGER PRIMARY KEY,
  order_time    TEXT NOT NULL,
  delivery_date TEXT NOT NULL,
  slot_end      TEXT,                                   -- end of the delivery slot; NULL when unknown (§6.9)
  total_czk     REAL,
  fetched_at    TEXT NOT NULL);

CREATE TABLE order_lines (                              -- one row per SKU per order; duplicate entries merged
  order_id         INTEGER NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
  sku              INTEGER NOT NULL REFERENCES skus(sku),
  quantity         REAL CHECK (quantity >= 0),                     -- sale units of all entries; NULL = unknown
  weight_kg        REAL CHECK (weight_kg >= 0),                    -- weighed SKUs: actual total weight
  textual_amount   TEXT,                                           -- this delivery's text (per piece if weighed)
  line_price_czk   REAL NOT NULL,
  claimed_quantity REAL NOT NULL DEFAULT 0 CHECK (claimed_quantity >= 0),
  PRIMARY KEY (order_id, sku));

CREATE TABLE cancelled_orders (                         -- orders seen upcoming and later listed as cancelled (§6.1)
  order_id INTEGER PRIMARY KEY,
  seen_at  TEXT NOT NULL);

CREATE TABLE prefs (                                    -- standing preferences on product tags
  tag_id TEXT NOT NULL REFERENCES product_tags(tag_id) ON DELETE CASCADE,
  kind   TEXT NOT NULL CHECK (kind IN ('never')),       -- `on_sale` is a tag attribute (stockup_mode), not a pref
  at     TEXT NOT NULL,
  PRIMARY KEY (tag_id, kind));

CREATE TABLE runs (
  run_id       TEXT PRIMARY KEY,
  started_at   TEXT NOT NULL,
  finished_at  TEXT,                                    -- stays NULL for a run that crashed, also after its recovery
  state        TEXT NOT NULL CHECK (state IN ('dry','writing','done','failed')),
  recovered    INTEGER NOT NULL DEFAULT 0 CHECK (recovered IN (0,1)),     -- finalised by a later run (§6.15)
  t_date       TEXT,                                    -- NULL when the run failed before T was known
  cadence_days REAL,
  options      TEXT NOT NULL DEFAULT '{}',              -- JSON audit, e.g. {"date": "YYYY-MM-DD", "dry_run": false}
  summary_md   TEXT);

CREATE TABLE run_upcoming_orders (                      -- orders checked out but not yet delivered, as a run saw them
  run_id        TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  order_id      INTEGER NOT NULL,
  order_time    TEXT,                                   -- NULL when Rohlik doesn't report it
  delivery_date TEXT NOT NULL,
  slot_end      TEXT,                                   -- end of the delivery slot; NULL when unknown (§6.9)
  sku           INTEGER NOT NULL REFERENCES skus(sku),
  amount        REAL NOT NULL,
  PRIMARY KEY (run_id, order_id, sku));

CREATE TABLE run_plan (                                 -- one row per tag decision with an output line (§6.11);
  run_id        TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,   -- a `variety` or `assorted` tag has one per allocated SKU
  sku           INTEGER NOT NULL REFERENCES skus(sku),  -- the chosen SKU or type, else the tag's most recently bought
  reason        TEXT NOT NULL CHECK (reason IN ('due','suggest_gate','wait_sale','size_unknown',
                                                'basket_limit','unavailable','stockup','budget_limit','overdue')),
  normal_units  REAL NOT NULL DEFAULT 0 CHECK (normal_units >= 0),   -- the one-cycle need, or an `always` tag's usual batch
  stockup_units REAL NOT NULL DEFAULT 0 CHECK (stockup_units >= 0),  -- an `on_sale` top-up above the need (§6.10)
  sale_until    TEXT,                                   -- a top-up's sale end date; NULL without one (§6.14)
  size          REAL CHECK (size > 0),                  -- the size used, in size_unit
  size_unit     TEXT CHECK (size_unit IN ('kg','l','pcs','m')),
  fallback_from INTEGER REFERENCES skus(sku),          -- `solo`: the preferred SKU this row stands in for (§6.13)
  PRIMARY KEY (run_id, sku));

CREATE TABLE run_cart (                                 -- per-SKU cart snapshot: every SKU in the cart, planned,
  run_id            TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,   -- or agent-owned by the previous run
  sku               INTEGER NOT NULL REFERENCES skus(sku),
  before_qty        REAL NOT NULL,                      -- the cart at plan time
  user_owned_before REAL NOT NULL,
  target_qty        REAL,                               -- NULL = no write intended
  after_qty         REAL,                               -- set when the SKU's write is confirmed or it is skipped, else when the run is finalised (§6.15)
  agent_owned       REAL,                               -- set together with after_qty
  PRIMARY KEY (run_id, sku));

CREATE TABLE run_edits (                                -- edits this run detected (§6.15)
  run_id       TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  sku          INTEGER NOT NULL REFERENCES skus(sku),
  proposal_run TEXT NOT NULL REFERENCES runs(run_id),   -- the run that proposed the edited line (§6.15)
  PRIMARY KEY (run_id, sku));

CREATE TABLE run_calls (                                -- call log without payloads
  run_id      TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  seq         INTEGER NOT NULL,
  tool        TEXT NOT NULL,
  args_json   TEXT NOT NULL,
  duration_ms INTEGER NOT NULL,
  outcome     TEXT NOT NULL,
  PRIMARY KEY (run_id, seq));
```

5.3 Rules the schema doesn't express
- **Identity:** immutable engine-assigned `tag_id`, renameable name. Resolve SKU references in plans, carts and edits via the **current** mapping; history survives renames, merges and splits.
- **SKU states:** waiting (`assigned_by` NULL), ignored, or tagged with exactly one product and one storage tag. Auto-ignore a SKU whose cached order lines are all zero-priced unless assigned by agent/user. Sync returns an engine-ignored SKU to waiting when a paid line appears.
- **Units:** all members use the tag's base unit. `tags apply`, `merge` and `set` reject a weighed SKU in any unit but `kg` (actual weight) or `pcs` (pieces); switching between them re-counts history. `tags apply` requires a numeric `units_per_pack` in the tag's unit or explicit null if text doesn't parse in that unit, except a weighed SKU in `pcs` (weight text is expected; default 1, override for a bunch). Other mismatches mean unknown size (§6.2); sync never fails on units.
- **Source/storage:** every writing `tags` command records its `--source`; agent commands cannot overwrite user assignments or sizes. `tags storage-set` changes only the stock-up flag, never the seeded set.
- **Mode:** nullable until assessed, defaulted or set (§6.14). Reject a supplied mode for a tag short-life after `apply`/`set`; retain an existing mode unused while short-life. On `apply`, accept only an unchanged value for an existing tag; change it with `set`. Merge keeps INTO's mode, else FROM's.
- **Preferred SKU:** exactly `solo` tags have one, from their own tagged SKUs. Set by setup's guess (§6.13), `tags apply` (§7.3), or `tags set --preferred` (makes the tag `solo`; reject a conflicting `--policy`, or `--policy solo` without a preferred SKU). No purchase, price or cart change moves it. The agent names one only for a new `solo` tag; on existing tags only `--source user` may change it.
- **Protection:** naming a preferred SKU as user also makes its assignment the user's. Reject an agent-source transaction that would clear/change a user-set preference (policy, move, ignore, merge). A user-source command may do so and reports the loss. Judge each tag's **end state**, not intermediate entries; report both changes when tags swap their preferred SKUs.
- Another policy clears the preference. If the preferred SKU moves or is ignored and the tag loses its preference, switch to `cheapest` and report "<tag> now buys the cheapest: its preferred product moved; name another to keep it `solo`". A merge keeps INTO's policy/preference except that a user-set preference in FROM wins over an agent-set one in INTO. Report every preferred product dropped.
- **Migration 1 → 2:** for each `solo` tag use §6.13's largest-share SKU over its window at migration without the price condition; without a window purchase use the most recently bought SKU, then lower ID. Mark as agent choices for the §8.1 check.
- Delete empty product tags in the same transaction, dropping and reporting their preferences. Before deleting FROM in a merge move its preferences to INTO, collapsing duplicates.

5.4 Transactions
- Sync (orders, lines, new SKUs, latest texts, cancelled orders), each `tags`/`prefs` command, and crash recovery before planning are each atomic. A command violation rolls back the whole change and reports precise errors.
- Writing run, in order: (1) before any write commit `runs.state = 'writing'`, plan, cart with targets, upcoming observations and detected edits; (2) immediately after the pre-write read commit all skips' `after_qty`, `agent_owned` and edits before any write; (3) after **each** confirmed write commit its target as `after_qty` and its `agent_owned`; (4) at §7.1 step 13 commit remaining cart results, assessed modes, `state = 'done'`, `finished_at` and `summary_md`. §6.15 defines the values. Any failure after (1), even before the first write, leaves `writing` for recovery.
- Commit a dry run once at the end with `state = 'dry'`, assessed modes and guessed preferred products. For setup, that same transaction sets `setup_completed_at`; failure anywhere leaves setup incomplete. Before write-ahead, store failed runs as `failed` for audit (§7.1).
- Ignore dry/failed runs for cycles, ownership, origin and replay; their `run_upcoming_orders` are still observations (§6.6).

## 6. Algorithms

Every computation runs at an evaluation time t, with evaluation date e (§6.0).

### 6.0 Time and numerics
- **Days and history.** Arithmetic is in whole days; e = the local date of t. **History** = the orders delivered before e (`delivery_date < e`). Every placed order outside history is incoming stock (§6.9).
- **Window.** Per tag, ending at e: **365 days** for a long-life tag, **183 days** for a short-life tag (see the glossary); a window event is a history event dated after e − W. The window bounds n, the rate (§6.8), the usual batch and MAX (§6.10), the assessment (§6.14), the gate and the tag's lifetime: a tag with no window event drops out until bought again. "The window" below means the tag's own window.
- **Rounding.** Comparisons use ε = 1e-9. Round up = `ceil(x − 1e-9)`, round down = `floor(x + 1e-9)`, and round = half up. C may be fractional, and so may a horizon: consumption is linear within a day.
- **Medians and percentiles.** A median of an even count is the mean of the two middle values. Percentiles use the nearest rank: rank ⌈p · n⌉, ascending.

### 6.1 Sync and coverage
- Every run upserts the newest delivered orders (`fetch_orders(order_type="delivered", limit=15)`), including late claims. Quantity = `items[].quantity`, else warranty pieces, else NULL. Store the end of `deliverySlot.timeRange`, else NULL, also for upcoming orders.
- If none of the newest orders was cached, page **forward** from the earlier of the newest cached order's order and delivery dates, or e − 365 days for an empty cache. Request delivered orders with `date_from=start`, exclusive `date_to=e + 1 day`, `limit=15`. Date ranges return oldest first (§4.5). Upsert by ID. Stop on fewer than 15 or reaching the newest read; otherwise advance to the earlier of the last returned order's order and delivery dates. The overlap handles a page ending mid-day; a non-advancing start (15 on one day) fails the run. No gaps, coverage warning or vacation heuristic.
- **Upcoming orders and cart.** Every run also reads upcoming orders (`order_type="upcoming"`, `limit=15`) and the cart. If either read fails, the run fails: "nobody looked" must never look like "nothing on the way".
- **Vanished orders.** These are orders recorded in some run's `run_upcoming_orders` that are no longer upcoming, aren't cached as delivered, and aren't in `cancelled_orders`.
  - If any exist, the run calls `fetch_orders(order_type="cancelled", limit=15)` once, and stores in `cancelled_orders` those vanished orders that it lists.
  - An order still unexplained keeps its last-seen lines as incoming stock (§6.9) while its last-seen delivery date is today or later, with the warning "order <id> is no longer listed". After that date it is dropped, with the warning "order <id> disappeared without being delivered or cancelled".
- **New SKUs** from order lines, upcoming orders or the cart are inserted as waiting for tags.
  - `skus.textual_amount` follows the latest text seen, whether from an order line, a cart line or product details.
  - `weighted` comes from order lines.

### 6.2 Sizes and base quantities — the input boundary
All quantities are normalised here. Later sections use only base quantities, sizes and the "unknown" marker.
- **parse(text)** follows the grammar of §10.4 and returns (amount, unit): `g`/`kg` become kg, `ml`/`l` become l, `ks` becomes pcs, and `m` (metres) stays m. Anything else parses to nothing.
- **size(s, text)**, for a SKU s of a tag with base unit u:
  - `upp_override`, if set;
  - else 1, for a weighed SKU in a `pcs` tag: one piece, whatever its weight and text;
  - else parse(text), when its unit is u;
  - else unknown. A parse in another unit makes the size unknown, reported as "size in another unit: <text>".
- **Current size** (used for sizing and current prices) = size(s, the live `textualAmount` from this run's product details), else size(s, `skus.textual_amount`).
- **Line base quantity** of a **delivered** line, including one delivered today:
  - a weighed line with `weight_kg`, in a `kg` tag: weight_kg × (1 − claimed ÷ quantity), or weight_kg alone when nothing was claimed;
  - otherwise, including every weighed line in a `pcs` tag, whose claims count in pieces: (quantity − claimed) × size(s, the line's own `textual_amount`, else `skus.textual_amount`);
  - unknown when a needed quantity or size is unknown, and never below 0.
- **Lines of undelivered orders and cart lines:** units × current size. Actual weights and claims exist only once a line is delivered.
- **Stored sizes carry their unit.** `upp_override` and `run_plan.size` are stored together with the base unit they were given in. If that unit differs from the tag's current base unit (after `tags set --base-unit` or a merge), the stored size counts as unknown; it is never reinterpreted.
- **Size-unknown tags.** A tag is size-unknown at e when any of its window events, incoming lines or cart lines has an unknown base quantity.

### 6.3 Events
- **Definition.** An event of tag g in a placed order O is O's lines of g:
  - date = O's delivery date;
  - placed = O's placement time (§6.6);
  - q = Σ line base quantities;
  - spend = Σ `line_price_czk`;
  - sku_units = {sku: quantity}.
- **q = 0.** An event with q = 0 enters no rate, balance or reset, but the order still *contains* g for §6.12.
- **n** = the number of the window's delivered events of g with q > 0.

### 6.4 Cadence C
The median of the last ≤ 8 gaps between consecutive distinct delivery dates in history, clamped to [4, 21] days. `meta.cadence_days` overrides it, and fewer than 2 gaps → 7.

### 6.5 Delivery date T
`--date` (≥ today) sets T without slot reads. Otherwise read days 0..3 independently; take the earliest date with a free slot, without a fallback warning even if an earlier day failed. Skip a failed day (§4.5); stop searching on exhausted transport retries. With no slot found use today + 1: "no free delivery slot in the next 4 days" if all were readable, else "couldn't read the delivery slots for N of the next 4 days" (count unreadable/unreached days).

### 6.6 Placed orders, cycles and matching
Resolve cycles once per run for ownership, origin, incoming stock and misses.
- **Placed orders:** union of cached delivered, current upcoming and every run's `run_upcoming_orders`, with last-seen time, date and lines. Cancelled orders are boundaries only: no stock, events or miss replay.
- **Placement:** use `order_time` when known. Otherwise infer from the first run recording the order (first sighting); resolve missing times one order at a time, by first sighting, then order ID. Its **reference run** is the last non-dry run owning SKUs the order contains (including provisional crash ownership, §6.15 step 1) that started before first sighting and after every other placement known by then (a known `order_time` before that sighting, or a placement inferred earlier in this pass). Place at reference finish, or start if crashed (`finished_at` NULL); without a reference use first-sighting run start. Later runs cannot move placement; no two orders share a reference.
- **Match:** sort orders by placement, then ID. Each closes the cycle of `writing`/`done` runs started in [previous placement, this placement), plus its reference run. Assign an overlap to the earlier cycle; match the last run in the cycle. A run starting exactly at placement is in the next cycle, except its own reference run. An unmatched order closes no run's cycle.
- **Checkout pending:** last non-dry run L owned ≥1 SKU, all its owned SKUs left, cart otherwise empty, no order closed its cycle, and <24 hours since L finished (started if crashed). Stop after reads: no plan, edit detection or writes. Store `dry` so L remains the reference; show only "looks like you just checked out — re-run once the order shows up". At 24 hours treat missing lines as edits. A cart merged into an existing order (§1.4) can thus yield incoming stock, locked tags until the next placement, and one miss.
- **Checkout in progress:** a newly first-sighted upcoming order holds all SKUs owned by the last non-dry run that started before its placement (at least one SKU, at least the owned units), and the cart still shows them. Store `dry`, no writes: "checkout in progress — re-run shortly". A later sighting of that order does not trigger this guard.

### 6.7 Ownership at close, origin and written stock-up
- **Ownership at close** of a cycle whose last run is L: owned[s] = L's `agent_owned[s]`.
  - A SKU edited in the cycle (a `run_edits` row of one of its runs) instead takes the `agent_owned[s]` of the edit's proposal run, i.e. what the agent wrote before the edit.
  - The **owner run** of s is that proposal run for an edited SKU; otherwise it is the latest run of the cycle, up to L, with a `due` or `stockup` row for s. Every owned SKU has one, since a cycle starts with nothing owned, so a locked tag's untouched lines keep the run that proposed them.
  - **Offered** units of s = owned[s] when its owner run's row for s has reason `due` or `stockup`, else 0; their base quantity uses that row's size. Used by `variety` tags (§6.12, §6.13).
- **Origin** of an event of tag g in an order matched to a cycle:
  - it is **agent-only** iff, for every SKU s of g in the order, the order's units of s ≤ owned[s];
  - otherwise it is **user-initiated**;
  - events of unmatched orders are user-initiated.
- **Choice event** of g: a delivered event of g with q > 0 whose order is unmatched, or in which, for some SKU s that the order contains or the agent owned, the order's units of s differ from owned[s] (absent = 0). The user added, removed or changed something in g. Only a `variety` tag's mix uses it (§6.13): the agent's unchanged lines never count, so neither its own allocations nor its sold-out substitutions shift the mix. Accepted noise: a line Rohlik shorts at picking looks like the user's removal.
- **Written stock-up** of s = max(0, min(stockup_units[s], owned[s] − normal_units[s])) in sale units, where `stockup_units` and `normal_units` come from the owner run's plan row (0 without a row).
  - **Taken stock-up** of s in an order, when its owner run's row for s has stockup_units > 0, = max(0, the order's units of s − normal_units[s]); otherwise 0. Units the user kept count as normal first, so a deleted top-up never absorbs a kept need, and units the user added to a top-up line count as stock-up too: raising a top-up is how the user raises MAX (§6.10).
  - stockup_base of an event = Σ_s taken stock-up of s × (the line's base quantity ÷ its units). This is in actual base units, so weighed pieces in a `kg` tag use their real weight.
  - stockup_base is 0 for unmatched orders.

### 6.8 Rate
Learn from all positive purchases regardless of origin: checkout approves the quantities, not a claim that the shelf is empty. Only user additions reset stock (§6.9).
- [a, b): first and last distinct dates of positive window events, or, if these don't span two dates, the two most recent distinct positive history dates. No interval → no rate; the tag cannot be due.
- r = Σ q of history events dated in [a, b) ÷ (b − a). Exclude b: that delivery hasn't been eaten yet.

### 6.9 Stock transitions — one routine for history, projection and backtest
- **State:** batches, each with an arrival date, an arrival time (for resets), a quantity and a stock-up flag.
- Each day d consume r_d (§6.8 evaluated using only events before d), oldest arrival first; same-day normal batches precede stock-up. Before the first rate use that rate; from e on use today's r. Recompute only the day after an event and the day one leaves the window. Replaying all days at today's rate would turn rate fluctuations into fictitious stock (§13.3).
- **There is no expiry write-off** (measured: it cut precision from 51 % to 43 %).
- **Event order:** by arrival (delivery) date, then placement time, then order ID.
- **Applying an event:**
  1. If the event is user-initiated with q > 0, drop every normal batch that had **arrived before the event's order was placed**: its arrival time, i.e. its order's slot end or, when that is unknown, the end of its delivery date, is before the placement time. The user was running out of what was on his shelf when he decided to buy. A stock-up still on the shelf survives, and so does every batch still on its way, whether ordered before or after his decision.
  2. Add a stock-up batch of stockup_base and a normal batch with the rest.
- **History:** start empty at the first cached event, apply the history events in date order, then advance to e. An event outside the window whose base quantity is unknown is skipped (no batch, no reset); inside the window it makes the tag size-unknown (§6.2). Every projection starts there, so a stock-up bought before the window is still on the shelf (measured: starting at the window start let stock-up tags reach 13 weeks of stock).
- **Incoming stock** arrives at its delivery date; a date before e counts as e, and for an upcoming order the summary warns "delivery of <date> is overdue". It covers every placed, non-cancelled order outside history: upcoming orders, delivered orders with `delivery_date ≥ e`, and unexplained vanished orders (§6.1), each with its origin per §6.7.
- **The user-owned cart quantity** of g (§6.15) is a user-initiated event at T, placed now: it drops what is on the shelf now, but nothing still on its way. The new batch being planned arrives at T, after every known decision, so no known reset ever drops it.

### 6.10 Due, need, levels and amounts
- **Horizon:** H = T + C, fractional, no safety margin or rounding. A 2-day long-life margin reduced precision at equal coverage; rounding C up cost another point. Accept small kg-weighed shortfalls rather than biasing purchases; whole produce uses pieces (§10.4), and user's corrections count (§13.3).
- **Project** per §6.9. Held = stock at T before the new batch + incoming base quantity arriving **after T**. Without a new batch, shortfall on [T,H) = r × (H − T) − consumed. Due iff shortfall > ε; need = shortfall if due, else 0. This is the smallest covering amount: the new batch follows every known placement and older resettable batches are consumed first.
- **Levels:** for all positive long-life window events, usual batch = mean q; MAX = largest q. An `always` line roughly reproduces its batch; whole units, actual weights and user edits can change it. Top-ups alone cannot exceed MAX, but rounded need or a heavier weighed piece can raise it. If top-ups start above zero for a year, MAX can drift down; raising one in the cart sets a new observed purchase for 12 months. No window event → drop-out.

| Condition | Normal base amount | Stock-up base amount |
| --- | --- | --- |
| Short-life, due | need | 0 |
| `always`, due | max(need, usual batch − incoming after **H**), on top of projected stock, regardless of sale | 0 |
| `on_sale`, qualifying sale, not waiting | need (possibly 0) | max(0, MAX − held − base allocated to normal) |
| `on_sale`, due, qualifying sale while waiting | need | 0 |

Otherwise no line. Allocate normal then stock-up in the same policy pool (§6.13); `on_sale` buys both only from the qualifying pool. The parts enter different batches (§6.7, §6.9).

- **Units:** cover need by rounding up. For `always` add units while the next brings the total closer to its normal amount (include ties). Add stock-up units while held + this order < MAX, stopping **before** the first unit that would put the order itself above MAX; do not cap need at MAX. Rounding up prevents accepted top-ups shrinking away (§13.3).
- For a single SKU of size z: `normal_units` = round up(need ÷ z); for `always` take max of that and round((usual batch − incoming after H) ÷ z). `stockup_units` = max(0, min(round up(stock-up ÷ z), round down(MAX ÷ z) − normal_units)). Weighed units are whole pieces of their current size (§6.2).
- **Caps, in order:** (1) short-life normal only: cap base amount at P90 of positive delivered window q; still round up, at least 1 unit. (2) During allocation cap final SKU total, user-owned + agent, at min(`stock.maxAvailableAmount`, cart's `maxBasketAmount` if present). When a SKU fills, spread moves to another candidate; single stops. Normal first means the cap cuts top-up first. No room for even 1 agent unit → `basket_limit`. Add a partial fill and say "capped at your usual quantity" or "capped at the basket limit".

### 6.11 Classification at e
The first matching rule wins. Every due tag that isn't added appears in the summary with its reason, except a locked one, whose line the user set himself (§6.15): no other due tag vanishes silently. Plan rows (§5.2) are stored for every rule that produces an output line (rules 4, 5, 10 and 11). All rows of a tag share one reason.

A **managed long-life tag** is a long-life tag with a stored stock-up mode (§6.14). It stays managed while it has at least one window event, however rarely it is bought.

1. In prefs `never` → excluded (shown only by `tags list`).
2. Paused (§6.12), or a `variety` tag whose mix types are all dropped → not proposed. Shown as a reminder (§2): in the first 3 normally finished non-dry runs that started after the order that paused it was placed, then only by `status`. An all-dropped `variety` tag reads "all types dropped — buy one to resume".
3. Locked in this cycle (§6.15) → not proposed, and its lines are left untouched.
   - For this run only, a tag in which an SKU the agent owns got no live data (§7.1 step 8) is left as it is too: being unable to check isn't the same as no longer wanting it. The summary says "couldn't check today — kept as it was".
4. Size-unknown (§6.2), with at least 2 events in the window, or a managed long-life tag → suggestion `size_unknown`, naming the product.
5. Due, n = 2, and not a managed long-life tag → suggestion `suggest_gate`: "bought twice in 6 months" ("in 12 months" for a long-life tag), naming the window so that it doesn't contradict a longer purchase count elsewhere.
6. No rate, or n < 3 (n = 0 for a managed long-life tag) → nothing. A long-life tag with a stored mode drops out on the date its latest event leaves the window (that event's date + 365 days) and gets a one-time notice (§2) dated then: "<tag> dropped out: not bought for 12 months — buy it once and it's back" (§8.1).

For the rest, the tag's storage and mode decide what it wants (§6.10, §6.14):

7. **Short-life:** due → a line of one cycle.
8. **`always`:** due → a line of the usual batch. Sales don't matter.
9. **`on_sale`:**
   - a qualifying sale (§6.13) while not waiting (§6.14) → a top-up to MAX: reason `due` when the tag is also due, else `stockup`. It wants nothing when it isn't due and the top-up comes to zero units (§6.10);
   - else, due with a qualifying sale while waiting → a line of one cycle (`due`);
   - else, due → suggestion `wait_sale`: "running low — waiting for a sale".
10. A tag that wants a line or `wait_sale`:
    - no candidate (§6.13) → `unavailable`, or `size_unknown` when no SKU has a known size;
    - else, for a line, the cart cap leaving no room for even one agent unit → `basket_limit`;
    - else, a top-up of a tag that isn't due, which the budget trims to zero (§6.14) → suggestion `budget_limit`: "on sale −40 % — skipped: stock-up budget reached";
    - else the line is **added**, or the suggestion `wait_sale` is shown.
11. A managed long-life tag that wants nothing, whose last purchase is more than twice its usual gap ago → suggestion `overdue`: "not bought for 9 weeks (usually every 4) — check your stock". It catches a tag whose estimate has drifted (§13.3). It is a reminder (§2), dated the day the gap was exceeded; its row is stored every run.
    - The **last purchase** is the latest placed, non-cancelled order containing the tag with q > 0, incoming orders included.
    - The **usual gap** = (b − a) ÷ (k − 1), where [a, b) is the rate's interval (§6.8) and k the number of distinct dates of the tag's events with q > 0 from a to b.
12. Otherwise nothing.

### 6.12 History replay: misses and pause
A **miss** is a line the agent added that the user removed before the order was placed. Process every placed, non-cancelled order in order of placement time, oldest first, over the whole history (nothing is pruned). For each order O_k:
1. **Added set A_k** — only for an O_k **matched** to a run (§6.6); for an unmatched (manual) order A_k is empty, because the user ordered without the skill. A_k is the tags, through the current mapping, that the agent added a line for in O_k's cycle:
   - the SKUs owned at close (§6.7) whose owner run's row has reason `due` or `stockup`;
   - the SKUs edited in O_k's cycle whose proposal run's row had reason `due` or `stockup` and whose proposal run owned them (`agent_owned[s]` > 0). A line the user changed just before a write that skipped it (§6.15) was never the agent's unless the agent already owned it.
   A line whose write failed never reached the cart, so it isn't in A_k. Suggestions (`suggest_gate`, `wait_sale`, `overdue`, `budget_limit`, …) are never added, so they never create a miss.
2. **Misses.** For each g ∈ A_k: if O_k contains a line of g (any SKU, any quantity, even if later claimed), there is no miss; otherwise the agent added g and the user removed it — a **miss**: misses[g] += 1. At misses[g] ≥ 2, g is **paused**.
3. **Clearing.** For every tag O_k contains (matched or not): misses := 0 and paused := false. Buying a tag, or asking the agent to add it, is how a paused tag comes back.
4. **Type misses** (`variety` tags only). For each matched O_k and each type s the agent offered (§6.7): if O_k has no units of s, type_misses[g, s] += 1; at 2, s is **dropped** from g's mix (§6.13). Any placed order containing s sets type_misses[g, s] := 0 and undrops s. A dropped type is never offered, so only the user brings it back. A tag whose types are all dropped is treated as paused (§6.11).

Misses count per placed order, never per day. A reduced quantity is not a miss, and neither is a swap between the SKUs of a `variety` or `assorted` tag. Removing a top-up counts like removing any other added line. Accepted noise: a line Rohlik fails to deliver looks like the user's removal.

### 6.13 Variant choice
Allocate §6.10's base amount by **breadth × order** (`cheapest` = single × cheapest, `solo` = single × preferred, `assorted` = spread × cheapest, `variety` = spread × proportional).
- **Candidates:** not ignored, bought in cached history **or the tag's preferred SKU**, known current size and live price/stock. Orderable = AVAILABLE with `maxAvailableAmount` > 0, or PREORDER with `expectedReplenishment` on/before T.
- **Fit first:** limit = P90 for short-life, max(need, usual batch) for `always`, max(need, MAX) for `on_sale`. Drop a pack >1.5 × limit if another fits; if none fits keep only the smallest pack. Price is secondary to buying what is needed.
- **Cheapest order:** ascending price per current base unit (`salePrice` when sale counts, else `originalPrice`; no price excludes). Break ties by greater marked discount (0 if unknown or sale doesn't count), then most recently bought for `cheapest` / least recently bought for `assorted` (last placed order, any origin), then lower SKU ID. Preferred order puts the preferred SKU first, others in cheapest order. Proportional order uses the `variety` mix below.
- **Allocation:** single puts all units on the first pool member; spread adds one at a time to the member furthest below its share (equal unit shares for `assorted`, recent mix for `variety`), renormalised over the pool. Ties follow policy order. Stock-up continues from the normal allocation. Units stop as §6.10 says: when the next unit doesn't fit, allocation stops; it never skips to a smaller pack. For SKU cart caps see §6.10; budget trims last-allocated stock-up units first (§6.14).

- **`cheapest`:** note "cheapest of N options" when there was a choice.
- **`solo`:** buy the preferred SKU, never switch for price. If it isn't a candidate (for any reason) or fit excluded it, buy the cheapest fallback for **need only**, no usual batch/top-up; note "<preferred> unavailable — <pick> instead" (or "comes in a bigger pack than needed"). An `on_sale` `solo` tag has **no fallback**: without the preferred SKU it is `unavailable`. Record `fallback_from` on fallback or unavailable-for-want-of-preferred rows. Date the §2 reminder from the first stored run with such a row since the last row buying the preferred SKU; buying it again ends the streak. Show the preferred SKU's availability (§8.1).
- **First-run preferred guess:** only agent-source `cheapest` tags with n ≥ 3, at least 2 SKUs with a purchase and no `on_sale` mode (including this run's assessment). A SKU's purchases are the events counted in n in which its own base quantity is positive; share = its purchases ÷ the sum of its tag's SKUs' purchases. Unknown quantities don't count. Paid price = Σ line price ÷ Σ gross base quantity (§6.14) over its positive-price, positive-gross window lines; no such lines → no price.
- Favourite = greatest share, then most recent purchase (delivery date, placement time), then lower SKU ID. Guess `solo` with this favourite only if share **>40 %** and paid price **> mean** of other members' known paid prices; both sides need a price. Otherwise leave `cheapest`. Store guessed policy/preference as agent-source on setup completion (§5.4); never guess after setup. Show evidence (e.g. "solo: prefers Pohodová vejce L — 9 of 15 purchases, 18 % pricier than the others you bought") and repeat guesses in the final tag check (§8.2).
- Price distinguishes preference from simply buying cheapest: in 45 reviewed multi-product tags it guessed 13, matching 7 user choices including product; share alone guessed 25, matching 9 tags but 2 wrong products. Exclude `on_sale`: paid prices reflect discounts and choosing `solo` would restrict sale opportunities.
- **`assorted`:** pick fewest units (user-owned cart + already allocated), then cheapest order. Thus spread before repeating with no extra per-SKU limit. Note e.g. "the 3 cheapest of 13 options".
- **`variety`:** split one shared slot's total at the tag's pace (§§6.8–6.10).
  - **Mix types** = the SKUs of g bought in the window (any origin) that aren't dropped (§6.12). A type leaves the mix when it is dropped (§6.12) or when it has no purchase left in the tag's window; the latter gets a one-time notice (§2) dated the day its latest purchase leaves the window (§8.1).
  - **Mix:** w_s ∝ s's base quantity over g's last 6 choice events (§6.7), or its last 6 delivered events when it has no choice event, plus ½ × size(s). The floor keeps a type the user buys less often from vanishing.
  - **Allocated types** = the mix types that are candidates, with w renormalised over them. With no allocated type, the tag has no candidate (§6.11). A tag whose mix types are all dropped is treated as paused (§6.11).
  - **Allocation:** units are added one at a time to the type with the largest w_s × (Q + size(s)) − (Q_s + size(s)), with w renormalised over the pool, Q = Σ Q_s over the pool's types, and Q_s the sum of:
    - over g's last 6 placed, non-cancelled orders in which g was bought or offered (delivered or incoming): max(the order's base quantity of s, s's offered base quantity). A type offered and deleted has had its turn;
    - the base quantity of s's user-owned cart units;
    - what this run has already allocated to s.
  - Ties go to the least recently bought type, then the lower SKU id. Known limit: a type with a small share, sold in much bigger packs than the others, may rarely be offered, and then leaves the mix visibly.

- **Sale pool.** The **qualifying pool** holds the candidates whose sales qualify (§6.14), by policy:
  - `cheapest` and `assorted`: the candidates at the head of the cheapest order whose sales qualify, up to the first candidate whose sale doesn't. A sale thus counts only when the discounted product is also the cheapest per base unit: a pricier product on sale is never bought over a cheaper one at its regular price;
  - `solo`: the preferred product, when its sale qualifies;
  - `variety`: the allocated types whose sales qualify, with their mix shares.
  The tag **has a qualifying sale** iff its qualifying pool is non-empty. An `on_sale` tag allocates both its parts in the qualifying pool, so everything it buys is on sale; an `always` tag uses all its candidates.
- **Suggestion rows** (`wait_sale`, `basket_limit`, `budget_limit`, `overdue`, …) carry the first candidate in the policy's order, or for `variety` the most recently bought type (or, without a candidate, the most recently bought SKU), and show the tag's name.
- **No candidate:**
  - `unavailable`, with the `availabilityReason` of the most recently bought SKU, or "no live data"; for a `solo` tag, why its preferred product isn't a candidate: its `availabilityReason`, or what is missing ("pack size unknown", "no price", "no live data"), or "comes in a bigger pack than needed";
  - `size_unknown` when no SKU of g has a known size;
  - either way, no cart line.
- The chosen SKU, or a `variety`/`assorted` tag's allocation, is final for the run — amounts, caps and budget.

### 6.14 Discounts and stock-up modes
- **Sale:** `salePrice` set and `saleValidTill` date > e or absent. Show the end date on top-up lines. Only Rohlik's marked discount counts: 1 − salePrice ÷ originalPrice; unknown without `originalPrice`, never qualifying. Qualifies iff sale counts and discount ≥ `stockup_min_discount` (§11). Inflated regular prices may trigger unwanted top-ups; two removals pause (§6.12).
- **Waiting:** some plan row of this tag belongs to a cycle closed by a non-cancelled order and has both `stockup_units` > 0 and written stock-up > 0 (§6.7). Wait if that row's `sale_until` > e, or if undated and its order was placed <7 days before t. Keeping or removing the top-up makes no difference. Same-cycle re-runs don't start a wait and need no new write; failed or budget-zero top-ups don't start one either. Another SKU, new end date or months-long sale doesn't override the wait; buy only the due need on a qualifying sale meanwhile.
- **Modes:** only long-life tags use them. After §6.11's gates, `always` buys regardless of sale using price only to rank; `on_sale` uses §6.13's qualifying pool (preferred SKU only for `solo`), with §6.10 amounts. Without a qualifying sale a due `on_sale` tag is only `wait_sale`.
- **Assessment:** at setup assess each long-life tag with n ≥ 3 and no mode. On its window lines require positive line price and positive gross base quantity before claims (`weight_kg` for weighed `kg`, else quantity × size using that line's text); require current `originalPrice` and size. Paid price per base unit = line price ÷ gross. Count a line as bought on sale iff paid price ≤ (1 − `stockup_min_discount`) × current originalPrice ÷ current size.
- Set `on_sale` iff **more than half the eligible gross quantity** was bought on sale; else `always`, including no evidence. Store on successful dry setup (§5.4); show evidence, e.g. "on_sale: 9 of 12 packs bought at least 35 % below today's regular price", for confirmation/correction (§8.2). Later, default an unassigned long-life tag reaching n ≥ 3 to `always`; never reassess a set mode. A later price increase or a free replacement merged into a paid line can look like a sale.
- **Value** of a top-up: saved_czk = Σ stockup_units × (originalPrice − salePrice), and extra_spend_czk = Σ stockup_units × salePrice, over the line's SKUs.
- **Budget** (stock-up parts only; normal parts are never limited):
    - sort the top-ups by saved_czk, descending (ties: tag name, then `tag_id`);
    - accept while Σ extra_spend_czk ≤ `stockup_budget_czk` (1000);
    - trim the first that doesn't fit to the largest whole stock-up units that fit, then stop. A spread line trims its last-allocated stock-up units first. A top-up trimmed to zero keeps only its normal part; for a tag that isn't due, that leaves the suggestion `budget_limit` (§6.11).
- **Plan rows** keep `normal_units` and `stockup_units` separately, and a top-up's `sale_until`. All of a tag's rows share its reason: `stockup` for a top-up of a tag that isn't due, otherwise `due`.

### 6.15 Cart ownership, edits and writes
**Before planning:**
1. **Cycle.** Find the current cycle's runs and their last run L (§6.6). For this, a crashed `writing` run provisionally owns, per SKU: the `agent_owned` stored by a confirmed write or a skip (§5.4); else max(0, target − user_owned_before) for a SKU it meant to change; else before_qty − user_owned_before. With no run in the cycle, nothing is agent-owned.
2. **Recovery.** If the newest non-dry run is `writing`, it crashed. Finalise it now, in one transaction. Let x = the units of the order matched to it if one has closed its cycle, otherwise the current cart.
   - A SKU with a stored `after_qty`, from a confirmed write or a skip just before writing (§5.4), keeps the `after_qty` and `agent_owned` stored then. A confirmed write reached the cart and a skipped SKU kept its state, so any later difference is the user's edit, and edit detection (step 3) sees it: a removed top-up still counts as added (§6.12) and starts its wait (§6.14).
   - Another SKU the crashed run meant to change (target set and ≠ before_qty): after_qty := x[s], and agent_owned[s] := clamp(x[s] − user_owned_before[s], 0, max(target[s], before_qty[s]) − user_owned_before[s]). Recovery is exact only for confirmed writes and skips: an unrecorded outcome is inferred from the cart, so a line the user removed after such a write can come back once (accepted).
   - Any other SKU: after_qty := before_qty[s], and agent_owned[s] := before_qty[s] − user_owned_before[s]. The crashed run never touched it, so any difference from x is the user's edit, and edit detection (step 3) sees it.
   - state := `done`, recovered := 1; `finished_at` stays NULL.
3. **Edit detection**, skipped while a checkout is pending:
   - Each s with L.agent_owned[s] > 0 and cart[s] ≠ L.after_qty[s] was edited, by the user or by the agent at the user's request (§1.3).
   - It gets a `run_edits` row, and agent_owned[s] := 0. The row's proposal_run is s's **proposing run**: the latest run of the cycle, up to L, with a `due` or `stockup` row for s, or L when there is none. So a later edit of a locked tag's line still points at the run that proposed it (§6.7).
   - The **locks** are the edits detected by the current cycle's runs whose proposal run is also in the current cycle. A locked tag isn't proposed, and its lines are left untouched until the cycle closes.
4. **Ownership.** agent_owned[s] = L.agent_owned[s] for unedited s, and user_owned[s] = cart[s] − agent_owned[s] (at least 0).

**Targets:**
- a SKU with a `due` or `stockup` plan row: user_owned[s] + normal_units + stockup_units;
- a SKU agent-owned by L whose tag isn't locked or left as it is (§6.11 rule 3) and that has no such row: user_owned[s]. This removes, for example, an `on_sale` line after its sale has ended;
- no other SKU gets a target, so suggestions and unavailable rows never reach the cart.

**Write protocol:**
1. Commit the run as `writing` (§5.4).
2. Re-read the cart once. For each tag the run means to write (one with a SKU whose target ≠ before_qty): if any of its SKUs changed since the planning read, every SKU of the tag is skipped, so a shared need is never half-written. A skipped SKU gets after_qty := before_qty and agent_owned := before_qty − user_owned_before, its previous ownership. Each changed SKU gets a `run_edits` row, with its proposing run found as in step 3 but up to this run, or this run when there is none, so the tag is locked for the cycle, even when the line was absent before. These are stored in one transaction before the first write (§5.4). A change to any other tag is left to the next run's edit detection.
3. For each other SKU whose target ≠ cart[s]:
   - line present → `update_cart_item(s, target)` (target 0 only when user_owned[s] = 0);
   - line absent → `add_items_to_cart` with the target units; `update_cart_item` can't create a line (V4).
4. After a write error or timeout, never retry blindly:
   - re-read the cart, and continue if s already reached its target;
   - otherwise retry once: `update_cart_item(s, target)` when the line is present, `add_items_to_cart` with the missing units when it is absent, and `update_cart_item` when the re-read failed too, since it never adds on top of an unknown line;
   - if that fails too, report s. The retry's error decides: continue with the next SKU when it concerned s (e.g. sold out); stop writing on a transport or authentication error.
   A write is **confirmed** when Rohlik reports success or a re-read shows s at its target. Each confirmed write stores at once, in its own transaction (§5.4): after_qty[s] := target, agent_owned[s] := clamp(target − user_owned_before[s], 0, max(target[s], before_qty[s]) − user_owned_before[s]).
5. Re-read the cart. Every `run_cart` row without a stored after_qty (§5.4) gets one: before_qty when the run attempted no write to s, else the re-read cart, since a write that wasn't confirmed has an unknown outcome. Its agent_owned[s] = clamp(after_qty[s] − user_owned_before[s], 0, max(target[s], before_qty[s]) − user_owned_before[s]), with target = before_qty when NULL. Lines already at their target, locked lines and user-only lines keep before_qty, so a re-run that writes nothing keeps the agent's ownership. The re-read never replaces a known value: where the cart differs from after_qty, the user changed it during the run, and the next run's edit detection (step 3) sees it. These values are stored when the run is finalised as `done` at its end (§5.4, §7.1 step 13); every `run_cart` row of a `done` run then has non-NULL `after_qty` and `agent_owned`, which the engine asserts. A failure before that leaves the run `writing`, and step 2 of the next run recovers it.

A re-run with unchanged inputs makes zero writes. Residual risk (documented): an edit made in the app between the re-read and the write can still be overwritten, because the API has no conditional writes.

### 6.16 Minimum order and totals
- **After writing:** take the cart total from `get_cart` (`data.totalPrice`). If it is below `minimalStandardOrderPrice`, warn with the shortfall and Xtra's `orders_without_min_remaining`. The engine never adds items to reach the minimum.
- **Dry runs** report the observed cart total and, separately, the **projected** total.
  - projected = observed + Σ (target − cart) × unit price, over the SKUs with a target.
  - Unit prices come from product details, which the run reads for every cart SKU too (§7.1 step 8): `salePrice` when its sale counts, else `originalPrice` (not the per-kg `unitPrice`). A SKU without live details is left out, and the summary says the projected total is incomplete.
  - Planned removals and reductions therefore count, and the minimum-order check uses the projected total.

## 7. Runs

7.1 `run [--date YYYY-MM-DD] [--dry-run]` steps:
1. Acquire the lock; load `auth.json` and config.
2. No valid session → status `auth_required`.
3. Read `get_user_info().id`, then open and migrate `<account_id>/replenish.db`. If the ID differs from the last account in `auth.json`, add the note "different account than last time" and update `auth.json`.
4. Read the cart and upcoming orders, sync delivered orders, and resolve vanished orders (§6.1). If any of these reads fails, the run fails.
5. Fewer than 3 delivered orders in the last 183 days → status `insufficient_history`; the summary says how many exist and that 3 are needed. Stop.
6. Any SKU in history, upcoming orders or the cart that is still waiting for tags → status `needs_tags`. Stop. Product details are read for the listed SKUs first. Each listed SKU shows:
   - sku, name, latest text and weighted flag;
   - the parsed unit and size, or null. When the text doesn't parse, it shows a hint from price ÷ `unitPrice`;
   - times bought and last bought;
   - what it was bought together with in at least 2 orders, at most 8, most frequent first: product tags, and products still waiting for tags by name, so that the first run, when nothing is tagged yet, has co-purchases too;
   - its order-line texts when they differ from the latest one, e.g. "'2 l' in 3 orders, '500 ml' now": a pack that changed size, or a text that was wrong (§10.4). Texts that parse to the same size count as the same, and weighed products are never listed: their line text is that delivery's piece weight.
7. Resolve cycles (§6.6), recover a crashed `writing` run (§6.15), then find ownership at close, edits and user-owned quantities (§6.7, §6.15).
8. Read details in batches of up to 20 IDs for every SKU of a tag with n ≥ 2 or managed long-life (§6.11), plus every cart SKU. Apply §4.4; total failure stops the run at stage `details`, before any write.
9. Replay misses (§6.12), set modes (§6.14), guess preferred products on setup only (§6.13), then plan (§6.4–§6.14).
10. Switch to a dry run when:
    - there is no `setup_completed_at`: this is the first run, and it gets the setup report (§8.2);
    - a checkout is pending or in progress (§6.6): the run gets its banner.
11. Unless dry: apply the §4.2 remaining-token-lifetime check **at the start of the write phase**; if it passes, write (§6.15).
12. Check the minimum order (§6.16) and read the checkout link; a failed link read is only a warning, which the summary shows.
13. Render the summary (§8.1) and finalise the run in one transaction (§5.4): the final cart state of §6.15, the assessed stock-up modes, the guessed preferred products and, for a first run, `setup_completed_at`. Release the lock.

A run that stops early — `insufficient_history`, `needs_tags`, `auth_required` at step 11, or any error before its write-ahead commit (§5.4), unexpected ones included — is stored as `failed`, together with every upcoming order it read, even when a later read of the same step failed. A run that fails after that commit stays `writing`, and the next run recovers it (§6.15).

7.2 A dry run writes nothing to the cart; this covers `--dry-run`, every first run, and a pending or in-progress checkout. It is stored with `state = 'dry'` and, apart from its upcoming-order observations and the stock-up modes and preferred products it set, ignored by §6.6–§6.15.

7.3 **Tagging handshake.** On `needs_tags`, write one JSON array `[{sku, product_tag, policy?, base_unit?, storage_tag, stockup_mode?, units_per_pack?, preferred?, ignore?}]`, using §10.4 for assignments:
- Give a product tag and seeded storage tag unless ignoring. New product tags need `policy` and `base_unit`. For existing tags, ignore supplied equal values and reject different ones (use `tags set`); likewise for optional `stockup_mode` (§5.3). Give a mode only when the user stated it.
- Supply `units_per_pack` as §5.3 requires (numeric in the tag's unit, or explicit null if undetermined). `preferred: true` designates a `solo` preference: two for one tag, new or existing, are rejected; exactly one for a new `solo` tag, never with `ignore`, and on an existing tag only with `--source user`.
- Run `tags apply <file>`. The engine maps names to immutable IDs and creates new product tags as needed. Fix any validation errors, then re-run `run` with the same options.

7.4 **Expected runtime:** the first run takes up to ~3 minutes (a 12-month history sync and ~300 product lookups); later runs take under a minute. The very first command on a machine also waits for uv to provision Python and the locked packages. `SKILL.md` tells the agent to allow for this.

## 8. Output

8.1 **Summary.** Markdown rendered by the engine in English, with product names as in Rohlik (followed by the pack text in brackets where two products of a tag share a name), and presented verbatim. It is short by design: in a writing run the cart itself shows what was added, and `data` (§8.3) keeps every plan line with its reasons, so the agent can answer "why X?" on request.

**Header:** one line with T and its source ("your date", "earliest slot" or "tomorrow, no slot found") and the assumed next delivery, T + C; then banners for: dry run; checkout pending; checkout in progress; different account; vanished orders; overdue deliveries.

**Sections**, in this order, omitting empty ones:
1. **Would add** (dry runs only, since the cart doesn't show them): product · quantity, one line each, top-ups marked.
2. **Topped up on sale** (`on_sale` tags): one line per tag: product · top-up quantity · Rohlik's discount · "until <date>". Without it, a bigger-than-usual line would look like a mistake; removing it counts as removing a line (§6.12) and starts the sale's wait (§6.14).
3. **Suggestions (not added):** product · reason: "bought twice in 6 months", "running low — waiting for a sale", "not bought for 9 weeks (usually every 4) — check your stock" (a reminder, §2), "on sale −40 % — skipped: stock-up budget reached", "pack size unknown: <product>", "size in another unit: <text>", "basket limit reached", "unavailable: <Rohlik's availability text>" for a tag that wanted a line but has no candidate, and "couldn't check today — kept as it was" (§6.11 rule 3).
4. **Reminders** (§2): a paused tag, "Paused: milk — removed twice; buy it once, or ask me to add it, and I'll resume"; a type dropped from a `variety` mix: "Gouda 48+ dropped from sliced cheese — removed twice; buy it once and it's back". Also the one-time notices (§2): a type that left a `variety` mix ("Goat cheese slices left the sliced-cheese mix: not bought for 6 months"), and a long-life tag with a stored mode that dropped out ("toilet paper dropped out: not bought for 12 months — buy it once and it's back"). Also as a reminder, a `solo` tag that couldn't buy its preferred product (§6.13): "eggs: Pohodová L unavailable (Vyprodáno.) — Milujeme M instead; name another to change it".
5. **Check these tags** (only when the agent tagged products since the previous run, or the 1 → 2 migration set preferred products: then it lists every `solo` tag with its preferred product, except those the user named himself, in every run until a non-dry run finishes normally, which clears `preferred_check`). The user's own corrections are never listed back to him: grouped by storage tag, each tag with its policy (for `solo`, its preferred product), its stock-up mode if long-life, "counted in pieces" or "by weight" if it has weighed products, and its new products, e.g. "Chilled — yogurt fruit (variety): Hollandia blueberry, Hollandia raspberry"; also possible wrong merges, i.e. SKUs of one tag bought together in at least 2 orders (except `variety` and `assorted` tags, whose SKUs are bought together by design). It ends: "Tell me if any is wrong; otherwise they stay." (§10.2 step 5).
6. **Warnings:** the minimum-order shortfall and the Xtra exemptions left; skipped or failed writes; "planned for delivery on T — re-run with `--date` if you pick another day", and without a free slot §6.5's "no free delivery slot in the next 4 days" or "couldn't read the delivery slots for N of the next 4 days"; a checkout link that couldn't be read.
7. **Totals:** the cart total from Rohlik (for dry runs, the observed and the projected total); top-up spend and savings.
8. **Checkout link.**

8.2 **Setup report** (first run). The engine writes the full report to `<account_id>/setup-report.md` in the data directory and returns its path as `data.report_path`; `summary_md` carries a compact version that links to it, since the full report runs to several hundred lines. The full report, shown before the plan:
- **What tags are**, in plain words:
  - a tag is a need, not a product, and products in one tag are interchangeable for the household;
  - usage and purchases are counted per tag;
  - the skill picks products within a tag by its policy: `cheapest` always takes the cheapest available one; `solo` takes your preferred product, whatever else you buy now and then, and the cheapest available one only when it is unavailable — guessed where one product makes up over 40 % of a tag's purchases and costs more than the others you bought; `variety` mixes the types you eat from one shared slot, such as sliced cheeses, in your recent proportions; `assorted` takes one each of the several cheapest, for things you buy a few kinds of at once, such as pasta shapes;
  - "same use" matters: a 1 kg curd bucket for baking and 250 g tubs for eating are different tags;
  - a wrong grouping causes wrong substitutions and quantities;
  - a tag that is too narrow may never reach 3 purchases, and is then never added.
- **Stock-up.** Short-life tags are bought one delivery at a time. Long-life tags (every product keeps) have a stock-up mode, guessed from the prices you paid over the last 12 months:
  - `always`: when it runs low, your usual batch (your average purchase) is added, whatever the price;
  - `on_sale`: on a sale of at least 35 %, it is topped up to your largest purchase, once per sale; when it runs low without one, you only get a reminder.
  Each guessed mode is shown with its evidence in the mapping below; tags that qualify later default to `always`. Every order counts, whoever filled the cart: when a quantity is wrong, change it in the cart, and the skill learns from that order.
- **Full mapping, grouped by storage tag:**
  - within each storage tag (with its stock-up flag), the product tags by how often they are bought, each with its policy (for `solo`, its preferred product, and for a guessed one its evidence, §6.13), its stock-up mode and evidence if long-life, "counted in pieces" or "by weight" if it has weighed products, and its products (name, pack size, times bought);
  - highlighted: multi-product tags, `solo`, `variety` and `assorted` tags, possible wrong merges, unknown pack sizes, order-line texts that differ from today's (§7.1 step 6), and ignored SKUs.
- **How to correct**, by telling the agent:
  - split, merge or rename a product tag;
  - move a product;
  - change a policy, a `solo` tag's preferred product, a stock-up mode, or a product's storage tag;
  - count a tag's weighed products in pieces or by weight;
  - group types eaten from one shared slot into a `variety` tag, or kinds bought several at a time where only the price matters into an `assorted` tag;
  - edit a storage tag's stock-up flag;
  - ignore a product;
  - mark a product tag "never".
- **History:** depth and cadence; how many tags will be added when due, suggested or ignored.
- **Backtest** on the user's own history (§13.4), with a one-line interpretation, e.g. "about half of what I'd add you bought that week; about 7 in 10 within two orders". Precision reads "n/a" when nothing was proposed.
- **The cart this run would have built**, in §8.1's sections ("Would add" first), marked "nothing was written".
- **Check these tags:** the report ends with every guess in one short list, each with its evidence in a few words: the `solo` guesses with their preferred products (§6.13) and the `on_sale` modes (§6.14). It asks the user, once, to confirm or correct them and the tags, policies and modes above; anything he doesn't correct stays (§10.2 step 5).
- **The compact version** (`summary_md`), grouped by storage tag like the full mapping: the header and banners; in full, the tags that can be added or suggested (n ≥ 2, or a managed long-life tag) and every flagged tag — multi-product, `solo`, `variety`, `assorted`, a guessed mode or preferred product, a possible wrong merge, an unknown pack size or differing order-line texts, an ignored product; for the other tags, a count per storage tag, e.g. "Chilled: 41 more tags, each bought once"; the history and backtest lines; the cart this run would have built; "Full report: <path>"; and the guess list and the tag check, which end it.

8.3 **Envelope.** Every command prints exactly one JSON envelope to stdout, in UTF-8, also when it fails unexpectedly (status `error`, stage `internal`):
```json
{"status": "ok|dry_run|needs_tags|auth_required|insufficient_history|error",
 "summary_md": "…", "data": {}, "warnings": []}
```
- `data` for `run`: T, C, plan lines, writes and totals; on the first run, also `report_path` (§8.2).
- `data` for `needs_tags`: the SKU list.
- `data` for `error`: `{stage, wrote, actions}`; `summary_md` says the same in words.
  - `stage`: the step that failed. For `run`, it is named after its §7.1 step (e.g. `lock`, `sync`, `details`, `write`); for other commands, it is the command;
  - `wrote`: whether a cart write was attempted before the failure. A run that failed after its write-ahead commit is recovered by the next run (§5.4, §6.15);
  - `actions`: at least one suggested action in plain words, e.g. "another run is in progress: wait for it to finish" or "Rohlik didn't answer: try again in a few minutes".
- `login` also prints its URL or code to stderr (§4.2).

## 9. CLI

`uv run replenish.py <command> [options]`. Test-only options:
- `--fixtures DIR`: recorded responses replace the MCP client;
- `--now ISO`: only with `--fixtures`, or in `backtest`.

| Command | Purpose |
| --- | --- |
| `login` | Interactive login (§4.2). |
| `run [--date YYYY-MM-DD] [--dry-run]` | One run (§7). |
| `tags list [--tag TAG]` | Product tags with their SKUs, storage tags, stock-up modes and, for `solo` tags, preferred products, plus the storage tags' attributes, as Markdown. |
| `tags apply FILE [--source agent\|user]` | Assign SKUs (and sizes) to tags in one transaction, creating new product tags. The agent uses `--source user` for the user's corrections. |
| `tags rename TAG NEW_NAME` | Rename a product tag; its `tag_id`, preferences and history stay. |
| `tags merge FROM INTO` | Move FROM's SKUs and preferences into INTO, then delete FROM; INTO keeps its policy, preferred product, base unit and stock-up mode, taking FROM's mode when it has none (§5.3). |
| `tags set TAG [--policy cheapest\|assorted\|solo\|variety] [--preferred SKU] [--stockup-mode always\|on_sale] [--note TEXT] [--base-unit kg\|l\|pcs\|m]` | Change a product tag's attributes; a base-unit change is validated against its SKUs, and `--stockup-mode` is rejected for a short-life tag. `--preferred` names one of the tag's SKUs and makes the tag `solo`; `--policy solo` needs a preferred product (§5.3). |
| `tags storage-set NAME --stockup yes\|no` | Set a storage tag's stock-up flag (the set itself is fixed). |
| `prefs never add\|remove TAG` | Maintain the never list. |
| `prefs cadence DAYS\|auto` | Override or reset the cadence. |
| `backtest [--csv DIR] [--raw-units]` | §13.4. |
| `status` | History depth, cadence, last run, owned lines, locks, paused tags, dropped types, and live precision and recall over the last 5 matched orders (agent lines kept; ordered tags that had been added). |

- TAG arguments accept a tag name or a `tag_id`.
- Every `tags` command that writes takes `--source agent|user` (default `agent`); `user` assignments are never overwritten by the agent (§5.3).
- Exit codes: 0 for `ok`/`dry_run`; 2 for `needs_tags`, `auth_required` and `insufficient_history`; 1 for `error`.
- Command summaries stay short: counts, naming at most 10 items (e.g. `tags apply` says how many tags it created and names the first 10). `tags list` flags a product whose order-line texts differ from today's (§7.1 step 6).

## 10. SKILL.md and tagging rules

10.1 **Frontmatter:** `name: rohlik-replenish`; description triggers on filling/preparing/restocking the cart, reordering usual groceries, tag corrections and standing preferences (never, sale-only, preferred product).

10.2 **Agent procedure.** Start each of stages 2–4 only after its predecessor succeeds. On failure stop, explain the stage, cause and options, and act only on the user's choice. Never bypass it by editing the cart or data files.
1. **User precedence.** Apply §1.3 to one-offs, carrying them out after the run; otherwise fill the cart autonomously.
2. **Dependencies.** Check `uv --version` against the minimum in `SKILL.md` (oldest that reads the lock). If missing/older, give the exact OS-specific command for Astral's official, user-local install/update without administrator rights. On consent install and continue, by full path if necessary. uv provisions Python and locked packages on first use; allow §7.4's runtime.
3. **Run.** Use `--date` for a named delivery day, `--dry-run` for preview. On `auth_required`, run `login` with visible output, direct the user to finish routine browser login, then retry with the same options. On `needs_tags` (any run), complete §7.3; on `insufficient_history`, present the summary and stop. On `error`, report stage, write status and actions (§8.3); if uv produced no envelope, report its error output and suggest actions.
4. **Present.** Show `summary_md` verbatim, without recomputation, reordering or omission; at most two sentences of commentary. Answer "why X?" from `data`; link `data.report_path` if present. After a writing run only (`data.dry_run` is false), ask in one line to check each item's count in the cart before checkout: the changed counts teach the engine.
5. **Tag check.** When the summary ends in "Check these tags", ask only that question. Apply each correction with `tags … --source user`; silence leaves the tags unchanged. After the first (dry setup) run, run again with the same options once the user answers or says to go ahead.
6. **Corrections.** Use `tags … --source user` for tag corrections, `tags apply` with `units_per_pack` for unknown/mismatched sizes; show the result with `tags list --tag`. For a standing preferred product P, move P to X first if needed (`tags apply --source user`), then `tags set X --preferred P --source user`; explain a `variety`/`assorted` mix will end. For a product never seen in orders or cart, explain it can be chosen once seen and offer to add it this time. A one-off is not a preference. Use `prefs never add` for "never order X"; `tags set X --stockup-mode on_sale|always --source user` for long-life sale-only/always requests. Explain that short-life tags cannot wait for sales.

10.3 **Authorization.** Invoking a non-dry `run` authorizes its planned cart changes. The agent MUST NOT check out, reserve slots, touch data files (including the database), compute quantities, ask which products/quantities/variants to buy, or change the cart on its own initiative. Only explicit user requests permit independent cart edits (§1.3). The failed-stage choice, count reminder and grouping check of §10.2 are not purchase decisions.

10.4 **Tagging contract.** `reference/tagging.md` MUST state the following rules and give the agent examples:
- Group a household need, not a brand: merge substitutes for the **same use**; split products bought together or for different uses. When unsure split. Only at the user's request group shared-slot types as `variety` or several price-driven kinds as `assorted`.
- Use short lowercase English names, never brands or pack sizes. Include distinguishing type, fat %, flavour, cut, size class, decaf, lactose-free or organic as relevant; never omit a required claim (e.g. gluten-free).
- Default `cheapest`; use `solo` when the specific variant matters. For a new `solo` tag mark the user's named product, else the most-bought one, as `preferred: true`. Only the user changes an existing preference. The first run's guesses (§6.13–§6.14) are for the tag check; the agent sets a long-life mode only on explicit instruction. Never overwrite user assignments.
- Choose `kg`, `l`, `pcs`, or `m` for products priced per metre. When the household eats or uses each piece of a weighed product whole, one at a time (loose fruit, peppers, cucumbers), use `pcs` irrespective of weight; a bunch/pack gives its piece count as `units_per_pack`. Use `kg` for other weighed goods (vegetables cooked by weight, meat, fish, deli, cheese) and tags mixing loose pieces with bags/packs.
- Assign storage **per SKU**, not per need: fresh dairy `chilled`, UHT milk `dry`, frozen goods `frozen`. Fresh and frozen may serve the same use. Ignore non-products (catalogues, deposits, gifts) with `ignore: true`.
- **Pack grammar** (§6.2): a number (`.` or `,` decimal) followed by `g`, `kg`, `ml`, `l`, `ks` or `m`, and nothing else; ignore prefixes like `cca`; `N x size` and `N× size` multiply; spaces are optional: `2 x 100 g` = 0.2 kg, `6×1,5l` = 9 l, `cca 190 g` = 0.19 kg, `308,8 m` = 308.8 m. `80 mytí` does not parse. Resolve only null or differently-unitized sizes, from the name/text in the tag's base unit, else explicit null (§7.3). Display differing historical texts (§7.1 step 6); do not override a possible pack change unless the name or user establishes the right size.

## 11. Configuration

`config.toml` (optional) holds only the user's preferences:

| Key | Default | Used in |
| --- | --- | --- |
| `stockup_min_discount` | 0.35 | §6.14 |
| `stockup_budget_czk` | 1000 | §6.14 |

All other engine constants are fixed by their governing rules (§§4, 6–7, 9); only the backtest may vary them through its own options.

**Storage tag seeds**, inserted by the schema migration; the flag is editable with `tags storage-set`:

| Storage tag | `stockup_eligible` |
| --- | --- |
| bakery | 0 |
| fresh-produce | 0 |
| chilled | 0 |
| fresh-meat-fish | 0 |
| frozen | 1 |
| dry | 1 |
| drinks | 1 |
| drugstore-household | 1 |
| pet | 1 |
| other | 0 |

## 12. Safety and robustness

- **Fail closed.** Test the client-wrapper allowlist (§4.3). Orders/cart, vanished orders, missing live data and unknown sizes follow §§4.4, 6.1–6.2 and 6.11: inability to read is not permission to remove or add.
- **Cart safety.** Never clear the cart, lower user-owned quantities or write during dry runs (including setup). §6.15 controls convergence, idempotence and crash recovery; §5.1's process lock covers each whole command. Errors follow §8.3; action requires consent (§10.2).
- **Upgrades.** Older engines refuse newer schemas; migration is one-way (§5.1). README tells users to copy `replenish.db` before the first run with a newer schema and to make it dry if the migration fills choices for review (§8.1). The engine never restores a copy.
- **Privacy and determinism.** Never store/log raw responses or personal profile fields. Secrets belong only in the keyring (§4.2). Inject `now`; use §6.0 day arithmetic, §3.3 ordering and §8.3 UTF-8 output.

## 13. Testing and acceptance

13.1 **Unit acceptance:** test every rule and its boundaries. The closed-form need must match an independent search over purchase quantities in randomised cases. At fixed 3:2:1 weights, every type is bought within 10 percentage points of its share over 60 one-unit decisions; at equal weights with 300/150/400/200 g packs, every type is still bought over 60 one-unit decisions. Use the engine API for durable state (§5.1). Test the 1 → 2 migration on a real database produced by the version-1 engine.

13.2 **Fixture acceptance:** exercise complete runs through a fake MCP client serving anonymised recorded responses (delivered/upcoming orders, details, cart, slots and user info). Assert the plan, **exact** cart writes and rendered summary sections, including failure paths, without a real account.

13.3 **Closed-loop acceptance.** Drive the real engine against a fake Rohlik for 104 weekly cycles after 26 weeks of manual history. Give the synthetic household known per-tag consumption: fresh goods; two weighed tags with ±15 % piece-weight variation (one eaten by weight in kg, one whole in pieces); `variety`, `always` and `on_sale` (40 % sale for 2 weeks every 6). Consume a delivery only from its delivery date. Use independent random streams per tag and purpose.

Measure each tag in 26-week blocks: bounds apply to the blocks after the first, reports to every block. Unless excepted below, units bought must be within −20 %/+30 % of consumption, with at most 3 shortage days per block. For kg-weighed goods **report** shortage days instead of bounding them; still bound purchases. Where the user trims, bound average stock by max(1.5 cycles, 1 unit + 0.5 cycle) for short-life, usual batch + 1.5 cycles for `always`, MAX + 1 cycle for `on_sale`. Untrimmed stock has no bound: learned rates and accepted round-ups need not converge to true consumption.

A **correcting user** checks at each cart (their own order in history). If stock won't last to the next delivery, raise/add the line to cover the need. If they went without since the last check, cover both the next need and what they missed, crediting any surplus already in the line. Trim excess to the stock bound, never below that catch-up amount. Report raised, trimmed and manually added lines and buys of paused tags per behaviour and block.

| Behaviour | Acceptance and exceptions |
| --- | --- |
| A (accept all): accept agent lines only | No tag pauses. In the fractional-rate, ±30 % daily-noise check, every tag must buy ≥80 % of consumption in every measured block; don't assert shortage days there. |
| C (correct): adjust as above | Apply stock, shortage and purchase bounds. |
| D (impulse): C plus one unit of each tag every 5 weeks regardless of stock | Only the shortage bound: extras raise the learned rate. |
| E (growth): correcting user, demand doubles at week 52 | Bound purchases from the second block after the change. Allow 10 shortage days in the change block; for long-life tags allow 10 in each of the two blocks after the change. Assess `on_sale` in A, C and G, not E: a larger top-up may need the user's correction. |
| G (decline): correcting user, demand halves at week 52 | Delete every agent line of the tag while stock covers 2 weeks; buy a paused tag when it runs out. Bound purchases from the second block after the change. |
| H (sales stop): A, `always`, 2 units/week, sales stop at week 30 | Quantity must not depend on sales. |
| V (shared slot): A, 3 types, 3 units/week total, initial mix 3:2:1 | Count shortages on total slot stock. Every block buys all types, each within 10 percentage points of its starting unit share. |
| V-C (extra choice): V plus 1 unit to a line in half the orders | Every type with ≥10 % initial share is still bought each block. |
| V-G (reject a type): V, delete one type on every offer and correct the others as in C | Drop the type within 2 offers; never pause the tag. |

**Why these bounds.** Four-year single-unit trials: resetting on every order overbought `always` by 23–38 %; without resets, doubled consumption needed correction every order rather than ~20 corrections then none. Averages without a balance bought 60–119 % of consumption. Rounding top-ups down exhausted `on_sale` purchases in ~2 years; rounding up bought 0.92–1.15 of consumption. Replaying all days at today's rate also decayed purchases to zero; daily rates bought 0.99–1.05 at noisy 0.3–3.3 units/week.

Accept-all doesn't correct inherited bias or unit rounding: rice at 1.10 of consumption grew from 4.5 to 7.2 cycles in two years, coffee from 9.7 to 14.1 (ratio 1.23), cheese at 1.17 after rounding 2.001 to 3. Count actual orders and let trims correct both errors, not an agent-only adjustment. Resets can't see retained buffers (~1.4 cycles), and a unit after a demand drop can exceed 1.5 cycles.

For kg-weighed goods, learning 1–4 % low can leave grams missing before delivery despite buying 0.95–1.08 of consumption. Across 20 draws the 3-day bound failed for one piece/week in 7 accept-all draws (worst 13 days) and 10 correcting (worst 6); at ~8 pieces/week, in 18 (worst 18) and 4 (worst 5). In pieces, shortages never exceeded one day. A half-day margin reduced the potato-like failures to 0–2 draws but left 2–3 weeks of stock for a one-piece tag and raised trims from 4 to ~16 in 18 months. Hence whole produce in pieces, no kg margin, and reported rather than bounded kg shortage days.

13.4 **Backtest** (`backtest`, also used by the setup report).
- **Data:** replay the cached history, or `--csv DIR` with the dataset of §15 loaded into an in-memory database, each order evaluated as of its delivery date.
- **Conventions:**
    - every delivered order delivered at least 183 days after the first one is evaluated at e = T = its delivery date (the CSV has no order times), using the orders strictly before it, at tag level only;
    - P = the tags that would be **added**: due, n ≥ 3, not paused. Suggestions are reported separately. In the backtest only, a tag the model would add that the order lacks counts toward its pause heuristic (the engine's real miss rule needs agent cart lines, which a CSV replay has not). The CSV's sale columns are empty, since Rohlik's order lines carry no sale markers, so every long-life tag is treated as `always` and only the due signal is measured, not quantities or top-ups;
    - an order's spend = the sum of its line prices.
- **Metrics,** macro-averaged over orders, with A_k = the tags in O_k:
    - proposed tags per order;
    - precision, same order = |P ∩ A_k| ÷ |P|, skipping orders with an empty P;
    - precision, this or next order = |P ∩ (A_k ∪ A_{k+1})| ÷ |P|;
    - recall, lines = |P ∩ A_k| ÷ |A_k|;
    - recall, spend = the spend of O_k's lines whose tag ∈ P ÷ O_k's spend.
  If no order qualifies, say that more history is needed.
- **Units:** native units by default; `--raw-units` uses size 1 for every SKU (raw sale quantities), to separate unit effects from model effects.
- **CSV loader:**
    - tag names are lowercased and cut to 64 characters (one name in the provided dataset has 65);
    - sizes come from `textual_amount` by §6.2; `products.csv`'s `base_unit` and `base_amount_per_pack` are informational;
    - a tag's base unit is kg if any of its SKUs is weighed, else the majority unit of its parsed sizes. The provided dataset's tags predate §10.4's rule for loose produce, so the loader keeps every weighed tag in kg;
    - a tag whose SKUs don't share one unit is loaded in raw sale units;
    - `storage_class` maps to storage tags: `chilled-dairy` and `chilled-other` → `chilled`, `dry-canned` → `dry`.
- **Acceptance** on the provided dataset:
    - report all metrics; they SHOULD be at least the baseline minus 3 points;
    - the baseline comes from the reference script `proxy_backtest_v11.py` (raw sale quantities) on the provided 44-order dataset: 13.5 tags per order, precision 48 % (same order) / 65 % (this or next order), recall 28 % of lines and 28 % of spend;
    - a larger shortfall MUST be explained in the delivery notes, together with the `--raw-units` result.

13.5 **Determinism.** Two runs on the same fixtures and `--now` produce byte-identical `data` JSON, except `data.report_path`, which names the data directory; the report files themselves are byte-identical.

13.6 **Live acceptance** is with the user after review. With uv missing, stop at dependencies and suggest user-local installation; only on consent install and continue to `login`. Setup writes nothing, groups its report by storage tag and ends with the tag check. The next run fills the cart, omits added lines from its summary and asks the user to check counts. An immediate re-run writes nothing; a removed line stays removed through two further runs; two removals of the same agent line in separate orders yield a pause in `status`. A version-1 database migrates to 2, the next run shows `solo` tags and their preferred products, and after "make Pohodová L my eggs" the next writing run buys Pohodová L.

13.7 **Fixture recorder.** A committed recorder and anonymiser (`tools/record_fixtures.py`) captures read-only responses and strips names, e-mails, addresses, phones, courier and payment fields, so fixtures can be regenerated.

## 14. Verification items

Resolve open items by read-only checks before relying on them. Record findings under their stable IDs in the [Rohlik API notes](../skills/rohlik-replenish/reference/rohlik-api-notes.md). Write calls happen only in an explicit non-dry `run`.

| Open item | What to establish |
| --- | --- |
| V3 product details | Confirm live PREORDER fields and replenishment time (§6.13). |
| V5 upcoming placement | Do upcoming orders carry `orderTime`? If so remove the placement inference, reference run (§6.6) and their tests. |
| V8 cart added to placed order | Without modifying an order (§1.4), check only whether a separate order ID is created. If so it is an ordinary order, not a checkout-pending lapse (§6.6). |
| V9 checkout publication | If upcoming publication is immediate, remove checkout-pending, its banner and tests (§6.6). |
| V10 delivery handoff | Does an order leave upcoming at the same moment it appears as delivered? |
| V11 price fixation | Check a sale ending between checkout and delivery. §6.14 assumes checkout; if delivery fixes the price, require the sale to last through T. |

## 15. Deliverables

```
rohlik-replenish/
  SKILL.md
  README.md                      installing uv, login, commands, data directory, upgrading (§12)
  replenish.py                   entry point with a PEP 723 header (bounded pins)
  replenish.py.lock              uv lock --script
  engine/                        modules
  reference/tagging.md
  reference/rohlik-api-notes.md  V1–V11 findings
  tools/record_fixtures.py       fixture recorder + anonymiser
  tests/  tests/fixtures/
```
- **Tests** MUST run on the locked dependency versions. Export the lock with `uv export --script replenish.py` to a pinned requirements file (committed, and regenerated whenever the lock changes), then run `uv run --with pytest --with-requirements <that file> pytest`. Passing `--with-requirements replenish.py` would resolve versions afresh and ignore the lock.
- **Backtest dataset**, used by `--csv DIR` and provided with the spec together with `proxy_backtest_v11.py`: all 44 orders delivered from 2025-10-07 to 2026-10-26, with 1,040 lines and 363 products.
  - `purchases.csv`: order_id, delivered_date, product_id, product_name, quantity, unit, unit_price_czk, line_price_czk, sale_indicator, original_price_czk, textual_amount, weighted;
  - `products.csv`: product_id, product_name, tag, storage_class, base_unit, base_amount_per_pack, orders_count, total_spend_czk;
  - `orders.csv`: order_id, delivered_date, total_price_czk, line_count. `total_price_czk` is the amount paid **after credits**; four orders were mostly paid with credits.
- **Column meanings:**
  - `tag` is the SKU's product tag, and `storage_class` its storage tag;
  - `quantity` is in sale units (pieces for weighed products);
  - `textual_amount` is that delivery's text (per piece for weighed products).
