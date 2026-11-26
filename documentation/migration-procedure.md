
# Enterprise Switch Migration Procedure

## 1. Purpose

This document outlines the technical methodology for migrating
a Cisco Catalyst 2960-X switch to a Cisco Catalyst 9200L.

The primary objective is to modernize network infrastructure
while preserving connectivity, network segmentation, security
controls and endpoint availability.

## 2. Migration Scope

- Legacy switch replacement
- Cisco IOS to IOS XE migration
- VLAN configuration and segmentation
- Fiber uplink establishment
- Secure management configuration
- Spanning-tree implementation
- PoE endpoint connectivity
- Post-migration validation
- Configuration backup and documentation

## 3. Pre-Migration Assessment

Before replacing an existing network switch, collect and
document its current operational state.

### Configuration Assessment

- Running and startup configurations
- Management interface configuration
- VLAN database
- Access and trunk port assignments
- VTP configuration
- Spanning-tree configuration
- Authentication and management settings
- NTP configuration

### Hardware Assessment

- Switch model and software version
- Available Ethernet interfaces
- SFP transceiver compatibility
- Fiber uplink requirements
- PoE capacity and utilization
- Connected network endpoints

### Pre-Migration Commands

```text
show running-config
show startup-config
show version
show inventory
show vlan brief
show interfaces status
show interfaces trunk
show spanning-tree
show vtp status
show power inline
show mac address-table dynamic
show cdp neighbors detail
show lldp neighbors detail
```

Preserve the existing configuration securely before
proceeding with the replacement.

## 4. New Switch Preparation

Prepare the replacement switch before connecting it to
the existing network infrastructure.

### 4.1 Initial Configuration

- Assign a descriptive hostname.
- Configure local administrative authentication.
- Configure encrypted remote management.
- Set administrative session timeouts.
- Configure timestamps and NTP.
- Disable unnecessary management services.

Illustrative configuration:

```text
configure terminal
hostname ACCESS-SW01
no ip http server
no ip http secure-server
ip ssh version 2
service timestamps log datetime msec
lldp run
end
```

SSH also requires appropriate cryptographic keys,
authentication and VTY configuration.

### 4.2 Management Network

Configure a dedicated management VLAN and assign
an appropriate management IP address.

The following values are fictional examples.

```text
configure terminal
vlan 100
 name MANAGEMENT
exit

interface vlan 100
 ip address 192.0.2.10 255.255.255.0
 no shutdown
exit

ip default-gateway 192.0.2.1
end
```

The default gateway configuration assumes the switch
is operating as a Layer 2 access switch.

### 4.3 VLAN Configuration

Recreate the required VLANs based on the approved
network design.

Example VLAN structure:

| VLAN | Purpose |
|---|---|
| 100 | Network Management |
| 200 | Corporate Devices |
| 300 | Security Devices |
| 400 | Wireless Infrastructure |
| 500 | Guest Network |

These VLAN identifiers are illustrative and do not
represent an actual deployed network.

```text
configure terminal
vtp mode transparent

vlan 100
 name MANAGEMENT
vlan 200
 name CORPORATE
vlan 300
 name SECURITY
vlan 400
 name WIRELESS
vlan 500
 name GUEST
end
```

VTP transparent mode allows local VLAN administration
without synchronizing the local VLAN database through VTP.

### 4.4 Spanning Tree

Configure the appropriate spanning-tree mode to
maintain compatibility with the existing network.

```text
configure terminal
spanning-tree mode rapid-pvst
end
```

Verify root bridge selection and interface forwarding
states before connecting production endpoints.

## 5. Fiber Uplink Configuration

Establish an IEEE 802.1Q trunk between the replacement
switch and the upstream network switch.

Verify the following:

- Compatible SFP transceivers
- Supported fiber type
- Interface speed compatibility
- Negotiation settings
- Native VLAN consistency
- Allowed VLAN consistency
- Optical transmit and receive power

Illustrative trunk configuration:

```text
configure terminal
interface TenGigabitEthernet1/1/1
 description UPLINK-TO-DISTRIBUTION
 switchport mode trunk
 switchport trunk allowed vlan 100,200,300,400,500
 switchport nonegotiate
 no shutdown
end
```

### 5.1 Fiber Negotiation Troubleshooting

When connecting different generations of Cisco switches,
fiber negotiation compatibility must be considered.

For supported interfaces and transceivers, disabling
speed negotiation on both ends may resolve link
establishment problems.

```text
interface TenGigabitEthernet1/1/1
 speed nonegotiate
```

This command is hardware-dependent and should only
be applied when required.

The speed negotiation configuration is separate
from Dynamic Trunking Protocol negotiation.

### 5.2 Uplink Validation

```text
show interfaces status
show interfaces trunk
show interfaces transceiver detail
show spanning-tree
show cdp neighbors detail
show lldp neighbors detail
show interfaces counters errors
```

Confirm that the required VLANs are allowed, active
and forwarding across the trunk.

Investigate any optical power alarms before considering
the fiber connection fully validated.

## 6. Access Port Configuration

Configure endpoint interfaces according to their
intended network segment.

### Security Device Configuration

Example configuration for four PoE security devices:

```text
configure terminal
interface range GigabitEthernet1/0/1 - 4
 description SECURITY-ENDPOINT
 switchport mode access
 switchport access vlan 300
 spanning-tree portfast
 spanning-tree bpduguard enable
 power inline auto
 no shutdown
end
```

PortFast and BPDU Guard should only be applied to
appropriate endpoint-facing interfaces.

BPDU Guard is included here as a recommended
security enhancement.

### Access Port Validation

```text
show vlan brief
show interfaces status
show mac address-table dynamic vlan 300
show spanning-tree vlan 300
show power inline
```

Confirm that endpoints are assigned to the correct
VLAN and are transmitting Ethernet traffic.

## 7. PoE Validation

Power over Ethernet must be validated independently
from Ethernet data connectivity.

Verify:

- Available switch PoE budget
- Allocated power per endpoint
- Powered device detection
- Operational PoE status
- Physical Ethernet link
- Dynamic MAC address learning

```text
show power inline
show power inline gi1/0/1 detail
show interfaces gi1/0/1
show mac address-table interface gi1/0/1
show logging | include ILPOWER
```

A device receiving PoE does not necessarily have
a functional Ethernet connection.

## 8. Physical Layer Diagnostics

Investigate interfaces displaying connectivity
problems, CRC errors or intermittent link failures.

### Interface Diagnostics

```text
show interfaces gi1/0/1
show interfaces gi1/0/1 counters errors
```

### Time Domain Reflectometry

```text
test cable-diagnostics tdr interface gi1/0/1
show cable-diagnostics tdr interface gi1/0/1
```

TDR can help identify:

- Open cable pairs
- Shorted cable pairs
- Impedance abnormalities
- Approximate distance to cable faults

TDR testing may interrupt connectivity and should
be performed during an appropriate maintenance window.

Results must be interpreted carefully because connected
endpoint circuitry and unused pairs on 100 Mbps devices
can affect measurements.

## 9. Post-Migration Validation

Complete the following checks after deployment.

### Layer 1

- Physical interface connectivity
- Fiber uplink status
- Transceiver diagnostics
- Speed and duplex negotiation
- PoE availability
- Interface error counters

### Layer 2

- VLAN membership
- Trunk forwarding
- Spanning-tree status
- Dynamic MAC address learning
- CDP and LLDP neighbor discovery

### Layer 3

- Management IP reachability
- Default gateway connectivity
- Packet loss and latency
- Remote management accessibility
- NTP synchronization

### Application Layer

- Security camera video availability
- Wireless access point functionality
- End-to-end application connectivity

Physical connectivity and MAC address learning alone
do not confirm application availability.

## 10. Rollback Strategy

A rollback plan should be prepared before performing
a network infrastructure migration.

Rollback criteria may include:

- Loss of critical network connectivity
- Failure to establish the uplink
- Unexpected spanning-tree behaviour
- Persistent endpoint connectivity failures
- Management access failure

Recommended rollback procedure:

1. Disconnect the replacement switch from the network.
2. Reinstall the previous switch.
3. Restore its original uplink and endpoint connections.
4. Verify management and endpoint connectivity.
5. Document the migration failure.
6. Investigate the underlying issue before retrying.

## 11. Configuration Backup

Save the active configuration after successful
migration and validation.

```text
copy running-config startup-config
```

Collect the following documentation:

```text
show running-config
show startup-config
show version
show inventory
```

Store configuration backups in an authorized,
access-controlled location.

Production configuration files must not be uploaded
to public repositories.

## 12. Project Closure

- Confirm network connectivity.
- Document outstanding technical issues.
- Escalate endpoint-specific problems.
- Preserve configuration backups.
- Update infrastructure inventory.
- Record migration results.
- Identify future maintenance requirements.

## 13. Technical Competencies

This migration methodology demonstrates:

- Enterprise network infrastructure deployment
- Cisco IOS and IOS XE administration
- VLAN segmentation
- IEEE 802.1Q trunking
- Rapid PVST+
- Fiber optic networking
- SFP troubleshooting
- Secure network management
- PoE troubleshooting
- TDR cable diagnostics
- Layer 1, Layer 2 and Layer 3 troubleshooting
- Change management
- Configuration management
- Technical documentation

## Disclaimer

This document is an educational technical walkthrough
based on practical network engineering experience.

All IP addresses, VLAN identifiers, hostnames, interface
assignments and configuration examples are illustrative.

No confidential organizational information or actual
production configurations are included.
