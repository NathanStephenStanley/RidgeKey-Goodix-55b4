# RidgeKey (`27c6:55b4` Goodix Fork)

A fork of [labrouss/RidgeKey](https://github.com) with [TheWeirdDev/libfprint-goodix55b4-milan](https://github.com) patched into the bundled `libfprint` build for macOS.

Tested and working on a **Lenovo Yoga 6 13ALC6 (AMD Ryzen)** running macOS with the Goodix `27c6:55b4` fingerprint sensor.

## What's Changed
Upstream RidgeKey uses standard `libfprint`, which only covers Match-on-Chip readers. The `27c6:55b4` is a Match-on-Host TLS reader and isn't in upstream `libfprint`.

This fork:
- Integrates `libfprint-goodix55b4-milan` (pure C Milan matcher, no OpenCV required) into RidgeKey's `libfprint` tree.
- Registers `goodix55b4` in the macOS Meson build scripts and fixes Apple Clang build issues.

## What Works
- Fingerprint enrollment in the RidgeKey app
- Waking and unlocking the macOS lock screen
- System Settings and `.pkg` installer password prompts
- Terminal `sudo` via PAM
- Custom tap gestures

*(Note: Like upstream RidgeKey, this does not replace Apple's Secure Enclave—so FileVault cold-boot unlock, Apple Pay, App Store, and Safari autofill still require your password.)*

---

## Step 1: One-Time Sensor Provisioning (Required)

Before RidgeKey can talk to a `27c6:55b4` sensor, the reader needs compatible firmware (`GF3268_RTSEC_APP_10041`) and an all-zero PSK. You only have to do this once.

> **Dual-booting Windows?** Disable the Goodix fingerprint device in Windows Device Manager. Windows Update will overwrite the firmware and reset the PSK the next time you boot into it.
>
> **Warning:** Flashing firmware carries risk. Never put `run_55b4.py` in a startup script.

### Running `goodix-fp-dump` on macOS
You can run the flasher directly on macOS using either **Homebrew** or **MacPorts**.

#### Option A: Using MacPorts
```bash
sudo port install libusb openssl3 python312 py312-pip py312-cryptography py312-pyusb
```

#### Option B: Using Homebrew
```bash
brew install libusb openssl@3 python@3.12
```

#### Clone and prepare the flasher
```bash
git clone --recurse-submodules https://github.com
cd goodix-fp-dump
git checkout cc43bb3b3154a0bccc0412ae024013c7e1923139

# Set up venv (use /opt/local/bin/python3.12 for MacPorts, or python3.12 for Homebrew)
/opt/local/bin/python3.12 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install crcmod python-periphery

# Create a dummy spidev module since macOS doesn't use Linux SPI
touch spidev.py
```

#### Patch `protocol.py` for macOS `libusb`
When the sensor reboots during flashing, macOS `libusb` throws `errno = None` instead of Linux's `ENODEV`. Patch `protocol.py` so the script doesn't abort mid-flash:

```bash
python3 -c '
with open("protocol.py", "r") as f:
    code = f.read()
code = code.replace("if error.errno in", "if error.errno is None or error.errno in")
code = code.replace("error.errno ==", "error.errno is None or error.errno ==")
with open("protocol.py", "w") as f:
    f.write(code)
'
```

#### Flash and verify
Make sure `ridgekeyd` is stopped, then run:
```bash
# For MacPorts:
sudo DYLD_FALLBACK_LIBRARY_PATH=/opt/local/lib .venv/bin/python run_55b4.py

# For Homebrew:
# sudo DYLD_FALLBACK_LIBRARY_PATH="\$(brew --prefix)/lib" .venv/bin/python run_55b4.py
```

Follow the confirmation prompt. Once it outputs `Firmware: GF3268_RTSEC_APP_10041`, `Valid PSK: True`, and saves a test `fingerprint.pgm` after you touch the sensor, you're done. Do not run `run_55b4.py` again.

---

## Step 2: Building & Installing RidgeKey

1. Make sure your internal USB port for `27c6:55b4` is mapped in your OpenCore `USBMap.kext` / `UTBMap.kext` and shows up in **System Information -> USB**.
2. Clone this repository and run the macOS build script:
   ```bash
   git clone --recurse-submodules https://github.com<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ./build-libfprint-macos.sh
   ```
   *(See `PATCH_NOTES.md` for details on the C/Meson modifications made to `libfprint`.)*
3. Install the built `.pkg` / `.app` and enroll your fingerprints in the RidgeKey settings app.

---

## Credits
- [labrouss/RidgeKey](https://github.com) — Original macOS fingerprint daemon and UI
- [TheWeirdDev/libfprint-goodix55b4-milan](https://github.com) — Pure-C `libfprint` driver and Milan matcher for `27c6:55b4`
- [goodix-fp-linux-dev/goodix-fp-dump](https://github.com) — Firmware flashing and PSK provisioning tools
