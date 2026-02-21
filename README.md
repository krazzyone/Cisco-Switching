CDP, LLDP, and DTP are Layer 2 protocols used on Cisco switches for neighbor discovery and port negotiation.

## Cisco Discovery Protocol (CDP)
CDP is a Cisco-proprietary protocol that enables switches and routers to advertise their identity, capabilities, and neighbors every 60 seconds by default. It shares details like device ID, IP address, platform, and port info across enabled interfaces. CDP aids in network mapping and troubleshooting but should be disabled on edge ports for security. [youtube](https://www.youtube.com/watch?v=XiCajgwepr8)

## Link Layer Discovery Protocol (LLDP)
LLDP is a vendor-neutral IEEE 802.1AB standard, similar to CDP but interoperable across brands like Cisco, Juniper, and HP. It sends advertisements every 30 seconds with TLV elements for system name, management IP, and port details. Cisco switches support LLDP alongside CDP for mixed environments. [cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/cdp-lldp-mac-udld/cdp-lldp-mac-udld-configuration-guide/configure-lldp.html)

## Dynamic Trunking Protocol (DTP)
DTP is Cisco-proprietary and negotiates trunking (802.1Q or ISL) versus access mode on switch ports automatically. Modes include dynamic auto (forms trunk if prompted), dynamic desirable (actively seeks trunk), trunk (always trunk), and access/nonegotiate (no negotiation). It's enabled by default but poses security risks, so disable it on access ports. [linkedin](https://www.linkedin.com/posts/saleemdev_networking-cisco-ccna-activity-7406368237078343680-iinF)

## Comparison Table
| Protocol | Purpose                  | Vendor     | Default Interval | Key Risk/Note          |
|----------|--------------------------|------------|------------------|------------------------|
| CDP     | Neighbor discovery      | Cisco-only| 60 seconds      | Enable only internally [youtube](https://www.youtube.com/watch?v=XiCajgwepr8) |
| LLDP    | Neighbor discovery      | Multi-vendor | 30 seconds   | Supports LLDP-MED for VoIP [youtube](https://www.youtube.com/watch?v=XiCajgwepr8) |
| DTP     | Trunk/access negotiation| Cisco-only| Continuous      | VLAN hopping attacks [networklessons](https://networklessons.com/switching/cisco-dtp-dynamic-trunking-protocol-negotiation) |


**Dynamic Auto and Desirable are two key DTP modes on Cisco switches for negotiating trunk or access links.** [omnisecu](https://www.omnisecu.com/cisco-certified-network-associate-ccna/difference-between-dtp-dynamic-desirable-and-dynamic-auto-modes.php)

## Dynamic Auto Mode
This mode makes a switch port passive—it listens for DTP frames from the neighbor but does not send its own to initiate trunking. The port stays in access mode unless the other side is set to trunk or dynamic desirable, in which case it forms a trunk. If both ports are dynamic auto, no trunk forms since neither actively negotiates. Newer Cisco switches default to this for safety. [youtube](https://www.youtube.com/watch?v=03ldVOx4K3s)

## Dynamic Desirable Mode
Ports in this mode actively send DTP frames to negotiate and form a trunk link. They succeed with neighbors in trunk, dynamic auto, or dynamic desirable modes, converting the link to trunk. Older Cisco switches (like Catalyst 2950/3550) defaulted to desirable, which could auto-trunk unintended connections. It overrides passive modes like auto. [study-ccna](https://study-ccna.com/dynamic-trunking-protocol-dtp-cisco/)

## Key Differences Table
| Aspect              | Dynamic Auto                  | Dynamic Desirable             |
|---------------------|-------------------------------|-------------------------------|
| Behavior            | Listens only, passive        | Sends DTP, actively initiates [youtube](https://www.youtube.com/watch?v=a703v4g-w50) |
| Trunk Forms With    | Trunk, Desirable             | Trunk, Auto, Desirable [community.cisco](https://community.cisco.com/t5/switching/dynamic-trunking-protocol-modes-please-answer/td-p/1940927) |
| Default On          | Newer switches               | Older switches [youtube](https://www.youtube.com/watch?v=03ldVOx4K3s) |
| Risk                | Lower (no auto-initiation)   | Higher (unwanted trunks) [networklessons](https://networklessons.com/switching/cisco-dtp-dynamic-trunking-protocol-negotiation) |


Cisco switch ports have an administrative mode, set by your configuration, and an operational mode, which reflects the actual runtime behavior after negotiation.

## Administrative Mode
This is the configured setting on the port using commands like `switchport mode access`, `switchport mode trunk`, `switchport mode dynamic auto`, or `switchport mode dynamic desirable`. It dictates the port's negotiation intent via DTP (enabled by default). For example, "dynamic auto" means the port passively waits for trunking cues. [community.cisco](https://community.cisco.com/t5/routing/difference-between-administrative-mode-operational-mode-in/m-p/1662249)

## Operational Mode
This shows the real port state after interacting with the neighboring device, visible in `show interfaces switchport`. It can differ from administrative mode due to DTP negotiation—for instance, a "dynamic desirable" admin mode might result in "trunk" operational if the neighbor agrees, or "access" if not. [notes.networklessons](https://notes.networklessons.com/ethernet-administrative-operational-mode)

## Mode Interaction Table
| Admin Mode         | Neighbor Admin Mode | Operational Mode (Both Sides) |
|--------------------|---------------------|-------------------------------|
| Dynamic Auto      | Dynamic Auto       | Access                       |
| Dynamic Auto      | Dynamic Desirable  | Trunk                        |
| Dynamic Desirable | Dynamic Desirable  | Trunk                        |
| Trunk             | Access             | Access (mismatch fails trunk) [community.cisco](https://community.cisco.com/t5/routing/difference-between-administrative-mode-operational-mode-in/m-p/1662249)
