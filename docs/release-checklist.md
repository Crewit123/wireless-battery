# Release checklist (Defender + VirusTotal)

Golden rule: **never cause unnecessary virus warnings.** Do not publish a GitHub release until every step below is done for the **final** Setup and Portable artifacts.

## 1. Build Setup + Portable

Produce the release binaries you will actually upload (do not rescan an intermediate build, then rebuild):

- `WirelessBattery-Setup.exe` — main EXE + LICENSE only (single EXE; **never** pack Compat)
- `WirelessBattery-portable.zip` (main EXE + LICENSE only; scan the portable `WirelessBattery.exe` inside, matching README / release notes)
- `SHA256.txt` — **always** generate with the script below; never hand-edit or paste `Get-FileHash` output

### Generate `SHA256.txt` (required)

After the final Setup + portable EXE exist (same files you will upload):

```powershell
# Prefer hashing the portable EXE you put in the ZIP (release name WirelessBattery.exe):
.\scripts\write-sha256-manifest.ps1 `
  -SetupPath .\WirelessBattery-Setup.exe `
  -PortablePath .\WirelessBattery.exe `
  -OutFile .\SHA256.txt

# Then verify before Defender / VirusTotal / publish:
.\scripts\verify-sha256-manifest.ps1 `
  -ManifestPath .\SHA256.txt `
  -SetupPath .\WirelessBattery-Setup.exe `
  -PortablePath .\WirelessBattery.exe
```

The writer emits **sha256sum** field order only (`<64-hex>␠␠<filename>`). Do **not** paste `Get-FileHash` tables or filename-first lines (`WirelessBattery-Setup.exe  <hash>`). That layout made updates fail with “A unique SHA-256 checksum for the installer is required.” on v2.0.1 / v2.1.1.

`verify-sha256-manifest.ps1` must pass before publish. It fails if the Setup line is missing/unparseable or the hash does not match the Setup file on disk.

Rebuilds change hashes — treat a new binary as a new release candidate, regenerate `SHA256.txt` with the script, and restart scans.

## 2. Windows Defender scan (required)

Update definitions, then custom-scan each final file. Prefer **MpCmdRun** (works on this machine):

```powershell
$Mp = "${env:ProgramFiles}\Windows Defender\MpCmdRun.exe"
& $Mp -SignatureUpdate

$Artifacts = @(
  '.\WirelessBattery-Setup.exe',
  '.\WirelessBattery.exe'   # portable payload; adjust path if still inside the ZIP extract folder
)

foreach ($f in $Artifacts) {
  if (-not (Test-Path $f)) { throw "Missing: $f" }
  Write-Host "Scanning $f ..."
  & $Mp -Scan -ScanType 3 -File (Resolve-Path $f).Path
  if ($LASTEXITCODE -ne 0) { throw "Defender flagged or failed: $f (exit $LASTEXITCODE)" }
}

Get-MpThreatDetection | Sort-Object InitialDetectionTime -Descending | Select-Object -First 20
Get-FileHash $Artifacts -Algorithm SHA256
```

Equivalent PowerShell Defender cmdlets (also available on this machine):

```powershell
Start-MpScan -ScanType CustomScan -ScanPath (Resolve-Path '.\WirelessBattery-Setup.exe').Path
Start-MpScan -ScanType CustomScan -ScanPath (Resolve-Path '.\WirelessBattery.exe').Path
Get-MpThreatDetection | Sort-Object InitialDetectionTime -Descending | Select-Object -First 20
```

**Do not ship if Defender flags.** Investigate (false positive vs real issue) before any release. Fix packaging or wait for definition updates; do not “release anyway.”

Optional: also scan the portable ZIP.

## 3. VirusTotal (required) — hard bar

1. Upload **Setup** and **Portable** EXEs (or the exact files linked in notes) at https://www.virustotal.com/
2. Wait for the analysis to finish.
3. If a report already exists for the **exact** SHA-256, reuse that report URL.
4. **Pass / fail before docs or publish** (apply to Setup and Portable separately):
   - **No Trojan / named malware-family labels** (e.g. `Trojan.*`, `Trojan:Win32/*`, `Wacatac`, `TR/*.MalwareX`). Generic labels are accepted by owner decision (2026-12-02): `Malware/Win.Generic.*`, `BehavesLike.*.ObfuscatedPoly*`, bare `Unsafe`/`Malicious`/ML scores. They still count toward the ≤ 5 total.
   - **≤ 5** security vendors flagged (same ballpark as clean historical releases such as v2.1.2 Setup ~5/68 — **not** withdrawn v2.1.3 Setup 8/69).
    - Microsoft Defender result on the VT report: clean. Local Defender scan: clean.
   - Fail → stop. Do not publish, do not retarget README “latest” hashes. Rebuild / packaging / signing first; withdraw any accidental release+tag.
5. Record for each file:
   - VirusTotal GUI link (`https://www.virustotal.com/gui/file/<sha256>`)
   - Detection count (must be ≤ 5) and confirmation of no Trojan labels
   - SHA-256 (must match `SHA256.txt` / `Get-FileHash`)

## 4. Update release notes AND README

Match the existing style (see `.github/release-v2.0.0.md` and the README VirusTotal bullets):

**Release notes** — Verification section, for example:

```markdown
## Verification

- Microsoft Defender: no threats found in the final app, installer or portable ZIP.
- **Wireless Battery - Setup:** [VirusTotal report](https://www.virustotal.com/gui/file/<setup-sha256>)
- **Wireless Battery - Portable:** [VirusTotal report](https://www.virustotal.com/gui/file/<portable-sha256>)
- Exact SHA-256 values are included in `SHA256.txt`.
```

**README** — keep the top download block links in sync:

```markdown
- **Wireless Battery - Setup:** [VirusTotal report](https://www.virustotal.com/gui/file/<setup-sha256>)
- **Wireless Battery - Portable:** [VirusTotal report](https://www.virustotal.com/gui/file/<portable-sha256>)
```

Use a documentation-only commit for README / notes hash updates when the release tag must stay on the build commit (see README “Publishing a release”).

## 5. Only then publish

- Publish the GitHub release with the scanned assets and notes that already contain VT links.
- Do not invent CI VirusTotal uploads or API secrets for this gate unless already configured; **local Defender + manual VT + README/notes** is the required bar.
- Avoid AV-bait packaging (unsigned weird packers/crypters). Stick to the project’s normal Inno Setup / release EXE flow. Code signing is optional and already noted as not yet done for the installer — do not invent a heavy signing pipeline unless the user asks.

## Quick gate

| Gate | Pass condition |
|------|----------------|
| SHA256.txt | Written by `scripts/write-sha256-manifest.ps1`; `scripts/verify-sha256-manifest.ps1` exits 0 |
| Defender | Exit code 0 on custom file scans; no new threats in `Get-MpThreatDetection` for these artifacts |
| VirusTotal | Reports exist for exact Setup + Portable hashes; **≤ 5** detections each; **no Trojan/malware-family labels** |
| Docs | VT links + hashes in release notes **and** README |
| Publish | Only after all rows above pass |

## After a device-support release

1. Post the pending reporter replies from `docs/device-support-replies-pending.md` (GitHub issues + Reddit/forum paste texts).
2. Close matched GitHub issues once the reply is up (or leave open until the reporter confirms).
3. Clear or archive sections in that file after posting so the next release does not re-send old notes.
