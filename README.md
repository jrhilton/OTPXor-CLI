# OTPXor-CLI

**OTPXor-CLI** is an offline Windows command-line and interactive utility for generating high-entropy one-time pads and encrypting or decrypting files for secure peer-to-peer transfer.

Using on-chip `RDRAND` hardware random number generation (supported on modern Intel and AMD x64 processors), OTPXor produces one-time pad files locally on your PC—without passwords, accounts, telemetry, or cloud services.

When used correctly, one-time pads are the only encryption system proven to achieve information-theoretic secrecy under the principles of information theory (Claude Shannon, 1949, *"Communication Theory of Secrecy Systems,"* *Bell System Technical Journal*, Vol. 28).

---

## Get It on the Microsoft Store

* **Microsoft Store:** [OTPXor-CLI](https://apps.microsoft.com/detail/9PDP6SJG3LZS?hl=en-us&gl=GB&ocid=pdpshare)
* **Platform:** Windows 10 / 11 (x64) Command Line Interface
* **Runtime:** Self-contained .NET 8 (no separate runtime installation required)

---

## Native Linux Version

From version 1.2 onwards, a native Linux build (compiled C binary) is available.

The Windows and Linux versions are fully interoperable—for example, a file encoded on Windows can be decoded on Linux, and vice versa.

* **Download / Source:** [OTPXor-CLI Linux Directory](https://github.com/jrhilton/OTPXor-CLI/tree/main/Linux)
* **Architecture:** `x86_64` with `RDRAND` support (modern Intel and AMD processors)
* **Dependencies:** OpenSSL 3 (`libcrypto.so.3`, included by default on most modern distributions)
* **Compatible Distributions:** Built on Ubuntu 22.04 LTS; should run on other 64-bit distributions with OpenSSL 3.x and compatible glibc (2.35+), including:
  * **Ubuntu** 22.04 LTS / 24.04 LTS or later
  * **Debian** 12 (Bookworm) or later
  * **Linux Mint** 21 or later / **Pop!_OS** 22.04 or later
  * **Fedora** 36 or later
  * **openSUSE Tumbleweed** / **Leap** 15.5+
  * **Arch Linux** (and derivatives such as Manjaro / EndeavourOS)

---

## Key Features

* **Files of Any Size:** Encrypt and decrypt files larger than 2 GB using chunked streaming I/O.
* **Hardware RNG:** Generate high-entropy one-time pad files locally using on-chip x64 `RDRAND` hardware random number generation (Intel and AMD processors).
* **Storage Media Presets:** Choose from 16 built-in presets (CD-R, DVD-R, BD-R, USB flash drives, HDD, and LTO/DDS tape) or enter any custom byte size.
* **Automatic Offset Tracking:** Tracks used bytes via companion `.log` files to help prevent accidental reuse of spent one-time pad sections.
* **Integrity Verification:** Built-in SHA-512 verification rejects tampered or corrupted payloads before saving decoded files.
* **Embedded Metadata:** Stores and displays original filename, sender, company, UTC timestamp, and software version on decode.
* **Dual Operation Modes:** Use the interactive menu or automate directly from Command Prompt and PowerShell (`-g`, `-e`, `-d`).
* **Batch Selection:** Select specific OTP batches by Unix timestamp or automatically use the latest generated pad.
* **Overwrite Protection:** Automatic output filename collision protection prevents existing files from being overwritten during decoding.
* **100% Offline:** Zero network access, zero telemetry, zero analytics, and zero cloud dependencies.

---

## Usage

After installing from the Microsoft Store, launch **OTPXor** from the Start menu for the interactive console menu, or run it directly from Command Prompt / PowerShell using its App Execution Alias:

```powershell
# Launch interactive menu
OTPXor

# Generate a one-time pad
OTPXor -g ...

# Encode a file
OTPXor -e ...

# Decode a file
OTPXor -d ...
