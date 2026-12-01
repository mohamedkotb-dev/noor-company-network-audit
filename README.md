# Noor Trading Company: Network Security Audit & Remediation Case Study

A scenario-based case study. I reviewed the network of a 25-person office, found the design weaknesses, triaged three security alerts by OSI layer, and wrote a prioritized hardening plan.

**Tools:** Wireshark · Linux CLI (`ip`, `ping`, `traceroute`, `ss`, `nslookup`, `dig`) · Git/GitHub
**Concepts:** OSI & TCP/IP models · ARP · ICMP · DNS · TCP/UDP · HTTP/HTTPS · TLS · VLANs · firewalls

> **Scope:** This is a paper-based scenario exercise. The investigation steps below are the method I would follow, not results from a live environment.

---

## 1. The Scenario

| Item | Current setup |
|------|---------------|
| Company | Noor Trading Company, 25 employees, one office |
| Internet | ISP modem connected to a router |
| Storage room | An old **hub** with 6 PCs and a **file server** holding the accounting data |
| Second floor | A switch |
| Wi-Fi | One wireless access point shared by **employees and guests** |
| Email | SaaS |
| Website | IaaS at a cloud service provider (CSP) |

**Alerts received**
- **A:** Bandwidth jumped to 10x normal at 3:00 AM from a PC on the hub.
- **B:** Packet sniffing on the hub shows file data moving between two machines that aren't mine.
- **C:** A customer says the website won't open by name, but opens when typing the IP.

---

## 2. Network Topology

### Before

```mermaid
flowchart TD
    ISP[ISP] --> Modem[Modem]
    Modem --> Router[Router]
    Router --> Hub[Old Hub - storage room]
    Router --> SW[Switch - 2nd floor]
    Router --> WAP[Shared Wi-Fi AP<br/>employees + guests]
    Hub --> PCs[6 PCs]
    Hub --> FS[(File Server<br/>accounting data)]
```

### After

```mermaid
flowchart TD
    ISP[ISP] --> Modem[Modem]
    Modem --> RF[Router + Firewall]
    RF --> SW1[Switch - storage room]
    RF --> SW2[Switch - 2nd floor]
    RF --> GW[Guest Wi-Fi<br/>isolated VLAN, internet only]
    SW1 --> PCs[6 PCs]
    SW1 --> FS[(File Server<br/>accounting data)]
    SW2 --> Staff[Employee devices + staff Wi-Fi]
```

---

## 3. Design Weaknesses

| # | Weakness | Risk | Fix |
|---|----------|------|-----|
| 1 | **Legacy hub** carrying the PCs and the accounting file server | A hub repeats every frame to every port, so anyone on it can sniff traffic to and from the file server. Collisions also slow the segment. | Replace it with a switch, which forwards frames only to the right port using its MAC address table. |
| 2 | **No firewall rules** at the edge | Unfiltered traffic lets internal hosts be scanned and reached from outside. | Enable the firewall on the router with a default-deny inbound policy and explicit allow rules. |
| 3 | **Guests and employees share one Wi-Fi network** | Any visitor can discover internal devices and the file server. | Put guests on a separate SSID mapped to an isolated VLAN with internet-only access. |
| 4 | **Unencrypted web traffic** possible on the website | HTTP can be read or altered in transit. | Serve the site over HTTPS (443) and redirect HTTP (80) to it. |

---

## 4. Alert Triage

### Alert A: 10x bandwidth spike at 3:00 AM from a PC on the hub
- **Layer:** Network (L3) / Transport (L4)
- **What it could mean:** Unusual outbound transfer at an off-hours time. Possible causes include malware, data exfiltration, or a scheduled backup/update nobody documented. The alert alone doesn't tell which.
- **Next steps:**
  1. Identify the host by IP/MAC and check who uses it.
  2. Look at active connections on it (`ss -tunap` on Linux, `netstat -ano` on Windows) and where the traffic goes.
  3. Check for scheduled tasks or backup jobs at that hour.
  4. If it can't be explained, isolate the PC from the network and review it.

### Alert B: file data between two other machines visible via sniffing on the hub
- **Layer:** Data Link (L2)
- **What it means:** This is how a hub behaves. It sends every frame to every port, so any connected device can see other devices' traffic. Since the accounting file server sits on this hub, the exposure is serious.
- **Next steps:**
  1. Capture on the segment with Wireshark and confirm which hosts and protocols are exposed (check for unencrypted file-sharing traffic).
  2. Look at ARP requests/replies for signs of spoofing.
  3. Replace the hub with a switch so frames stop being broadcast.

### Alert C: website opens by IP but not by name
- **Layer:** Application (L7), DNS
- **What it means:** Since the site responds on its IP, the server and the network path are working. The problem is name resolution, not SSL/TLS or encryption.
- **Next steps:**
  1. Run `nslookup` / `dig` for the domain against the configured DNS server and compare with a public resolver.
  2. Check the A/AAAA records at the DNS provider and make sure they point to the website's current IP (relevant because the site runs on IaaS).
  3. Capture DNS queries and responses in Wireshark to see whether the lookup fails, times out, or returns a wrong address.

---

## 5. Hardening Plan (by priority)

| Priority | Action | Why |
|----------|--------|-----|
| **High** | Replace the hub with a switch | Stops frames being broadcast to every port; protects the accounting file server first. |
| **High** | Investigate Alert A, then fix Alert C | A possible compromise comes first. The DNS issue is affecting customers, so fix it next. |
| **High** | Firewall rules on the router: default-deny inbound, allow only what is needed | Closes unused ports and limits exposure. |
| **Medium** | Isolate guest Wi-Fi on its own VLAN | Keeps visitors away from internal systems. |
| **Medium** | HTTPS on 443, redirect HTTP 80 | Encrypts customer traffic to the website. |
| **Ongoing** | Keep the topology diagram current and take periodic Wireshark captures | Builds a normal-traffic baseline, so spikes like Alert A are easier to spot. |

**Cloud note:** With SaaS email, the provider runs the platform and the company manages accounts and access. With IaaS for the website, the company is responsible for the server OS, patching, and the cloud firewall rules.

---

## 6. What I Practiced

- Reading a network design and spotting weak points
- Mapping each alert to the right OSI/TCP-IP layer before picking a tool
- Separating a DNS problem from a TLS problem
- Prioritizing fixes by risk instead of listing them flat

---

*Author: Mohamed Kotob · [LinkedIn](https://www.linkedin.com/in/mohamed-kotb-a13607444) · [GitHub](https://github.com/mohamedkotb-dev)*
