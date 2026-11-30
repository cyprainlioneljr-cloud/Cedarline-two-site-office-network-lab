# Cedarline lab handoff

## Start here

Open [cedarline-final.pkt](cedarline-final.pkt) in Cisco Packet Tracer. The VPN was built using version 9.0.0.0810 on macOS. Select Realtime. Allow interfaces, address discovery and the VPN to settle; final reopening required several ping attempts before zero-loss connectivity. Use the [acceptance report](README.md) for captured results and [Sprint 6](../sprint-06-site-connectivity/README.md) for full WAN routing and simulation details.

## Architecture

Houston uses a 2911 office router for VLAN gateways and DHCP, three switches including a 3560-24PS PoE switch, a 2811 voice router, DNS/HTTP server, dedicated IoT server, printer, camera, wired PCs and wireless clients. Brno uses a 2911 office router, 2960 switch, two PCs, AP, laptop and smartphone. Each office router connects to a dedicated 2911 VPN router. A third 2911 represents the provider. New router-to-router links use copper crossover; endpoint links use straight-through. The provider transport is a simulation abstraction, not literal intercontinental copper. Physical site separation was used to prevent cross-city Wi-Fi visibility in Sprint 3.

## Address inventory

| Network/device | Address and purpose |
| --- | --- |
| Houston Finance VLAN 10 | 10.10.10.0/24 (Finance subnet); gateway 10.10.10.1 (R-HOU-01 Finance) |
| Houston Operations VLAN 20 | 10.10.20.0/24 (Operations subnet); gateway 10.10.20.1 (R-HOU-01 Operations) |
| Houston Security VLAN 40 | 10.10.40.0/24 (Security subnet); gateway 10.10.40.1 (R-HOU-01 Security) |
| Houston Guest VLAN 50 | 10.10.50.0/24 (Guest subnet); gateway 10.10.50.1 (R-HOU-01 Guest) |
| Houston Shared Services VLAN 60 | 10.10.60.0/24 (services subnet); gateway 10.10.60.1 (R-HOU-01 services) |
| Houston Voice VLAN 70 | 10.10.70.0/24 (voice subnet); gateway 10.10.70.1 (R-HOU-01 Voice) |
| Houston Cameras VLAN 80 | 10.10.80.0/24 (camera subnet); gateway 10.10.80.1 (R-HOU-01 Cameras) |
| Brno Operations VLAN 20 | 10.20.20.0/24 (Brno subnet); gateway 10.20.20.1 (R-BRNO-01) |
| SRV-HOU-INV-01 | 10.10.60.10 (DNS/HTTP inventory server) |
| SRV-HOU-IOT-01 | 10.10.40.10 (dedicated IoT registration server) |
| PC-HOU-SEC-01 | 10.10.40.11 (Security workstation), sticky MAC 0060.5C13.5859 |
| PRN-HOU-SHARED-01 | 10.10.60.20 (shared printer) |
| CAM-HOU-ENTRANCE-01 | 10.10.80.11 (entrance camera), primary PT-IOT-NM-1CFE adapter |
| R-HOU-VOICE-01 | 10.10.70.10 (2811 call service) |
| PC-BRNO-01 | 10.20.20.11 (Brno workstation tested over VPN) |
| Finance wireless laptop | 10.10.10.22 (latest observed Finance laptop lease) |
| Brno wireless laptop | 10.20.20.21 (latest observed Brno laptop lease) |
| Brno smartphone | 10.20.20.22 (last recorded smartphone lease; verify current address) |
| Houston office/VPN transit | 10.255.10.1 (office Gi0/1), 10.255.10.2 (VPN Gi0/0), /30 |
| Brno office/VPN transit | 10.255.20.1 (office Gi0/1), 10.255.20.2 (VPN Gi0/0), /30 |
| Houston provider link | 198.51.100.1 (ISP Gi0/0), 198.51.100.2 (Houston VPN Gi0/1), /30 |
| Brno provider link | 203.0.113.1 (ISP Gi0/1), 203.0.113.2 (Brno VPN Gi0/1), /30 |

DHCP leases can change. VLAN 30 IT and VLAN 90 Management were planned but not deployed as operational networks in this verified final scope. VLAN 999 is a parking VLAN with no routed gateway.

## Switch port inventory

| Switch | Active access ports | Uplinks | Disabled parking ports |
| --- | --- | --- | --- |
| SW-HOU-01 | Fa0/1 Finance PC; Fa0/2 Operations PC; Fa0/5 inventory server; Fa0/7 Finance AP; Fa0/8 meeting AP; Fa0/9 printer; Fa0/10 Security PC; Fa0/11 IoT server | Gi0/1 to SW-HOU-02; Gi0/2 to R-HOU-01 Gi0/0 | Fa0/3–4, Fa0/6, Fa0/12–24 (16) |
| SW-HOU-02 | Fa0/2 Guest AP; Fa0/6 Finance test PC | Gi0/1 to SW-HOU-01; Gi0/2 to PoE switch Gi0/1 | Fa0/1, Fa0/3–5, Fa0/7–24 (22) |
| SW-HOU-POE-01 | Fa0/1 Reception phone; Fa0/2 Operations phone; Fa0/3 camera; Fa0/24 voice router | Gi0/1 to SW-HOU-02 | Fa0/4–23, Gi0/2 (21) |
| SW-BRNO-01 | Fa0/1–2 Brno PCs; Fa0/3 Brno AP | Gi0/1 to R-BRNO-01 Gi0/0, access VLAN 20 | Fa0/4–24, Gi0/2 (22) |

Houston router-on-stick terminates VLANs on R-HOU-01 Gi0/0 subinterfaces. Brno has one LAN on R-BRNO-01 Gi0/0. Voice ports retain access VLAN 1 and tagged voice VLAN 70. The four switches have 81 disabled parking ports in total.

## Services and lab credentials

The HTTP test page is http://inventory.cedarline.test, resolving to 10.10.60.10 (inventory/DNS server). Camera management is http://10.10.40.10/home.html on the dedicated IoT server. The old inventory server's IoT service is retired; retain HTTP and DNS.

Reception extension 7001 maps to MAC 000A.F365.CA3C; Operations extension 7002 maps to 000A.4132.57B7. Voice DHCP option 150 points to 10.10.70.10 (call router), with the first twenty voice addresses excluded. Phones demonstrated PoE; camera PoE was not verified.

| Lab use | Username/SSID | Public synthetic password/key |
| --- | --- | --- |
| Houston router SSH | netadmin | Cedarline-Admin-Lab!26 |
| IoT registration portal | securityadmin | Cedarline-Camera-Lab!26 |
| VPN pre-shared key | Both peers | Cedarline-VPN-Lab!26 |
| Finance Wi-Fi | CEDARLINE-FINANCE | Cedarline-Finance-Lab!26 |
| Guest Wi-Fi | CEDARLINE-GUEST | Cedarline-Guest-Lab!26 |
| Brno Wi-Fi | CEDARLINE-BRNO-OPS | Cedarline-Brno-Lab!26 |

These values are intentionally public educational credentials and must not be reused outside the lab. Wi-Fi uses WPA2-PSK/AES. Finance AP was channel 1, meeting AP channel 11; a client channel-display discrepancy and the guest/Brno channel final verification remain documented in Sprint 3.

## Access policy

- HOU-GUEST-IN on R-HOU-01 Gi0/0.50 inbound permits DHCP, UDP/TCP DNS to the inventory/DNS server and gateway echo; denies RFC1918 destinations; permits other destinations. Internet service was not implemented.
- HOU-CAMERAS-OUT on Gi0/0.80 outbound permits the Security workstation and dedicated IoT server to the camera, denies other camera-subnet destinations, then permits other destinations.
- HOU-IOT-SERVER-OUT on Gi0/0.40 outbound permits camera traffic to the IoT server and denies other routed sources to that server. Security PC and IoT server communicate locally in VLAN 40, bypassing that routed ACL.
- HOU-MGMT-SOURCES on VTY 0–4 permits the Security workstation only. R-HOU-01 uses SSH v2, local netadmin login, 60-second authentication timeout, user-selected three retries and five-minute idle timeout; transport input ssh excludes Telnet. Other routers' management was not hardened to the same standard.
- SW-HOU-01 Fa0/10 allows one sticky MAC and shutdown on violation. The replacement-device violation and manual recovery were tested in Sprint 5; the learned address persisted in final acceptance.
- VPN-INTERESTING selects Brno Operations to the inventory server and the reverse direction. It selects encryption, not application authorization. Provider has no private LAN routes. Other Houston services have no intersite route in this configuration.

The site VPN uses IKEv1 AES-256/SHA-1, pre-shared authentication, DH5 and 86400-second IKE lifetime; ESP AES-256/SHA-HMAC, tunnel mode, no PFS. DH5/SHA-1 are legacy simulator constraints, not a production recommendation.

## Operating and troubleshooting checks

Start with the exact device name and CLI prompt. Office routers, VPN routers and the voice router have different jobs. Verify the client's address, mask, gateway and DNS before changing router configuration.

| Symptom | First checks | Interpretation/action |
| --- | --- | --- |
| Local IP works, remote IP fails | Client ipconfig; gateway ping; office and VPN show ip route | Missing workstation gateway and missing peer routes both occurred during the build |
| Hostname fails but IP works | nslookup; client DNS setting; server DNS service and record | Renew DHCP if DNS absent; ensure pool supplies DNS; verify spelling |
| VPN traffic fails | WAN peer ping; selectors; crypto map attachment; IKE policy/key; show crypto isakmp sa; show crypto ipsec sa | Compare both peers; verify routes to public peers separately from private traffic routes |
| Ping works but IKE empty | Inspect active ESP SAs and take counters before/after fresh traffic | Document current encryption separately from fresh IKE/rekey status; do not declare new negotiation passed |
| Simulation ESP drop | Read OSI explanation and compare live SAs/SPIs; test fresh realtime traffic | A no-matching-SPI drop occurred; fresh traffic and a fresh capture later completed the round trip; root cause unproven |
| Security PC disconnected | show port-security interface fastethernet0/10; compare sticky MAC | Restore the authorized device before manual shutdown/no shutdown; do not remove security blindly |
| IoT camera missing | Wired adapter, static addressing, gateway, service/account, ACL counters | A single primary wired adapter restored the camera; secondary Ethernet plus primary wireless had failed |
| New endpoint on unused port fails | show interfaces status; VLAN and shutdown state | Assign intended access VLAN and enable only the approved port |

## Controlled WAN recovery procedure

Use the device-window CLI of R-BRNO-VPN-01. Its provider interface is Gi0/1, while Gi0/0 is the office transit link. During an intentional test, shutdown Gi0/1 and confirm local gateway remains reachable while inventory fails. Do not save the intentionally broken state.

Restore:

```text
configure terminal
interface gigabitethernet0/1
 no shutdown
end
show ip interface brief
```

Generate inventory traffic from PC-BRNO-01, then inspect IKE and IPsec state. Record counters before and after traffic. The final exercise recovered connectivity and active ESP counters, but did not demonstrate new IKE negotiation after the outage. Only after restoring and verifying service, save:

```text
copy running-config startup-config
```

Save the Packet Tracer project too. Router startup-config saving and .pkt saving are separate steps. Never overwrite earlier sprint checkpoints during final work.

## Final limitations and future work

No remote-access/client VPN, real Internet connectivity, stateful firewall, AD/IAM, high availability, full camera egress filtering, separate operational management VLAN, real RF survey, actual print job, real video retention/NVR or production inventory app was implemented. Router ACLs do not inspect same-VLAN traffic; host IP/MAC restrictions can be spoofed. Port security was tested on one workstation port only. Management hardening applies to R-HOU-01, not every infrastructure device. The most recent WAN recovery IKE table remained empty while ESP traffic passed. Cold-boot persistence and rekey under that condition remain unverified.

The final acceptance run verifies the selected educational requirements with explicit limits. It is not a claim that every original aspiration or production security requirement was delivered. The full lab runs locally with synthetic data at $0.
