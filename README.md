# ESP32 & ESP32-S3 DNS Firewall

An open-source DNS server and firmware firewall for **ESP32** and **ESP32-S3** microcontrollers, built for home and family network protection.

## Background & Account Migration Notice
This repository is the official continuation of the project, now maintained under **`cybersecurityforchild`** (`cybersecurity.for.child@gmail.com`). Migration became necessary after losing 2FA and recovery access on the legacy `babuwalid01` account, which prevented further account recovery and safe publishing.

## Project Goals & Open-Source Foundation
- **Primary Goal:** Provide a transparent, local-first firewall layer that helps block adult content, phishing domains, malware distribution, and gaming distractions without relying on opaque closed-source services.
- **Long-Term Stability:** Prioritize predictable operation, clear documentation, and hardware-aware engineering over short-term gimmicks.

## Hardware & Architecture
- **Supported MCUs:** ESP32, ESP32-S3 (target custom build: ESP32-S3 with **16 MB Flash** and **8 MB PSRAM**)
- **Telemetry:** Built-in MCU chip temperature readout via `temperatureRead()` (no external DS18B20 sensor module)
- **DNS & Control Plane:** UDP port 53 DNS responder forwarding allowed queries to `1.1.1.3`, Captive Portal Wi-Fi setup (`DNS-Firewall-Setup` / `192.168.4.1`), `Preferences` (NVS) persistence, and Web UI dashboard
- **Blacklist Footprint:** Merged sorted `PROGMEM` list with **3,654 unique domains** (~97.80 KB header file, ~93.76 KB actual `PROGMEM` usage)
- **Maintainer:** Walid Ul Islam (Satkhira, Bangladesh)

## Pros & Limitations (Current Firmware)
### Pros
- **Instant Local Blocking:** Drops blocked domains locally with a zero-IP response (`0.0.0.0`) instead of waiting on upstream filtering.
- **Captive Portal & Persistence:** Easy Wi-Fi onboarding and saved query counters (`totReq`, `allowReq`, `blkReq`) across reboots.
- **Headroom on Custom S3 Hardware:** 16 MB Flash and 8 MB PSRAM comfortably absorb the ~94 KB `PROGMEM` blacklist and PSRAM packet buffer.
- **Safe Root Handling:** Core everyday domains are kept out of exact-match blocking in the merged list while targeted ad/analytics subdomains remain filtered.

### Limitations / Risks to Address
- **Linear Blacklist Scan:** `processDnsFirewall()` currently loops through all `blacklistCount` entries with `strcpy_P` per query, which can add latency under heavy traffic; binary search is recommended for the sorted list.
- **Domain Buffer & Exact-Match Gaps:** `char domain[128]` can truncate longer FQDNs, and blocking a parent domain only catches exact/subdomain matches if structured consistently.
- **Per-Query Upstream Socket:** Uncached allowed queries open a new `WiFiUDP` exchange with a 300 ms wait window, which can stall under bursts.
- **Over-Broad List Entries:** Certain broad platform or service entries present in the merged list may disrupt legitimate logins or apps and should be audited privately before production rollout.
- **No OTA Support Yet:** Over-the-air (OTA) firmware updates and rollback validation are not yet enabled in this release.
- **Placeholder Logo & Version Mismatch:** `LOGO_JPG_DATA` is a minimal JPEG stub (`0xFF, 0xD8, 0xFF, 0xD9`), and `DEV_VERSION` (`S3.26.12.16-WEB-HEADLESS-LITE`) differs from the UI fallback string (`S3.26.12.19-WEB-HEADLESS-LITE`).

## Licensing
- **License:** Mozilla Public License 2.0 (**MPL-2.0**)
- **Clause:** Incompatible With Secondary Licenses
- Keep the root `LICENSE` file and source-file license headers intact when modifying, building, or redistributing this firmware.
