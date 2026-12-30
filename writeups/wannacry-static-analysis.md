# Static Analysis of a Real WannaCry Sample

**Author:** Thibault Py — Founder, Aurveil Cybersécurité
**Date:** December 2026
**Environment:** Isolated VMware lab (Kali attacker VM + Windows Server target VM, host-only network)
**Sample source:** theZoo malware repository
**SHA256:** `ED01EBFBC9EB5BBEA545AF4D01BF5F1071661840480439C6E5BABE8E080E41AA`

## Objective

Perform a hands-on static analysis of a real, neutralized WannaCry ransomware sample to understand its anti-analysis tricks, internal structure, and command-and-control (C2) configuration — without ever executing the payload on a network-connected machine.

## Lab setup

The sample was downloaded and analyzed on an isolated Windows Server VM with no external network connectivity (host-only adapter, later fully disconnected), separated from the attacker VM used for earlier phishing exercises. This isolation guarantees that even if a sandbox-evasion trick triggered execution, the ransomware could not reach its C2 infrastructure or any other host.

## PE metadata and entropy analysis (PEStudio)

PEStudio revealed deliberate metadata spoofing: the binary's internal `description` field read "DiskPart" and its `original-file-name` was set to `diskpart.exe`, impersonating a legitimate Windows disk-partitioning utility to look benign in a quick file listing or antivirus triage.

File entropy measured **7.995 / 8.0** — essentially the theoretical maximum for an 8-bit byte stream. This near-maximal entropy is a strong static indicator of packed or encrypted content, since genuine machine code has detectable statistical structure while compressed/encrypted data approaches true randomness.

The import table showed `LoadResource`, `LockResource`, and `SizeofResource` — Windows APIs used to read a resource embedded directly inside the PE file at runtime, rather than dropping a separate file to disk. This explained why no obvious second-stage payload was visible in the directory listing: it was hidden inside the executable's own resource section.

## Extracting the embedded payload

PEStudio's resource viewer located a resource named `XIA`, flagged with a PKZIP self-extracting signature, spanning roughly 3.4 MB (offset `0x00100F0` to `0x00359725`) — far too large to be an icon or version resource. PEStudio's own UI offered no direct "export resource to file" action, only clipboard-copy options for metadata.

The resource was instead extracted by opening the original `.exe` directly as an archive in 7-Zip ("Open archive"), which correctly parsed the embedded PKZIP structure and listed all 36 internal files without any additional tooling. Extraction required the publicly documented password `WNcry@2ol7`.

## Internal file structure

The extracted archive matched the publicly documented 2017 WannaCry structure exactly:

| File | Purpose |
|---|---|
| `b.wnry` | Ransom note wallpaper (bitmap) |
| `c.wnry` | C2 configuration (780 bytes) |
| `r.wnry` | Recovery information |
| `s.wnry` | Encryption key archive (~3 MB) |
| `t.wnry` | Encryption engine (embedded second-level archive) |
| `u.wnry` | Decryptor UI binary (`@WanaDecryptor@`) |
| `taskdl.exe` / `taskse.exe` | Helper executables (never executed) |
| `msg\*.wnry` | Ransom notes in ~28 languages |

## Decoding the C2 configuration (`c.wnry`)

Reading the 780-byte `c.wnry` file revealed five hardcoded `.onion` addresses plus a direct download URL for the Tor Browser Bundle (`tor-win32-0.2.9.10.zip` from `dist.torproject.org`) — the mechanism WannaCry used to bootstrap Tor connectivity for ransom payment on infected hosts with no prior Tor installation. These addresses matched publicly documented 2017 indicators of compromise, confirming the sample's authenticity.

## Extracting the ransom note

`m_english.wnry` turned out to be a genuine RTF document with embedded OLE objects, which made plain-text extraction non-trivial — naive regex-based stripping either left raw RTF control codes visible or, when tightened, accidentally deleted the body text itself (RTF wraps both formatting groups and paragraph content in braces). The reliable fix was to let Windows' own rendering engine do the parsing:

```powershell
Add-Type -AssemblyName System.Windows.Forms
$rtb = New-Object System.Windows.Forms.RichTextBox
$rtb.LoadFile("ransom_note_en.rtf")
$rtb.Text
```

The recovered note displayed the full social-engineering structure used in the real 2017 attack: an urgency-driven countdown (ransom doubles after 3 days, files permanently lost after 7), a trust-building mechanism (free decryption of a few files to "prove" the decryptor works), payment instructions restricted to a narrow daily window (9:00–11:00 AM GMT), and a closing instruction warning victims not to remove the software or disable antivirus until payment clears.

## Key takeaways

- Metadata and file-name spoofing are a cheap but effective first line of evasion against manual triage.
- Entropy analysis is a fast, reliable static signal for packed/encrypted payloads before any disassembly is needed.
- Embedded-resource extraction via archive tools (7-Zip) can bypass the lack of a dedicated export feature in a PE analysis tool.
- A sample's hardcoded network indicators (onion addresses, URLs) are strong authenticity signals when they match public threat intelligence.
- Always resolve file paths dynamically rather than hardcoding long hashes/identifiers — a transcription error in a 64-character SHA256-derived folder name cost significant debugging time chasing a phantom "file disappearing" issue that was never actually caused by the malware or by security software.

## Tools used

PEStudio, 7-Zip, PowerShell (`System.Windows.Forms.RichTextBox` for RTF parsing), Windows Defender diagnostic cmdlets (`Get-MpThreatDetection`, `Get-MpComputerStatus`) to rule out AV interference during the investigation.
