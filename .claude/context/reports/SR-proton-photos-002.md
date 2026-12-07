**FOR CLAUDE.AI:** This is a status report generated inside Claude Code for the project below. Read it fully, update your stored memory for this project from Section 6, then reply with a short confirmation of what changed plus answers to any of Section 3's open questions you can address. Do not restate the report back to me. Treat Section 2 as current truth and anything you remembered previously as superseded.

---

```yaml
report_id: SR-proton-photos-002
project: Proton photos (security checks of the unofficial "Photos for Proton" apps)
repo: none for the audit itself; this session ran in github.com/Satejp10/proton-photos-pre-release (a copy of the Android app's repo) and checked github.com/gitakoos/photos-desktop
branch: claude/dazzling-faraday-fegdt1
generated_utc: 2026-12-07T21:04Z
surface: claude code web
session_id: session_01JgeXKD9NmnjqA36hg6sofA
project_started: 2026-11-28 (first audit; from the audit report in Box, not from git)
days_active: n/a (the repo's git history belongs to the app, not to this audit)
total_commits: n/a
commits_since_last_report: n/a
previous_report: SR-proton-photos-001 (2026-11-28)
previous_report_delivered_to_chat: yes (it is in Box and folded into the STATUS files)
supersedes: none (adds the 1.5.0 check; SR-001 and the audit report v2 stay valid for 1.4.0 and Android)
standalone: true
```

---

# TLDR

- **What:** a check that Photos for Proton desktop **1.5.0 for Windows** (github.com/gitakoos/photos-desktop, tag v1.5.0, released 2026-12-06) is an official build matching its public source, and that the copy the app auto-installed on the user's PC matches it.
- **Status:** **Clean.** Every check in the re-verify steps was done. Both installers and both signatures match GitHub and the pinned key. Everything that can be rebuilt matched byte for byte, and the installed `photosforproton.exe` is identical to the verified one.
- **Changed since SR-001:**
  - The main program now imports the Windows sockets library. It uses only server calls, for a new local-only video server, and nothing that opens outbound connections.
  - The bundled Node.js went from 24.15.0 to 24.22.3.
  - The signatures and the release commit's signature were checked this time.
- **Blocked:** nothing.
- **Next:** keep "Update automatically" off (Settings → About), and re-verify each new release before installing it.
- **Needs a decision from you:** confirm that "Update automatically" is now off.

---

# 1. Delta since SR-proton-photos-001

**Shipped (checked):**
- 1.5.0 verified end to end: the release files, the source diff and the installed copy. `[verified: check_release.py run, see Section 5]`
- The minisign signature check was done for the first time; 1.4.0's audit couldn't fetch the signature file. `[verified: minisign_verify.py]`
- The v1.5.0 release commit carries a valid SSH signature from the developer's GitHub signing key. 1.4.0's commit was unsigned. `[verified: sshsig_verify.py]`

**Changed direction:** none.

**New problems:** none found. One rule from the 1.4.0 checklist no longer holds as written. "No networking DLL imports" is now false for `photosforproton.exe`, which imports `ws2_32.dll`. It is explained in 2.3 and is not a concern.

**Dropped:** nothing.

---

# 2. Full state (standalone)

## 2.1 What this is and why
- **Photos for Proton** is an unofficial photo app for Proton Drive by one developer ("Akoos", GitHub `gitakoos`). It is not affiliated with Proton AG. It has an Android app and a Windows desktop app.
- This project is the user's security check of those apps before and while using them.
- On 2026-11-28 the user audited Windows 1.4.0 and Android 2.6.0-test9 and found them clean.
- The Windows app's "Update automatically" setting was on, and it installed 1.5.0 by itself. This report checks that release and the installed copy.

**Hard constraints:**
- Install only files whose SHA-256 matches the GitHub release digest.
- Windows updates must verify against the pinned minisign key `RWSwAiqujmDd0nLz1I4pZntgpQAwmiU7zLI37NrHQ76aG2aYH8ChtkL5`.
- Re-verify every new build before installing it.
- Never mark a check as passed unless it was done.

## 2.2 Timeline
- 2026-11-28: audit of Windows 1.4.0 and Android 2.6.0-test9; both clean. `[logged: 2026-11-28, audit report v2 in Box]`
- 2026-12-06: 1.5.0 released (published 2026-12-06T00:26:41Z). `[verified: GitHub releases API, fetched through Bright Data]`
- Between 2026-12-06 and 2026-12-07, the PC auto-updated from 1.4.0 to 1.5.0. `[verified: the user's PowerShell output shows DisplayVersion 1.5.0]`
- 2026-12-07: this check. Report generated 2026-12-07T21:04Z.

## 2.3 Results

**Verdict: clean.** 1.5.0 is an official build that matches its public source as far as it can be rebuilt. The copy installed on the PC is that build.

| Check | Result | Detail |
|---|---|---|
| Installer SHA-256 vs GitHub digest | **pass** | Full installer and the Update-from-1.4.0 installer, plus both `.minisig` files, all equal GitHub's digests. `[verified: sha256sum]` |
| Minisign signature, pinned key | **pass** | Both installers are valid. The key id D2DD608EAE2A02B0 matches. The trusted comments read `version:1.5.0` (full) and `version:1.5.0 from:1.4.0` (update). `[verified: minisign_verify.py]` |
| Payload unpack | **pass** | Full installer: 363 zip entries (356 files plus 7 empty folder entries). Update installer: 6 files, all byte-identical to the full installer's copies. `[verified: exe_scan.py, check_release.py]` |
| `sidecar.exe` vs nodejs.org | **pass** | Official Node.js v24.22.3 `win-x64/node.exe`, byte-identical to SHASUMS256.txt. `[verified]` |
| `server.mjs` / `ortWorker.mjs` rebuild | **pass** | Byte-identical to my rebuild from tag v1.5.0. `[verified: cmp]` |
| npm packages | **pass** | 7 packages and all 343 files match the official npm tarballs. Every tarball matches its lockfile integrity, and the shipped lockfile agrees with the tag's on all 32 entries. `[verified]` |
| UI vs Tauri asset table | **pass** | All 25 asset names are present. 24 of 25 assets decompress to my rebuild's exact bytes. `index.html` has the same structure, re-formatted by Tauri's build step, as in 1.4.0. The CSP hash of the main UI script is present. The UI was rebuilt twice with identical output. `[verified: check_release.py, html_same.py]` |
| Update key and CSP in the exe | **pass** | The pinned key string and all 11 CSP directives from `tauri.conf.json` are present. `[verified]` |
| No networking DLL imports | **changed, explained** | The installer imports none. `photosforproton.exe` now imports `ws2_32.dll` (1.4.0 imported none). The imported calls are WSAStartup, WSASocketW, bind, listen, accept, recv, send, getsockname, setsockopt, shutdown, closesocket and getaddrinfo, with no `connect`, so the program cannot open outbound connections itself. The source has one socket user on Windows: the new video server, `app/src-tauri/src/video_play.rs:205`. It binds 127.0.0.1 only, checks the Host header at :324 and a token at :332. `TcpStream::connect` appears only in its test module (:432 onward). `files_drive.rs` and `tiny_http` are Linux-only (`lib.rs:46`, Cargo.toml Linux section). `[verified: pefile, grep of v1.5.0 and v1.4.0 sources]` |
| ffmpeg / ffprobe `--disable-network` | **pass** | Both have `--disable-network` and the file and pipe protocols only, and import no networking DLLs. Their configure strings match the tag's `ffmpeg/build.sh` exactly (with libjxl added). Both were built 2026-11-28. `[verified]` |
| Other payload files | **pass** | `LICENSE`, `NODE-LICENSE.txt`, `THIRD-PARTY-NOTICES.txt` and the search vocabulary are identical to the tag. `package.json` is exactly what `sidecar/build.mjs:175-177` writes. `[verified: cmp]` |
| Web addresses in `photosforproton.exe` | **pass** | Only expected ones: account.proton.me, github.com, tile.openstreetmap.org, akoos.eu, www.photosforproton.eu, developer.microsoft.com (the WebView2 link), plus local-only names (127.0.0.1, ipc.localhost, asset.localhost, pfpview.localhost). `[verified: string scan]` |
| Release commit signature | **pass** | Tag v1.5.0 points to commit `6fe31d7`. Its SSH signature is valid with gitakoos's GitHub key "PC commit signing" (ssh-ed25519, added 2026-11-21). `[verified: sshsig_verify.py]` |
| Source diff v1.4.0..v1.5.0 | **pass** | 49 commits, nothing worrying; findings below. `[verified: read the diff]` |
| Installed copy | **pass** | `photosforproton.exe` in `%LOCALAPPDATA%\Photos for Proton` has SHA-256 `1CCE463C…A93A`, the same as the verified payload. `[verified: the user's PowerShell output vs payload]` |
| Rust host rebuild | **not done** | Needs a Windows toolchain. This is the same limit as the 1.4.0 audit. |
| ffmpeg rebuild | **not done** | Not byte-reproducible here (same as 1.4.0). |
| VirusTotal | **not done** | Not attempted. |

**New hashes (SHA-256):**
- `Photos-for-Proton-Setup.exe` 1.5.0: `81866a552715a3424eeb4cdc72b8c789c95339ca36cc5ab09066eaffa7875066` (88,562,688 bytes)
- `Photos-for-Proton-Update-from-1.4.0.exe`: `43a689f41c517a19dcfbea3ea79a9475139dae6ef0ae45ec0c5021702f374f16` (67,757,056 bytes)
- `photosforproton.exe`: `1cce463cef029963040b9a3645f2786f03499b237fd175db13bedcb38e83a93a`
- `resources\sidecar.exe` (Node.js 24.22.3): `86fc4785327db5f5c7558dc6156c543b433c313e813a222e088086222ab4afa6`
- `resources\sidecar\server.mjs`: `8d9e6f42e2c2d8e1d4af13ad7e2f7959f07c04debcf37c124643ff4bd478e331`
- `resources\sidecar\ortWorker.mjs`: `f94012c1674c4f8a314d909b2dadfef04a22d125f439caa81ebe2049dca909ee`
- `resources\ffmpeg\ffmpeg.exe`: `e953b2e2122d01968a15c8cc2f402b74b3bf2d4a6961bf76a5c183b0dd5ae144`
- `resources\ffmpeg\ffprobe.exe`: `c40809685819c9da9f91c2f049f059017f93e5152eba4ed0467bf325b2d292f3`

**Source diff findings (file:line at tag v1.5.0)** `[verified: read this session]`
- **Network:**
  - No new host that the app fetches from.
  - The one new real host is docs.proton.me. It opens in the browser for Proton Docs files and the New document and New spreadsheet actions (`app/src/lib/myFilesPanes.ts:207`, `sidecar/proton/myFilesContent.ts:297`).
  - New command `open_web_link` (`app/src-tauri/src/lib.rs:3744`, filter `is_web_link` at :3701) opens http(s) and mailto links in the default browser. It runs only on a click (`MarkdownView.tsx:90`, `MyFiles.tsx:532` and :1387).
  - New local video server, described in the table above.
  - The CSP is unchanged (`script-src 'self'`; `connect-src 'self' ipc: http://ipc.localhost`).
- **Telemetry:**
  - None added: no analytics, crash reporting or tracking.
  - New logging stays on the PC: `resource_log.rs` (only with Detailed logging on), download-slot counts and screen names.
- **Keys, passwords, session:**
  - Sign-in and key code are unchanged: `browserLogin.ts`, `vault.ts`, `sessionLock.ts`, `vaultKeep.ts`, `api.ts`, `hello.rs`. `secure_store.rs` changed only its tests.
  - New caches are sealed with the existing store key (`sidecar/proton/store.ts`).
  - New plain-text files hold no secrets:
    - `computer_device.txt` and `computer_folders.txt` hold a Drive device id and hashed folder ids (`session.ts:2877`, :2887).
    - `account_owner.txt` holds a SHA-256 tag of the user id (`accountState.ts:119`).
- **Updater:**
  - Unchanged: `sidecar/update.ts`, `update_sig.rs` (the key at :46 equals the pinned key), `setup/sign-update.mjs`, `setup/payload.mjs` and `build-setup.ps1`.
  - It still takes pre-releases (`sidecar/update.ts:87-88`).
- **Dependencies:**
  - New UI packages: docx-preview 0.4.1, dompurify 3.5.0, jszip 3.10.1 (plus helpers), marked 18.2.0, pdfjs-dist 6.5.438.
  - New sidecar package: ignore 7.0.16, bundled into `server.mjs`.
  - All 31 new packages match npm's integrity values.
  - Rust: url 2.5.9, form_urlencoded 1.2.3 and cookie 0.18.3; their checksums match crates.io.
  - The ffmpeg recipe adds libjxl v0.13.0 at a pinned commit.
- **Deletes and uploads:**
  - Deleting from the Explorer folder already sent photos to the Proton trash in 1.4.0. 1.5.0 adds an off switch, default on (`cloud_mount.rs:446-451`, `explorer_rules.rs:432`).
  - Two-way folder sync runs only on folders the user adds (`sidecar/server.ts:407`). More than 20 deletes at once wait for a yes (`computerSyncPlan.ts:577`).
  - The `%TEMP%` sweep removes only the app's own files (`cloud_mount.rs:625`).
- **Outside contributors:**
  - msallin: PRs #10-#18 merged with empty diffs. #44-#46 are small speed changes.
  - solarizeddev: PRs #33-#37, #39 and #40 cover date fixes, resize, map zoom, a trash cache, a Linux profiler (not shipped) and face circles.
  - None of them touches networking, uploads or credentials.

**Install location and the auto-update switch** `[verified: source]`
- **Install location:**
  - `%LOCALAPPDATA%\Photos for Proton\photosforproton.exe` (`setup/src-tauri/src/lib.rs:689-690`).
  - The actual folder is in `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\PhotosForProton`, value `InstallLocation`.
- **"Update automatically":**
  - Settings → About ("Version, updates and links"), Windows only (`app/src/views/Settings.tsx:1993`).
  - It is on by default in official builds (`app/src/lib/updatePrefs.ts:37-46`) and checks each time the window is shown.
  - **It installs pre-releases too.**
- **How the PC updated:** a 1.4.0 app downloads `Photos-for-Proton-Update-from-1.4.0.exe`, which carries only the 6 changed files. It runs the file only if the signature verifies with the pinned key and says `from:1.4.0`. That file is verified above.

**Differences from the 1.4.0 audit:**
1. `photosforproton.exe` imports `ws2_32.dll`, for the local video server; it has no outbound calls.
2. Node.js 24.15.0 → 24.22.3, still the official nodejs.org build.
3. ffmpeg and ffprobe now match the current build recipe. 1.4.0's lagged behind it.
4. Minisign signatures were checked, and passed. In 1.4.0 they couldn't be.
5. The release commit is SSH-signed. 1.4.0's wasn't.
6. The UI has new npm packages, and the sidecar has one; all are listed above.
7. New features: Proton Docs links, a switch for Explorer deletes and new sealed caches.
8. The installed copy came from the update installer, not the full installer. Both are verified and consistent.

**Uncommitted work in progress:** none (this report and the log are committed).

## 2.4 Decisions

| Decision | Date | Why | Rejected | Reversible? |
|---|---|---|---|---|
| Check both the full installer and Update-from-1.4.0 | 2026-12-07 | The PC was updated by the update installer (`sidecar/update.ts` picks it for a 1.4.0 app) | Checking only the full installer would not cover what actually ran | cheap |
| Fetch GitHub metadata through Bright Data and have the user upload the binaries | 2026-12-07 | This session's proxy refuses github.com release pages and api.github.com (403) | Routing around the proxy; not allowed | cheap |
| Accept `ws2_32.dll` in `photosforproton.exe` | 2026-12-07 | Server-only imports, no `connect`; one source user, bound to 127.0.0.1 | Marking it a fail; the 1.4.0 rule was "no networking libraries", but no outbound capability exists | cheap |
| Treat the `index.html` difference as expected | 2026-12-07 | Same tags and references; Tauri re-serialises HTML at build time, the same as in 1.4.0 | Byte equality; impossible after Tauri's rewrite | cheap |

## 2.5 Dead ends
- `git verify-commit` fails here because the session's signing wrapper only signs, and `ssh-keygen` isn't installed. Use `sshsig_verify.py` instead.
- `api.github.com` and the github.com release pages return 403 in this cloud session. Don't retry. Use Bright Data for metadata and have the user upload binaries.

## 2.6 Invariants (do not break)
- Install only files whose SHA-256 matches GitHub's digest, and on Windows only if the minisign signature verifies with `RWSwAiqujmDd0nLz1I4pZntgpQAwmiU7zLI37NrHQ76aG2aYH8ChtkL5`.
- Keep "Update automatically" off. It is on by default and installs pre-releases.
- Treat every downloaded binary as untrusted: unpack each in a new, empty folder, keep scripts separate and run Python with `-I`.
- A check that couldn't be done is "not done", never "pass".

## 2.7 Known issues and debt
- The compiled Rust host and ffmpeg are not rebuilt from source. Trust in those two parts rests on matching strings, imports, the key, the CSP and the UI table, not on a rebuild. This is deliberate (no Windows toolchain) and unchanged from 1.4.0.
- The GitHub release is not marked immutable, so the developer could replace its files later. The hashes above are the ones checked on 2026-12-07.
- On the PC, only `photosforproton.exe` was compared. The other 5 updated files came from the same signed installer, so they are very likely identical `[inferred]`. The optional command in Section 7 checks them.
- Of the 49 commits, only the release commit's signature was checked.

---

# 3. Open questions for you

1. Is "Update automatically" (Settings → About) now off? This has been open since 2026-11-28.
2. Do you want to stay on 1.5.0 now that it is verified, or hold here until the next release is verified?

---

# 4. Next actions

1. **Turn off "Update automatically"** (Settings → About). This is first because while it's on, any new release, pre-releases included, installs without a check. Acceptance: the switch shows off.
2. **Before installing any later Windows release, re-verify it in Claude Code** with `Photos-for-Proton-reverify-steps-v2.md` from Box. Upload the installer, its `.minisig`, and, for an in-app update, `Update-from-<your version>.exe` with its `.minisig`.

---

# 5. Verification ledger

**Ran this session:**
- `sha256sum` on the 4 uploaded files: all equal GitHub's digests.
- `python -I check_release.py`: hashes, minisign, unpack, update-vs-full, sidecar.exe vs nodejs.org, bundle rebuilds, npm, UI table, key, CSP, imports and ffmpeg. All passed except the `ws2_32` item (explained) and two npm false alarms, caused by empty folder entries the unpacker wrote as files. They were fixed and re-run with `--recheck`, and passed.
- `html_same.py`: `index.html` has the same structure as the rebuild.
- `pefile` import listing of `ws2_32.dll`.
- A string scan of the exe for web hosts.
- `sshsig_verify.py` on the v1.5.0 commit: VALID.
- `minisign_verify.py` self-test (fixture valid, tampered file rejected).
- `npm ci --ignore-scripts` plus the sidecar rebuild and `vite build` (twice).

**Read this session:**
- The v1.4.0..v1.5.0 diff.
- `sidecar/update.ts`, `update_sig.rs`, `setup/src-tauri/src/lib.rs`, `video_play.rs`, `lib.rs`, `Cargo.toml`, `sidecar/build.mjs`, `ffmpeg/build.sh`.
- The 1.4.0 audit report v2 and the newest STATUS file (Box).

**Not verified:**
- The Rust host and ffmpeg (not rebuilt).
- VirusTotal.
- Signatures of the other 48 commits.
- The 5 other updated files on the PC (only `photosforproton.exe` was hashed there).

---

# 6. Memory block (for Claude.ai to store)

- Windows 1.5.0 (tag v1.5.0, 2026-12-06) was verified clean on 2026-12-07 in Claude Code: an official build matching its source; the copy on the user's PC matches.
- Windows 1.5.0 Setup.exe SHA-256: 81866a552715a3424eeb4cdc72b8c789c95339ca36cc5ab09066eaffa7875066.
- Windows 1.5.0 Update-from-1.4.0.exe SHA-256: 43a689f41c517a19dcfbea3ea79a9475139dae6ef0ae45ec0c5021702f374f16.
- Windows 1.5.0 photosforproton.exe SHA-256: 1cce463cef029963040b9a3645f2786f03499b237fd175db13bedcb38e83a93a.
- Windows 1.5.0 sidecar.exe is official Node.js 24.22.3, SHA-256 86fc4785327db5f5c7558dc6156c543b433c313e813a222e088086222ab4afa6.
- Both 1.5.0 installers carry valid minisign signatures from the pinned key RWSwAiqujmDd0nLz1I4pZntgpQAwmiU7zLI37NrHQ76aG2aYH8ChtkL5.
- From 1.5.0, photosforproton.exe imports ws2_32.dll for a local-only (127.0.0.1) video server; it has no outbound connect. Expected; not a concern.
- The in-app updater installs Update-from-<current>.exe, which carries only the changed files; re-verify that file and its .minisig, not only Setup.exe.
- "Update automatically" is in Settings → About; it is on by default and installs pre-releases. Keep it off.
- Install folder: %LOCALAPPDATA%\Photos for Proton (registry HKCU\...\Uninstall\PhotosForProton, InstallLocation).
- The reusable re-verify steps and scripts are in Box (Claude/Proton photos), file Photos-for-Proton-reverify-steps-v2.md.
- The Claude Code cloud session can't reach github.com release pages or api.github.com; use Bright Data for metadata and upload binaries directly.

---

# 7. Appendix

**Optional: check the other updated files on the PC.** This PowerShell command prints OK or DIFF for each file:

```powershell
$k = Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\PhotosForProton' -ErrorAction SilentlyContinue; $d = if ($k.InstallLocation) { $k.InstallLocation } else { Join-Path $env:LOCALAPPDATA 'Photos for Proton' }; @{ 'resources\sidecar.exe'='86FC4785327DB5F5C7558DC6156C543B433C313E813A222E088086222AB4AFA6'; 'resources\sidecar\server.mjs'='8D9E6F42E2C2D8E1D4AF13AD7E2F7959F07C04DEBCF37C124643FF4BD478E331'; 'resources\sidecar\ortWorker.mjs'='F94012C1674C4F8A314D909B2DADFEF04A22D125F439CAA81EBE2049DCA909EE'; 'resources\ffmpeg\ffmpeg.exe'='E953B2E2122D01968A15C8CC2F402B74B3BF2D4A6961BF76A5C183B0DD5AE144'; 'resources\ffmpeg\ffprobe.exe'='C40809685819C9DA9F91C2F049F059017F93E5152EBA4ED0467BF325B2D292F3' }.GetEnumerator() | ForEach-Object { $h = (Get-FileHash -Algorithm SHA256 (Join-Path $d $_.Key)).Hash; '{0}  {1}' -f $(if ($h -eq $_.Value) { 'OK  ' } else { 'DIFF' }), $_.Key }
```

**Release facts:**
- Release id 470752628.
- Tag v1.5.0 = commit 6fe31d778d1a32f8c872421d6ad15118aa412665, tree 0f78155ae71c85db867cfe5f967dd4c2364934f3.
- Not a pre-release. `immutable: false`.

**Scripts** (all in `Photos-for-Proton-reverify-steps-v2.md` in Box):
- `exe_scan.py`: unpacks the installer.
- `check_release.py`: runs all Windows checks; `--recheck <work_dir>` re-runs the npm, UI and ffmpeg checks.
- `minisign_verify.py`
- `sshsig_verify.py`
- `html_same.py`
- `rebuild_sidecar.mjs`
