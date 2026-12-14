# MirageWiFi

**Run the whole Wi-Fi security assessment from one live console on Kali Linux.**

![platform](https://img.shields.io/badge/platform-Kali%20Linux-557C94)
![edition](https://img.shields.io/badge/edition-Free%20and%20Pro-blue)
![status](https://img.shields.io/badge/Pro-early%20access-orange)

MirageWiFi orchestrates the Kali Wi-Fi stack (monitor mode, scanning, handshake and PMKID capture, GPU cracking and active attacks) behind a single real-time browser dashboard. You drive the entire engagement from the first scan to a client-ready report, without juggling ten terminals and losing the thread.

**Authorized testing only.** Use MirageWiFi exclusively on networks you own or are explicitly authorized in writing to assess. Unauthorized use is illegal.

![MirageWiFi live dashboard](og-image.png)

## Why MirageWiFi over free scripts

Free tools hand you raw output and leave the interpretation, the safety and the paperwork to you. MirageWiFi gives you a guided workflow, a scope rail that refuses out-of-perimeter actions, and a deliverable your client can actually read.

**In-scope by design.** Declare the engagement and confirm authorization; the target scope and time window are enforced server-side.

**Traceable.** Every action is logged with the real ESSID, BSSID and device, so the report almost writes itself.

**Local-only dashboard.** Loopback and token protected; nothing is exposed on the network.

## Free vs Pro

| Capability | Free | Pro |
|---|:---:|:---:|
| Live, mesh-aware scan (2.4 / 5 / 6 GHz) | yes | yes |
| Handshake and PMKID capture into a loot store | yes | yes |
| WPS testing (Pixie Dust, PIN, offline algorithms) | yes | yes |
| Dictionary recovery, PSK and default-credential keygen | yes | yes |
| Reports in JSON / HTML / CSV | yes | yes |
| GPU-accelerated cracking (hashcat -m 22000) | no | yes |
| Evil Twin + captive portal, KARMA / MANA | no | yes |
| WPA3 downgrade (SAE) and SSID confusion | no | yes |
| WPA-Enterprise (EAP) rogue AP, MSCHAPv2 capture | no | yes |
| MITM, network discovery, RouterSploit, custom modules | no | yes |
| Automated attack chains (stop at first success) | no | yes |
| Client-ready PDF reports (scope, severity, remediation) | no | yes |
| AI advisor for the next step (local Ollama / BYOK) | no | yes |

The Free edition is free forever for reconnaissance and hardware proof. Pro unlocks the full offensive toolkit, currently in early access via waitlist.

## Install (Kali Linux)

Requirements: Kali Linux (bare metal, live USB, or a VM with a USB Wi-Fi adapter in passthrough) and a wireless adapter with monitor mode and frame injection.

Quickstart guide: https://heartb1t.github.io/mirage-wifi-site/install.html

## Download

Get the Free edition and join the Pro waitlist: https://miragewifi.gumroad.com/l/hbzayw

Site: https://heartb1t.github.io/mirage-wifi-site/

## Languages

Interface and reports in Italian, English, Spanish, French and German.

## Legal

Proprietary software, licensed under an EULA; source code is not public. Use only on networks you own or are explicitly authorized in writing to assess. Unauthorized use is illegal and voids the license.
