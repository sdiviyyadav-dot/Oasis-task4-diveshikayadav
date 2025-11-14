# Task 4 — Research Report on Common Network Security Threats
**Author:** Diveshika Yadav  
**Internship:** Oasis Infobyte – Cybersecurity

---

## 1. Denial of Service (DoS) and Distributed DoS (DDoS)

### What it is
- **DoS**: Ek attacker target service ko itna overloaded kar deta hai ki legitimate users service use nahi kar pate.  
- **DDoS**: Multiple compromised systems (botnet) se coordinated traffic bhej kar attack kiya jata hai.

### How it works (simple)
- High-volume traffic ya specially crafted packets bhej ke server/connection resources exhaust kar di jaati hain.
- Example vectors: UDP flood, TCP SYN flood, HTTP request flood.

### Real-world example
- 2016 Mirai botnet ne IoT devices ka use karke major websites par DDoS attacks kiye.

### Impact
- Service downtime, revenue loss, brand reputation damage, regulatory penalties.

### Mitigation
- Rate limiting, traffic filtering (ACLs), CDN + WAF, DDoS mitigation services (Cloudflare, AWS Shield), redundant architecture, monitoring & alerting.

---

## 2. Man-in-the-Middle (MITM)

### What it is
- MITM attacker user aur server ke beech intercept/modify karta hai communications ko bina dono ko pata chale.

### How it works
- Attacker network traffic ko sniff karke session hijack, credential capture, ya content modification karta hai.
- Common methods: ARP spoofing, rogue Wi-Fi hotspot, HTTPS stripping.

### Real-world example
- Rogue Wi-Fi hotspots in public places used to capture login credentials.

### Impact
- Credential theft, data leakage, transaction tampering.

### Mitigation
- Use HTTPS/TLS everywhere, HSTS, certificate pinning (where relevant), VPN for untrusted networks, strong mutual authentication, avoid open Wi-Fi for sensitive tasks.

---

## 3. ARP Spoofing / Poisoning and MAC-level Attacks

### What it is
- Local network mein attacker ARP table ko false entries se poison karta hai taki traffic attacker ke device se route ho.

### How it works
- Attacker sends forged ARP replies mapping gateway IP to attacker MAC and intercepts traffic.

### Impact
- MITM on LAN, credential capture, session hijacking.

### Mitigation
- Use static ARP entries for critical hosts, switch port security, dynamic ARP inspection (on managed switches), use encrypted protocols (TLS/SSH).

---

## 4. DNS Spoofing / DNS Cache Poisoning

### What it is
- DNS responses ko manipulate kar ke users ko malicious IP par redirect karna.

### How it works
- Attacker injects fake DNS records into resolver or poisons cache.

### Real-world example
- Attacks where banking websites redirected to phishing clones.

### Mitigation
- DNSSEC, use trusted DNS resolvers, monitor DNS traffic, apply query/response validation.

---

## 5. IP / MAC Spoofing & Session Hijacking

### What it is
- Attacker forges source IP or MAC to impersonate legitimate host.

### Impact
- Bypassing IP-based access controls, session hijack.

### Mitigation
- Use strong authentication (not IP-based only), ingress/egress filtering (filter spoofed IPs at edge routers), use encrypted sessions (TLS/SSH).

---

## 6. Eavesdropping & Packet Sniffing

### What it is
- Network traffic ko capture kar ke sensitive info (cleartext passwords, tokens) read karna.

### Mitigation
- Encrypt traffic (TLS, SSH), use VPN, disable unnecessary cleartext services (FTP, Telnet), use network segmentation.

---

## 7. Rogue Devices and Insider Threats

### What it is
- Unauthorized devices (USB / Wi-Fi / IoT) or malicious insiders causing breaches.

### Mitigation
- Network access control (NAC), device inventory, segmentation, least privilege, logging & anomaly detection.

---

## 8. Ransomware & Malware propagation over Networks

### How it spreads
- Phishing emails → malicious payload → lateral movement via SMB/remote desktop.

### Mitigation
- Patch management, endpoint protection, network segmentation, backups (offline), restrict SMB/unused services, EDR solutions.

---

## 9. Spoofing (Email/SPF/DKIM/DMARC)

### What it is
- Email sender address forged to appear legitimate (phishing).

### Mitigation
- SPF, DKIM, DMARC setup; user awareness training; email filtering.

---

## General Prevention Checklist (Quick)
- Patch systems regularly.  
- Use TLS everywhere; disable insecure protocols.  
- Network segmentation (separate critical systems).  
- Use firewalls, WAF, IDS/IPS, and NAC.  
- Strong authentication (MFA) and least privilege.  
- Centralized logging and SIEM for anomaly detection.  
- Regular backup & incident response plan.  
- Security awareness training for users.  
- Use DDoS protection and CDN for public-facing services.

---

## Example Real-World Case Studies (short)
1. **Mirai Botnet (2016)** — IoT devices used for massive DDoS. Lesson: secure IoT, change default creds.  
2. **DNS hijack incidents** — Users redirected to phishing sites. Lesson: DNSSEC and monitoring.  
3. **Ransomware attacks (WannaCry)** — SMB vulnerability exploited; lesson: patching & backups.

---

## Conclusion
Network threats bahut varied hain — DDoS, MITM, spoofing se lekar ransomware tak. Effective defense layered approach (defense-in-depth) se aata hai: prevention, detection, response, recovery. Simple steps jaise encryption, patches, segmentation, aur user training bohot matter karte hain.

---

## Deliverables (to upload)
- `network_security_threats_report.md`  ← (this file)  
- `screenshots/` (if you include any diagrams or capture of logs)  
- `references.txt` (optional — list of web links or papers you used)

---

## Demo Video Idea (optional)
- 5–7 min explainer: show example of ARP spoofing detection, show how TLS prevents MITM, and explain DDoS conceptually (do not perform attacks).

---

*
