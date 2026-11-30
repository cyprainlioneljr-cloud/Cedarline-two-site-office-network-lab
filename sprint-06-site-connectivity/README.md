# Sprint 06 · Site connectivity and VPN

Brno Operations reaches the Houston inventory/DNS server through a verified site-to-site IPsec VPN. Dedicated VPN routers preserve the existing office routers and Sprint 5 hardening. Open [cedarline-site-connectivity.pkt](cedarline-site-connectivity.pkt) in Packet Tracer 9.0.0.0810.

## Topology and addresses

| Device | Interface | Address | Connected device/port |
| --- | --- | --- | --- |
| R-HOU-01 | Gi0/1 | 10.255.10.1 (Houston office transit) /30 | R-HOU-VPN-01 Gi0/0 |
| R-HOU-VPN-01 | Gi0/0 | 10.255.10.2 (Houston VPN transit) /30 | R-HOU-01 Gi0/1 |
| R-HOU-VPN-01 | Gi0/1 | 198.51.100.2 (Houston VPN WAN endpoint) /30 | R-ISP-01 Gi0/0 |
| R-ISP-01 | Gi0/0 | 198.51.100.1 (Houston provider gateway) /30 | R-HOU-VPN-01 Gi0/1 |
| R-ISP-01 | Gi0/1 | 203.0.113.1 (Brno provider gateway) /30 | R-BRNO-VPN-01 Gi0/1 |
| R-BRNO-VPN-01 | Gi0/1 | 203.0.113.2 (Brno VPN WAN endpoint) /30 | R-ISP-01 Gi0/1 |
| R-BRNO-VPN-01 | Gi0/0 | 10.255.20.2 (Brno VPN transit) /30 | R-BRNO-01 Gi0/1 |
| R-BRNO-01 | Gi0/1 | 10.255.20.1 (Brno office transit) /30 | R-BRNO-VPN-01 Gi0/0 |

New routers are Cisco 2911 models and links use copper crossover. Ethernet links abstract provider handoffs and transport, rather than representing real intercontinental copper cabling. WAN addresses are documentation ranges, not real public assignments. Existing LAN interfaces were retained.

## Protected traffic and routing

The mirrored VPN-INTERESTING ACLs select traffic between 10.20.20.0/24 (Brno Operations subnet) and 10.10.60.10/32 (Houston inventory/DNS server). The crypto map CEDARLINE-MAP sequence 10 is attached to Gi0/1 on both VPN routers. These ACLs select encryption traffic; they are not interface filtering ACLs.

| Router | Destination | Next hop |
| --- | --- | --- |
| R-BRNO-01 | 10.10.60.10/32 (inventory/DNS server) | 10.255.20.2 (Brno VPN transit) |
| R-BRNO-VPN-01 | 10.20.20.0/24 (Brno Operations) | 10.255.20.1 (Brno office transit) |
| R-BRNO-VPN-01 | 10.10.60.10/32 (inventory/DNS server) | 203.0.113.1 (Brno provider gateway) |
| R-BRNO-VPN-01 | 198.51.100.2/32 (Houston VPN WAN peer) | 203.0.113.1 (Brno provider gateway) |
| R-HOU-VPN-01 | 10.10.60.10/32 (inventory/DNS server) | 10.255.10.1 (Houston office transit) |
| R-HOU-VPN-01 | 10.20.20.0/24 (Brno Operations) | 198.51.100.1 (Houston provider gateway) |
| R-HOU-VPN-01 | 203.0.113.2/32 (Brno VPN WAN peer) | 198.51.100.1 (Houston provider gateway) |
| R-HOU-01 | 10.20.20.0/24 (Brno Operations) | 10.255.10.2 (Houston VPN transit) |

The provider has both WAN networks directly connected and was not given private LAN routes. No default route, NAT or Internet access was required. PC-BRNO-01 uses 10.20.20.11 (Brno workstation), gateway 10.20.20.1 (Brno office gateway), and DNS 10.10.60.10 (Houston DNS server).

## VPN configuration

Both peers use IKEv1 policy 10 with AES-256, SHA-1, pre-shared-key authentication, Diffie-Hellman group 5, and an 86,400-second IKE lifetime. CEDARLINE-SET uses esp-aes 256 and esp-sha-hmac in tunnel mode. PFS was not enabled. The common key is a synthetic public lab value shown during configuration.

Only DH groups 1, 2 and 5 were offered by this simulator. Group 5 and SHA-1 are legacy choices, so this is a simulator exercise rather than a modern production VPN template. Both new VPN routers activated the simulated securityk9 package after accepting the simulated licence prompt and restarting.

## Validation

| Test | Evidence |
| --- | --- |
| Each VPN router to local office router | Five of five ping replies |
| Each VPN router to provider gateway | Repeat tests five of five replies |
| VPN WAN endpoints across provider | Bidirectional ping success |
| Brno workstation to inventory/DNS server | Repeat ping four replies, zero loss |
| Live VPN status | Both peers show QM_IDLE / ACTIVE and active inbound/outbound ESP SAs with nonzero SPIs |
| Encryption counters | Brno encrypts 13 / decrypts 9; Houston encrypts 9 / decrypts 13 in paired captures |
| Brno DNS and HTTP | Inventory hostname resolves and default server HTTP page loads |
| Brno scope boundaries | Camera and dedicated IoT server pings fail at Brno gateway, consistent with missing routes outside the selected scope |
| Guest regression | Guest gateway responds; internal inventory-server ping remains blocked |

Initial IPsec output had counters but zero SPI and blank ESP sections. A follow-up live capture resolved that uncertainty with active SAs and increasing counters on both peers. One historical Brno send error remains visible; the subsequent application tests passed. The inventory page is the default simulator HTTP page, not a production inventory application.

## Troubleshooting record

1. Existing office 2911 routers accepted the licence command silently but did not activate security features, including after a confirmed reload. No root cause was established. A fresh 2911 displayed the expected licence acceptance prompt and exposed VPN commands after activation. Two fresh dedicated VPN routers were used rather than replacing working LAN gateways.
2. Brno transit addressing initially overlapped interfaces. Correcting interface addresses and moving the cable to VPN Gi0/0 restored the local link.
3. A provider address was typed without its zero octet and was corrected.
4. An extra exit after the transform-set command returned to privileged EXEC in this simulator. The crypto map command failed there; re-entering global configuration fixed it.
5. Later route captures lacked both WAN peer host routes despite earlier successful WAN tests. These were restored. Their disappearance was observed; no cause was proven.
6. PC-BRNO-01 had no default gateway. Local ping worked, while off-subnet inventory traffic could not leave. Its gateway and DNS settings were corrected.
7. Brno's later running configuration lacked its previously observed IKE policy and pre-shared key. Both peers' Phase 1 settings were reapplied and saved. Negotiation then succeeded. The cause of the missing configuration was not established.
8. Several diagnostic tests were run from a different router than intended. Device prompts were checked to distinguish office routers, VPN routers and self-pings.

## Scope and handoff

This sprint verifies a site-to-site VPN for one Houston server and the Brno Operations subnet. It does not grant general Houston LAN access. The negative camera/IoT tests establish the configured routing boundary, not proof that a Houston ACL denied those probes. Protocols beyond the demonstrated ping, DNS and HTTP are not separately restricted by the crypto selector.

The VPN router and provider management planes were not hardened in this sprint. Earlier SSH hardening covered R-HOU-01 only. No remote-access/client VPN, real Internet provider, failover, MTU stress test, packet capture on the provider, or restart persistence test was completed. Remote-access VPN remains unimplemented; final troubleshooting and handoff remain for Sprint 7. The user was instructed to save all five modified routers and the project; this checkpoint exists, but startup configurations were not independently inspected.

The lab is local, uses synthetic data and costs $0. Screenshots are genuine user-supplied captures; failed and intermediate states are retained explicitly.

## Live simulation walkthrough

A Houston-server-to-Brno-workstation simulation was added after the initial VPN validation. An early inbound capture at R-BRNO-VPN-01 displayed the WAN endpoint addresses, ESP protocol 50, and encrypted data, but its OSI explanation explicitly reported no matching SPI and dropped that packet. The cause was not established. Fresh realtime tests then passed in both directions. A fresh simulation Event List showed delivery to PC-BRNO-01 and the return path to SRV-HOU-INV-01.

At PC-BRNO-01, the OSI view shows an inbound ICMP type 8 request from 10.10.60.10 (Houston inventory server) to 10.20.20.11 (Brno workstation), and an outbound type 0 reply with reversed addresses. The Houston server's inbound details show the returning type 0 reply. The Event List labels the completed exchange ICMP, while later separate IPSec events are also visible; the earlier dropped ESP capture is not presented as the successful packet's encryption proof. The active VPN SAs and paired counters documented above supply the separate encryption validation.

## Evidence walkthrough

All captures are user-supplied. Failed and intermediate events are retained alongside successful results.

### 01. Houston router interfaces and routing baseline

<img src="screenshots/01-houston-router-interfaces-and-routing-baseline.png" alt="Houston router interfaces and routing baseline" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 02. Brno router interfaces and routing baseline

<img src="screenshots/02-brno-router-interfaces-and-routing-baseline.png" alt="Brno router interfaces and routing baseline" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 03. Brno security package disabled

<img src="screenshots/03-brno-security-package-disabled.png" alt="Brno security package disabled" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 04. Houston crypto commands before security package

<img src="screenshots/04-houston-crypto-commands-before-security-package.png" alt="Houston crypto commands before security package" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 05. Houston security package disabled

<img src="screenshots/05-houston-security-package-disabled.png" alt="Houston security package disabled" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 06. Brno vpn commands still unavailable after reload

<img src="screenshots/06-brno-vpn-commands-still-unavailable-after-reload.png" alt="Brno vpn commands still unavailable after reload" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 07. Packet tracer version 9 0 0 0810

<img src="screenshots/07-packet-tracer-version-9-0-0-0810.png" alt="Packet tracer version 9 0 0 0810" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 08. Fresh 2911 security package license prompt

<img src="screenshots/08-fresh-2911-security-package-license-prompt.png" alt="Fresh 2911 security package license prompt" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 09. Fresh 2911 vpn commands available after activation

<img src="screenshots/09-fresh-2911-vpn-commands-available-after-activation.png" alt="Fresh 2911 vpn commands available after activation" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 10. Houston dedicated vpn router crypto support

<img src="screenshots/10-houston-dedicated-vpn-router-crypto-support.png" alt="Houston dedicated vpn router crypto support" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 11. Brno local transit ping after port correction

<img src="screenshots/11-brno-local-transit-ping-after-port-correction.png" alt="Brno local transit ping after port correction" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 12. Houston local transit ping success

<img src="screenshots/12-houston-local-transit-ping-success.png" alt="Houston local transit ping success" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 13. Brno provider gateway ping success

<img src="screenshots/13-brno-provider-gateway-ping-success.png" alt="Brno provider gateway ping success" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 14. Houston provider gateway ping success

<img src="screenshots/14-houston-provider-gateway-ping-success.png" alt="Houston provider gateway ping success" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 15. Provider wan topology before vpn

<img src="screenshots/15-provider-wan-topology-before-vpn.png" alt="Provider wan topology before vpn" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 16. Brno to houston wan endpoint ping

<img src="screenshots/16-brno-to-houston-wan-endpoint-ping.png" alt="Brno to houston wan endpoint ping" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 17. Houston to brno wan endpoint ping

<img src="screenshots/17-houston-to-brno-wan-endpoint-ping.png" alt="Houston to brno wan endpoint ping" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 18. Simulator supported diffie hellman groups

<img src="screenshots/18-simulator-supported-diffie-hellman-groups.png" alt="Simulator supported diffie hellman groups" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 19. Brno ike phase1 policy

<img src="screenshots/19-brno-ike-phase1-policy.png" alt="Brno ike phase1 policy" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 20. Houston ike phase1 policy

<img src="screenshots/20-houston-ike-phase1-policy.png" alt="Houston ike phase1 policy" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 21. Houston crypto map attached to wan

<img src="screenshots/21-houston-crypto-map-attached-to-wan.png" alt="Houston crypto map attached to wan" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 22. Brno crypto map attached to wan

<img src="screenshots/22-brno-crypto-map-attached-to-wan.png" alt="Brno crypto map attached to wan" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 23. Brno inventory initial vpn pings time out

<img src="screenshots/23-brno-inventory-initial-vpn-pings-time-out.png" alt="Brno inventory initial vpn pings time out" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 24. Brno empty vpn sa missing wan peer route

<img src="screenshots/24-brno-empty-vpn-sa-missing-wan-peer-route.png" alt="Brno empty vpn sa missing wan peer route" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 25. Houston empty vpn sa missing wan peer route

<img src="screenshots/25-houston-empty-vpn-sa-missing-wan-peer-route.png" alt="Houston empty vpn sa missing wan peer route" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 26. Brno wan peer reachable after route restoration

<img src="screenshots/26-brno-wan-peer-reachable-after-route-restoration.png" alt="Brno wan peer reachable after route restoration" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 27. Wan peer ping from houston office router

<img src="screenshots/27-wan-peer-ping-from-houston-office-router.png" alt="Wan peer ping from houston office router" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 28. Brno inventory pings still time out

<img src="screenshots/28-brno-inventory-pings-still-time-out.png" alt="Brno inventory pings still time out" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 29. Houston vpn routes present ike table empty

<img src="screenshots/29-houston-vpn-routes-present-ike-table-empty.png" alt="Houston vpn routes present ike table empty" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 30. Brno workstation missing default gateway

<img src="screenshots/30-brno-workstation-missing-default-gateway.png" alt="Brno workstation missing default gateway" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 31. Brno running config missing ike policy and key

<img src="screenshots/31-brno-running-config-missing-ike-policy-and-key.png" alt="Brno running config missing ike policy and key" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 32. Houston ipsec transform and map config excerpt

<img src="screenshots/32-houston-ipsec-transform-and-map-config-excerpt.png" alt="Houston ipsec transform and map config excerpt" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 33. Brno inventory ping success after ike restoration

<img src="screenshots/33-brno-inventory-ping-success-after-ike-restoration.png" alt="Brno inventory ping success after ike restoration" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 34. Brno ipsec encrypt decrypt counters first success

<img src="screenshots/34-brno-ipsec-encrypt-decrypt-counters-first-success.png" alt="Brno ipsec encrypt decrypt counters first success" width="100%">

Initial nonzero counters had zero SPI and blank ESP sections; later live state was verified.

### 35. Brno active ike esp and increasing ipsec counters

<img src="screenshots/35-brno-active-ike-esp-and-increasing-ipsec-counters.png" alt="Brno active ike esp and increasing ipsec counters" width="100%">

Brno active IKE/ESP state and increasing counters.

### 36. Houston active ike esp and matching ipsec counters

<img src="screenshots/36-houston-active-ike-esp-and-matching-ipsec-counters.png" alt="Houston active ike esp and matching ipsec counters" width="100%">

Houston active IKE/ESP state and matching peer counters.

### 37. Brno inventory dns resolution over vpn

<img src="screenshots/37-brno-inventory-dns-resolution-over-vpn.png" alt="Brno inventory dns resolution over vpn" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 38. Brno inventory http by hostname over vpn

<img src="screenshots/38-brno-inventory-http-by-hostname-over-vpn.png" alt="Brno inventory http by hostname over vpn" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 39. Brno camera and iot server outside routed vpn scope

<img src="screenshots/39-brno-camera-and-iot-server-outside-routed-vpn-scope.png" alt="Brno camera and iot server outside routed vpn scope" width="100%">

Scope tests fail at Brno gateway; not evidence of a specific Houston ACL denial.

### 40. Guest isolation preserved after vpn

<img src="screenshots/40-guest-isolation-preserved-after-vpn.png" alt="Guest isolation preserved after vpn" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 41. Final site to site vpn topology

<img src="screenshots/41-final-site-to-site-vpn-topology.png" alt="Final site to site vpn topology" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 42. Simulation brno inbound esp encrypted packet

<img src="screenshots/42-simulation-brno-inbound-esp-encrypted-packet.png" alt="Simulation brno inbound esp encrypted packet" width="100%">

Early captured ESP arrival shows outer VPN addresses and encrypted data. This packet was subsequently shown to drop.

### 43. Simulation brno vpn inbound osi view

<img src="screenshots/43-simulation-brno-vpn-inbound-osi-view.png" alt="Simulation brno vpn inbound osi view" width="100%">

Actual configuration or test capture; the troubleshooting narrative distinguishes intermediate and final states.

### 44. Simulation brno esp drop no matching spi

<img src="screenshots/44-simulation-brno-esp-drop-no-matching-spi.png" alt="Simulation brno esp drop no matching spi" width="100%">

Explicit ESP drop because no matching SPI was found. Root cause remains unproven.

### 45. Realtime brno to houston ping after spi drop

<img src="screenshots/45-realtime-brno-to-houston-ping-after-spi-drop.png" alt="Realtime brno to houston ping after spi drop" width="100%">

Fresh Brno-to-Houston realtime ping succeeds on repeat after the simulation drop.

### 46. Realtime houston to brno ping success

<img src="screenshots/46-realtime-houston-to-brno-ping-success.png" alt="Realtime houston to brno ping success" width="100%">

Fresh Houston-to-Brno realtime ping succeeds.

### 47. Simulation houston to brno request and return path

<img src="screenshots/47-simulation-houston-to-brno-request-and-return-path.png" alt="Simulation houston to brno request and return path" width="100%">

Fresh Simulation Event List shows request delivery to Brno PC and return to Houston server.

### 48. Simulation brno pc receives echo and generates reply

<img src="screenshots/48-simulation-brno-pc-receives-echo-and-generates-reply.png" alt="Simulation brno pc receives echo and generates reply" width="100%">

Brno PC receives ICMP type 8 and generates type 0 with reversed inner addresses.

### 49. Simulation houston server receives brno echo reply

<img src="screenshots/49-simulation-houston-server-receives-brno-echo-reply.png" alt="Simulation houston server receives brno echo reply" width="100%">

Houston server receives ICMP type 0 from Brno workstation, completing the round trip.

## Screenshot index

| Figure | Evidence |
| --- | --- |
| 01 | [Houston router interfaces and routing baseline](screenshots/01-houston-router-interfaces-and-routing-baseline.png) |
| 02 | [Brno router interfaces and routing baseline](screenshots/02-brno-router-interfaces-and-routing-baseline.png) |
| 03 | [Brno security package disabled](screenshots/03-brno-security-package-disabled.png) |
| 04 | [Houston crypto commands before security package](screenshots/04-houston-crypto-commands-before-security-package.png) |
| 05 | [Houston security package disabled](screenshots/05-houston-security-package-disabled.png) |
| 06 | [Brno vpn commands still unavailable after reload](screenshots/06-brno-vpn-commands-still-unavailable-after-reload.png) |
| 07 | [Packet tracer version 9 0 0 0810](screenshots/07-packet-tracer-version-9-0-0-0810.png) |
| 08 | [Fresh 2911 security package license prompt](screenshots/08-fresh-2911-security-package-license-prompt.png) |
| 09 | [Fresh 2911 vpn commands available after activation](screenshots/09-fresh-2911-vpn-commands-available-after-activation.png) |
| 10 | [Houston dedicated vpn router crypto support](screenshots/10-houston-dedicated-vpn-router-crypto-support.png) |
| 11 | [Brno local transit ping after port correction](screenshots/11-brno-local-transit-ping-after-port-correction.png) |
| 12 | [Houston local transit ping success](screenshots/12-houston-local-transit-ping-success.png) |
| 13 | [Brno provider gateway ping success](screenshots/13-brno-provider-gateway-ping-success.png) |
| 14 | [Houston provider gateway ping success](screenshots/14-houston-provider-gateway-ping-success.png) |
| 15 | [Provider wan topology before vpn](screenshots/15-provider-wan-topology-before-vpn.png) |
| 16 | [Brno to houston wan endpoint ping](screenshots/16-brno-to-houston-wan-endpoint-ping.png) |
| 17 | [Houston to brno wan endpoint ping](screenshots/17-houston-to-brno-wan-endpoint-ping.png) |
| 18 | [Simulator supported diffie hellman groups](screenshots/18-simulator-supported-diffie-hellman-groups.png) |
| 19 | [Brno ike phase1 policy](screenshots/19-brno-ike-phase1-policy.png) |
| 20 | [Houston ike phase1 policy](screenshots/20-houston-ike-phase1-policy.png) |
| 21 | [Houston crypto map attached to wan](screenshots/21-houston-crypto-map-attached-to-wan.png) |
| 22 | [Brno crypto map attached to wan](screenshots/22-brno-crypto-map-attached-to-wan.png) |
| 23 | [Brno inventory initial vpn pings time out](screenshots/23-brno-inventory-initial-vpn-pings-time-out.png) |
| 24 | [Brno empty vpn sa missing wan peer route](screenshots/24-brno-empty-vpn-sa-missing-wan-peer-route.png) |
| 25 | [Houston empty vpn sa missing wan peer route](screenshots/25-houston-empty-vpn-sa-missing-wan-peer-route.png) |
| 26 | [Brno wan peer reachable after route restoration](screenshots/26-brno-wan-peer-reachable-after-route-restoration.png) |
| 27 | [Wan peer ping from houston office router](screenshots/27-wan-peer-ping-from-houston-office-router.png) |
| 28 | [Brno inventory pings still time out](screenshots/28-brno-inventory-pings-still-time-out.png) |
| 29 | [Houston vpn routes present ike table empty](screenshots/29-houston-vpn-routes-present-ike-table-empty.png) |
| 30 | [Brno workstation missing default gateway](screenshots/30-brno-workstation-missing-default-gateway.png) |
| 31 | [Brno running config missing ike policy and key](screenshots/31-brno-running-config-missing-ike-policy-and-key.png) |
| 32 | [Houston ipsec transform and map config excerpt](screenshots/32-houston-ipsec-transform-and-map-config-excerpt.png) |
| 33 | [Brno inventory ping success after ike restoration](screenshots/33-brno-inventory-ping-success-after-ike-restoration.png) |
| 34 | [Brno ipsec encrypt decrypt counters first success](screenshots/34-brno-ipsec-encrypt-decrypt-counters-first-success.png) |
| 35 | [Brno active ike esp and increasing ipsec counters](screenshots/35-brno-active-ike-esp-and-increasing-ipsec-counters.png) |
| 36 | [Houston active ike esp and matching ipsec counters](screenshots/36-houston-active-ike-esp-and-matching-ipsec-counters.png) |
| 37 | [Brno inventory dns resolution over vpn](screenshots/37-brno-inventory-dns-resolution-over-vpn.png) |
| 38 | [Brno inventory http by hostname over vpn](screenshots/38-brno-inventory-http-by-hostname-over-vpn.png) |
| 39 | [Brno camera and iot server outside routed vpn scope](screenshots/39-brno-camera-and-iot-server-outside-routed-vpn-scope.png) |
| 40 | [Guest isolation preserved after vpn](screenshots/40-guest-isolation-preserved-after-vpn.png) |
| 41 | [Final site to site vpn topology](screenshots/41-final-site-to-site-vpn-topology.png) |
| 42 | [Simulation brno inbound esp encrypted packet](screenshots/42-simulation-brno-inbound-esp-encrypted-packet.png) |
| 43 | [Simulation brno vpn inbound osi view](screenshots/43-simulation-brno-vpn-inbound-osi-view.png) |
| 44 | [Simulation brno esp drop no matching spi](screenshots/44-simulation-brno-esp-drop-no-matching-spi.png) |
| 45 | [Realtime brno to houston ping after spi drop](screenshots/45-realtime-brno-to-houston-ping-after-spi-drop.png) |
| 46 | [Realtime houston to brno ping success](screenshots/46-realtime-houston-to-brno-ping-success.png) |
| 47 | [Simulation houston to brno request and return path](screenshots/47-simulation-houston-to-brno-request-and-return-path.png) |
| 48 | [Simulation brno pc receives echo and generates reply](screenshots/48-simulation-brno-pc-receives-echo-and-generates-reply.png) |
| 49 | [Simulation houston server receives brno echo reply](screenshots/49-simulation-houston-server-receives-brno-echo-reply.png) |
