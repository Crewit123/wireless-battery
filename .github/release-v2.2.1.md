## What’s new in 2.2.1

- **Turtle Beach Atlas Air** (`10F5:225E`) battery read on its 2.4 GHz dongle (issue #28). Not yet confirmed on a real headset; if it still shows *not detected*, send a Copy device report.
- **HyperX Cloud Flight S** dongle (`0951:16EA`) on the Cloud II battery reader (issue #29).

## Verification

- Microsoft Defender: custom file scan (ScanType 3) after SignatureUpdate — **no threats found** in the final `WirelessBattery-Setup.exe` or portable `WirelessBattery.exe`.
- **Wireless Battery - Setup:** [VirusTotal report](https://www.virustotal.com/gui/file/3893f524a26222ae53e546f2d285813d07af960481bd65192ea42882dbead01d) — 5/73
- **Wireless Battery - Portable:** [VirusTotal report](https://www.virustotal.com/gui/file/49e4bfc4f09242eb68eab9eeafee4ace82f033d6f631bfe66fb51fa3c77a9750) — 2/73
- **SHA-256 (from `SHA256.txt`):**
  - Setup `WirelessBattery-Setup.exe`: `3893f524a26222ae53e546f2d285813d07af960481bd65192ea42882dbead01d`
  - Portable `WirelessBattery.exe`: `49e4bfc4f09242eb68eab9eeafee4ace82f033d6f631bfe66fb51fa3c77a9750`
- Exact SHA-256 values are also included in `SHA256.txt` attached to this release.

The installer is not yet code-signed. Microsoft Defender reports the files clean, but SmartScreen may still show an unknown-publisher warning until signing and reputation are established.