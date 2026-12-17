# Secure Enterprise Network with FortiGate: Site-to-Site VPN, HA, DMZ and Remote Access

A lab project that connects a head office (HQ) and a branch office over an IPsec site-to-site VPN. It adds a high-availability FortiGate pair at the branch, a DMZ web server published to the internet, and client-based remote access VPN for employees working from outside the lab.

**Status:** completed and tested in an EVE-NG lab.

## Table of contents

1. [Objectives](#objectives)
2. [Features](#features)
3. [Topology](#topology)
4. [IP addressing plan](#ip-addressing-plan)
5. [Lab environment](#lab-environment)
6. [Implementation steps](#implementation-steps)
7. [Key configuration](#key-configuration)
8. [Testing and verification](#testing-and-verification)
9. [Troubleshooting](#troubleshooting)
10. [Challenges and lessons learned](#challenges-and-lessons-learned)
11. [Repository structure](#repository-structure)
12. [Security notes](#security-notes)

## Objectives

- Securely connect two sites over an untrusted network using IPsec.
- Keep the branch online if one firewall fails.
- Publish a server to the internet without exposing the internal LAN.
- Let remote employees reach HQ resources securely.

## Features

| Feature | Description |
|---|---|
| Site-to-site IPsec VPN | Tunnel `HQ_TO_BR` between HQ_FG and the branch cluster, created with the VPN wizard |
| High availability | FortiGate FGCP active-passive pair at the branch, with two heartbeat links and session pickup |
| DMZ | Isolated segment for a public web server, published with a virtual IP and a WAN to DMZ policy |
| Remote access VPN | Client-based IPsec VPN (`REMOTE_ACCESS`) with FortiClient, XAuth and a local user group |
| Internet access | ISP router with NAT, connected to a cloud network (Cloud1) |
| Security policies | Separate policies for WAN to DMZ, site-to-site traffic and remote access to the LAN |

## Topology

```mermaid
flowchart TB
    OUT["Outside_PC<br/>194.168.10.10"] --- ISP["ISP router (vIOS4)<br/>Gi0/0 194.168.10.1<br/>Gi0/1 200.1.1.1<br/>Gi0/2 200.2.2.1<br/>Gi0/3 DHCP (Cloud1)"]
    CLOUD["Cloud1 (internet / home network)"] --- ISP
    LAPTOP["Remote user laptop<br/>FortiClient"] --- CLOUD
    ISP --- HQ["HQ_FG<br/>port3 200.1.1.110"]
    ISP --- WSW["WAN_SW"]
    HQ --- SW["Switch"]
    SW --- PC1["HQ_PC1<br/>192.168.1.10"]
    SW --- PC2["HQ_PC2<br/>192.168.1.11"]
    HQ --- DMZ["DMZ_SERVER<br/>192.169.1.1"]
    WSW --- BR1["BR_FG_1 (primary)<br/>port3 200.2.2.111"]
    WSW --- BR2["BR_FG_2 (secondary)"]
    BR1 ---|"HA heartbeat port4, port5"| BR2
    BR1 --- LSW["LAN_SW"]
    BR2 --- LSW
    LSW --- BRPC["BR_PC<br/>193.168.1.10"]
    HQ -. "IPsec VPN" .- BR1
```

> Add a screenshot of your EVE-NG topology here, for example `docs/images/topology.png`.

## IP addressing plan

| Device | Interface | Address | Connects to |
|---|---|---|---|
| HQ_FG | port1 | DHCP (management) | HQ_NET |
| HQ_FG | port2 | 192.168.1.110/24 | HQ LAN switch |
| HQ_FG | port3 | 200.1.1.110/24 | ISP router Gi0/1 |
| HQ_FG | port4 | 192.169.1.110/24 | DMZ server |
| BR_FG_1 and BR_FG_2 | port1 | DHCP (management, per unit) | BR_NET |
| BR_FG_1 and BR_FG_2 | port2 | 193.168.1.111/24 | LAN_SW |
| BR_FG_1 and BR_FG_2 | port3 | 200.2.2.111/24 | WAN_SW |
| BR_FG_1 and BR_FG_2 | port4, port5 | Heartbeat | Each other |
| ISP router (vIOS4) | Gi0/0 | 194.168.10.1/24 | Outside_PC |
| ISP router (vIOS4) | Gi0/1 | 200.1.1.1/24 | HQ_FG port3 |
| ISP router (vIOS4) | Gi0/2 | 200.2.2.1/24 | WAN_SW |
| ISP router (vIOS4) | Gi0/3 | DHCP (192.168.216.140 in this lab) | Cloud1 |
| DMZ_SERVER | Gi0/0 | 192.169.1.1/24 | HQ_FG port4 |
| HQ_PC1 / HQ_PC2 | eth0 / e0 | 192.168.1.10 / 192.168.1.11 | HQ switch |
| BR_PC | eth0 | 193.168.1.10/24 | LAN_SW |
| Outside_PC | e0 | 194.168.10.10/24 | ISP router Gi0/0 |
| Remote access pool | Virtual `REMOTE_ACCESS` tunnel (no physical port) | 192.168.10.1 to 192.168.10.11 | VPN clients |

Default gateways: HQ PCs use `192.168.1.110`, the DMZ server uses `192.169.1.110`, BR_PC uses `193.168.1.111` and Outside_PC uses `194.168.10.1`. HQ_FG and the branch cluster use `200.1.1.1` and `200.2.2.1` as their default routes.

The branch cluster shares one set of addresses (193.168.1.111 and 200.2.2.111), so they stay the same after a failover.

## Lab environment

| Component | Details |
|---|---|
| Emulator | EVE-NG |
| Firewalls | FortiGate VM (evaluation license, which allows only DES encryption) |
| ISP router | Cisco vIOS |
| Switches | Cisco vIOS L2 (default VLAN) |
| Clients | Windows and Linux PCs, FortiClient VPN on a laptop for remote access |

## Implementation steps

1. Build the topology and set all interface addresses.
2. Configure the ISP router and confirm each FortiGate can ping it.
3. Form the branch HA cluster before configuring anything else on it.
4. Create the site-to-site IPsec VPN on both sides with the VPN wizard, using the same pre-shared key.
5. Create the DMZ virtual IP and the WAN to DMZ policy on HQ_FG.
6. Create the remote access VPN with a user group, an address pool and a policy to the LAN.
7. Connect the ISP router to Cloud1 and configure NAT for internet access.
8. Forward the IKE ports on the ISP router so FortiClient can connect from outside the lab.
9. Run the tests below and save the evidence.

## Key configuration

Pre-shared keys and passwords are never shown here. Do not commit real ones to GitHub.

### Site-to-site VPN (HQ_FG)

Created with the VPN wizard. The resulting tunnel `HQ_TO_BR`:

```
config vpn ipsec phase1-interface
 edit "HQ_TO_BR"
  set interface "port3"
  set peertype any
  set net-device disable
  set proposal des-md5 des-sha1
  set remote-gw 200.2.2.111
  set psksecret <site-key>
 next
end
config vpn ipsec phase2-interface
 edit "HQ_TO_BR"
  set phase1name "HQ_TO_BR"
  set proposal des-md5 des-sha1
  set src-name "HQ_TO_BR_local"
  set dst-name "HQ_TO_BR_remote"
 next
end
```

`HQ_TO_BR_local` is 192.168.1.0/24 and `HQ_TO_BR_remote` is 193.168.1.0/24. The wizard also created two policies, `vpn_HQ_TO_BR_local` (port2 to the tunnel) and `vpn_HQ_TO_BR_remote` (tunnel to port2). The branch mirrors this configuration with `remote-gw 200.1.1.110` and the subnets swapped. Only the LAN subnets are in the tunnel, so the DMZ is not reachable through the VPN.

### Branch HA (primary)

```
config system ha
 set group-name BR1-HA
 set mode a-p
 set password <ha-password>
 set hbdev port4 50 port5 50
 set session-pickup enable
 set override enable
 set priority 200
 set monitor port2 port3
end
```

The secondary uses the same settings with a lower priority (100). Port1 on each unit is reserved for separate management.

### DMZ publishing (HQ_FG)

The `WAN_TO_DMZ` policy (policy 4) allows HTTP from port3 to port4 and uses a virtual IP on HQ_FG's WAN address (200.1.1.110) that maps to the DMZ server (192.169.1.1). There is no policy from the DMZ to the LAN, so the server cannot start connections into the internal network.

### Remote access VPN (HQ_FG)

Created with the IPsec wizard as a client-based FortiClient tunnel named `REMOTE_ACCESS`:

```
config vpn ipsec phase1-interface
 edit "REMOTE_ACCESS"
  set type dynamic
  set interface "port3"
  set mode aggressive
  set peertype any
  set net-device disable
  set mode-cfg enable
  set ipv4-dns-server1 8.8.8.8
  set proposal des-sha1
  set dhgrp 14
  set xauthtype auto
  set authusrgrp "FG_GRP_1"
  set ipv4-start-ip 192.168.10.1
  set ipv4-end-ip 192.168.10.11
  set ipv4-split-include "LAN"
  set psksecret <remote-key>
 next
end
config vpn ipsec phase2-interface
 edit "REMOTE_ACCESS"
  set phase1name "REMOTE_ACCESS"
  set proposal des-sha1
  set dhgrp 14
  set keepalive enable
 next
end
```

- Incoming interface: port3. Local interface: port2.
- Users authenticate with XAuth against the local group `FG_GRP_1`.
- The split tunnel pushes only the `LAN` object (192.168.1.0/24) to clients.
- Policy `VPN_REMOTE_LAN` allows `REMOTE_ACCESS` to port2.

The address pool does not belong to any physical port. HQ_FG assigns these addresses to clients when they connect, and the traffic arrives on the virtual `REMOTE_ACCESS` tunnel interface. The pool must not overlap with any subnet already used in the lab.

### Reaching HQ_FG from outside the lab

The remote user's laptop is not part of the EVE-NG network. It reaches the lab through the ISP router's Gi0/3 (connected to Cloud1), which forwards the IKE ports to HQ_FG:

```
ip nat inside source static udp 200.1.1.110 500 192.168.216.140 500
ip nat inside source static udp 200.1.1.110 4500 192.168.216.140 4500
```

FortiClient connects to the Gi0/3 address (192.168.216.140 in this lab). Because the connection passes through NAT, NAT traversal must be on, so the encrypted traffic travels over UDP 4500:

```
config vpn ipsec phase1-interface
 edit "REMOTE_ACCESS"
  set nattraversal forced
 next
end
```

### FortiClient settings

| Setting | Value |
|---|---|
| VPN type | IPsec VPN |
| Remote gateway | ISP Gi0/3 address (from outside the lab) or 200.1.1.110 (from Outside_PC) |
| Authentication | Pre-shared key, with XAuth username and password |
| IKE version and mode | IKEv1, aggressive |
| Phase 1 and phase 2 | DES with SHA1, DH group 14 |
| NAT traversal | Enabled |

### Internet access

The ISP router's Gi0/3 gets an address by DHCP from Cloud1, and a NAT overload rule translates the lab networks (194.168.10.0/24, 200.1.1.0/24 and 200.2.2.0/24) to that address.

## Testing and verification

| Test | Action | Expected result |
|---|---|---|
| Site-to-site | Ping 193.168.1.10 from HQ_PC1 | Replies received |
| Encryption | Capture on the link between the sites | ESP packets only, no readable LAN traffic |
| DMZ publishing | Open `http://200.1.1.110` from Outside_PC | DMZ server responds |
| DMZ isolation | Ping 192.168.1.10 from the DMZ server | Fails |
| Remote access | Connect FortiClient from the laptop, check the assigned address (192.168.10.x), then ping 192.168.1.10 | Replies received |
| HA failover | Run a continuous ping, then power off BR_FG_1 | Brief loss, then replies resume through BR_FG_2 |
| Internet access | Ping 8.8.8.8 from the ISP router | Replies received |

> Add screenshots for each test in `docs/images/`.

## Troubleshooting

Useful commands:

```
get vpn ipsec tunnel summary
diagnose vpn ike gateway list
diagnose vpn tunnel list
get system ha status
diagnose sniffer packet port3 'udp port 500 or udp port 4500' 4
diagnose debug application ike -1
diagnose debug flow
```

| Problem | What to check |
|---|---|
| Tunnel will not come up | Pre-shared key, proposals, IKE version, WAN reachability |
| Tunnel up but no traffic | Static routes, both firewall policies, PC gateways, PC firewall |
| HA cluster will not form | Same model, firmware and license, heartbeat cables |
| DMZ page not reachable | Virtual IP, policy service, server gateway and web service |
| FortiClient times out | Gateway address, VPN type, matching DES and IKEv1 settings, packets arriving on port3 |
| Connected but no ping | Route to the LAN on the client, NAT traversal, policy and PC firewall |

## Challenges and lessons learned

- **Evaluation license:** the FortiGate VM accepted only DES encryption, so both VPNs use DES with SHA1 or MD5. This is weak. A production deployment should use AES-256 with SHA-256 or stronger, and IKEv2.
- **Duplicate addresses:** the first addressing plan gave two devices the same address on several links. Giving each device its own address on every shared subnet fixed it.
- **Remote client outside the lab:** FortiClient on a laptop could not reach the lab address 200.1.1.110. Bridging Cloud1 to the laptop's network and forwarding UDP 500 and 4500 on the ISP router fixed the connection.
- **NAT traversal:** the VPN connected but traffic did not pass until NAT traversal was forced so the encrypted data used UDP 4500.
- **Protocol match:** the wizard created an IKEv1 aggressive-mode tunnel with XAuth, so the FortiClient profile had to use the same version, mode and proposals.
- **Improvements for production:** certificates instead of pre-shared keys, IKEv2, a dynamic routing protocol over the tunnel, central logging with FortiAnalyzer and private (RFC 1918) addressing.

## Repository structure

```
.
├── README.md
├── configs/
│   ├── hq-fg.conf
│   ├── br-fg-1.conf
│   ├── br-fg-2.conf
│   ├── dmz-server.txt
│   └── isp-router.txt
└── docs/
    └── images/
        ├── topology.png
        └── test-results/
```

Before uploading configuration backups, remove all pre-shared keys, passwords, certificates and license information.

## Security notes

- This is a lab design. The 192.169.x, 193.168.x, 194.168.x and 200.x ranges are public address space, so keep the lab isolated from real networks.
- DES and SHA1 are obsolete. Do not use them outside a lab.
- Use strong, unique keys and passwords in real deployments.
- Restrict administrative access to a management network.
- Keep FortiOS up to date.


Add a license of your choice, for example MIT, as a `LICENSE` file.
