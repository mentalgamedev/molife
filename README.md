# MoLife

MoLife is a small daily XP game from the deeply dubious civic ecosystem of **Crestfallen**, allegedly powered by **mo.les.tech**. It turns everyday tasks into a daily challenge without requiring every part of life to receive attention every single day.

## Core loop

1. Do reusable **Actions** or clear temporary **One-offs** to deal **Damage**.
2. Each attack has a base Damage value.
3. One category can be marked **FOCUSED** directly in Track-o-Tron. Its Action damage is divided by the global Focus factor, so that area demands more real activity.
4. Reduce today's **Dark Doppelgänger** to 0 HP.
5. A victory awards exactly **20 Victory XP** once for that calendar day.
6. Receive an official *Crestfallen Daily* battle report.

There are no mandatory categories. A work-only day is valid, and repeating the same category no longer changes its damage. Damage after defeat is retained as **overkill** but never awards extra Victory XP.

The interface treats this as a finite daily fight, not an endless self-improvement meter: Dark Doppelgänger gets one prominent fighting-game HP bar, HP never drops below 0, and anything after the victory is optional.

### Fixed daily enemy strength

The configured enemy HP is the exact strength of every new Dark Doppelgänger. MoLife no longer ramps enemy HP upward with victories. Today's max HP is snapshotted when the fight begins, so changing difficulty in Settings affects the next daily fight and never rewrites the current one.

## Progression

MoLife tracks three different kinds of progress:

- **Level / Victory XP** — permanent progress from successful daily fights. Each victory awards 20 XP, and action grinding cannot inflate Level directly.
- **Street Cred / Rank** — consistency over the rolling last 30 days. A victory counts; overkill does not.
- **Streak** — consecutive victorious calendar days, plus the best streak.

Current ranks:

- Nobody
- Low-Life
- Hustler
- Thug
- Gangsta
- Kingpin
- Head Honcho


## Tenacious & Phat Ed's Pawnshop

Actions can be marked **Required for victory**. Repeatable actions can also define a **Required repetitions** count of 1–1000; **Daily** actions always require exactly one completion. At the start of each daily fight, MoLife snapshots each required action together with its required count. Changing those settings later affects the next daily fight rather than rewriting today's rules. Deleting an action removes it from today's snapshot so a fight can never become impossible.

While any required repetitions remain unfinished, Dark Doppelgänger is **TENACIOUS**. Normal action and combo damage can still accumulate, but it cannot finish the fight: once lethal damage has been reached, the displayed HP is held at 1 until all required repetitions have been completed. Track-o-Tron shows per-action progress such as **REQUIRED · 1 / 3**, keeps unfinished required actions at the top of their category, and visually marks them with a gold treatment. If the last outstanding requirement is completed after lethal damage is already banked, the enemy immediately goes down.

A lethal item from **Phat Ed's Pawnshop** can bypass Tenacious. Using an item does not switch Tenacious off globally; the item simply ignores the 1 HP survival rule for its own hit. Item use is explicit, consumes the item immediately, and records an immutable item transaction.

Victories can generate a mystery Pawnshop crate. Each newly defeated day rolls once at a 50% drop chance, but no new crate is issued while the player already carries 8 or more items. The roll is persisted for that day, so undoing and re-defeating cannot reroll it. Existing migrated inventories over the cap are never deleted; new drops resume after the inventory falls below 8.

Current item pool, preserving the same rarity/damage ladder as the old contraband system:

- **MoLight Pro** — 10 base DMG
- **Cosmic Laser Gun** — 20 base DMG
- **Flash Tube** — 25 base DMG
- **Light Rabbit Launcher** — 30 base DMG
- **Sunflower Beam** — 35 base DMG
- **Light Sword** — 40 base DMG
- **Rite Of Illumination** — 999 DMG, always special and always an instant kill at current HP limits

Normal items also roll a condition. Better conditions are progressively rarer:

- **Dubious** — ×0.5
- **Standard** — ×1.0
- **Pimped** — ×1.5
- **Over-engineered** — ×2.0

**Rite Of Illumination** does not roll a condition. Item rarity and condition rarity are weighted separately. Item cards reveal short Phat Ed descriptions on hover/focus or tap, while actual consumption requires a separate **USE ITEM** control. Unopened victory crates are automatically stashed at day rollover so a reward is not lost merely because the player forgot to tap it.


## Crestfallen connections

MoLife is designed as a small in-universe artifact from **Cosmic Trouble**, not as a conventional advertisement. The app links to the game unobtrusively in the footer and in Settings:

[Cosmic Trouble (Steam)](https://store.steampowered.com/app/3214490/Cosmic_Trouble/)

The Newswire has a dedicated contextual pool of spoiler-safe Crestfallen references. Public-facing material can mention characters and places such as **Lester Mogreen**, **Phat Ed’s Pawnshop**, **mo.les.tech**, the **Crestfallen Library**, and the **old municipal bathhouse**. A few deliberately cryptic reports about binary chanting or strange underground infrastructure are allowed because they do not reveal more than the game’s opening premise.

Content rule for future additions:

> MoLife may reveal the existence and public-facing identity of Cosmic Trouble characters, places, businesses, institutions and opening-premise rumors, but must not reveal later story events, hidden relationships, motives, cult plans, mysteries or supernatural explanations.

Private residents and protagonist-level characters are intentionally excluded from MoLife’s ambient public-news flavor; the crossover stays focused on people and places that plausibly belong in a citywide ticker.

## Crestfallen Daily

Defeating Dark Doppelgänger creates a persistent newspaper-style battle report containing enemy HP, total damage, overkill, combos landed, Victory XP, Street Cred and Streak.

MoLife can classify days as things such as:

- Corporate Drone
- Domestic Menace
- Wellness Criminal
- One-Track Mind
- Alarmingly Functional Adult
- Technically Victorious
- Needs Intervention

Reports are deterministic local content; they do not require an AI service.


## Crestfallen Newswire

The header contains a reactive fake news feed that comments on the current fight: Dark Doppelgänger HP, damage, combos, overkill, yesterday's result, rank, streak, level and dominant damage category. It also mixes in a small deterministic sample of tagged Crestfallen-world reports so references react to context such as Pawnshop items, loot, Tenacious status, work, combos, overkill and late-night activity without overwhelming the MoLife-specific feed. Before victory it reports on the ongoing hostilities; after defeat it becomes reluctantly congratulatory. On wider layouts the Newswire spans the full app width instead of staying inside the brand column.


## Static ambient background

MoLife deliberately uses a non-reactive dark ambient background with soft purple, light-blue and muted-orange radial glows. There is no device-tilt or pointer-reactive Motion FX system. Installed PWAs still request **portrait-primary** orientation in the web app manifest; MoLife also opportunistically asks the Screen Orientation API for portrait when running standalone.

## Track-o-Tron

The main action area is branded **Track-o-Tron**. Category action decks keep a consistent height. They only become independent scroll surfaces when their actions actually overflow; otherwise swiping through the action area continues to scroll the page normally. Scrollable decks allow normal scroll chaining at their edges.

## Categories and actions

- Settings save automatically; there is no separate Save button
- valid edits take effect on the live Track-o-Tron shortly after editing, and closing Settings flushes any pending valid change
- categories are fully editable
- every regular category has a user-selectable **Color**
- MoLife derives a safe bright accent plus darker/desaturated panel, action, border and glow variants from that one color
- exactly one normal category can be marked **FOCUSED** at a time from Track-o-Tron; clicking it again clears Focus
- the global **Focused category factor** is an inverse damage scaler applied only to that selected category; the default is **1.5×**
- repeated Actions from the same category no longer lose damage; logging several things later in the day is therefore order-independent unless a user-created Combo intentionally depends on order
- action order is editable by dragging the reorder handle; this order is reflected inside each Track-o-Tron category
- the Actions section has one-shot sorting by **category**, **Damage (high to low)** or **name (A to Z)**
- action editor rows inherit the same derived category tint system as the front-page action area
- actions have editable base Damage values
- reusable actions can be **Repeatable** or **Daily**; the internal legacy `once` identifier remains unchanged for compatibility
- every reusable action has a **Show in Track-o-Tron** toggle and a **Required for victory** toggle; required actions are forced visible and promoted to the top of their Track-o-Tron category
- repeatable Required actions have an editable integer **Required repetitions** value; Daily actions are fixed at 1
- each category has a quick **+ ONE-OFF** control for temporary unfinished business such as calls, forms or errands
- One-offs persist across days until completed, use the normal Focus/Chill damage calculation, never participate in Combos or Required-for-victory rules, and disappear immediately after use
- undoing a One-off transaction restores the pending One-off so accidental taps are reversible
- combos are user-defined ordered sequences of 2–8 action IDs with configurable ×1.05–×3.00 multipliers; unrelated actions do not break progress and repeated action IDs are allowed
- combo bonuses use the matched actions' actual effective damage, are logged as separate damage events, and can repeat after a sequence resets
- default action wording is intentionally qualitative rather than timed: **Quick movement / stretch**, **Walk / fresh air**, **Proper workout**, **Proper healthy meal**, **Focus session**, **Deep focus session**, **Practice / skill**, **Annoying admin task**, **Tiny chore**, **Proper chore / cleaning**, **Laundry**, **Big chore / deep clean**
- deleting a category moves its actions to **Uncategorized**
- Uncategorized is a permanent fallback with fixed 50% damage and a fixed neutral slate color


## Settings templates

Settings can be exported as a small JSON **template** and imported later to swap between different challenge setups. A template contains the configured enemy HP plus focused-category selection/factor, Chill Mode tuning, categories, colors, reusable actions, ordering, visibility, Required-for-victory flags and repetition counts, damage values, category links, combos and combo action links. A zeroed legacy Resistance field is retained internally only for compatibility with older v7-v13 state/template validation.

Templates deliberately do **not** behave like save-game backups. Pending One-offs are intentionally excluded because they are unfinished tasks rather than challenge rules. Importing a template leaves One-offs, Level, Victory XP, Street Cred, streak/history, today's already-recorded damage and Phat Ed's Pawnshop inventory untouched. Current combo progress is reset because the imported combo definitions may differ; today's Required snapshot only loses requirements whose action IDs no longer exist.

## History and statistics foundation

Action transactions retain immutable action/category identity, base Damage, effective Damage, efficiency and timestamp. Combo bonus transactions retain the combo identity, multiplier, bonus Damage and the source transaction IDs that produced them. Pawnshop item transactions retain the consumed item and actual damage dealt. Undoing a source action therefore also removes dependent combo bonuses and can revoke today's victory, its 20 XP and any still-current victory loot unless a remaining lethal item transaction independently bypasses Tenacious.

Detailed events are retained for recent history while compact daily summaries can remain longer.

## Accounts and sync

MoLife is local-first: the app works without an account, while signed-in users can sync their state across devices.

MoLife v4.7 adds an optional **verified-email public signup** flow on top of the v4.6 auth foundation:

- public signup collects username, email and password
- new public accounts remain `pending` until the email address is verified
- activation uses a cryptographically random, one-use token that expires after 60 minutes
- the usable activation secret lives in the URL fragment (`#verify=...`), so it is not sent in the initial HTTP request or normal access logs
- only a SHA-256 hash of the activation secret is stored server-side
- activation signs the user in and then uses the existing local-to-cloud import flow
- activation emails can be resent; issuing a replacement invalidates the previous token
- abandoned unverified accounts are eligible for automatic cleanup after 48 hours
- existing owner-created invite links still work and remain an immediate trusted registration path

Public signup is operationally fail-closed. It is exposed only when all three conditions are true: the modern auth schema is present, `registration_mode` is `public`, and authenticated SMTP is fully configured. Setting registration to `invite` or `closed` immediately removes public account creation without disabling existing accounts.

MoLife provides owner-only mail diagnostics in the Account dialog. The signed-in owner can send a real test message through the configured transactional mail transport while registration remains in `invite` mode. The security status also checks the configured sender domain for SPF and DMARC records; if an optional `dkim_selector` is configured, it checks the corresponding DKIM TXT record too. These checks are diagnostics rather than a guarantee of inbox placement: provider reputation and recipient filtering remain external to MoLife.

To avoid turning registration into an email-address lookup service, registration and resend use the same outward success response whether an address is new, pending, or already attached to an active account. An existing account receives a private informational email instead.

Cloud state still uses optimistic revisions so stale devices cannot silently overwrite newer data, and local browser data remains available when the backend is temporarily unreachable.

## Storage

Guest/local mode uses browser `localStorage`.

Signed-in users store validated MoLife game state in MySQL/MariaDB-compatible storage. Authentication data is server-owned and separated from gameplay state:

- `users` — identity, role, account status and verified email metadata
- `user_state` — validated MoLife game state
- `auth_sessions` — remembered-device credentials
- `auth_tokens` — invitations and temporary one-use account tokens
- `auth_rate_limits` — pseudonymized anti-abuse counters

Legacy remembered-device tokens and invitations remain readable only for migration compatibility.

MoLife gameplay state remains **v6** and deliberately retains the existing browser storage keys.

## Security

Highlights:

- database and SMTP credentials kept outside the public document root and outside Git
- restricted runtime database user
- Argon2id where available, otherwise PHP's adaptive default password hashing
- automatic password rehashing after successful login when parameters improve
- Secure + HttpOnly + SameSite=Strict cookies
- random selector/validator remembered-device credentials with only validator hashes stored server-side
- persistent tokens rotate when they restore a session
- one-use, expiring email-verification and invite tokens; only secret hashes are stored
- verification secrets use URL fragments to reduce accidental server/log exposure
- authenticated SMTP with certificate verification; no dependency on PHP `mail()`
- explicit owner role and active/pending account status
- registration kill switch (`public`, `invite`, `closed`)
- independent account/IP login throttling plus public-registration and verification-resend throttling
- HMAC-pseudonymized rate-limit bucket identifiers
- privacy-preserving public-registration responses for email addresses
- hidden bot-trap field as a low-friction supplemental anti-automation check
- first-owner creation protected by a private high-entropy setup code
- CSRF protection plus same-origin checks
- PDO prepared statements
- strict server-side state validation and payload limits
- API responses excluded from the service-worker cache
- restrictive browser security headers

## Auth architecture

MoLife v4.8 separates authentication from game-state validation. The reusable auth runtime now lives under `api/auth/`, while the MoLife-specific state schema validator lives in `api/molife-state.php`. The old `api/auth-store.php` and `api/mailer.php` paths remain as compatibility shims so the restructuring does not change production behavior.

The auth directory contains focused modules for identity/session handling, remembered-device credentials, invitations, one-use verification tokens, housekeeping and SMTP. The only MoLife-specific piece inside that directory is `state-bridge.php`, which exists solely to migrate legacy pre-auth-schema session/invite data. See `api/auth/README.md` for the portability boundary.

## v4.9 — Department of Uninvited Citizens

Public registration is treated as expendable infrastructure: if signup traffic becomes abusive, MoLife closes new registration before it risks the rest of the application.

Default server-side safeguards include:

- global registration budgets of 40/hour and 200/24h, in addition to existing per-IP/per-email limits
- global account-email budgets of 60/hour and 300/24h
- a maximum of 200 pending unverified accounts
- fail-closed abuse controls for public registration and verification resend
- bounded housekeeping for expired sessions/tokens/pending accounts
- one duplicate-account notification per address per 24h
- fixed 30-day lifetime for remembered-device credentials (secret rotation no longer extends expiry)
- permanent owner-setup lockout once any account exists
- active-account validation before protected cloud-state access
- activation requires both the one-use email token and the password chosen during registration
- an owner-only **Public registration firewall** status panel
- conservative host-only HSTS (`max-age=604800`, no preload or subdomain inheritance)
- production deployment is gated on the full MySQL/auth integration suite and followed by a live auth health check

The limits can be overridden through the private `security` config section. Existing installations need no config or database migration for v4.9; the defaults apply automatically.

## v4.10 — Bureau of Selective Priorities

Focus is now a live Track-o-Tron choice instead of a permanent per-category property. One category can be marked **FOCUSED** at a time; its future action damage is divided by the global Focus factor. Existing v6 data migrates automatically by selecting the strongest old Focus value above 1× (the default setup therefore keeps Work focused at 1.5×). Old templates with per-category Focus values are also translated on import.

Resistance keeps the same underlying 100% → 65% → 40% → 25% curve, but the global **Resistance buildup** factor controls how aggressively it applies. The default is 0.75 for a gentler curve; 1.0 is the original behavior and 0 disables resistance.

## v4.11 — Bureau of Unnecessary Force

Track-o-Tron action clicks now open an **Internal Hostility Report** so every registered attack gets unmistakable feedback. The report shows direct damage, base damage, effective damage percentage, remaining enemy HP, combo bonus damage when applicable, and outstanding Required-action status.

Each report also generates deterministic Crestfallen incident copy tailored to the hit. If lethal normal damage is blocked by Tenacious, the report explicitly records the Dark Doppelgänger's administrative return to 1 HP and the number of Required moves still outstanding. A successful finishing attack hands off to the existing *Crestfallen Daily* victory report after the attack report is dismissed.

This pass is presentation-only: it does not change the state schema, damage calculation, Required-action rules, combo math, undo behavior or cloud validation.

## v4.11.1 — Department of Invisible Bureaucracy

Fix public-account activation on browsers that enforce native form constraint validation before dispatching the submit event. The verification screen now disables and un-requires every hidden registration/login control, so the password-only activation request cannot be silently blocked by the hidden required username field.

The auth dialog also explicitly enforces `display: none` for elements carrying `hidden`, preventing authored flex/grid rules from making the login/register tabs or remembered-device row reappear on the activation screen.

## v4.12 — Department of Unfinished Business

The action-feedback popup is now deliberately compact. It keeps only the action name, direct damage, target HP, short Crestfallen incident copy, and conditional Combo/Tenacious information. The dialog resets to the top whenever it opens and is sized to stay comfortably within a normal phone viewport; the full *Crestfallen Daily* remains the detailed victory report.

Track-o-Tron now supports persistent **One-offs** for procrastinated tasks that should disappear when completed rather than become permanent habit definitions. One-offs are created directly inside a category with a name and base Damage value, persist across daily rollover, use normal Focus/resistance damage, never join Combos or Required rules, and are removed after their hit. Undo restores them. Existing once-per-day reusable actions are presented as **Daily** actions to distinguish the two concepts.

Public activation email is intentionally more conventional: the subject is **Confirm your email for MoLife**, the primary copy clearly describes account confirmation, and generated Message-IDs use the configured sender domain rather than the web-server hostname. Owner security status now exposes SPF/DMARC presence and optional DKIM-selector diagnostics. This improves the signals under MoLife's control, while acknowledging that spam-folder placement still depends heavily on the SMTP provider, DNS authentication, reputation and the recipient's filters.

## v4.12.1 — Bureau of Adequate Elbow Room

A tiny Track-o-Tron polish pass: One-off helper copy is shortened to **“Disappears when done”**, and One-off damage values get a few extra pixels of right-side breathing room.

## v4.13 — Bureau of Consolidated Reputation

The three separate **Street Cred**, **Level** and **Win Streak** cards are consolidated into a single profile dossier and moved below Phat Ed's Pawnshop, reducing the amount of long-term progression UI competing with the daily fight near the top of the page. Desktop keeps the three records side by side inside one frame; narrower layouts collapse them within that same dossier.

The signed-in Profile button now has a stronger dossier-style treatment and shows the current Level in a small circular badge at its upper-right corner. The badge follows the live Level display as Victory XP changes.

Attack reports use the shorter topline label **ATTACK** instead of **ATTACK REGISTERED**.

## v4.13.1 — Department of False Alarms

The signed-in account button keeps its slightly more deliberate styling, but the **PROFILE** kicker and circular Level badge are removed. The button now shows only the username, avoiding the Level indicator reading like an unread-notification badge.

## v4.14 — Department of Positive Reinforcement

Attack feedback now frames a completed action as damage **dealt** rather than health lost: the impact block shows a positive value such as **+15 DMG** with the enemy's remaining HP kept separate underneath the action name. Non-Tenacious attack reports move away from danger-red toward teal/violet reward accents, use more successful-hit status wording, and draw from a slightly more triumphant Crestfallen incident-copy pool.

The attack report also becomes another deliberately light-touch **Cosmic Trouble** crossover point. The existing Steam CTA style from Settings is reused in a compact block. It is guaranteed on the first attack report seen by a browser/install, then appears only occasionally afterwards (deterministically about one in eleven attack reports). The promo does not affect gameplay state or cloud sync and remains separate from the normal report when not selected.

## v4.15 — Office of Complimentary Violence

Attack reports now display plain damage values such as **15 DMG** rather than **+15 DMG**. The **DAMAGE DEALT** label already communicates direction, so the extra plus sign was unnecessary.

New MoLife states now begin with one **Standard MoLight Pro** in Phat Ed's Pawnshop: 10 DMG, the weakest base item in the normal item ladder. Existing v8 states receive the same starter item exactly once during the v9 state migration. The grant uses a stable item-instance ID so it cannot duplicate during repeated normalization, and signed-in accounts automatically save the migrated v9 state back to the server through the existing cloud-version migration path.

## v4.16 — Department of Productive Obsession

Focus now reinforces the behavior it asks for instead of immediately fighting against it. A focused category still has its action damage divided by the configured Focus factor, so choosing a priority means doing more real work in that area. However, the same factor now also slows that category's Resistance buildup.

The rule is deliberately simple: **effective Resistance buildup = configured Resistance buildup ÷ Focus factor**. With the default 0.75 Resistance buildup and 1.5× Focus factor, a focused category behaves as though its Resistance buildup were 0.50. Normal categories are unchanged.

At those defaults, the resistance portion of repeated actions is approximately **100% → 81% → 63% → 50%** for the focused category, versus **100% → 72% → 50% → 35%** normally. The final damage still includes the 1.5× workload division, so Focus remains a difficulty increase rather than a damage bonus.

Track-o-Tron copy now makes the slower focused resistance visible, and Settings explains that the Focus factor controls both workload and focused Resistance protection.

## v4.17 — Office of Dubious Loadouts

Phat Ed's Pawnshop now presents its eight-item capacity as a compact RPG-style equipment case instead of a list of full-size cards. Owned items fill fixed visual compartments in the existing damage-first order, unused capacity remains visible as numbered empty slots, and the Rite Of Illumination retains an exceptional legendary treatment. Pathological migrated over-capacity inventories remain fully accessible rather than hiding items.

Selecting an occupied slot reveals one shared inspection plate below the grid with condition, item name, damage, flavor text and the existing **USE ITEM** action. Selection is deliberately temporary UI state: it is never saved or cloud-synced, toggles off when the same slot is selected again, switches directly between items, and clears on normal app renders or clicks outside the inventory/detail area. Native buttons and `aria-pressed` preserve keyboard and assistive-technology behavior.

The combat and persistence model is unchanged: item damage, consumption, Tenacious bypass, victory handling, undo behavior, loot/drop behavior, the starter MoLight migration and state schema v9 all remain intact.

## v4.18 — Bureau of Portable Contraband

Pawnshop inspection now opens in a dedicated modal case file instead of expanding below the inventory grid. This fixes the mobile dead-feedback problem where tapping an upper inventory slot changed content below the fold with no immediately visible response. The overlay shows condition, item name, damage, Phat Ed's description, **USE ITEM** and **BACK**; clicking the backdrop, pressing Escape or using Back dismisses it.

The inventory selection remains transient UI state and is never persisted. Item use still routes through the existing Pawnshop combat function, so damage, consumption, Tenacious bypass, victory handling, loot and schema v9 are unchanged.

This pass also includes a conservative frontend-performance cleanup: the Newswire caches its text width instead of measuring layout every animation frame, limits visual updates to roughly 30 fps, stops its animation loop while hidden or reduced-motion is active, action-deck scroll measurements are throttled to animation frames, and narrow/mobile dialog backdrops avoid GPU-heavy blur. A code-audit report with larger follow-up opportunities is in [PERFORMANCE.md](PERFORMANCE.md).

## v4.19 — Bureau of Emotional Weather

MoLife now includes an optional daily mood signal. The slider starts visually at **Balanced**, but that default position is not recorded: a day receives a mood entry only after the user actually moves the control. The last position selected on that date wins, and the value is stored immediately in generic daily-metric storage so future graphing can query mood without a mood-specific history format. The current scale is **Very Low → Low → Balanced → Elevated → Very High**; the tracker records self-reported state only and does not interpret or diagnose it.

The state schema is now **v10** with generic `metrics.daily` storage, retaining up to roughly ten years of daily metric rows when state size permits and preserving at least one year when payload trimming is needed. Existing v9 users migrate with an empty metric history. The v9→v10 migration explicitly does not re-grant the v9 starter MoLight to users who already consumed it.

**Chill Mode** is a persistent challenge setting that increases normal Action and One-off damage by a configurable **1.25×–4×** multiplier (default **2×**) so a daily fight can require less activity. It is applied after Focus and Resistance, leaves Pawnshop-item damage unchanged, and naturally increases combo bonuses because combos are calculated from the effective damage of their source Actions. Chill Mode is visible on the fight HUD while active and is included in exported challenge templates; mood history is not.

The Resistance help text is also simplified to explain the setting direction directly: **0 = no resistance, 1 = normal resistance, higher values make resistance stronger.**

The graph/history viewer remains intentionally out of scope for this release. The daily-metric format is designed as the input for that later generic visualization layer.

## v4.20 — Joint Committee on Higher Metrics

The deferred visualization layer is now live as a reusable **Data Terminal**. Mood is the first metric provider, but the graph code is metric-agnostic: each provider supplies its reader, fixed domain, baseline, labels and value formatter, allowing later damage/action/category metrics to reuse the same overlay.

The terminal supports **Week**, **Month**, **Year** and **Custom** date ranges. Week/Month/Year represent the trailing 7/30/365 calendar days including today. Custom views can span up to 3,660 days, matching the long-term daily-metric storage horizon.

Mood uses a fixed **-100…+100** scale with **Balanced = 0** as an explicit baseline. Unlogged days remain real gaps in the primary series and are never substituted with zero/Balanced. An optional dashed **7-day trend** averages only available readings in each trailing seven-day window and explicitly states that missing days are ignored rather than imputed.

Summary cards show recorded-day coverage, average, lowest and highest readings for the selected range. The chart remains descriptive only: Mood is still treated as a self-reported signal, not a diagnosis.

The release's entirely serious statistical authority is the **Joint Committee on Higher Metrics**, operating under an equally serious **04:20 Elevated Data Clearance**. The Committee denies that the version number influenced this naming decision.

State schema remains **v10**; v4.20 adds no new persisted fields or database migration.

## v4.21 — Office of Mandatory Alignment

A small UI-cleanup pass fixes the **Daily Challenge** settings layout. Those rows now use a dedicated two-column grid with a consistent right-hand control column, top-aligned controls, equal numeric widths and a matching Chill Mode toggle. Disabled Chill multiplier styling now dims the disabled content without collapsing the whole row visually. On narrow screens the same rows deliberately stack into one column.

The Mood tracker now belongs to **Track-o-Tron** visually and structurally: it appears immediately below the category/action grid rather than between the fight HUD and Track-o-Tron. Its functionality, daily metric storage and graph integration are unchanged.

State schema remains **v10** and no gameplay, mood, Chill Mode or persistence behavior changes in this release.

## v4.22 — Department of Legacy Disposal

This maintenance pass removes retired frontend code and fixes a few issues uncovered by the audit.

Two stale responsive rules were still affecting the live UI: the old circular XP-orb layout left **92px of unnecessary right padding** on the mobile fight HUD, and the retired `.progression-grid` breakpoint forced the current Street Cred rank card to span the entire dossier grid at intermediate widths. Both obsolete overrides are removed.

The main stylesheet also shed roughly **14 KB** of unused rules from superseded Pawnshop cards, inline inventory inspection, the old XP/fight orbs, old settings editor controls, retired attack-report fragments and related responsive rules. Live inventory, Track-o-Tron, settings editors, attack reports and progression selectors are preserved.

Browser storage handling is more defensive. A failed `localStorage` write no longer aborts the in-memory action or prevents a signed-in cloud save from being queued. Invite/verification hash links also remain usable for the current page load when `sessionStorage` is unavailable in hardened/private browser modes.

A new `tests/frontend-smoke.mjs` maintenance check now verifies duplicate DOM IDs, JavaScript `#id` references, service-worker coverage for local CSS/JS assets, CSS brace structure and a small retired-selector guard. It runs in both CI and the production deployment gate.

Compatibility names such as `DalliApp`, `DALLI_*` constants and the tiny legacy PHP include shims are intentionally retained because they preserve existing local/account migration paths rather than representing unfinished cleanup.

State schema remains **v10** and no gameplay rules change in this release.

## v4.23 — Department of Basic Instructions

The first-run experience now has a short **MoLife orientation** overlay explaining the core loop: real-life Actions deal damage, daily victory awards XP, repeated categories build Resistance, Focus deliberately increases workload, Chill Mode reduces the required effort, and Mood tracking is optional. A permanent **i** button sits immediately left of Settings and reopens the briefing at any time.

The briefing opens automatically only for genuinely fresh users. Existing v10 and older saves migrate with the briefing already acknowledged, so this release does not interrupt returning users. Startup waits for account/cloud resolution before deciding whether to show onboarding, preventing a returning signed-in user on a new device from being mistaken for a fresh guest. If a guest has already read the briefing and later creates an account, that acknowledgement follows them into the new account state. Resetting game data also preserves it.

The Mood tracker empty badge now reads **NOT SET TODAY**, with the helper copy **MOVE THE SLIDER TO SET TODAY'S MOOD**. The underlying rule is unchanged: an untouched centered slider is missing data, while deliberately setting the slider to the center records Balanced.

The predefined starter Actions are rebalanced for the current Focus + Resistance system:

- Proper workout: **30**
- Walk / fresh air: **15**
- Quick movement / stretch: **10**
- Proper healthy meal: **15**
- Focus session: **25**
- Deep focus session: **45**
- Practice / skill: **15**
- Annoying admin task: **15**
- Tiny chore: **10**
- Proper chore / cleaning: **20**
- Laundry: **15**
- Big chore / deep clean: **30**

Existing predefined Actions receive the new value only when their stored damage still exactly matches the old stock value. Customized damage values remain untouched.

State schema is now **v11**, adding only `onboarding.infoSeen`. Cloud validation and integration coverage were extended accordingly.

## v4.23.1 — Template Compliance Unit

Settings templates now use **template format v2** and record the originating MoLife state version. Legacy v1 templates remain importable.

Legacy templates created before the v4.23 starter rebalance receive the same exact-value damage migration as old state saves: a predefined Action is upgraded only when its imported damage still exactly matches the old stock value. Hand-tuned/custom values remain untouched.

Template copy now explicitly lists the settings that travel with a template: enemy HP, Focus/Resistance/Chill tuning, categories/colors, Action type/damage/order/visibility/Required counts, and combo multipliers/sequences. One-offs, progression, fight/mood history, current-fight data, Pawnshop inventory and onboarding state remain user data and are not portable challenge settings.

The frontend smoke gate now checks template-format metadata, legacy v1 support, exact-value damage migration and coverage of every current challenge-setting field.

State schema remains **v11**; this patch changes only the portable template format.

## v4.23.2 — Bureau of New Citizens

MoLife can now send the operator a compact notification after a public account successfully completes email verification. The notification is triggered only after the account commits its `pending → active` transition; registration-form submissions, abandoned pending accounts, wrong-password verification attempts and reused verification tokens do not notify the operator.

Configure the recipient inside the private `app` config section:

```php
'registration_admin_notify_email' => 'molife@example.com',
```

Leave the value empty or omit it to disable notifications. The message contains only the username, verified email address, activation time in UTC, and the current count of verified public users. It does not include passwords, verification tokens, IP addresses, user agents, gameplay state or Mood data.

Admin-mail delivery is deliberately non-fatal. Activation is committed first; if the operator message cannot be delivered, MoLife logs the mail failure while returning successful activation to the user.

State schema remains **v11** and no database migration is required.

## v4.24 — Bureau of Authorized Alternate Selves

MoLife now supports **three fixed configuration profiles** with one-click switching. Each profile owns the complete challenge-settings payload: enemy HP, Focus/Resistance/Chill tuning, categories/colors, Actions and combos. Progression, today's fight, One-offs, Mood/history, Pawnshop inventory, onboarding and account identity remain shared.

Profiles and Settings Templates deliberately use the **same normalized settings schema and validation path**. Exporting a template exports the active profile's settings; importing one replaces only the active profile's settings. This avoids maintaining two subtly different definitions of a MoLife configuration and keeps later expansion to a flexible profile count straightforward.

Existing v11 users migrate safely to state schema **v12**: their current settings are cloned into Profile 1, Profile 2 and Profile 3, with Profile 1 active. The migration does not re-run the pre-v11 stock Action-damage conversion, so user-customized v11 values remain untouched. Shared One-offs keep their stored category association across profile switches; when the active profile lacks that category, they temporarily appear under Uncategorized instead of being destructively reassigned.

Settings also gains active-profile cleanup controls for **Remove all categories**, **Remove all Actions**, and **Remove categories + Actions**. Uncategorized remains the permanent fallback. Removing Actions also removes dependent combos; shared progression/history and the other profiles are unaffected.

Verified non-owner accounts can now delete themselves from the Account dialog. Deletion requires the current password, exact username confirmation and a final destructive confirmation. The server enforces same-origin and CSRF checks, re-verifies the password, deletes the user transactionally, relies on foreign-key cascades for synced state/sessions/auth tokens, clears browser authentication, and removes that account's local cache. The owner account is intentionally protected until an explicit ownership-transfer flow exists.

No SQL migration is required. The bounded state/API request ceiling is raised from **256 KiB to 512 KiB** to provide headroom for three legal profile payloads; server validation still enforces the same per-profile settings limits.

## v4.25 — Office of Optional Selves

Profiles are now managed **only inside Settings**; the main MoLife screen no longer shows a profile selector.

Fresh/local/new-account state starts with exactly **one profile named Default**. Users can add and remove profiles in Settings, with a minimum of 1 and a hard maximum of **5**. Adding a profile creates an exact copy of the currently active profile's template-equivalent settings and activates the new profile immediately, making it safe to branch an existing setup without rebuilding categories, Actions or combos. Profiles can still be renamed, switched, and overwritten from the active setup.

Removing a profile deletes only that profile's configuration. Shared progression, today's fight, One-offs, Mood/history, Pawnshop inventory, onboarding and account identity remain untouched. The final remaining profile cannot be removed. If the active profile is removed, MoLife activates a surviving profile and reconciles transient combo/Required-for-victory state against it.

State schema is now **v13**. Existing v12 users keep all of their existing profiles; the migration does not collapse the previous three slots. Older pre-profile state migrates to a single Default profile. Profile IDs are now stable opaque identifiers rather than fixed slot names, allowing add/remove without renumbering.

Profiles and Settings Templates remain deliberately tied to the **same settings payload and normalization path**. No SQL migration is required. The bounded API request ceiling increases from **512 KiB to 1 MiB** to provide headroom for up to five valid profile payloads.

## v4.26 — Department of Personal Space

The Profiles section gets a cosmetic spacing pass: more room between its heading, controls, profile cards and shared-state note, plus slightly roomier profile rows and action spacing on desktop and mobile.

Repeated human-facing uses of **questionable** and **suspiciously** have been refreshed. Pawnshop/configuration flavor now favors **dubious**, while the old “Suspiciously Functional Adult” gag becomes **Alarmingly Functional Adult**. Stable internal identifiers such as the persisted Pawnshop condition id `questionable` remain unchanged for compatibility.

State schema remains **v13** and no SQL migration is required.

## v4.26.1 — Department of Vertical Integration

Fixes the Profiles section on narrow/mobile screens. The section header now actually stacks its explanatory copy above the **Add profile** button instead of leaving the desktop flex row active, which previously squeezed the copy into a thin column and stretched the button to the height of the text.

Profile cards also get slightly tighter mobile-only spacing so the section remains readable without wasting vertical space. No profile behavior, settings data, sync behavior or schema changes.

State schema remains **v13** and no SQL migration is required.

## v4.27 — Office of Retroactive Productivity

Category **Resistance has been removed from gameplay**. Repeating Actions in one category no longer reduces later damage, so users can log several things they did earlier in the day without the order of entry changing the result. Focus remains a deliberate workload increase, Uncategorized still uses its fixed 50% modifier, and Chill Mode still boosts regular Action and One-off damage. The old Resistance tuning field is no longer shown and is normalized to zero internally only to preserve compatibility with older state/template validation.

The Track-o-Tron Resistance meter and explanatory copy are gone, including the old Newswire saturation message. The onboarding briefing now explicitly tells users to edit/create Actions and categories around their own goals, and keeps Focus as a separate priority concept.

Pawnshop victory loot now rolls at **50%** instead of 40%. The app no longer advertises the numeric drop chance in the Pawnshop UI; it only reports the actual outcome after a victory.

State schema remains **v13** and no SQL migration is required.

## v4.28 — Bureau of Missing Packets

Cloud synchronization now drains an in-flight save and any subsequent queued edits before signing out, instead of abandoning a write that has not yet completed. Failed uploads now preserve newer edits made while the failed request was in flight, rather than restoring an outdated snapshot. New-account initialization and state migration use the same serialized save queue. Users receive an explicit local-copy warning if pending changes cannot be uploaded before sign-out.

Cloud refresh responses are ignored when a local edit, save, session change, or newer revision occurred while the request was pending. Late responses from a previous signed-in account cannot overwrite the current account's cloud revision or local state. Account deletion no longer uploads data that will immediately be deleted.

Service-worker caching now applies only to the known application assets and the MoLife app-shell navigation. It no longer grows CacheStorage with unrelated or cache-busted same-origin GETs, and activation only deletes old MoLife-owned caches.

Profile/category changes now discard unused per-category scroll offsets, and profile switching, Settings closure and reset release active drag-reorder listeners. The reset confirmation correctly refers to all profiles, rather than the retired three-profile arrangement.

New deterministic cloud-sync race tests run in CI alongside existing frontend and PHP checks. State schema remains **v13**; no SQL migration is required.

## v4.29 — Damage Assessment Department

Action buttons automatically move below other, unused normal Actions after they have been logged today; repeatedly logged Actions remain ordered by last use. All Required Actions remain ahead of ordinary Actions, including those already completed. Original user-defined order is preserved before first execution. Undo recomputes the order from recorded transactions.

Today's fight now displays a prominent, responsive cumulative DAMAGE DEALT scoreboard beside the Doppelgänger HP on wide screens, stacked compactly on mobile. The total keeps increasing after the enemy hits zero HP; overkill remains separately visible.

This release changes no saved state or schema.

## v4.30 — Department of Responsible Checkmarks

Adds an optional, independent Meds Tracker directly below Mood. Each profile has configurable medication entries, with a name and optional dose/time label. Every entry is a once-per-day manual check-off showing the logged time; an explicit Undo is available on the same day. For multiple daily administrations, configure separate entries. No dose calculation, scheduling, automatic reminders, diagnosis or medical guidance is provided.

Taken entries are shared daily account state and follow dated history, even when profile settings switch, medications are renamed, or definitions are later removed. Recent days show a disclosure with medication names, saved dose labels and timestamps. Medications do not create action/combo events, damage, XP or victory progress.

Actions and Medications editors are collapsible in Settings so mobile users don't have to scroll through the entire Actions editor just to configure other sections. Medication definitions are included in profile Settings Templates; actual taken records are excluded. The panel explains that these records are part of locally saved/synced account data.

State schema advances **v13 → v14**, with compatible client migrations and matching strict server-side validation. No SQL migration is required. Existing v13 accounts and templates preserve all previous settings and progression.

## v4.31 — Bureau of Graphical Continuity

The Data Terminal is available via a compact graph icon in the main header; Mood's **View trend** still opens Mood directly. Its title and labels are general-purpose. **Damage dealt** is a second provider, using archived fight totals and today's current action/combo/item transactions. Missing fight archives remain missing, and recorded zero-damage days stay zero. The damage y-axis adapts to the selected range.

The primary and optional trend lines now connect available observations across dates without readings. These lines do not interpolate, store or include absent readings in coverage or averages. No new saved fields or SQL migration are required.

An opt-in menstrual-cycle calendar and optional descriptive mood/cycle comparison are designed in [docs/cycle-tracker-design.md](docs/cycle-tracker-design.md), but are not implemented in this release.

## v4.32 — Office of Personal Chronology

Opt-in **Cycle Tracker** opens from Settings with a local MIT-licensed Air Datepicker v3.6.0 calendar. Users may enter/edit/delete **observed** period or spotting intervals, optionally labeling period flow; no cycle prediction or medical advice is provided. Recorded dates are shaded in the calendar and listed for editing, with accessible date-input fallbacks.

Sensitive records are saved separately in an **account-scoped, browser-local namespace**, never in cloud-synced application state, history, activity profiles or settings templates. Switching identities closes the tracker; successful account deletion also deletes that account's local cycle records on the current browser. Users can separately disable tracking while retaining their local entries, export a plaintext JSON copy, or delete all entries with confirmation. The UI warns this is **not encrypted**, might be readable on a shared device and is not backed up by cloud sync. The bundled calendar, CSS and license live under `vendor/` for offline availability.

Main state schema remains **v14**; there is no SQL migration or change to battle/combo/medication behavior. Phase estimates, Mood overlays and optional encrypted cross-device sync remain separate follow-up features described in [the design](docs/cycle-tracker-design.md).

## v4.32.1 — Department of Unauthorized Translation

Fixes Air Datepicker's bundled default Russian calendar: month names and weekday labels now follow the browser locale (with English fallback), including regional first-day-of-week conventions. The rest of MoLife remains in English. No cycle-data or state migration is needed; the Cycle Tracker script and service-worker cache version are updated to invalidate the earlier offline assets.

## v4.33 — Bureau of Retroactive Productivity

**Combos are retired.** MoLife supports retrospectively logging a day's activities in any order. No new Combo progress or bonus attacks are produced; their Track-o-Tron panel, Settings editor, attack feedback, victory statistics, Newswire references and editor styles are removed. Old Combo settings are discarded across profiles and imported templates. The empty `combos: []` and `comboProgress: {}` fields remain for compatibility with the existing v14 cloud validator.

**Historical integrity:** Past earned Combo bonus transactions and newspaper reports are preserved. Damage, XP, victory state, archived fights and Data Terminal statistics remain intact. Existing bonus transactions in today's fight log appear as *Legacy bonus*, and Undo removes dependent previously-awarded bonuses if their source action is undone. No new order-based rewards can be earned.

Main state schema remains **v14**; no SQL migration. PWA cache bumped to 4.33.

## v4.34 — Office of Questionably Correlated Affairs

The Data Terminal's **Mood** graph can optionally display actual locally recorded period and spotting intervals as shaded bands. **Show recorded cycle dates** appears only when the current local account has explicitly enabled the Cycle Tracker and logged an interval. It is unchecked on every opening, resets on metric changes, and is not available for the Damage graph.

Bands align with the same calendar-date axis as Mood readings and remain clipped to the selected Week/Month/Year/Custom range. They show **only observed records**, not predicted phases, ovulation or fertility. Missing Mood entries stay missing (including explicit `null` readings): they do not affect record counts/averages, and unshaded dates cannot establish any phase or absence of bleeding. The chart includes a readable legend and accessible text counts for observed period and spotting days. No medical or causal interpretation is made.

This is a **browser-local read-only overlay**. Cycle data never enters `DalliApp` syncable state, profiles, templates, server APIs, analytics or the Data Terminal's shared metrics store. Closing the Data Terminal, using Escape or switching accounts clears rendered sensitive bands; invalid/unavailable local storage fails closed without data loss. Existing cycle records are unchanged, no SQL/state migration, and the offline app cache is updated.

## v4.35 — Department of Personal Space

The mobile header now wraps the account and navigation groups onto separate rows when they cannot fit together. Login, registration and sync messages can wrap without colliding with the Data Terminal, About or Settings shortcuts. The signed-in profile button correctly respects its hidden state on every screen size. No state or database changes; the PWA cache is updated.

## Self-hosting

See [DEPLOY.md](DEPLOY.md) for the provider-neutral self-hosting guide.
