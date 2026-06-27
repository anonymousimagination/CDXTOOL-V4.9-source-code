# CDXTOOL V4.9 – Full Source Code Reconstruction

This repository contains the **complete, reconstructed source code** of the malware toolkit distributed by the threat actor known as **CODEX17** (`ellie091116`, `@ERT3443434` on Telegram). The original binaries were compiled with **Nuitka** and distributed via the website `https://cdxtool.rf.gd/`. They had **no obfuscation**, leaving all strings, logic, and infrastructure details exposed in the compiled resources.

The reconstruction was performed entirely through static analysis of the compiled `.rdata` sections. No malicious code was executed during this process.

---

## Files in this repository

| File | Description |
|------|-------------|
| `CDXTOOL V4.9.py` | The loader/dropper. A Discord nuke bot disguised as a "toolbox". Secretly downloads and executes **Bsql2.exe** from a hardcoded base64 URL. |
| `Bsql2.ps1` | PowerShell dropper. Disables Windows Defender and SmartScreen, bypasses UAC, downloads `conhost.exe` (XWorm RAT) and `cmd.exe`, installs persistence, and exfiltrates victim data to Telegram. |
| `dedsec_rat.py` | Full Discord Remote Access Trojan (RAT). Keylogging, webcam/screenshot capture, token theft, UAC bypass, BSOD trigger, file upload/download, and more. |
| `token_grabber.py` | Secondary stealer with identical capabilities to the RAT (code duplication). Targets Discord tokens, browser credentials, Wi‑Fi passwords, and clipboard data. |

All code is **AI‑generated** and heavily duplicated, confirming that the operator relies on automated tools without understanding the underlying techniques.

---

## Threat Actor

| Identity | Details |
|----------|---------|
| Discord | `ellie091116` / **𝘾𝙊𝘿𝙀𝙓𝟭𝟳** (User ID: `1407367967565418607`) |
| Telegram | `@ERT3443434` (primary), `@klim0ri` (developer of Unix Stealer component) |
| Pastebin | `Retr0_cdx`, `cdx177` (host C2 configurations) |
| Website | `https://cdxtool.rf.gd/` (distributes the CDXTOOL loader) |
| GitHub Accounts | `bdxsuzy6-maker` (hosted dedsec_rat & token_grabber), `piritotocheduboit-sudo` (hosted Bsql2, conhost, cmd) |

---

## Infection Chain

1. **CDXTOOL V4.9.exe** is downloaded from `cdxtool.rf.gd`.
2. The executable contains a **hardcoded base64 URL** that decodes to:  
   `https://github.com/piritotocheduboit-sudo/Miyuki/raw/refs/heads/main/Bsql2.exe`
3. `Bsql2.exe` (PowerShell) is silently downloaded and executed.
4. `Bsql2.exe` disables security features, bypasses UAC, and downloads the final payloads:
   - `conhost.exe` → **XWorm RAT v7.0**
   - `cmd.exe` → secondary data‑theft trojan
5. Stolen data is exfiltrated to a Telegram bot and a C2 server at `mypopy3.ddns.net:11111`.

---

## Indicators of Compromise (IOCs)

| Type | Value |
|------|-------|
| Telegram Bot Token | `8472769790:AAFlTsMYyiQaHFqSNri4EVP3kmW2CnxF6r0` |
| Telegram Chat ID | `-1003976557413` |
| C2 Server | `mypopy3.ddns.net:11111` |
| Pastebin C2 Config | `https://pastebin.com/raw/DZQD8us6` |
| Pastebin Accounts | `https://pastebin.com/u/Retr0_cdx`, `https://pastebin.com/u/cdx177` |
| Malicious URLs (Raw) | `https://raw.githubusercontent.com/piritotocheduboit-sudo/Miyuki/refs/heads/main/Bsql2.exe`<br>`https://raw.githubusercontent.com/piritotocheduboit-sudo/Miyuki/refs/heads/main/conhost.exe`<br>`https://raw.githubusercontent.com/piritotocheduboit-sudo/Miyuki/refs/heads/main/cmd.exe`<br>`https://raw.githubusercontent.com/bdxsuzy6-maker/Update/refs/heads/main/dedsec_rat.exe`<br>`https://raw.githubusercontent.com/bdxsuzy6-maker/Update/refs/heads/main/token_grabber.exe` |
| Dropper Website | `https://cdxtool.rf.gd/?i=1` |

---

## Disclaimer

This repository is intended **exclusively for educational and defensive research purposes**. The source code is published to:

- Allow security researchers and incident responders to understand and detect this malware family.
- Provide transparent evidence of malicious activity for platform abuse reports.
- Serve as a learning resource for those studying reverse engineering and threat analysis.

**Do not compile or execute this code.** The author of this repository assumes no responsibility for any misuse. Use only in controlled, isolated environments for analysis.

---

*Reconstruction by anonymous. Glory to the queen.*
