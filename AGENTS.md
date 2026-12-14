# MeetingScribe

Native macOS app (SwiftPM, macOS 26, arm64) that captures a live meeting, transcribes it
on-device, and asks the `claude` CLI for real-time ASK / FLAG / ANSWER suggestions against a
context brief. It is used in live client meetings, so capture must keep working after every change.

## Two locations; keep them separate

| What | Where |
| --- | --- |
| Source + build (this repo) | `/Volumes/Cache/repos/MeetingScribe` |
| Runtime data | `~/Documents/MeetingScribe`: `context.md`, `contexts/*.md` (+ `contexts/.meta/`), `sessions/` |

The data path is hardcoded in `src/Store.swift` (`Paths.root`). Another agent session reads
`sessions/` live, so the paths and file formats there are a contract: leave them unchanged.
Keeping data off the external drive also means meetings still work if the Cache drive is unmounted.

## Build, sign, install, test

```bash
./build.sh            # compile + sign into build/MeetingScribe.app
./build.sh --install  # also installs to /Applications and registers with LaunchServices/Spotlight
build/MeetingScribe.app/Contents/MacOS/MeetingScribe --workflowtest --out <dir>   # offline workflow checks (release.sh runs these)
```

- Swift 5 language mode on purpose, to avoid strict-concurrency churn. Dependency pins live in `Package.swift`.
- `build.sh` fetches the diarization model once into `build/models` (pinned revision) and bundles it,
  so a meeting never downloads anything.
- Dev builds are signed with the stable "ImageSmith Dev" identity so the Screen Recording (TCC) grant
  survives rebuilds. Ad-hoc signing (`SIGN_ID=-`) ties the grant to the binary hash, so every rebuild
  silently revokes it and capture fails with SCStreamError -3801; `build.sh` refuses it.
- `build.sh --install` requires a normal Quit and preserves an existing Developer ID installation.

## Releases and Sparkle updates

Sparkle is embedded and signed inside-out by `build.sh`. Dev builds use ImageSmith Dev without hardened
runtime, because that self-signed identity has no Apple Team ID for framework library validation.
Releases use Apple Development for preparation, then Xcode cloud Developer ID, hardened runtime,
notarization and stapling. The phased, resumable workflow is `scripts/release.sh`
(prepare / submit / finish / publish / status); read `docs/updates.md` before releasing.

The Sparkle signing key stays in the login Keychain (account `meetingscribe`); only its public key is in
Info.plist. Ask Scott if Keychain authorization fails, rather than exporting the key or changing
Keychain permissions. `AppUpdater` defers updates during capture start/stop, preparation and summary work.

## Contracts and non-obvious behavior

- Capture (`Capture.swift`): one `SCStream`. `.audio` = REMOTE (everything the Mac plays, i.e. the call),
  `.microphone` = LOCAL. Channel separation is by source, not by speaker.
- `sessions/<ISO8601 start>/transcript.jsonl` lines are `{"t","ch":"remote"|"local","text","spk"?}`
  (`spk` only when known); `transcript.txt` is `[HH:MM:SS] REMOTE: …`, deliberately without speakers.
  Both are fsync'd per write. Lines are appended in finalization order, so `t` can be a few seconds out of order.
- Additive per-session files (`Meeting.swift`): `meeting.json`, `speakers.json` (`{"R2":"Bethany"}`),
  `notes.md`, `highlights.jsonl`, `summary.md`.
- Model calls (`ModelPolicy.swift`, `ModelRunner`) run `claude -p --output-format stream-json --safe-mode
  --restricted --strict-mcp-config --no-session-persistence --tools ""` with an explicit model and effort per
  role, and strip inherited model/effort environment overrides. Keep these flags: the user's own Claude
  settings, MCP servers and tools must not leak into meeting calls. `LiveAdviceTests.swift` checks them.
- `BriefBuilder.swift` builds briefs with `claude -p --restricted --tools Read,Glob,Grep,Bash[,WebSearch]
  --add-dir <folders> --add-dir ~`. Headless Bash is limited to read-only commands, and `--restricted` ignores
  the user's settings so a permissive allow rule can't turn it into a writer.
- The brief owns the advisor's instructions; the app adds none.
- Speaker labels (`R1…R8` / `L1…L8`) are anonymous, per channel and per session; nothing links a voice to a
  name across channels or meetings.

## Dev modes (`src/Main.swift`)

- `--selftest N`: live capture for N seconds. Run it as
  `open -W /Applications/MeetingScribe.app --args --selftest 60` so TCC attributes it to the bundle;
  it logs to `~/Documents/MeetingScribe/selftest.log`.
- `--filetest remote.wav local.wav`: feeds audio files through the real transcription path.
- `--advisortest transcript.jsonl [--brief path]`: runs two advisor cycles.
- `--render out.png [--dark] [--route prep|build|live|brief|session]`: renders the UI offscreen with sample
  data. The sidebar renders blank offscreen; screenshot the real window for that.
- `--buildbrief <folder|-> "<description>" [--out path]`, `--summarize <session dir>`, `--projectcheck <folder> [--out path]`.
