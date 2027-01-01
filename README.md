# PumpSpy Outlet

## Backstory

I've always wanted a way to monitor the sump pump in my house.  I toyed with building my own but my EE skills are just not good enough to do that within the bounds of my free time.  So instead, after finding a few repositories where people have reverse engineered the PumpSpy Outlet to work with Home Assistant, I purchased a PumpSpy outlet off eBay that was listed as non-working.  I figured I could probably figure out what was wrong with it.

When I first got the outlet, I plugged it in and was greeted with a flashing red light.  I followed the official instructions I found online to reset the device.  Within a few seconds I had the device in setup mode (amber lights) and I verified the device was broadcasting its PumpSpy WiFi network.  I unplugged the outlet and put in on the desk thinking I got this fixed and would set it up later.

Fast forward a week or so and I went to actually setup the device and was greeted with a red light again, this time a solid red light, not blinking.  I tried everything I did previously to get the device back into setup mode and nothing worked.  I continued to try on several different occasions over the next week, no luck.

I composed an email and sent it to the official PumpSpy support email address.  I kinda had some hopes because this seems like a small business located in Michigan.  I explained what had happened and what I was hoping they could help with.  I did receive a response after a few weeks, but because I bought the device from eBay, they wouldn't exchange it.  I replied and explained how I didn't want to exchange it but wanted to fix it... they replied with sorry we can't help you.

At that point I considered that authorization to do whatever I could to salvage this device instead of throwing it in the trash.

What follows is all the information that me and Gemini figured out.  Yes I know "AI", but without it this would have taken me a month or more of digging, and I managed to do this about 10 hours of work after day job.

I did let Gemini summarize what we found, I'll try to proof it and add some pictures eventually.

# PumpSpy Smart Outlet 2.0 Boot-Loop Recovery (`ISM43362-M3G-L44` / STM32F205)

## 1. Hardware & Pinout Reference

* **Device:** PumpSpy Smart Outlet 2.0
* **Wi-Fi / MCU Module:** Inventek Systems `ISM43362-M3G-L44` (STMicroelectronics `STM32F205` ARM Cortex-M3 MCU + Broadcom/Cypress `BCM43362` 2.4 GHz Wi-Fi radio)
* **Setup / Reset Button:** Connected to **Module Pin 25 (`GPIO2`)**; rests at `3.3V` and pulls cleanly to `0V (GND)` only while pressed.
* **ROM Bootloader Pin (`BOOT0`):** **Module Pin 33** (top-view LGA layout: right-hand edge, 2nd pad up from the bottom-right corner near the U.FL connector).

### Carrier Board 4-Pin UART Header (`P2`)

| Header Pin | Module Signal | USB-to-TTL Connection (Adafruit `#954`) | Notes |
| :--- | :--- | :--- | :--- |
| Outside Pin A | `GND` | Black (`GND`) | Common ground |
| Inside Pin 1 | Module Pin 21 (`UART RX`) | Green (`TX`) | MCU receive |
| Inside Pin 2 | Module Pin 22 (`UART TX`) | White (`RX`) | MCU transmit |
| Outside Pin B | Module Pin 2 (`3.3V VDD`) | — | Used as the `3.3V` source for `BOOT0`; leave Adafruit Red (`5V`) disconnected |

---

## 2. Symptoms & Root Cause

### UART Console Output (`115200 8-N-1`)
On boot, the outlet runs custom Cypress/Broadcom WICED firmware (`Wiced_006.006.001.0001`, `Platform ISM43362_M3G_L44_OUTLET initialised`, `Starting Version 1.13 - ISM43362 2/28/2023`, WLAN MAC `C4:7F:51:AE:EA:9D`, `deviceid: 216051110308509`). Every Device Configuration Table (DCT) field prints as erased `0xFF` values:

* `NewConfigurationFlag = ffffffff`, `DeviceID = ffffffffffffffff`, `PumpSpyHostName = ▒▒▒▒...`, `PumpSpyHostPort = 65535`, `startup_delay = 65535`, `system_status = 4294967295`
* `device_configured = 255`, `countrycode = ffffffff`, `stored ap list[0].ssid = ▒▒▒▒...`

Because `NewConfigurationFlag` is `0xFFFFFFFF` and `device_configured` is `255`, the firmware skips AP provisioning mode, attempts `Joining1 : ▒▒▒▒...` -> `Failed to join THIS NETWORK : ▒▒▒▒...`, and reboots. The setup button interrupt works (`Changed to Pressed` / `Button Press init time:756` logged), and holding it at power-on triggers a brief green LED sequence in the primary bootloader, but leaves the DCT as `0xFF`.

### Why It Gets Trapped (Firmware Disassembly Findings)
1. **5-minute provisioning timeout (`wiced_configure_device` at `0x08014948`):** While broadcasting the `PumpSpy` setup AP, the firmware polls for **300 seconds (5 minutes)**. If `app_configuration_completed` never flips to `1`, it prints `ap thread timed out` and tears down the HTTP server. The caller (`0x0801382C`–`0x08013884`) does **not** check whether provisioning actually finished—it unconditionally overwrites `NewConfigurationFlag` with `0x0A0B0C0D` (`STATE_INITIALIZING`), saves the DCT, and reboots with incomplete/erased Wi-Fi config data.
2. **7.5-second factory-reset hold threshold:** The `Config Button Manager Thread` requires a **7,500 ms** hold (`-7500` / `0xFFFFE2B4` at `0x080121EC`) to trigger a factory reset. During the boot loop, the outlet reboots before a 7.5-second press can register.

---

## 3. Flash Layout & Why We Avoided App Patching

Dumping the 1 MB (`1,048,576`-byte) internal flash via `STM32CubeProgrammer` (`UART`, `COM3`, `115200` baud, **Even parity `8-E-1`**, `BOOT0` tied to `3.3V` at power-on) confirmed:
* **Chip ID:** `0x411` (`STM32F20x`), Bootloader protocol `v3.1`
* **Readout Protection (`RDP`):** Level 0 (`0xAA` — unlocked)

| Address Range | Sector | Size | Role |
| :--- | :--- | :--- | :--- |
| `0x08000000`–`0x08003FFF` | Sector 0 | 16 KB | Primary WICED bootloader |
| `0x08004000`–`0x08007FFF` | Sector 1 | 16 KB | **DCT Slot 1** (active/corrupted; retained only a 388-byte `BRCM` header/table at `0x08004000`–`0x08004183` and a 16-byte `0xDC0200CD` magic block at `0x08005F28`–`0x08005F37`) |
| `0x08008000`–`0x0800BFFF` | Sector 2 | 16 KB | **DCT Slot 2** (erased `0xFF` ping-pong slot) |
| `0x0800C000`–`0x080A132B` | Sectors 3–9 | ~597 KB | **Main Application** (`Version 1.13`, vector table starts at `0x0800C000`: SP `0x2000D764`, Reset Handler `0x0800C4A5`) |
| `0x080C0000`–`0x080FFFFF` | Sectors 10–11 | 256 KB | Unused (`0xFF`) |

**Key DCT Addresses Inside Sector 1 (from `wiced_dct_write` table at `0x080663E0`):**
* **`0x08005A30`** (offset `0x1A30`): `wifi_config.device_configured` (`uint8_t`) — followed immediately by `stored_ap_list[0]`
* **`0x08005F40`** (offset `0x1F40`): **`NewConfigurationFlag`** (`uint32_t`)

**`NewConfigurationFlag` Values (`0x08011700`–`0x08011764`):**

| Value | Little-Endian Bytes | Boot Mode / Log Message |
| :--- | :--- | :--- |
| **`0x0F0F0F0F`** | **`0F 0F 0F 0F`** | **Setup / Provisioning AP** (`New Configuration`, hosts `PumpSpy` Wi-Fi) |
| `0x0D0C0B0A` | `0A 0B 0C 0D` | Local OTA web server (`OTA Configuration`, `/wiced_ota_server/upgrade.html`) |
| `0x0B0B0B0B` | `0B 0B 0B 0B` | Test mode (`TEST_MODE Configuration`) |
| `0x0A0B0C0D` | `0D 0C 0B 0A` | Initializing state (`STATE_INITIALIZING Configuration`) |
| Anything else (`0xFFFFFFFF`, etc.) | `FF FF FF FF` | Normal STA Wi-Fi connection mode (`Joining1`) |

**Why not patch the firmware?** The Sector 0 bootloader contains a **CRC32 IEEE (`0xEDB88320`)** table at `0x08002A7C` and a **CRC16-CCITT (`0x1021`)** constant at `0x08000DBB`. Patching the main app (e.g., changing the 7.5-second button threshold) risks failing bootloader verification. Editing only Sector 1 leaves the bootloader and main app completely untouched, and the unit's MAC address and `deviceid` are stored outside the erased DCT payload.

---

## 4. Step-by-Step Fix (No Firmware Patching Required)

> **Warning — Keep a Full 1 MB Backup Before Modifying Flash:** Always save a complete 1 MB dump before erasing any sector. Confirm in the `STM32CubeProgrammer` log that only Sector 1 is erased—never run a Full Chip Erase.

1. **Connect via UART ROM Bootloader:**
   Tie `BOOT0` (Module Pin 33) to `3.3V` (`P2` Outside Pin B) at power-on. Open `STM32CubeProgrammer`, select **UART**, set your port (e.g., `COM3`), **115200 baud**, **Even parity (`8-E-1`)**, and click **Connect**.
   * *Verification:* The log confirms `Chip ID: 0x411` (`STM32F20x`) and `RDP Level 0`.

2. **Take a Full 1 MB Backup:**
   Open **Memory & File editing**, set **Address** to `0x08000000` and **Size** to `0x100000` (`1,048,576` bytes), click **Read**, and save the `.bin` file.
   * *Verification:* The saved file is exactly `1,048,576` bytes.

3. **Erase Only Sector 1:**
   Open **Erasing & Programming**, check **only Sector 1** (`0x08004000`, 16 KB), and click **Erase selected sectors**. *(Optional safety check: take a second 1 MB backup and diff to confirm only Sector 1 changed to `0xFF`.)*
   * *Verification:* `0x08004000`–`0x08007FFF` reads all `FF`, while `0x08000000` and `0x0800C000` remain intact. *(Note: leaving Sector 1 all `0xFF` alone does not clear the boot loop.)*

4. **Write `NewConfigurationFlag = 0x0F0F0F0F`:**
   In **Memory & File editing**, read `0x08005F40` (size `0x10`). Double-click the four bytes at **`0x08005F40`–`0x08005F43`** and change each from `FF` to **`0F`** (`0F 0F 0F 0F`). Press Enter after each. *(CLI equivalent: `STM32_Programmer_CLI -c port=COM3 br=115200 -w32 0x08005F40 0x0F0F0F0F`.)*
   * *Verification:* Re-read `0x08005F40` and confirm bytes `0x08005F40`–`0x08005F43` read `0F 0F 0F 0F`. *(Note: setting `0x08005A30` to `00` flips `device_configured` from `255` to `0`, though the outlet still attempts to join garbage `stored_ap_list[0]` data until `0x08005F40` is set to `0x0F0F0F0F`.)*

5. **Boot Into Setup Mode and Re-Provision:**
   Disconnect in `STM32CubeProgrammer`, remove the `BOOT0` jumper, reconnect your UART console at `115200 8-N-1`, and power-cycle. Connect to the `PumpSpy` Wi-Fi network with the PumpSpy Android app and complete setup **within 5 minutes**.
   * *Verification:* The UART log prints `New config flag 0f0f0f0f` -> `New Configuration` -> `Provisioning Mode`, then broadcasts the `PumpSpy` setup AP.

6. **Verify Online & Save a Post-Provisioning Backup:**
   Wait ~15–30 seconds after setup finishes so the outlet commits the new DCT and connects normally before unplugging it to reinstall at the sump pump. Optionally take one final 1 MB backup (`0x08000000`, size `0x100000`) to keep a known-good provisioned copy on hand.
   * *Verification:* The outlet joins Wi-Fi, connects to `www.pumpspy.com`, and appears online in the PumpSpy app.
