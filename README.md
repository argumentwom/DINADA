# DINADA (`v1.0.2026.1201`) — A Write-Only Cryptographic File Format & Multi-Language Reference Suite
> **Author**: `argumentum`  
> **License**: Public Domain / Unlicense (`https://unlicense.org`)  
> **Version**: `v1.0.2026.1201` (`544`-Byte / `512`-Byte Header · 3-File Role Separation · Fixed `3%` GF(2^8) RS Bit-Rot Self-Healing · `AutoIt v3.3.18.0` x64 · `PHP 8.3+` · `C# .NET 4.8`)  
> **AutoIt Forum Release & Pre-Compiled Binaries**: [AutoIt Forum Download Page](https://www.autoitscript.com/forum/files/file/555-dinada-v1020261201-write-only-3-file-cryptographic-container-format-3-bit-rot-self-healing-autoit-php-c/)  
> **Author-Ed25519-PublicKey**: `b4616e622c64c388c8a99cc800d3f57d1c3f2de6006186ecf0916940040200fc`  
> **Author-PreImage-Commitment-SHA256**: `dcbd6141bfac6f4650dccadffd7edc8bef4daed03e89b2d5f52d4856142f7a55`

---

## 1. Where This Came From (And What It's Actually For)

This format started from a pretty ordinary developer problem: bridging a PHP web app to local shell/backend tooling and stopping to ask a casual question — *"What if my website gets compromised, even while it's still in development?"*

When a web app, script, or unattended service writes logs, debug traces, form submissions, or files you want to inspect later, normal encrypted formats (`.zip`, `.7z`, symmetric AES files) all share the same catch: **the password that writes to the file is the same password that reads it**. If the server or config file ever gets exposed, everything already logged is exposed with it.

**`DINADA`** (*"De Nada"* / *"Say Nothing"*) was put together to solve that specific job:
- **What it IS:** A portable, self-contained **binary file format** (plus ready-to-use reference libraries in **AutoIt, PHP, and C#**) designed to save logs, notes, and file attachments **for the developer that only the developer wants to read**. Because it relies strictly on standard OS/platform cryptography (`NIST P-256`, `AES-256-GCM`, `PBKDF2-HMAC-SHA256`), the format is straightforward to implement in almost any language (Python, Go, Rust, Node.js, C++, etc.).
- **What it is NOT:** It is **not** meant to replace password hashing, TLS, a database, or any standard good practice — it's just a focused layer for logs and files that only you need to read.

---

## 2. The Simple Version — Just Using the Library

If you just want to drop the library into a project and use it — because that's what libraries are for — the whole model is **3 separate files** generated offline on your own machine:

1. **Master Key (`.dinada-master` / `.dnmaster` / `.dnm`)** — *Stays offline on your PC.*
   - Holds **only** the decryption key slot (`Slot_R`). Reads and verifies vaults; cannot append entries.
   - Leave the Read Password blank (`""`) on your private PC if you want **zero-popup auto-unlock** whenever a vault sits in the same folder.
2. **Virgin Seed (`.dinada-seed` / `.dnseed` / `.dns`)** — *Goes on the server as a read-only template.*
   - Immutable `544`-byte header (`512` B if 3% recovery is disabled). Cannot be written to directly; used only to spawn fresh daily/per-task Working Vaults.
3. **Working Vault (`.dinada-vault` / `.dnvault` / `.dnv`)** — *Where the server appends entries.*
   - Holds **only** the write/signing key slot (`Slot_W`). Appends `TEXT`, `FILE`, and `BLOB` records, but **contains zero decryption key material** (`Slot_R` is 80 zero bytes).

Pick whichever extension family fits your environment:
- **`full`** *(default)*: `.dinada-master` / `.dinada-seed` / `.dinada-vault`
- **`medium`**: `.dnmaster` / `.dnseed` / `.dnvault`
- **`short`** *(8.3 safe)*: `.dnm` / `.dns` / `.dnv`

| Operation | `Write Pass` on `Vault` | `Write Pass` on `Seed` | `Read Pass` (or `""`) on `Master` | Zero Passwords (`check`) |
| :--- | :---: | :---: | :---: | :---: |
| **Append & Sign Entries (`write` / `add`)** | ✅ Yes | ❌ No *(spawn Vault first)* | ❌ No *(read-only keyring)* | ❌ No |
| **Spawn Working Vault (`spawn-vault`)** | ❌ No | ✅ Yes | ❌ No | ❌ No |
| **Decrypt & Read Entries (`read`)** | ❌ No *(no read key)* | ❌ No | ✅ Yes *(with paired Vault)* | ❌ No |
| **Verify Signatures & Auto-Heal (`check`)** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |

### Quick 3-Step Usage

**Step 1 — Create the 3-file set offline on your PC (GUI `[New DiNada Set]` or CLI):**
```bat
LyDiNadaTool.exe create devlogs "ServerWritePass_123" "" short "Dev Logs" open auto
```
Keep `devlogs.dnm` on your workstation. Put `devlogs.dns` (and/or `devlogs.dnv`) + `"ServerWritePass_123"` on the server.

**Step 2 — Write from your server (`PHP 8.3+`, or C# / AutoIt):**
```php
<?php
require_once __DIR__ . '/DiNadaVault.php';
use App\Security\DiNadaVault;

// Spawn a fresh daily vault from the immutable Seed:
DiNadaVault::spawnVaultFromSeed('devlogs.dns', 'devlogs_today.dnv', 'ServerWritePass_123');

// Append a text note and a file attachment:
DiNadaVault::writeEntry('devlogs_today.dnv', 'ServerWritePass_123', DiNadaVault::ENTRY_TEXT, '{"event":"job_ok","ms":42}', 'Worker trace');
DiNadaVault::writeEntry('devlogs_today.dnv', 'ServerWritePass_123', DiNadaVault::ENTRY_FILE, '/var/tmp/debug_dump.txt', 'Dump');

// Zero-password verification & optional write-protect seal:
$info = DiNadaVault::verifyFile('devlogs_today.dnv');
DiNadaVault::setWriteProtect('devlogs_today.dnv', true);
```

**Step 3 — Copy `devlogs_today.dnv` home beside `devlogs.dnm` and read it (`LyDiNadaGUI.exe`, `LyDiNada.au3`, or CLI):**
```autoit
#include "LyDiNada.au3"

Local $aInfo = _LyDiNada_VerifyFile("devlogs_today.dnv")
ConsoleWrite("Role=" & $aInfo[14] & " | Entries=" & $aInfo[7] & @CRLF)

; Auto-discovers devlogs.dnm in the same folder and unlocks "" automatically:
Local $aRecs = _LyDiNada_ReadEntries("devlogs_today.dnv")
For $i = 1 To $aRecs[0][0]
    ConsoleWrite("#" & $aRecs[$i][0] & " (" & $aRecs[$i][9] & "): " & $aRecs[$i][5] & @CRLF)
Next
```

> **Note on `LyDiNadaGUI.exe` & `LyDiNadaTool.exe`:** Both companion tools are **working reference implementations and examples** so you can inspect vaults and see how the APIs are wired up right away. The core of this release is the file format specification and the cross-language libraries — feel free to adapt or build your own tools around them.

---

## 3. Under the Hood — Format Specification Summary

For anyone auditing the format or porting it to another language, the complete, highly technical byte-level specification lives in **`DINADA_v1_Specification.md`** (with API reference in `LyDiNada.ReadMe.md` and `dinada.5` / `dinada.man`). Here is the quick architectural overview:

- **Two Orthogonal `NIST P-256` (`secp256r1`) Keypairs**:
  - **Encryption (`ECDH_P256`)**: `PK_encrypt` (`64` B public point `Q_master = d_master · G`) sits in the header; `SK_decrypt` (`d_master`) lives **only** inside `Slot_R` in `ROLE_MASTER`.
  - **Signing (`ECDSA_P256`)**: `PK_verify` (`64` B) sits in the header; `SK_sign` lives **only** inside `Slot_W` in `ROLE_SEED` / `ROLE_VAULT`. Both public keys are bound by an immutable `KeyIdCRC32`.
- **Per-Record Ephemeral `ECDH` + `AES-256-GCM` + Immediate RAM Wipe**:
  - Every `"DN"` append generates a fresh 256-bit ephemeral scalar `k_ephem`, stores `R_ephem = k_ephem · G` in the record frame, derives a one-time `AES-256-GCM` key via `HKDF-SHA256` bound to monotonic `SequenceNo` (eliminating the `2^32` single-key GCM nonce limit), optionally compresses with `RAW DEFLATE` (`auto` skips `< 32 B` or incompressible payloads), signs the frame with `ECDSA P-256`, and immediately zeroes `k_ephem` in RAM (`ZeroMemory` / `Array.Clear`).
- **Role-Bound Key Slots (`143`-Byte `AES-256-GCM` AAD) & Fast Password Rotation**:
  - Each `80`-byte slot (`Salt[16] || Iter[4] || Nonce[12] || CipherKey[32] || Tag[16]`, `PBKDF2-HMAC-SHA256` default `200,000` iterations) authenticates `AAD = "DINADA_SLOT_W/R" (13 B) || UInt16LE(Flags & 0xFCFF) (2 B) || PK_encrypt (64 B) || PK_verify (64 B)`.
  - Header role bits (`00` Vault, `01` Master, `10` Seed) cannot be spoofed without breaking the GCM tag.
  - Because `0x0100` (`FLAG_WRITE_PROTECT` reversible seal tab) and `0x0200` (`FLAG_BITROT_RECOVERY`) are masked out (`Flags & 0xFCFF`), toggling Seal/Unseal or `3% <-> 0%` recovery needs **zero password**, and `passwd` rotates a slot password in `~1 ms` without re-encrypting any records.
- **Outer-Layer Fixed `3%` `GF(2^8)` Reed-Solomon Self-Healing (`Encrypt -> Sign -> FEC`, Default ON)**:
  - Systematic `RS(255, 247)` (`0x11D`, FCR `0`, stride-`B` interleaving) wraps the already-encrypted and ECDSA-signed bytes (`32 B` `"DNRS"` header shield -> `544 B` header; `12 + 8*B` byte `"DR"` shield per record; `--no-recovery` / `0%` opt-out -> `512 B`).
  - Any `verify`, `list`, `read`, `write`, or `repair` call automatically detects and repairs rotted header/record/parity bytes in RAM, re-checks `CRC32` + `ECDSA P-256`, and heals writable files in place with zero `.par2` sidecars or temp files.
- **`Open` vs. `Stealth` Metadata (`FLAG_STEALTH_META = 0x0008`) & Forward Compatibility**:
  - `Open` (default) allows zero-password browsing of filenames, comments, sizes, timestamps, and `OrigCRC32` (verified equal to the decrypted inner envelope). `Stealth` zeroes/masks all outer metadata (`0xFF`) so `ROLE_MASTER` is required even to list names or timestamps.
  - Readers dynamically resolve `HeaderLen` across `480..65,536` (`16`-byte aligned) and reserve `6` spare `Flags` bits (`0x0400..0x8000`) plus `65,534` future `CipherSuite` IDs.
- **Good to Know**:
  - **Past vs. Live Host Compromise:** If a server is compromised, historical records in the vault stay unreadable and tamper-evident (no `Slot_R` / `SK_decrypt` on the server, and prior `k_ephem` values are wiped). Of course, an attacker with live control of a host could still see *new* data before it is written, append new entries with the server's write key, or delete files on disk.
  - **Append-Only & Local Locks:** Reference libraries cap single payloads at `64 MiB`, append sequentially under OS exclusive file locks (`LOCK_EX` / Win32 share locks), and leave `readPass = ""` optional for private workstations where OS/disk protection guards your local Master file.
  - **Zero Custom Ciphers / Public Domain:** DINADA does not implement or ship custom crypto algorithms — it is a pure file-format framing layer calling the host OS's built-in `Windows CNG` (`bcrypt.dll`) in AutoIt/C# and standard `ext-openssl` in PHP, published in the Public Domain (`Unlicense`).

---

## 4. Release Packages & 1-Click Compilation

> **Pre-Compiled Windows Executables (`LyDiNadaGUI.exe` & `LyDiNadaTool.exe`)**: To keep this GitHub repository 100% plain-text source and documentation, the complementary pre-compiled binary `.zip` packages (along with the full release post) are available on the [AutoIt Forum Release Page](https://www.autoitscript.com/forum/files/file/555-dinada-v1020261201-write-only-3-file-cryptographic-container-format-3-bit-rot-self-healing-autoit-php-c/).


1. **`DiNada_v1.0.2026.1201_Source_Suite.zip`** *(100% Pure Source & Docs — `0` `.exe` files)*:
   - **Core Libraries & Specs**: `LyDiNada.au3`, `LyDiNada_ReedSolomon.au3`, `LyDiNadaGUI.au3`, `LyDiNadaGUI_merged.au3`, `LyDiNada.cs`, `LyDiNadaReedSolomon.cs`, `LyDiNadaTool.cs`, `Compile_LyDiNadaTool.bat`, `DiNadaVault.php`, `DiNadaReedSolomon.php`, `LyDiNada.ReadMe.md`, `DINADA_v1_Specification.md`, `dinada.man`, `dinada.5`, `UX_BLUEPRINT_v1.0.2026.1201.md`
   - **1-Click C# Build**: Double-click `Compile_LyDiNadaTool.bat` on Windows 10/11 to build `LyDiNadaTool.exe` in ~0.5s using Windows' built-in `.NET 4.x` `csc.exe` (no Visual Studio required).
   - **`examples\`**: `LyDiNada_Example.au3`, `LyDiNada_Example.cs`, `DiNadaVault_Example.php`
   - **`udf\`**: Modular HiDPI, Dark/Light Theme, IPC, Modals, Actions, EyeSlashs, and `LyDiNada.ico`
   - **`screenshots\`**: `LyDiNadaGUI_Dark_Master.png` & `LyDiNadaGUI_Light_Seed.png`
2. **`DiNada_v1.0.2026.1201_AutoIt_GUI_Bin.zip`**:
   - Pre-compiled **`LyDiNadaGUI.exe`** + `LyDiNada.ReadMe.md`.
3. **`DiNada_v1.0.2026.1201_CSharp_CLI_Bin.zip`**:
   - Pre-compiled **`LyDiNadaTool.exe`** + `LyDiNada.ReadMe.md`.

---

