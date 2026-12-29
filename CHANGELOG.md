# Changelog

All notable changes to the AeroFTP MCP Server extension will be documented in this file.

## [1.6.5] - 2026-12-29

### Safer two-way sync and unknown quotas (AeroFTP CLI v4.3.1)

Thin registration wrapper, no extension source changes. The CLI surface remains 78 tools, 40 primary operations plus 38 aliases, verified against `mcp_tools_total` in the AeroFTP 4.3.1 command inventory.

- **Two-way sync:** when the server holds only the beginning of a local file, as an upload that broke off leaves it, the whole local file is kept and the result says so.
- **Storage quota:** `aeroftp_storage_quota` answers `null`, no longer `0`, for a limit the server does not report. Scripts that read `0` need a change.
- **Checks:** `aeroftp_check_tree` says how many files it could compare only by size. `aeroftp_dedupe` counts under `skipped` the files left out for their size.
- **Vault errors:** a server that cannot open the vault no longer suggests a master password when the vault has none. On Linux it names the desktop session variables to pass to the server.
- **Windows:** use 4.3.1, not 4.3.0, where the desktop app closes when AeroAgent is opened.
- **Advertised CLI floor:** 4.3.1+. Tool names and the tool count are unchanged.

## [1.6.4] - 2026-12-17

### Cleanup of abandoned B2 uploads and preview-bound sync (AeroFTP CLI v4.2.9)

Thin registration wrapper, no extension source changes. The CLI surface remains 78 tools, 40 primary operations plus 38 aliases, verified against `mcp_tools_total` in the AeroFTP 4.2.9 command inventory.

- **Cleanup on Backblaze B2:** `aeroftp_cleanup` (and `remote_cleanup`) takes `min_age_hours` (default 24). On B2 it lists, and with `dry_run` false cancels, unfinished large-file uploads at least that old; uploads with an unknown start time are reported and never cancelled.
- **Preview-bound sync:** an `aeroftp_sync_tree` apply runs only what its preview showed, and is refused when the folder, server, login or encrypted-folder binding changed after the dry run. The dry run returns `preview_applicable` and `preview_notice`.
- **Encrypted folders:** a pooled connection with an encrypted-folder overlay reports in the `aeroftp://connections` resource, as `crypt_notice`, the names in its folder that do not decrypt.
- **Advertised CLI floor:** 4.2.9+ supplies these behaviors. Existing tool names and the tool count are unchanged.

## [1.6.3] - 2026-11-24

### A dead transport drops the pooled session (AeroFTP CLI v4.2.8)

Thin registration wrapper, no extension source changes. The CLI surface remains 78 tools, 40 primary operations plus 38 aliases, verified against `mcp_tools_total` in the AeroFTP 4.2.8 command inventory.

- **Pooled sessions:** a listing whose typed error is a dead transport drops that pooled session after the call and does not scan again. A not-found result, a permission error, and a listing timeout keep the session.
- **Advertised CLI floor:** 4.2.8+ supplies this behavior. Existing tool names, arguments and the tool count are unchanged.

## [1.6.2] - 2026-11-05

### SCP capabilities and recursive path safety (AeroFTP CLI v4.2.6)

Thin registration wrapper, no extension source changes. The CLI surface remains 78 tools, 40 primary operations plus 38 aliases, verified against the generated command inventory.

- **SCP capabilities:** saved SCP profiles are supported and advertised by the server; SFTP can fall back on the same SSH connection when the server lacks SFTP. Capability output retains SCP-specific restrictions.
- **Recursive sync path policy:** descendants inherit sensitive-path checks and refused prefixes protect both counterparts from orphan deletion. Refusals remain visible in scan reports.
- **Transfer reliability:** safe retries remain owned by each provider, uncertain cloud writes are not blindly replayed, completed downloads can verify usable published hashes, and exact filenames retain their identity.
- **Advertised CLI floor:** 4.2.6+ supplies this complete advertised behavior. Existing tool names, arguments and extension dependencies are unchanged.

## [1.6.1] - 2026-10-20

### Saved-profile authorization and cross-profile transfers (AeroFTP CLI v4.2.4)

Thin registration wrapper, no extension source changes. The catalog now contains 78 tools, 40 primary operations plus 38 aliases, verified against the CLI tools/list response and the generated command inventory.

- **`aeroftp_profile_auth`** configures and authorizes supported saved OAuth and GitHub profiles through configure/begin/finish/status/cancel actions. Authorization URLs and device codes are public; tokens, PEMs, PKCE and pending request secrets stay encrypted in the vault.
- **`transfer` and `transfer_tree`** reuse saved authentication and crypt overlays, preserve empty directories, and skip equal-size destinations using the one-way timestamp rule with a size fallback for unavailable or incomparable times. Connection and overlay recovery retain the captured profile owner across remote awaits.
- **Advertised CLI floor:** the badge moves to 4.2.4+, which ships the complete advertised surface. Older tools retain their previous per-feature requirements.
- **Lockfile metadata** is aligned with the extension version; dependencies are unchanged.

## [1.6.0] - 2026-09-21

### Bounded answers: the compare and sync tools say what they did not look at (AeroFTP CLI v4.2.0)

Thin registration wrapper, no source changes. The surface below comes from the CLI; the count is unchanged at 77 tools, 39 primary plus 38 `remote_*` and `server_*` aliases, and it still comes from `mcp_tools_total` in `docs/COMMAND-INVENTORY.json` in the AeroFTP repository, generated from the binary.

- **`check_tree` and `sync_tree` report the part of the tree they could not read.** `local_scan_incomplete` and `remote_scan_incomplete` arrive with `{side}_scan_errors` (directory listings that failed) and `{side}_scan_truncated` (the walk stopped at its depth or entry cap). A side is now reported incomplete not only when a listing failed but when the walk left out a path it can name, because a symbolic link is a gap without being a failure: no walk follows one, so the subtree behind it was never compared. Those paths come back in `{side}_skipped_links` and `{side}_unseen_paths`, each capped at 1000 entries with `_total` and `_truncated` alongside, and omitted entirely when empty. The six counter keys are always present, zero included, so an agent can branch on them without first checking whether they exist.
- **The reason this matters to an agent, stated in the tool description itself:** a file reported as missing on one side by an incomplete scan may simply be unread rather than absent. Turning it into a delete is exactly the defect this release closed in the application, where a local file replaced by a symbolic link was read as a user deletion and its remote twin was removed.
- **`list_servers` always emits `cryptOverlay` and `protocolClass`**, with `cryptOverlay` null when the profile carries no binding. A key that appears only when it has something to say cannot be told apart from a surface that forgot to answer, so the shape is now identical for an encrypted and an unencrypted profile.
- **`reconcile` gains a checksum path** that catches two files of equal size whose content differs, which a size-only diff reports as a match.
- **The connection pool opens seven more providers natively**: Immich, ImageKit, Uploadcare, Cloudinary, Filen, Koofr and B2.

The AeroFTP badge moves from v4.1.6+ to v4.2.0+, the minimum that ships the surface advertised here. Individual tools keep their own floors, noted per row.

## [1.5.0] - 2026-08-26

### Advertises the real tool surface, and adds transfer telemetry

Thin registration wrapper, no source changes.

- **`transfer_stats`** (new, AeroFTP v4.1.6+): returns the engine-level telemetry of the most recent DAG-engine transfer job seen by the process. Logical, wire and local-payload byte triple, retries, dispatch wait and runner nanos, concurrency high-water, time to first byte, real wall clock, and the CPU, RSS and file-descriptor delta bracketing the job. Read-only, no arguments, no external I/O, and it answers `available:false` when no such job has run. One limitation is stated on purpose, because an agent would otherwise read silence as zero: this server's own `transfer` and `transfer_tree` take the direct cross-profile path and do NOT run the DAG engine, so they are never counted here. The figures come from GUI or CLI folder and sync transfers in the same process.
- **`edit`** (AeroFTP v4.1.4+, documented properly here for the first time): find-and-replace on a remote UTF-8 text file without downloading it, all occurrences by default or only the first with `first=true`. Bounded to a 10 MB streamed read rather than a large read that is then truncated, and written back temp-then-rename so a failed transfer never leaves the target half-written. The row had been a six-word line that named neither guarantee.

The count is the other half of this release. The description advertised 45 and the README 75, two conventions for one surface, both counted by hand and both behind. The real figure is 77: 39 primary tools plus 38 `remote_*` and `server_*` aliases. It is now stated once, and the README says where it comes from: `mcp_tools_total` in `docs/COMMAND-INVENTORY.json` in the AeroFTP repository, generated from the binary, which a CI gate started checking for drift in v4.1.8. The advertised number had lagged for several app releases because nothing tied the two together, which is the same shape as a snapshot nobody regenerates and a gate nobody runs.

The AeroFTP badge moves from v4.0.5+ to v4.1.6+, the minimum that ships the full advertised surface. Individual tools keep their own floors, noted per row: v4.1.6 for `transfer_stats`, v4.1.4 for `edit`, v4.0.5 for the error-correction tools, v4.0.0 for the rest.

## [1.4.0] - 2026-07-11

### Adds S3 trash / version management tools and a delete dry-run (AeroFTP CLI v4.1.3)

Thin registration wrapper, no source changes. AeroFTP CLI v4.1.3 extends the MCP surface:

- **`remote_versions`**: list, download, and restore (server-side copy-forward) prior versions of an object on a versioned S3-family bucket, and purge a single version.
- **`remote_trash`**: browse bucket-wide soft-deleted objects and delete markers under a prefix, undelete (drop a delete marker), and empty the trash with a dry-run preview. The live current version is never swept.
- **`aeroftp_delete` / `aeroftp_delete_many` `dry_run`**: preview exactly which files and directories a delete would remove plus the bytes reclaimed, deleting nothing, so an agent can diff a preview against the real run (returns `deleted:false`, `would_delete:true`, and the byte total). Recursion is now opt-in through `recursive`, whose default refuses rather than silently erasing a subtree.

Requires AeroFTP CLI v4.1.3 or later for the S3 trash/version tools and the delete dry-run.

## [1.3.1] - 2026-06-18

### Documents the `expect_sha256` authenticity anchor on `correct_repair`

Thin registration wrapper, no source changes. The `aeroftp_correct_repair` tool exposed by the AeroFTP CLI gains an optional `expect_sha256` argument:

- **`aeroftp_correct_repair` `expect_sha256`**: an out-of-band authenticity anchor. A bare repair reconstructs toward whatever content hash the sidecar declares (integrity, not authenticity), so a planted same-length sidecar could drive the repair to attacker content. With `expect_sha256` set, the repair refuses a sidecar declaring a different hash before any byte is written. The vault and AeroSync paths were already higher-layer-authenticated.

Surfaced by the AeroVault dual blind security audit (finding M3). Tool count unchanged at 45.

Requires AeroFTP CLI v4.0.7 or later for the `expect_sha256` anchor (v4.0.5+ for the rest of the error-correction tools).

## [1.3.0] - 2026-06-16

### Adds error-correction tools (.aerocorrect sidecars)

Thin registration wrapper, no source changes. The MCP tool surface gains three error-correction tools that the AeroFTP CLI now exposes:

- **`aeroftp_correct_gen`**: generate a detached `.aerocorrect` Reed-Solomon recovery sidecar for a local file (par2-style, content-SHA bound, self-healing v2 format). Overhead `level` is 5-50 (default 15: low ~7, medium ~15, quartile ~25, high ~30).
- **`aeroftp_correct_verify`**: verify a local file against its sidecar (read-only, never mutates the file).
- **`aeroftp_correct_repair`**: repair a corrupted local file in place from its sidecar. Atomic and all-or-nothing: the rebuilt bytes are re-verified against the bound content hash before the original is replaced, so a bad or foreign sidecar can only fail, never corrupt good data.

These three operate on local files and have no `remote_*` alias. Tool count 42 -> 45.

Requires AeroFTP CLI v4.0.5 or later (the release that ships the `.aerocorrect` MCP tools).

## [1.2.0] - 2026-06-04

### Aligns with AeroFTP CLI v4.0.2 (agent-facing surface refinements)

Thin registration wrapper, no source changes. The tool set is unchanged (same 42 tools, same names). Two agent-facing refinements land in the CLI v4.0.2 tool surface:

- **`list_servers` is lean by default**: the tool now returns only identity fields and omits the repeated per-profile `transfer_capabilities` block unless you pass `include_capabilities: true`. On a vault of 80+ servers the default unfiltered call no longer overflows the agent tool-result cap.
- **Cleaner error strings**: S3, WebDAV and Azure XML error messages no longer leak `&apos;`/`&amp;`/`&lt;` into JSON error fields; the CLI now emits raw UTF-8.

Requires AeroFTP CLI v4.0.0 or later (v4.0.2+ to get the `include_capabilities` argument and the lean default).

## [1.1.0] - 2026-05-28

### AeroFTP CLI requirement bumped to v4.0.0+

Thin registration wrapper, no source changes. The MCP tool surface is unchanged: same 42 tools, same names, same arguments, same notifications. This release aligns the extension metadata with AeroFTP v4.0.0.

### What changed in AeroFTP v4.0.0 (under the hood)

- **Shared DAG transfer engine** is now the single production path for every transfer surface. The engine picks the right shape per call from each provider's capabilities: native multipart upload fan-out on S3 / B2 (and 17 other backends), server-side copy on every backend that advertises it, and intra-file segmented downloads when the server honours HTTP `Range`. Progress events the MCP server emits are now sourced from the engine's per-node lifecycle; downstream consumers see the same JSON shape and event cadence as before.
- **Multi-User Account Partition** in the desktop app and CLI. The MCP server is unaffected: it operates on the active user's partition through the same vault the CLI uses.

### Required CLI

- AeroFTP CLI **v4.0.0 or later**. Install via Snap (`sudo snap install aeroftp`), AUR (`yay -S aeroftp-bin`), or the GitHub Releases page.

## [1.0.9] - 2026-05-15

### AeroFTP CLI requirement bumped to v3.8.0+

Thin registration wrapper, no source changes; the capability below arrives automatically once the CLI is updated. Bump `aeroftp-cli` to v3.8.0 or later. Tool count unchanged: **42** (one existing tool enriched, no new tool).

### New MCP capability available via this extension

- **`aeroftp_storage_quota` / `remote_storage_quota` gain `scan` / `full` / `path` arguments**: by default the tool still returns the provider's reported quota in one API call. With `scan: true` the handler runs a bounded recursive walk (depth 100, 500k entries, `scan_truncated: true` when a cap is hit, symlinks skipped) and sums file sizes, so an agent gets a real `used` figure on backends with no quota API (raw FTP/FTPS, most S3/WebDAV). `full: true` scans from the account root; `path` scans a specific subtree (default `/`). Mirrors the CLI `aeroftp df --scan` semantics through the unified dispatcher. The legacy non-scan response now also carries `scanned: false`; existing callers are unaffected (only `server` is required).

### Required CLI

AeroFTP CLI **v3.8.0** or later (the scan path ships in the v3.8.0 backend).

## [1.0.8] - 2026-05-11

### AeroFTP CLI requirement bumped to v3.7.9+

This extension is a thin registration wrapper, no source changes; the new capabilities below arrive automatically once the CLI is updated. Bump `aeroftp-cli` to v3.7.9 or later. Tool count: **42** (up from 39 advertised by 1.0.7).

### New MCP capabilities available via this extension

- **`aeroftp_debug_snapshot`** (debug-surface): returns a live JSON snapshot of vault state, open sessions, scheduler, connection pool, watcher health, and the DebugPanel ring buffer (with redaction already applied). Lets an agent inspect its own state without round-tripping a question back to the user.
- **`aeroftp_debug_run_test`** (debug-surface): triggers one backend probe by id (vault status, keystore reachability, provider auth, FS read/write, network reachability, plugin script integrity) and returns a typed PASS or FAIL result with structured diagnostics. Same probes the user runs from the DebugPanel Tests tab.
- **`aeroftp_benchmark`** (debug-surface): runs the throughput benchmarks the user would launch from the DebugPanel Tests tab (UI render budget, IPC roundtrip latency). Returns the same structured result the panel displays, so an agent can compare measured against expected without asking the user to read a chart.

All three tools are read-only and safe by default. They are the same surface a maintainer asks for in an issue thread (vault status, network probe, IPC latency), now reachable by the agent directly. Companion AeroFTP `v3.7.9` release elevates the DebugPanel to a real diagnostic surface under `Ctrl+Shift+M` in every theme, so user-side and agent-side share the same buffer and the same redaction pipeline.

### Required CLI

The new debug-surface tools require **AeroFTP CLI v3.7.9 or later**. Upgrade your AeroFTP install (`aeroftp-cli --version` to verify) before pinning this extension.

## [1.0.7] - 2026-05-01

### AeroFTP CLI requirement bumped to v3.7.0+

This extension is a thin registration wrapper - no source changes; the new capabilities below arrive automatically once the CLI is updated. Bump `aeroftp-cli` to v3.7.0 or later. Tool count: **39** (up from 20 advertised by 1.0.6 - the gap reflects wave-5 cross-profile transfer and wave-6 ops tools that landed in the CLI binary alongside the v3.7.0 desktop release).

### New MCP capabilities available via this extension

- **`aeroftp_transfer` / `aeroftp_transfer_tree`** (wave-5, with `remote_*` aliases): cross-profile transfer between two saved profiles - single-file or recursive directory copy with `summary_only` mode and configurable `max_files` cap (default 1 000, hard cap 10 000). Source and destination provider opened once and reused across the whole batch (so a 1 000-file tree pays exactly two TCP/SSH sessions). Path validation rejects null bytes, `..` traversal, leading `-`, empty paths and >4 096 chars on both `src_path` and `dst_path`. Identical src/dst profiles refused by id and by canonical name (case-insensitive). Audit log includes profile ids, paths, bytes, and duration; credentials never leave the Rust temp-provider factory. Progress streaming on `transfer_tree` throttled at every ~5 files or 2 % delta.
- **`aeroftp_check_tree` per-group caps** (wave-6, Gap 4): `max_match`, `max_differ`, `max_missing_local`, `max_missing_remote` each fall back to `max_entries_reported`, so existing callers see no behavior change. New `omit_match` drops the noise bucket entirely from `groups` (counter still reported in `summary`) - agents can ask for "20 sample matches plus every diff" without tripping the response size cap.
- **`aeroftp_touch`** (wave-6 ops): create an empty file at a remote path, or report the file already exists. No portable utime API on top of `RemoteBackend`, so existing files come back with `action: "exists"` rather than mtime bumped.
- **`aeroftp_cleanup`** (wave-6 ops): BFS scan for orphan `.aerotmp` partial-transfer files. `dry_run: true` by default; deletes only when explicitly asked. Caps at 100 k entries / depth 100.
- **`aeroftp_speed`** (wave-6 ops): agent-grade throughput probe - random payload upload + download + SHA-256 integrity check + cleanup. Caps tighter than the CLI: 4 MiB default / 64 MiB max, iterations 1..3.
- **`aeroftp_sync_doctor`** (wave-6 ops): preflight risk summary with file/byte counts, human-readable risk strings, and a `suggested_next_command`. Lighter-weight than `sync_tree` `dry_run: true`.
- **`aeroftp_dedupe`** (wave-6 ops): SHA-256 duplicate detection grouped per size, modes `newest` / `oldest` / `largest` / `smallest` / `list`. Caps 100 k file scan / 256 MiB per file. `dry_run: true` by default.
- **`aeroftp_reconcile`** (wave-6 ops): categorized diff variant of `check_tree` with `elapsed_secs` and `suggested_next_command`. Compare via size only - no checksum-aware compare (limitation documented in the schema), since `RemoteBackend` doesn't expose `supports_checksum` and we don't want to download every file twice. For checksum-aware diffs use `aeroftp_check_tree` with `checksum: true`.

Each new tool ships with a matching `remote_*` alias for callers that prefer the cross-profile naming convention.

### Required CLI

The new wave-5 / wave-6 tools require **AeroFTP CLI v3.7.0 or later**. Upgrade your AeroFTP install (`aeroftp-cli --version` to verify) before pinning this extension.

## [1.0.6] - 2026-04-24

### Fixed

- **Windows: CLI resolver no longer stuck on PATH**. The AeroFTP Windows installer drops `aeroftp-cli.exe` in `%LOCALAPPDATA%\AeroFTP\` but does not register that directory in the user `Path` environment variable. The extension's `findCli()` relied solely on PATH lookup (`where aeroftp-cli`), so VS Code reported "aeroftp-cli not found" even when the CLI was properly installed and working on the same machine. `findCli()` now falls back to a per-OS list of canonical install locations after the PATH lookup fails:
  - Windows: `%LOCALAPPDATA%\AeroFTP\aeroftp-cli.exe`, `%ProgramFiles%\AeroFTP\aeroftp-cli.exe`, `%ProgramFiles(x86)%\AeroFTP\aeroftp-cli.exe`
  - Linux: `/snap/bin/aeroftp-cli`, `/usr/local/bin/aeroftp-cli`, `/usr/bin/aeroftp-cli`, `~/.local/bin/aeroftp-cli`
  - macOS: `/Applications/AeroFTP.app/Contents/MacOS/aeroftp-cli`, `/usr/local/bin/aeroftp-cli`, `/opt/homebrew/bin/aeroftp-cli`

  Existing users can upgrade the extension and the CLI gets discovered on first retry - no AeroFTP reinstall, no manual `cliPath` setting, no shell restart required. The `aeroftp.cliPath` override still wins when set, and the Install Guide / "Set CLI Path" flow still triggers only when every resolution step fails.

## [1.0.5] - 2026-04-22

### AeroFTP CLI requirement bumped to v3.6.0+

This extension is a thin registration wrapper - no code changes; the new capabilities below arrive automatically once the CLI is updated. Bump `aeroftp-cli` to v3.6.0 or later.

### New MCP capabilities available via this extension

- **`aeroftp_sync_tree` per-file delta breakdown**: the response (dry-run and apply) now carries `summary.delta_files[]`, an array of `{path, bytes_sent, total_size, speedup}` entries for every file serviced by the optimized rsync-over-SSH transfer path. The array is capped at 500 entries; when a run crosses the cap, `summary.delta_files_truncated: true` flags the truncation. The aggregate counters in `summary.delta_savings` keep counting past the cap, so top-line savings stay accurate even on very large trees. Both keys are omitted on runs where no file used the optimized path, preserving the absence-vs-null contract with the existing `delta_savings` block.
- **`aeroftp_read_file` soft-truncate inside the hard cap**: files that exceed the requested `preview_kb` window but sit below the 1 MB hard cap now return a truncated content payload with `truncated: true` instead of surfacing a hard error. The validator still rejects requests beyond the 1 MB hard cap. This eliminates the forced retry loop agents used to hit when they encountered a file slightly over the preview window they asked for.
- **`aeroftp_check_tree` exposes `compare_method` on the match group too**: previously only the `differ`, `missing_local`, and `missing_remote` groups carried the `compare_method: "checksum" | "size"` flag. The `groups.match` array now carries the same flag on every entry, so agents can tell whether a match was cryptographically verified via server-side checksum or fell back to size-only matching (typical on FTP where no checksum primitive exists).

## [1.0.4] - 2026-04-21

### AeroFTP CLI requirement bumped to v3.5.8+

The AeroFTP MCP server now exposes **20 tools** (up from 19) with significantly improved agent ergonomics. This extension is a thin registration wrapper - no code changes; the new capabilities arrive automatically as soon as the CLI is updated. Bump `aeroftp-cli` to v3.5.8 or later (v3.5.9 recommended for CLI-side parity).

### New MCP capabilities available via this extension

- **`aeroftp_delete_many`**: batch delete of up to 100 remote paths with configurable inter-delete backoff (`delay_ms`, default 200 ms, cap 2 000 ms). `recursive` and `continue_on_error` round out the surface; response carries per-item result + aggregate summary.
- **`aeroftp_list_servers` filtering**: optional `name_contains`, `protocol`, `limit` (default 200, cap 1 000), and `offset` arguments so agents can work against vaults with many profiles without paying a full-list parse on every invocation.
- **`aeroftp_read_file` preview window**: new `preview_kb` argument (default 5, hard cap 1 024). The too-large error message now tells the caller the window used and the cap so they can raise it or switch to `aeroftp_download_file`.
- **`aeroftp_upload_file` auto-mkdir**: new `create_parents` boolean. When true, the tool recursively mkdirs every missing parent of the destination idempotently.
- **`aeroftp_sync_tree` dry-run plan**: the dry-run response now includes a `plan[]` array (`{op, path, reason, bytes}`) plus a `planned.{uploaded, downloaded, deleted, skipped}` counter block, eliminating the need to shell out to `aeroftp-cli sync --dry-run -v` for agent-driven planning.
- **`aeroftp_check_tree` two-sided checksum**: with `checksum=true`, the tool now requests the remote checksum via `provider.checksum()` when supported, picks SHA-256 → SHA-1 → MD5, and compares algo-for-algo. Cross-algorithm mismatches safely fall back to size-only. New `compare_method: "checksum" | "size"` field on each diff entry plus a top-level `checksum_remote_supported` flag.

### Reliability

- **Connection pool auto-reset on transport failure**: pool entries are now invalidated (fire-and-forget disconnect) when a tool call fails with a transport-level error (`NotConnected`, `Timeout`, `NetworkError`, message patterns like *"Data connection is already open"*, *"broken pipe"*, *"connection reset"*). Short operations transparently retry once on a fresh connection. `aeroftp_close_connection` is no longer required after a failed FTP upload.

## [1.0.3] - 2026-04-19

### AeroFTP CLI requirement bumped to v3.5.5+

The AeroFTP MCP server now exposes **19 tools** (up from 16) plus progress notifications on long-running transfers. This extension is a thin registration wrapper and requires an AeroFTP CLI with the matching feature set.

### New MCP capabilities available via this extension

- **`aeroftp_sync_tree`**: synchronise a local directory with a remote directory. Direction (upload / download / both), dry-run, delete-orphans (unidirectional), conflict resolution (larger / newer / skip), glob excludes, max-depth.
- **`aeroftp_check_tree`**: tree diff against a remote root. Reports `match`, `differ`, `missing_local`, `missing_remote` groups with optional SHA-256 checksums and one-way mode.
- **`aeroftp_close_connection`**: explicitly evict a pooled connection by server name or id.
- **Real-time progress notifications** (`notifications/progress`): emitted on uploads, downloads, and sync_tree runs when the client attaches a `progressToken`. Rate-limited to roughly 10 Hz with a guaranteed final flush.
- **`aeroftp://connections` resource expanded**: now returns full per-connection metadata (protocol, state, idle_secs, connected_at, requests_served) plus `max_pool_size` and `idle_timeout_secs` on the envelope. Useful for agents planning cache-friendly call orderings.

### Performance note

AeroFTP MCP reuses a pooled connection across tool calls. Measured speedup against the CLI cold-start path is approximately **14x on warm calls** (13-14 ms via MCP vs ~194 ms via CLI) on a local SFTP target. This is why MCP is now the recommended transport for agent workflows that issue multiple consecutive operations against the same server.

## [1.0.2] - 2026-04-17

### Fixed

- **README Marketplace badge**: the retired `shields.io/visual-studio-marketplace` endpoint returned the literal text "retired badge" next to the label. Switched to `vsmarketplacebadges.dev` so the badge now shows the real published version.
- **AeroFTP version badge**: bumped from `v3.5.2` to `v3.5.4+` to reflect the minimum CLI version required for the `aeroftp mcp` subcommand to work.

### Required CLI

The extension registers `aeroftp-cli mcp` as the MCP server command. This subcommand was added in **AeroFTP v3.5.4**. Earlier versions will fail at startup with "unrecognized subcommand 'mcp'". Run `aeroftp --version` to confirm, and upgrade AeroFTP first if needed.

## [1.0.1] - 2026-04-16

### Changed

- License: MIT → GPL-3.0 (aligned with AeroFTP upstream).

## [1.0.0] - 2026-04-16

### Added

- **Multi-target MCP registration**: Install for Claude Code, Claude Desktop, Cursor, and Windsurf simultaneously via quick pick
- **Auto-detection**: Only shows targets that are installed on the system
- **Safe merge**: Preserves existing MCP servers in each target's config file
- **Status bar indicator**: Shows MCP server state (active, partial, inactive, no CLI, error)
- **Diagnostics command**: Per-target health check (CLI, MCP capability, config, permissions)
- **First-run prompt**: Detects `aeroftp-cli` and offers to configure all detected targets
- **Custom CLI path**: Setting for non-standard installations
- **Getting Started walkthrough**: 3 guided steps (install CLI, configure MCP, verify)
- **Platform-specific install guide**: Linux (Snap, AUR, deb, rpm, AppImage), macOS (.dmg), Windows (.msi)
- **Output channel**: Diagnostic logs and install instructions
- **Corrupt config recovery**: Option to view or overwrite malformed config files
- **Atomic writes**: Temp file + rename for safe config updates
- Cross-platform support (Linux, macOS, Windows)
