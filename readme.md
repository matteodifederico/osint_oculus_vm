# 🕵️ OSINT Virtual Machine

This repository provides the documentation, configuration, and setup notes for a pre-built **OSINT Virtual Machine** based on Kali Linux.  
The VM is designed to provide a stable and privacy-focused environment for Open-Source Intelligence investigations.

---

## 📥 Download

➡️ Download the latest OVA release here:  
https://sourceforge.net/projects/oculus-osint/files/

*(Host the `.ova` file externally, e.g., Mega.nz, Google Drive, or Archive.org, since GitHub does not support large file hosting.)*

---

## 🔑 Credentials

- **Username:** `oculus`  
- **Password:** `oculus`  
- Root is disabled for direct login (use `sudo`).  

---

## 🛠️ Tools Included

The VM includes a curated set of OSINT tools grouped into categories:

### 🌐 Recon & Networking
- amass, theHarvester, sublist3r, recon-ng
- finalrecon, ffuf, dirb, wafw00f
- fierce, nmap, zenmap, whois, dnsutils

### 👤 Social Media & Username Recon
- sherlock, maigret, holehe, h8mail, phoneinfoga

### 📂 Archiving & Metadata
- httrack, instaloader, youtube-dl / yt-dlp
- exiftool, binwalk, bulk-extractor, pdf-parser, pdfid

### 🔒 APIs & Data Sources
- shodan (Python client), censys, waybackpy

### 📝 Notes & Reporting
- cherrytree, joplin, eyewitness, maltego (CE)

### 🧰 Utilities
- jq, csvkit, fd-find, ripgrep, libreoffice-writer, libreoffice-calc

---

## 🔧 System Notes

- **Base OS:** Kali Linux (latest OVA version)
- **Browsers Installed:** Firefox ESR, Brave, Chromium
- **VPN Support:** OpenVPN & WireGuard pre-installed
- **System cleaned:** logs, history, SSH keys, machine-id regenerated  
- **MAC addresses:** will be re-initialized when importing the OVA (check “Reinitialize MAC” on import)

---

## 🗑️ Disclaimer

This VM is provided for **educational and research purposes only**.  
The maintainers are not responsible for any misuse of the tools included.  

---

## 🚀 Import Instructions

1. Open **VirtualBox** → `File` → `Import Appliance`  
2. Select the `.ova` file you downloaded  
3. Tick **“Reinitialize MAC addresses”** during import  
4. Start the VM and log in with the credentials above  

---

## 📜 License

This repository (scripts, docs, configs) is released under the MIT License.  
The VM itself includes third-party tools under their respective licenses.
