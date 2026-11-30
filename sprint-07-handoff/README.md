# Sprint 07 · Final verification and handoff

The final checkpoint was saved, closed and reopened, then tested for intersite access, office services and security restrictions. A controlled Brno provider-link outage was introduced and recovered. Open [cedarline-final.pkt](cedarline-final.pkt) and use the [handoff guide](HANDOFF.md) for addressing, ports, operating checks, recovery and limitations.

## Acceptance results

| Check | Observed result | Figures |
| --- | --- | --- |
| Reopened checkpoint reaches inventory | Initial timeouts, then repeat ping zero loss | 01 |
| VPN state after reopening | Both peers QM_IDLE / ACTIVE, active ESP and matching SPIs/counters | 02–03 |
| Brno DNS and HTTP | Name resolves and default server webpage loads | 04–05 |
| Guest access | DNS and gateway permitted; internal server ping and HTTP blocked | 06–08 |
| Camera management | Security controls camera; Operations portal request times out | 09–10 |
| Router SSH | Authorized login/logout works; Operations source confirmed and refused | 11–13 |
| Office phones | Reception 7001 calls Operations 7002, Connected displayed | 14 |
| Printer | Operations ping zero loss | 15 |
| Controlled WAN outage | Local gateway still reachable, remote inventory fails | 16–17 |
| WAN recovery | Interface up/up and inventory ping zero loss | 18–19 |
| Encryption after recovery | Active ESP; encrypt 22→26, decrypt 17→21; IKE table remained empty | 20–22 |
| Sticky MAC persists | Fa0/10 secure-up, original MAC, zero violations | 23 |
| Unused switch ports | 81 disabled in VLAN 999; active connections retained | 24–27 |
| Finance and Brno Wi-Fi | Wireless address settings and local gateway pings pass | 28–29 |
| Final topology | Restored links and services captured in Realtime mode | 30 |

## Recovery findings

The deliberate fault was shutdown of R-BRNO-VPN-01 Gi0/1, the provider interface. The user was instructed not to save the shutdown state. During the fault, 10.20.20.1 (Brno local gateway) replied, while 10.10.60.10 (Houston inventory server) was unreachable, with responses from 10.255.20.2 (Brno VPN transit interface). A shutdown-state interface capture was not supplied; fault effects and the restored interface were captured.

After no shutdown, the interface returned up/up and inventory ping recovered. The IKE table remained empty during follow-up, while inbound/outbound ESP SAs were ACTIVE and a fresh four-packet test increased encrypted and decrypted counters by four. This verifies recovery of protected data traffic using the active IPsec SAs. It does not verify new IKE negotiation or rekey after this outage. Both peers had active IKE state in the earlier post-reopen check. One historical Brno send error was visible; the fresh data counters increased without an additional send error in the paired captures.

Closing/reopening a saved Packet Tracer project was tested. This is not a cold power-cycle test of every device. Startup configuration saving was performed through the user-guided workflow; individual startup configurations were not exported or independently compared.

## Scope and remaining limitations

Acceptance is for the demonstrated local educational lab. Printer acceptance means IP reachability, not a print job. Camera imagery is simulated. The inventory app is the default Packet Tracer HTTP page. Security controls are stateless ACLs, source restrictions and a single demonstrated sticky-MAC port; this is not a complete production security deployment. Legacy IKEv1/SHA-1/DH5, unimplemented remote-access VPN, incomplete management hardening on additional routers, same-VLAN bypass of routed ACLs, and the recovery IKE observation are recorded in the handoff guide.

The lab ran locally with synthetic data at $0. All figures are actual user-supplied captures, including intermediate failures. No untested requirement is treated as passed.

## Evidence walkthrough

### 01. Brno inventory connectivity recovers after reopen

<img src="screenshots/01-brno-inventory-connectivity-recovers-after-reopen.png" alt="Brno inventory connectivity recovers after reopen" width="100%">

Initial failures and partial replies precede a zero-loss repeat after reopening.

### 02. Brno active ike and esp after reopen

<img src="screenshots/02-brno-active-ike-and-esp-after-reopen.png" alt="Brno active ike and esp after reopen" width="100%">

Brno active IKE and ESP; encrypted 7, decrypted 5, one send error.

### 03. Houston active ike esp matching counters after reopen

<img src="screenshots/03-houston-active-ike-esp-matching-counters-after-reopen.png" alt="Houston active ike esp matching counters after reopen" width="100%">

Houston active IKE/ESP; encrypted 5 and decrypted 7 match Brno in reverse.

### 04. Brno inventory dns after reopen

<img src="screenshots/04-brno-inventory-dns-after-reopen.png" alt="Brno inventory dns after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 05. Brno inventory http after reopen

<img src="screenshots/05-brno-inventory-http-after-reopen.png" alt="Brno inventory http after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 06. Guest dns permitted inventory ping blocked after reopen

<img src="screenshots/06-guest-dns-permitted-inventory-ping-blocked-after-reopen.png" alt="Guest dns permitted inventory ping blocked after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 07. Guest gateway reachable after reopen

<img src="screenshots/07-guest-gateway-reachable-after-reopen.png" alt="Guest gateway reachable after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 08. Guest inventory http blocked after reopen

<img src="screenshots/08-guest-inventory-http-blocked-after-reopen.png" alt="Guest inventory http blocked after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 09. Security camera management works after reopen

<img src="screenshots/09-security-camera-management-works-after-reopen.png" alt="Security camera management works after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 10. Operations iot portal blocked after reopen

<img src="screenshots/10-operations-iot-portal-blocked-after-reopen.png" alt="Operations iot portal blocked after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 11. Authorized ssh login after reopen

<img src="screenshots/11-authorized-ssh-login-after-reopen.png" alt="Authorized ssh login after reopen" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 12. Authorized ssh session exit after reopen

<img src="screenshots/12-authorized-ssh-session-exit-after-reopen.png" alt="Authorized ssh session exit after reopen" width="100%">

This is normal logout after an authorized session, not a denied login.

### 13. Operations address confirmed ssh refused after reopen

<img src="screenshots/13-operations-address-confirmed-ssh-refused-after-reopen.png" alt="Operations address confirmed ssh refused after reopen" width="100%">

Operations source address is shown and SSH is refused before authentication.

### 14. Phone call connected final acceptance

<img src="screenshots/14-phone-call-connected-final-acceptance.png" alt="Phone call connected final acceptance" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 15. Operations printer ping final acceptance

<img src="screenshots/15-operations-printer-ping-final-acceptance.png" alt="Operations printer ping final acceptance" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 16. Brno vpn interface baseline before controlled outage

<img src="screenshots/16-brno-vpn-interface-baseline-before-controlled-outage.png" alt="Brno vpn interface baseline before controlled outage" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 17. Controlled wan outage local gateway up inventory unreachable

<img src="screenshots/17-controlled-wan-outage-local-gateway-up-inventory-unreachable.png" alt="Controlled wan outage local gateway up inventory unreachable" width="100%">

Local gateway remains reachable during the controlled provider-link outage; inventory access fails.

### 18. Brno provider interface restored up up

<img src="screenshots/18-brno-provider-interface-restored-up-up.png" alt="Brno provider interface restored up up" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 19. Inventory ping restored after controlled outage

<img src="screenshots/19-inventory-ping-restored-after-controlled-outage.png" alt="Inventory ping restored after controlled outage" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 20. Ike table empty at first recovery check

<img src="screenshots/20-ike-table-empty-at-first-recovery-check.png" alt="Ike table empty at first recovery check" width="100%">

Initial recovery check has an empty IKE table despite restored ping.

### 21. Recovery active esp counters before retest empty ike

<img src="screenshots/21-recovery-active-esp-counters-before-retest-empty-ike.png" alt="Recovery active esp counters before retest empty ike" width="100%">

Before retest: IKE empty; active ESP, encrypted 22, decrypted 17.

### 22. Recovery active esp counters increase after retest

<img src="screenshots/22-recovery-active-esp-counters-increase-after-retest.png" alt="Recovery active esp counters increase after retest" width="100%">

After four-packet retest: ESP active, encrypted 26, decrypted 21. New IKE negotiation is not demonstrated.

### 23. Security sticky mac protection persists final check

<img src="screenshots/23-security-sticky-mac-protection-persists-final-check.png" alt="Security sticky mac protection persists final check" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

### 24. Main switch final port status 16 unused disabled

<img src="screenshots/24-main-switch-final-port-status-16-unused-disabled.png" alt="Main switch final port status 16 unused disabled" width="100%">

16 unused ports disabled; Fa0/11 connected in VLAN 40 for IoT server.

### 25. Second switch final port status 22 unused disabled

<img src="screenshots/25-second-switch-final-port-status-22-unused-disabled.png" alt="Second switch final port status 22 unused disabled" width="100%">

22 unused ports disabled; two access ports and two trunks connected.

### 26. Poe switch final port status 21 unused disabled

<img src="screenshots/26-poe-switch-final-port-status-21-unused-disabled.png" alt="Poe switch final port status 21 unused disabled" width="100%">

21 unused ports disabled; phones, camera, call router and uplink connected.

### 27. Brno switch final port status 22 unused disabled

<img src="screenshots/27-brno-switch-final-port-status-22-unused-disabled.png" alt="Brno switch final port status 22 unused disabled" width="100%">

22 unused ports disabled; three access ports and router uplink connected.

### 28. Finance wireless address and gateway final check

<img src="screenshots/28-finance-wireless-address-and-gateway-final-check.png" alt="Finance wireless address and gateway final check" width="100%">

Finance wireless address 10.10.10.22 (Finance laptop), valid gateway, zero-loss ping.

### 29. Brno wireless address and gateway final check

<img src="screenshots/29-brno-wireless-address-and-gateway-final-check.png" alt="Brno wireless address and gateway final check" width="100%">

Brno wireless address 10.20.20.21 (Brno laptop), valid gateway, zero-loss ping.

### 30. Final accepted two site topology

<img src="screenshots/30-final-accepted-two-site-topology.png" alt="Final accepted two site topology" width="100%">

Final-checkpoint configuration or test evidence supplied during acceptance.

## Screenshot index

| Figure | Evidence |
| --- | --- |
| 01 | [Brno inventory connectivity recovers after reopen](screenshots/01-brno-inventory-connectivity-recovers-after-reopen.png) |
| 02 | [Brno active ike and esp after reopen](screenshots/02-brno-active-ike-and-esp-after-reopen.png) |
| 03 | [Houston active ike esp matching counters after reopen](screenshots/03-houston-active-ike-esp-matching-counters-after-reopen.png) |
| 04 | [Brno inventory dns after reopen](screenshots/04-brno-inventory-dns-after-reopen.png) |
| 05 | [Brno inventory http after reopen](screenshots/05-brno-inventory-http-after-reopen.png) |
| 06 | [Guest dns permitted inventory ping blocked after reopen](screenshots/06-guest-dns-permitted-inventory-ping-blocked-after-reopen.png) |
| 07 | [Guest gateway reachable after reopen](screenshots/07-guest-gateway-reachable-after-reopen.png) |
| 08 | [Guest inventory http blocked after reopen](screenshots/08-guest-inventory-http-blocked-after-reopen.png) |
| 09 | [Security camera management works after reopen](screenshots/09-security-camera-management-works-after-reopen.png) |
| 10 | [Operations iot portal blocked after reopen](screenshots/10-operations-iot-portal-blocked-after-reopen.png) |
| 11 | [Authorized ssh login after reopen](screenshots/11-authorized-ssh-login-after-reopen.png) |
| 12 | [Authorized ssh session exit after reopen](screenshots/12-authorized-ssh-session-exit-after-reopen.png) |
| 13 | [Operations address confirmed ssh refused after reopen](screenshots/13-operations-address-confirmed-ssh-refused-after-reopen.png) |
| 14 | [Phone call connected final acceptance](screenshots/14-phone-call-connected-final-acceptance.png) |
| 15 | [Operations printer ping final acceptance](screenshots/15-operations-printer-ping-final-acceptance.png) |
| 16 | [Brno vpn interface baseline before controlled outage](screenshots/16-brno-vpn-interface-baseline-before-controlled-outage.png) |
| 17 | [Controlled wan outage local gateway up inventory unreachable](screenshots/17-controlled-wan-outage-local-gateway-up-inventory-unreachable.png) |
| 18 | [Brno provider interface restored up up](screenshots/18-brno-provider-interface-restored-up-up.png) |
| 19 | [Inventory ping restored after controlled outage](screenshots/19-inventory-ping-restored-after-controlled-outage.png) |
| 20 | [Ike table empty at first recovery check](screenshots/20-ike-table-empty-at-first-recovery-check.png) |
| 21 | [Recovery active esp counters before retest empty ike](screenshots/21-recovery-active-esp-counters-before-retest-empty-ike.png) |
| 22 | [Recovery active esp counters increase after retest](screenshots/22-recovery-active-esp-counters-increase-after-retest.png) |
| 23 | [Security sticky mac protection persists final check](screenshots/23-security-sticky-mac-protection-persists-final-check.png) |
| 24 | [Main switch final port status 16 unused disabled](screenshots/24-main-switch-final-port-status-16-unused-disabled.png) |
| 25 | [Second switch final port status 22 unused disabled](screenshots/25-second-switch-final-port-status-22-unused-disabled.png) |
| 26 | [Poe switch final port status 21 unused disabled](screenshots/26-poe-switch-final-port-status-21-unused-disabled.png) |
| 27 | [Brno switch final port status 22 unused disabled](screenshots/27-brno-switch-final-port-status-22-unused-disabled.png) |
| 28 | [Finance wireless address and gateway final check](screenshots/28-finance-wireless-address-and-gateway-final-check.png) |
| 29 | [Brno wireless address and gateway final check](screenshots/29-brno-wireless-address-and-gateway-final-check.png) |
| 30 | [Final accepted two site topology](screenshots/30-final-accepted-two-site-topology.png) |
