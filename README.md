# ssdwatch

Watches how much your Mac is writing to its SSD, tells you **which process** is
responsible, and alerts you when an AI coding tool starts burning through write
endurance — the failure mode in [openai/codex#28224](https://github.com/openai/codex/issues/28224),
where a TRACE-level SQLite log sink wrote ~37 TB in 21 days (~640 TB/year) on a
1 TB drive.

No dependencies, no sudo, no Homebrew. Runs on the system `/usr/bin/python3`.

## Where this came from

In July 2026, [openai/codex#28224](https://github.com/openai/codex/issues/28224)
reported that Codex's SQLite feedback-log sink defaulted to a global `TRACE`
level, persisting every log target — dependency noise and raw protocol payloads
included. One user measured roughly **37 TB written in 21 days**, extrapolating
to ~640 TB/year. On a 1 TB SSD that is ~640 full-drive writes annually, enough
to burn through a typical write-endurance warranty inside a year.

The mechanism is what makes it nasty. The database churned
`~/.codex/logs_2.sqlite` by inserting and pruning continuously: in one 15-second
sample, 36,211 rows were inserted while the retained row count stayed flat. The
file held 1.2 GiB while its `AUTOINCREMENT` counter had passed **5.5 billion**.
Every insert was a real disk write, but the file never grew — so disk-usage
tools, folder-size checks, and `du` all showed nothing wrong.

I run Codex, Claude Code and several other AI tools, and wanted to know if any
of them were doing this to my drive. That question turned out to be harder to
answer than expected, and this tool is the result.

### What the investigation actually found

- **My Codex was fine.** 157,114 lifetime inserts against 20,085 retained rows —
  a ratio of 8×. The bug report's was in the thousands. The check works cold,
  days after the fact, because `AUTOINCREMENT` never decrements its counter even
  when rows are pruned. That persistence is what makes the damage auditable.
- **`smartctl` is a dead end on Apple Silicon** (see below), which forced the
  `ioreg` + `libproc` approach.
- **AI tools were not the problem.** On this machine they account for ~8% of
  writes, with Codex specifically at ~1.4%. The real top writers were Firefox,
  Apple's neural-engine model compiler, Photos analysis, and `cfprefsd`.
- **macOS was already doing this better than I was.** Late in the process I
  found `/Library/Logs/DiagnosticReports/disk writes_*.diag` — daily
  per-process write profiles the system has been recording all along, covering
  processes that already exited. That became the `reports` command and is now
  the recommended starting point. Everything else here is live investigation.

### Corrections made along the way

Recorded because each was wrong in a way that looked plausible:

- Rates were computed in binary units (2^30) but labelled `GB`, then compared
  against TBW figures quoted in decimal TB — a ~10% apples-to-oranges error.
  Now decimal throughout for rate math; `human_bytes` stays binary and labels
  GiB/TiB.
- The file-churn detector used `st_size` and charged an mtime change the file's
  **entire** size as bytes written. Docker's sparse `Docker.raw` (59.6 GiB
  logical, 22.8 GiB allocated) was therefore reported as 59.6 GiB written in a
  30-second window in which the disk counter moved 50 MiB. Now uses `st_blocks`,
  and the column is labelled an upper bound with ground truth printed alongside.
- Per-process snapshots systematically undercount short-lived processes, since a
  process that exits takes its counter with it. An early "AI tools are 0.68% of
  writes" claim came from exactly that blind spot; the daily reports put the
  real figure closer to 8%.

## Why not just use smartctl / DriveDx

On Apple Silicon the internal SSD is behind Apple's own NVMe controller
(`AppleANS3CGv2Controller`), and `smartctl` can't read its SMART attributes —
there is no accessible `Data Units Written` / percentage-used counter. Verified
on this machine: `APPLE SSD AP1024R`, macOS 27, arm64.

So ssdwatch uses two counters that *are* available, neither requiring sudo:

| Source | What it gives |
|---|---|
| `IOBlockStorageDriver` → `Statistics` → `Bytes (Write)` (via `ioreg`) | Whole-disk host writes, cumulative since boot |
| `proc_pid_rusage(RUSAGE_INFO_V2).ri_diskio_byteswritten` (via `libproc`) | Per-process bytes written — the same counter Activity Monitor's Disk tab shows |

Per-process attribution was validated against a controlled 400 MiB writer and
came back exact.

## Usage

No install step. Run it directly when you want to know what's going on:

```bash
./ssdwatch reports   # BEST: daily per-process history from macOS's own profiler
./ssdwatch top       # how much has each running process written, ever
./ssdwatch churn     # SQLite: runaway insert detection, incl. historical
./ssdwatch files     # which files are being written, any format
./ssdwatch watch     # live: who is writing to disk right now
./ssdwatch status    # rates, endurance projection, top writers
```

**Start with `reports`.** macOS profiles disk writes continuously and drops a
daily per-process breakdown in `/Library/Logs/DiagnosticReports/disk writes_*`.
It covers **processes that have already exited**, goes back as far as the
reports are retained, and needs no setup whatsoever — it has been running since
long before you installed this tool. Nothing else here comes close for
retrospective analysis; the rest of the commands exist for live investigation
and for the SQLite-specific check.

`top` and `churn` are the two to run **after** a session — they read counters
the kernel and SQLite have been maintaining all along, so they work cold. See
[Do I need to be running it?](#do-i-need-to-be-running-it-while-the-tool-misbehaves)

## Do I need to be running it while the tool misbehaves?

Mostly no. Three of the counters are **cumulative and persistent**, so the
system has already been recording on your behalf and you can just ask afterward:

| Command | Catches damage after the fact? | Why |
|---|---|---|
| `reports` | **yes, best** | macOS has been profiling disk writes per process all along, including processes that exited. Days of history, zero setup. |
| `top` | partly | The kernel counts per running process since it started — but a process that already exited took its counter with it, so `top` systematically **undercounts** short-lived tools. Use `reports` to see those. |
| `churn` (ratio) | **yes** | `sqlite_sequence.seq` is the highest rowid ever used. `AUTOINCREMENT` never decrements it, even when rows are pruned — which is exactly how the reporter saw 5.5 billion against 0.5M retained rows. |
| `status` (since boot) | **yes** | The `ioreg` whole-disk counter accumulates from boot. |
| `churn` (rows/min) | no | Needs two readings to make a delta. |
| `files` | no | Size/mtime diff between two scans. |
| `watch` | no | Live by definition. |
| `status` (trailing rates) | no | Needs `sample` to have been running periodically. |

So the practical answer: **run `ssdwatch top` and `ssdwatch churn` after a codex
session**, cold, and they'll tell you what happened while you weren't looking.
Reach for `watch` and `files` only when you already suspect something and want
to see it live.

The one genuine gap is short-lived processes — something that starts, writes
hard, and exits between your checks leaves no per-process trace. Only the
`sample` agent catches those, and only if it happens to sample in the window.

## What it covers

This is not codex-specific, but the three layers have different reach:

| Layer | Command | Coverage |
|---|---|---|
| Per-process writes | `watch`, `status` | **Every process on the machine.** Nothing is filtered. |
| File/directory churn | `files` | Every watched directory, any storage format |
| SQLite insert churn | `churn` | SQLite databases only |

**Per-process attribution needs no configuration ever.** It enumerates all
readable processes; the `process_labels` config only maps them to friendly
names (codex, claude-code, cursor, ollama...). A tool you install next month
shows up immediately under its binary name.

`files` is the format-agnostic one, and it's what covers the non-SQLite tools:

| Tool | Storage | Caught by |
|---|---|---|
| codex | SQLite + autoincrement | `churn` and `files` |
| Claude Code | JSONL append (`projects/`, `history.jsonl`) | `files` |
| Claude desktop, VS Code, Cursor, Codex app | Electron LevelDB | `files` |
| ollama | plain logs + model blobs | `files` |

`churn` **auto-discovers** SQLite databases under the watched directories
rather than using a fixed list, so new ones are picked up on their own.

### Adding tools

`watch_dirs` in `~/.ssdwatch/config.json` is the only list worth maintaining,
and missing directories are skipped silently — listing a tool you don't have
costs nothing. To find what you're not watching:

```bash
./ssdwatch paths --discover
```

That lists recently-active directories under `~` and `~/Library/Application
Support` that aren't in your config. It's how I found that the Codex *desktop
app* (`~/Library/Application Support/Codex`, 121 MB with its own SQLite DBs)
was being missed entirely while only `~/.codex` was watched.

### Optional: background monitoring

If you'd rather be alerted than check manually:

```bash
./ssdwatch install     # launchd agent, samples every 5 min (-m to change)
./ssdwatch uninstall
```

Two things to know before you do:

- **It appears in System Settings → Login Items as `python3`, not `ssdwatch`.**
  macOS labels background items by the executable, and the plist's program is
  the interpreter. An unidentifiable login item is poor hygiene — if you don't
  want that, stick to running the commands manually.
- **Install copies the script to `~/.ssdwatch/ssdwatch`** and points launchd at
  the copy. Not tidiness: a launchd agent gets no TCC access to `~/Documents`,
  `~/Desktop` or `~/Downloads` and dies with `Operation not permitted` before it
  can open a script stored there. Re-run `install` after editing this file.

Confirm alerts can reach you with `./ssdwatch test-notify`. If nothing appears,
approve notifications for **Script Editor** in System Settings → Notifications
(that's what `osascript` posts as), or `brew install terminal-notifier`, which
ssdwatch will prefer automatically.

## What it can and can't do

No network imports at all — no `socket`, `urllib`, `http`, `requests`, `ssl`.
The only external commands it invokes are `ioreg`, `sysctl`, `ps`, `du`
(read-only), `osascript` (posts notifications) and `launchctl` (only on
install/uninstall). It writes solely to `~/.ssdwatch/`, and opens the watched
SQLite databases read-only (`mode=ro`).

## Commands

```bash
./ssdwatch status        # summary: rates, endurance projection, top writers
./ssdwatch watch         # live view, refreshing every 10s — who is writing NOW
./ssdwatch churn         # sample watched SQLite DBs for runaway inserts
./ssdwatch paths         # size up ~/.codex, ~/.claude, ~/.ollama, etc.
./ssdwatch sample -v     # one sampling cycle, printed (what launchd runs)
./ssdwatch test-notify   # confirm notifications actually reach you
./ssdwatch config        # write/print ~/.ssdwatch/config.json
```

## What triggers an alert

All thresholds live in `~/.ssdwatch/config.json`.

| Alert | Default trigger |
|---|---|
| High SSD write rate | >25 GB/hr in the current window **and** >25 GB/hr over the trailing hour, with ≥15 min of history |
| Process writing heavily | A single process exceeds 8 GB/hr **and** wrote ≥1 GB in the window |
| Endurance projection | Trailing-24h rate annualizes to >120 TB/year |
| Runaway SQLite logging | A watched DB inserts >2000 rows/min |

The double condition on the first two is deliberate: a one-off Xcode build,
`docker pull`, or Ollama model download should not page you. Each alert has a
60-minute cooldown. Alerts go to Notification Center and append to
`~/.ssdwatch/alerts.log`.

## The two churn detectors

### `files` — format-agnostic

Snapshots allocated size (`st_blocks`, not `st_size` — sparse files like
`Docker.raw` report 59.6 GiB logical against 22.8 GiB real) and mtime across
every watched directory, waits, and re-snapshots.

- **growth / new** — *measured.* Allocation actually increased by this much.
- **touched** — **an upper bound, not a measurement.** An mtime change proves
  the file was written; it says nothing about how much. A single byte changed
  in a 20 GiB VM image is indistinguishable from a full rewrite.
- **deleted** — count of files that disappeared

The touched column still earns its place — it's the only way to see LevelDB
compaction or SQLite page updates, which leave file size unchanged and are
invisible to `du`. Just read it as "these files saw write activity", not as a
byte count.

Every run prints the whole-disk counter for the same window as ground truth. If
touched exceeds it, the bound is loose and the tool says so explicitly.

Costs about 0.4s per scan across ~25,000 files, so it's cheap to run for a
minute while an agent works.

### `churn` — SQLite-specific

This is the part that catches the codex bug specifically, and it's the reason
watching folder sizes isn't enough.

The pathological pattern is *insert-and-prune*: rows are written and deleted
continuously, so every insert is a real disk write but **the file never grows**.
The issue reporter's DB held 1.2 GiB while its autoincrement counter had passed
5.5 billion — billions of rows written to disk, half a million retained.

So ssdwatch tracks `sqlite_sequence.seq` (lifetime insert count, index-backed
and cheap) against `PRAGMA page_count`. Sequence climbing while pages stay flat
is the signature.

`ssdwatch churn` also prints the lifetime-to-retained ratio. On this machine:

```
logs_2.sqlite:logs   157,054 lifetime   0 rows/min   retained 20,045   ratio 8x
```

**Your codex 0.144.6 is not affected** — 157k lifetime inserts against 20k
retained rows is normal log rotation. The reporter's ratio was in the thousands.

Log writes only happen during active sessions, so re-run `ssdwatch churn` while
an agent is actually working to get a meaningful sample.

## If a tool does start churning

For codex, the workaround from the issue is a SQLite trigger that drops inserts
until a fix ships. Quit codex first, then:

```bash
sqlite3 ~/.codex/logs_2.sqlite "CREATE TRIGGER IF NOT EXISTS block_log_inserts BEFORE INSERT ON logs BEGIN SELECT RAISE(IGNORE); END;"
```

Reverse it with `DROP TRIGGER block_log_inserts;`. This is a local hack against
an app-managed database — expect it to be wiped by a schema migration, and drop
it once the upstream fix lands. It will also make in-app feedback reports
useless, since there will be nothing to attach.

## Known limitations

- **Short-lived processes are invisible to attribution.** The per-process
  counter is read at sample time, so a process that starts and exits between
  samples contributes to the whole-disk total but lands in `(unattributed)`.
  Long-lived daemons — codex app-server, claude, node, ollama — are exactly the
  case this handles well. Use `ssdwatch watch -n 2` to catch short bursts.
- **Root-owned processes can't be read** without sudo (`proc_pid_rusage`
  returns EPERM). They also land in `(unattributed)`.
- **These are host writes, not NAND writes.** The drive's internal write
  amplification is not visible, so real flash wear is somewhat higher than
  reported.
- **The TBW budget is a guess, and the softest number here.** Apple publishes no
  endurance figure for its soldered internal SSDs, so the 600 TB default is
  inferred by analogy with 1 TB consumer TLC NVMe drives, which are warranted
  from ~200 TBW (Crucial P3) to ~600 TBW (Samsung 990 Pro, WD SN850X). 600 is
  the **optimistic** end — set `tbw_budget_tb` to 200 for a pessimistic view.
  It's also a warranty threshold, not a failure point: drives routinely survive
  well past it. It only affects the projection line and one alert.
- **Units:** rates and the endurance projection use decimal GB/TB (10^9/10^12)
  to match how TBW is specified. File and directory sizes use binary units and
  are labelled GiB/TiB. Mixing the two understates the projection by ~10%.
- **Sleep dilutes rates.** Time asleep counts as elapsed time with near-zero
  writes, so trailing rates read low after an idle period. This errs toward
  under-alerting, not over.

## Footprint

One JSON line per sample in `~/.ssdwatch/samples.jsonl` — roughly 90 KB/day at
the 5-minute default, rotated at 8 MB. The monitor is not going to be the thing
wearing out your drive.

## Reference numbers from the machine this was built on

Captured 2026-07-25 on a MacBook Pro (M1 Max, 64 GB, `APPLE SSD AP1024R` 1 TB,
macOS 27), as a sanity check for what "normal" looks like on an active dev
machine:

- **64.5 GB/day average → ~24 TB/year**, per macOS's own daily profiler across
  six days (range 43–92 GB/day depending on workload). The `ioreg` counter
  independently gave ~25 TB/year over the same period, which is a useful
  cross-check of both methods.
- Against a 600 TB budget that's ~25 years; even at a pessimistic 200 TBW it is
  8+ years. The drive was never the constraint.
- Share of writes by AI tooling: ~8% confirmed (Claude 19.3 GB, ChatGPT 6.9 GB,
  codex 5.5 GB over six days), possibly up to ~17% depending on how much of the
  33.8 GB attributed to `node` is Claude Code rather than ordinary dev work.
  Only 5.5% of those `node` samples carried coalition data to disambiguate.
- Largest single writers were `firefox` (~36 GB), `ANECompilerService` (~25 GB,
  Apple Neural Engine model compilation), `cfprefsd` (~11 GB) and `analyticsd`
  (~8 GB, the "Share Mac Analytics with Apple" setting).
