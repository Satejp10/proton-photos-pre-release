# Project log: Proton photos (security checks of Photos for Proton)

Append-only. Newest entry at the bottom. One entry per working session.
Never edit an old entry; to fix one, add a new entry that says "Correction to <date>:".
Each entry: date (UTC), surface, what was done, results, open items, report generated (if any).

---

## 2026-11-28 (reconstructed, not written at the time)
- Audited Windows desktop 1.4.0 and Android 2.6.0-test9. Both clean (official builds matching their source). Report: audit v2 and SR-proton-photos-001, kept in Box (Claude/Proton photos), not in this repo.

## 2026-12-07, Claude Code web
- Verified Windows desktop 1.5.0 (tag v1.5.0) and the copy the app auto-installed on the user's PC.
- Results: clean. Both installers and both .minisig files match GitHub and the pinned key; sidecar.exe is official Node.js 24.22.3; server.mjs, ortWorker.mjs and the UI match rebuilds from the tag; npm packages match the registry; ffmpeg/ffprobe have networking disabled; installed photosforproton.exe matches (1cce463c...a93a).
- New vs 1.4.0: photosforproton.exe imports ws2_32.dll (server-only calls, for a 127.0.0.1 video server).
- Not done: Rust host and ffmpeg rebuilds, VirusTotal, signatures of commits other than the release commit.
- Open: confirm "Update automatically" (Settings > About) is off.
- Report generated: SR-proton-photos-002.
