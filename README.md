
# Enterprise Cisco Switch Migration

## Project Overview

Successfully performed an enterprise network switch migration
from a Cisco Catalyst 2960-X to a Cisco Catalyst 9200L within
a production manufacturing environment.

The project involved switch deployment, network segmentation,
fiber uplink troubleshooting, secure management configuration,
PoE device diagnostics, and post-migration validation.

## Project Objectives

- Replace legacy network infrastructure.
- Maintain production network connectivity.
- Preserve existing VLAN segmentation.
- Establish reliable fiber uplink connectivity.
- Restore connectivity for security cameras and access points.
- Implement secure remote switch management.
- Maintain configuration backups and asset documentation.

## Hardware and Technologies

| Component | Technology |
|---|---|
| Legacy Switch | Cisco Catalyst 2960-X |
| New Switch | Cisco Catalyst C9200L-24P-4X |
| Operating System | Cisco IOS XE |
| Uplink | 1 Gbps Fiber |
| Transceiver | Cisco GLC-LH-SMD |
| Trunking | IEEE 802.1Q |
| Spanning Tree | Rapid PVST+ |
| VLAN Management | VTP Transparent |
| Device Discovery | CDP and LLDP |
| Remote Management | SSH v2 |
| Power Delivery | PoE / PoE+ |
| Cable Diagnostics | TDR |

## Network Architecture

```mermaid
graph TD
    A[Enterprise Core Network] --> B[Distribution Switch]
    B -->|802.1Q Fiber Trunk| C[Cisco Catalyst 9200L]
    C --> D[Wireless Access Point 1]
    C --> E[Wireless Access Point 2]
    C --> F[Security Camera 1]
    C --> G[Security Camera 2]
    C --> H[Security Camera 3]
    C --> I[Security Camera 4]
    C --> J[Management VLAN]
```

## Implementation

### 1. Pre-Migration Assessment

- Reviewed existing switch configurations.
- Documented VLANs and interface assignments.
- Identified connected devices and MAC addresses.
- Reviewed existing PoE utilization.
- Identified uplink and transceiver requirements.
- Preserved existing configuration backups.

### 2. Switch Configuration

- Configured switch hostname and management interface.
- Configured management IP and default gateway.
- Enabled SSH version 2.
- Configured local authentication.
- Disabled unnecessary HTTP and HTTPS management services.
- Configured administrative session timeouts.
- Configured NTP synchronization.
- Enabled LLDP device discovery.
- Recreated 15 custom VLANs.
- Configured VTP transparent mode.
- Implemented Rapid PVST+.
- Configured access and trunk interfaces.

### 3. Fiber Uplink Deployment

Established an IEEE 802.1Q fiber trunk between the
new Catalyst 9200L and the existing distribution switch.

An initial connectivity issue was resolved by identifying
a negotiation incompatibility between the connected interfaces.

Configured the appropriate negotiation settings on both
ends and successfully established a 1 Gbps fiber connection.

Validated:

- Physical interface connectivity
- Trunk encapsulation
- Allowed VLANs
- Spanning-tree forwarding state
- CDP and LLDP neighbors
- Management network reachability
- Interface error counters

### 4. Network Segmentation

Configured dedicated access ports for security cameras
using the designated security VLAN.

Verified VLAN membership, trunk forwarding, spanning-tree
status and dynamic MAC address learning.

### 5. PoE and Camera Troubleshooting

During post-migration testing, multiple cameras exhibited
intermittent connectivity and PoE detection issues.

Diagnostic procedures included:

- Physical interface status verification
- Dynamic MAC address table analysis
- PoE allocation and detection monitoring
- CRC and FCS error analysis
- Spanning-tree verification
- System log analysis
- Time Domain Reflectometry (TDR)
- Remote PoE power cycling

TDR testing identified potential cable-pair abnormalities.
These findings were documented and escalated to the
responsible camera support team.

Following troubleshooting and subsequent monitoring,
all four cameras established Ethernet connectivity,
received PoE power, and appeared in the dynamic MAC table.

Long-term stability and live video verification remained
subject to follow-up validation.

## Diagnostic Commands

```cisco
show version
show interfaces status
show interfaces trunk
show vlan brief
show spanning-tree
show mac address-table dynamic
show power inline
show interfaces counters errors
show cdp neighbors detail
show lldp neighbors detail
show interfaces transceiver detail
show logging
show ip arp
show ntp associations
```

### Cable Diagnostics

```cisco
test cable-diagnostics tdr interface gi1/0/9
show cable-diagnostics tdr interface gi1/0/9
```

### Configuration Backup

```cisco
write memory
show running-config
show startup-config
```

## Project Results

| Validation | Result |
|---|---|
| Switch Deployment | Successful |
| Management Connectivity | Verified |
| Fiber Uplink | Operational |
| Management Ping Test | 100/100 successful |
| Custom VLANs Configured | 15 |
| Camera VLAN Assignment | 4/4 |
| Camera Ethernet Connectivity | 4/4 at final check |
| Camera MAC Address Learning | 4/4 at final check |
| Camera PoE Availability | 4/4 at final check |
| Access Point Connectivity | 2/2 at observed check |
| Configuration Backup | Completed |
| Asset Inventory Update | Completed |

## Security Considerations

- Encrypted remote management through SSH.
- Dedicated management VLAN.
- VLAN-based network segmentation.
- Disabled unnecessary web management services.
- Controlled VLAN propagation using VTP transparent mode.
- Restricted VLANs permitted across trunk interfaces.
- Secure storage of production configuration backups.

## Lessons Learned

- Fiber negotiation settings must be compatible across
  different switch generations.
- PoE availability does not guarantee Ethernet connectivity.
- Physical link status alone does not confirm device health.
- MAC address learning helps verify Layer 2 communication.
- TDR results require interpretation based on endpoint
  hardware and negotiated Ethernet speed.
- Production migrations require thorough validation,
  documentation and configuration backups.

## Future Improvements

- Upgrade IOS XE to an appropriate supported release.
- Monitor intermittent PoE connectivity.
- Investigate optical power warning thresholds.
- Confirm camera availability through the video
  management system.
- Explore automated configuration backups using Python,
  Netmiko or Ansible.

## Technical Skills Demonstrated

- Enterprise Network Administration
- Cisco IOS and IOS XE
- Network Infrastructure Migration
- VLAN Configuration and Segmentation
- Fiber Optic Networking
- Layer 1, Layer 2 and Layer 3 Troubleshooting
- Network Security and Hardening
- Spanning Tree Protocol
- Power over Ethernet
- Network Diagnostics
- Infrastructure Documentation
- Configuration and Change Management

## Disclaimer

This project documents a real-world infrastructure
migration using sanitized technical information.

Confidential configurations, internal IP addresses,
credentials, device identifiers and organizational details
have been intentionally excluded.
