# Changelog

English ｜ [简体中文](./CHANGELOG.md)

## 0.7.1

- **Configuration moved to host-side YAML files** (no longer relies on browser `localStorage`):
  - The config directory is `$DSH_HOME/dsh-balance-inquiry/`, falling back to
    `~/.dsh/dsh-balance-inquiry/` when `DSH_HOME` is unset (`~` expansion, relative paths, and
    paths containing spaces or non-ASCII characters all work).
  - The directory holds exactly two files: `config.yml` (global settings, plan list, latest
    readings) and `credentials.yml` (per-plan secrets keyed by plan id). Keeping secrets apart
    makes `config.yml` safe to share; `credentials.yml` is removed automatically once no plan
    needs it, so no empty file is left behind.
  - New host route `GET / POST /plugins/dsh-balance-inquiry/config`, guarded by the session
    cookie. Writes are atomic (write `.tmp`, then rename) and a corrupt file is reported in
    `errors` instead of crashing the process.
  - On the first read after upgrading, the old three JSON shards (`settings.json` /
    `accounts.json` / `results.json`) are merged into YAML and deleted. The `localStorage` copy is
    removed once the migration succeeds (leaving it would create a second source of truth, so
    stale data would resurface whenever the host route is unavailable); after that, `localStorage`
    is the sole store only in a plain browser environment.
  - Cleaned up the old save path: once the file backend is active, `persist*` no longer writes a
    second copy to `localStorage` (the two copies would drift apart), two legacy key constants
    that were never read are gone, and the file header comment now describes the YAML storage
    accurately.
  - Ships a minimal in-repo YAML reader/writer (`lib/yaml.js`, zero runtime dependencies): block
    mappings and sequences, multi-line block scalars, comments, document markers, CRLF and BOM all
    parse; unsupported syntax such as anchors and aliases raises a clear error instead of being
    silently misread.
  - The settings page gained a "Configuration storage" section showing the directory in use.
  - 165 new self-test assertions cover path resolution, the two files and their secret split,
    partial writes, legacy JSON migration, type validation, corrupt-YAML tolerance, the HTTP
    route (403 / 405 / 400 / 204), the YAML reader/writer's own round trips and edge cases, and a
    source-level guard that the old save path is really gone.

## 0.6.0

- **One plan can now bind several providers at once**:
  - "Provider IDs" changed from a single-select dropdown to **multiple selection** through a
    **dedicated popup**: one row per already-added provider (display name + ID), with a search box,
    select-all-shown, clear-selection, and an "in use" badge on the current provider. Ticks only
    edit a draft inside the popup; "OK" writes it back, while "Cancel" or Esc discards it.
  - Bound providers render as removable chips in the form, each with its own × button, plus a
    "Clear all" action.
  - Matching is now "any id in the plan's list matches the current provider"; the official
    `deepseek-official` and `deepseek-account` still match each other, and unbound plans keep
    falling back to the most critical balance.
  - The stored field moved from the single `dshProviderId` to the array `dshProviderIds`; old
    configs are migrated into a one-item list on read, so upgrades never lose a binding.
  - Self-test grew to 79 assertions: field normalization (dedupe / trim / separator splitting /
    legacy fallback), matching, legacy migration, zh/en dictionary key parity, and a source-level
    guard (after stripping comments, every `t("…")` key must have a translation and the form must
    never write the single-value field again).

## 0.4.5

- **Fix the missing "Provider ID" options and the untranslated labels**:
  - The dropdown now lists DSH's **built-in official providers**: `deepseek-official`
    (official API-key login) and `deepseek-account` (account login). They register with an
    empty `settingsPath` and keep their configuration in their own entries rather than in a
    `config.providers` map, so the previous settings-document-only scan never saw them.
  - The provider list now merges two sources — the adapter directory
    (`llm.listConfigurableProviders()`) and the settings document's `providers` map — and
    de-duplicates them. When the directory throws or the runtime is older, it falls back to
    the settings document alone without losing the custom providers it already listed.
  - The field label is now "Provider ID", the first option is now **"Not set"**, and the three
    missing `form.dshProvider*` strings were added to both dictionaries (the UI used to print
    the raw keys).
  - Tests: added assertions for official-route visibility, two-source de-duplication,
    graceful degradation, dropdown rendering, and the label regression — plus a **systematic
    missing-translation guard**: every literal `t("…")` key in the bundle must have a
    translation in both dictionaries, and the two key sets must match (verified with a
    negative test that the guard actually fails).

## 0.4.4

- **Secure Provider ID Binding & Automatic Switching**:
  - Removed sniffing/retrieving `baseURL` and sensitive network configuration in the host.
  - Added restricted read-only route `GET /plugins/dsh-balance-inquiry/providers` to safely return configured provider IDs and display names.
  - Accounts can link to a provider ID defined in DSH `cordis.patch.yml` (`dshProviderId`).
  - When switching models/providers in DSH, the bottom-left sidebar entry automatically detects the switch and displays the corresponding plan's balance; falls back to the most critical plan when unmatched.

## 0.4.1

- Added the English docs [`README_en.md`](./README_en.md) and
  [`CHANGELOG_en.md`](./CHANGELOG_en.md); the Chinese files now carry an "English" language
  switch at the top.
- Both English files are shipped inside the npm package.

## 0.4.0

- **Multiple plans**: one plan = one configuration (provider / billing type / token / endpoint /
  website). The "Add plan" dialog asks for the billing type first (pay-as-you-go API key or
  Token Plan / Coding Plan) and then the provider; the plans you added line up as bars on the
  level-1 settings page (plan name + remaining balance), and clicking one opens a level-2 edit
  page.
- **Auto detection removed**: the `auto` query mode and the address sniffing are gone; the
  provider is specified explicitly per plan and the address no longer takes part in the decision.
- **Balance board**: the sidebar button **left click** opens the board (`shell.overlay`), where
  every plan is a rounded rectangle card showing the plan name, remaining balance and last query
  time; **left click** a card to open that plan's provider site. The board also lets you add a
  plan and refresh immediately. Press Esc or click the backdrop to close.
- **Plans billed in credits / points no longer show the quota conversion rate**: only New API and
  custom scripts display "conversion rate / currency unit".
- **Current provider**: the host half gained a read-only route
  `GET /plugins/dsh-balance-inquiry/whoami`, which reads `agentDefaultModel` and the current
  provider's `baseURL` (no secrets); the "Add plan" dialog pins a one-click
  "Use the provider in use now" entry.
- Storage split into three keys: `dsh-balance-inquiry:accounts` (plans), `:settings` (global
  settings) and `:results` (each plan's last reading). A legacy single-plan configuration is
  converted into one plan on first read.
- Self-tests: 236 client assertions, 27 host-half assertions, and a 22-assertion file-by-file
  install check.

## 0.3.3

- Took the current implementation as the baseline and cleared the historical baggage: removed the
  old configuration migration (per-second `refreshSeconds` → per-minute `autoQueryInterval`), the
  old storage-key (`dsh-quota:*`) migration, the old factory-address cleanup, and the old
  package-name cleanup in the install script.
- Trimmed comments to functional notes only: dropped provenance and history remarks; `NOTICE.md`
  now only states the license and copyright, and `LICENSE` keeps just the MIT text.
- Removed the README's "reinstall / recover" and "credits and license" sections along with the
  migration and rename notes.
- Self-tests: 219 client assertions, 22 host-proxy assertions, and a file-by-file install check.

## 0.3.2

- No site is preset at the factory any more: `baseUrl` / `websiteUrl` default to empty and no
  request is sent while the address is blank. The settings status line now distinguishes
  "endpoint not filled in yet" from "access token not filled in yet".
- When both the address and the access token are empty, the sidebar button only refreshes and does
  not navigate.

## 0.3.1

- The install instructions now use the official command
  `dsh plugin --profile desktop add dsh-balance-inquiry`; `files` gained `docs/*.png` and
  `CHANGELOG.md`.

## 0.3.0

- Added usage queries for 8 coding plans (Token Plan / Coding Plan), with time windows normalized
  to 5-hour / weekly / monthly.
- Renamed the plugin to `dsh-balance-inquiry`, with a new icon and settings-page name.
- Added the host-half proxy route: when a direct browser request is blocked by CORS, the request
  is sent by the host process instead.

## 0.2.0

- Added six native balance endpoints — New API, DeepSeek, StepFun, SiliconFlow, OpenRouter,
  Novita — plus custom usage scripts.
- keep-last-good: on a transient failure the last successful balance keeps showing for 10 minutes.
- Multiple plans and currencies, a sidebar tooltip, a configurable website, an auto-refresh
  interval and a request timeout.

## 0.1.0

- First release: shows "剩余额度：XXX ￥" at the bottom of the sidebar; clicking it opens the
  provider site.
