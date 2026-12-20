# OTPXor-CLI 1.2

**OTPXor-CLI** is a lightweight, local command-line utility for generating One-Time Pads (OTPs) and encoding or decoding files of any size (including files larger than 2 GB) using SHA-512 integrity verification.

> **Disclaimer:** This software is provided **AS IS** without warranty of any kind. (C) 2026 James Hilton. All rights reserved.

---

## Features

* **Hardware-based OTP Generation:** Generates pads strictly using Intel `RDRAND` (with runtime CPUID verification; aborts cleanly if `RDRAND` is unavailable or fails).
* **Streamed File Processing:** Handles arbitrarily large files ($> 2\text{ GB}$) using chunked I/O (`1 MB` buffers).
* **Integrity Verification:** Embeds payload metadata (original filename, sender, company, UTC timestamp, version) and verifies the decoded output with **SHA-512** before saving.
* **Interactive & CLI Modes:** Run with no arguments for a guided menu interface, or pass flags directly for scripting.
* **Zero Cloud Dependencies:** Runs completely offline.

---

## Requirements & Dependencies

### Running the Pre-Compiled Binary (Ubuntu 22.04 LTS / Debian or later)

The pre-compiled `otpxor` binary dynamically links against OpenSSL's `libcrypto` (OpenSSL 3.0.x on Ubuntu 22.04 LTS) and requires an x86_64 CPU with Intel `RDRAND` support.

On a standard Ubuntu 22.04 LTS system (or later), `libssl3` is usually already installed. If you encounter a missing library error (e.g., `libcrypto.so.3: cannot open shared object file`), install it with:

```bash
sudo apt update && sudo apt install -y libssl3
```

To verify your CPU supports `RDRAND`:

```bash
grep -oE 'rdrand' /proc/cpuinfo | sort -u
```
---

## Quick Start

1. Download the compiled `otpxor` binary from this repository.
2. Make it executable:

   ```bash
   chmod +x otpxor
   ```
3. Run it interactively:

   ```bash
   ./otpxor
   ```

   On first run, you will be prompted to accept the Terms, Conditions, and Security Notices.

---

## Usage

### Interactive Menu

Launch without arguments:

```bash
./otpxor
```

### Command-Line Flags

| Command | Description |
| :--- | :--- |
| `./otpxor -g [-size <bytes>]` | Generate a new OTP pad (omit `-size` to pick from presets or enter a custom size). |
| `./otpxor -e <file> [-b <ts>] [-s <name>] [-c <company>]` | Encode a file using the latest (or specified `-b` timestamp) OTP pad. |
| `./otpxor -d <file>` | Decode a payload file (`payload_<ts>_<start>-<end>.bin`). |
| `./otpxor -about` | Show program and security information. |
| `./otpxor -help` | Show usage help. |

> **Note:** Do not pass both `-e` and `-d` in the same command.

---

## Data Folders & Files

On first launch, OTPXor creates its working directory at:

```text
~/Documents/OTPXor/v1/
├── encode_pads/    # Generated OTP_*.OTP pads and OTP_*.log offset trackers
├── decode_pads/    # Place matching OTP_*.OTP (and .log) files here to decode
└── settings.ini    # Default sender name, company name, and T&C acceptance
```

* **Encoding** saves `payload_<timestamp>_<start>-<end>.bin` alongside the input file and updates the corresponding `.log` file so pad bytes are never reused.
* **Decoding** reads the matching `OTP_<timestamp>.OTP` from `~/Documents/OTPXor/v1/decode_pads/`. If the SHA-512 check fails, the decoded output is **not** saved.

---

## Security Notes

* **Never reuse a One-Time Pad.** Always keep the accompanying `.log` file intact and unedited.
* **Do not store or share OTP pads via cloud services.** Transfer pads physically using encrypted or offline media.
* **Hardware RNG:** This build uses Intel `RDRAND` exclusively for pad generation and fails immediately if `RDRAND` is unsupported, disabled in firmware/VM settings, or fails to return entropy.
