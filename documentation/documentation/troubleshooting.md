
# Network Troubleshooting and Root Cause Analysis

## 1. Overview

This document describes the troubleshooting methodology
used during a Cisco Catalyst 2960-X to Catalyst 9200L
network infrastructure migration.

The diagnostic process involved physical-layer connectivity,
fiber negotiation, VLAN forwarding, Power over Ethernet,
interface errors and endpoint communication.

All examples are sanitized or illustrative.

## 2. Troubleshooting Methodology

A structured, bottom-up troubleshooting approach based
on the OSI model was followed.

| Layer | Diagnostic Focus |
|---|---|
| Layer 1 - Physical | Cabling, SFP modules, optical power, PoE |
| Layer 2 - Data Link | VLANs, MAC addresses, trunks, spanning tree |
| Layer 3 - Network | IP connectivity, gateway reachability |
| Layer 7 - Application | Endpoint service availability |

The troubleshooting process followed these principles:

1. Identify and reproduce the problem.
2. Collect operational evidence.
3. Establish potential causes.
4. Isolate the affected components.
5. Implement controlled corrective actions.
6. Validate connectivity.
7. Document results and outstanding issues.

## 3. Issue 01 - Fiber Uplink Failure

### Symptoms

- Fiber interfaces failed to establish connectivity.
- Management connectivity was unavailable through the uplink.
- Communication between connected switches was unsuccessful.

### Potential Causes

- Incompatible SFP transceivers
- Incorrect fiber type
- Damaged fiber connection
- Incorrect interface configuration
- Interface speed negotiation incompatibility
- Optical signal abnormalities

### Diagnostic Commands

```text
show interfaces status
show interfaces transceiver detail
show interfaces capabilities
show inventory
show interfaces trunk
show running-config interface TenGigabitEthernet1/1/1
```

### Root Cause Analysis

The fiber connection involved different generations
of Cisco Catalyst switches.

The transceivers supported compatible optical standards,
but the interfaces did not initially establish a link.

The successful corrective action indicated that
interface negotiation compatibility was the primary
factor preventing link establishment.

### Corrective Action

For the compatible interfaces and transceivers,
speed negotiation was disabled on both ends.

Illustrative configuration:

```text
configure terminal
interface TenGigabitEthernet1/1/1
 speed nonegotiate
 no shutdown
end
```

The corresponding upstream interface was configured
with compatible negotiation settings.

This command is hardware-dependent and should not
be applied universally to all fiber connections.

### Validation

- Physical uplink established.
- Interface operated at 1 Gbps.
- Full-duplex operation verified.
- IEEE 802.1Q trunk operational.
- Required VLANs forwarding.
- CDP and LLDP neighbor discovery successful.
- Management connectivity restored.
- Extended ping test completed successfully.

### Result

RESOLVED - Fiber connectivity established.

Optical power warnings remained a separate
follow-up investigation.

## 4. Issue 02 - Optical Receive Power Warning

### Symptoms

The fiber uplink became operational, but transceiver
diagnostics indicated an optical receive power warning.

### Diagnostic Commands

```text
show interfaces transceiver detail
show interfaces counters errors
show interfaces TenGigabitEthernet1/1/1
```

### Investigation

Digital Optical Monitoring (DOM) provides visibility
into transceiver operating characteristics, including:

- Transmit optical power
- Receive optical power
- Operating temperature
- Supply voltage
- Laser bias current
- Alarm and warning thresholds

Optical receive power must remain within the
supported operating range of the transceiver.

Excessively high or low optical power may affect
connection reliability.

### Potential Causes

- Optical power exceeding recommended thresholds
- Transceiver measurement inaccuracies
- Incorrect optical components
- Fiber path characteristics
- Transceiver hardware issues

### Recommended Corrective Actions

- Verify manufacturer optical specifications.
- Inspect and clean fiber connectors.
- Test with known-good compatible components.
- Validate optical power using an optical power meter.
- Compare readings from both transceivers.
- Monitor interface errors and link stability.
- Evaluate attenuation requirements if excessive
  optical receive power is independently confirmed.

### Result

OPEN - Link operational, but optical readings require
additional investigation.

Successful connectivity does not independently
confirm acceptable optical signal levels.

## 5. Issue 03 - Endpoint VLAN Assignment

### Symptoms

Connected security endpoints required assignment
to the appropriate network segment following migration.

### Investigation

The following were verified:

- Existing access port configuration
- Required endpoint VLAN
- VLAN availability on the replacement switch
- Allowed VLANs across the uplink
- Spanning-tree forwarding state
- Dynamic MAC address learning

### Diagnostic Commands

```text
show vlan brief
show interfaces status
show interfaces trunk
show spanning-tree
show mac address-table dynamic
```

### Corrective Action

Endpoint-facing interfaces were assigned to the
designated security VLAN.

Illustrative configuration:

```text
configure terminal
interface range GigabitEthernet1/0/1 - 4
 description SECURITY-ENDPOINT
 switchport mode access
 switchport access vlan 300
 spanning-tree portfast
 power inline auto
 no shutdown
end
```

VLAN 300 and the interface assignments above
are fictional examples.

### Validation

```text
show vlan brief
show interfaces trunk
show spanning-tree vlan 300
show mac address-table dynamic vlan 300
```

Confirmed that the security VLAN was active and
forwarding across the uplink.

### Result

RESOLVED - Endpoint VLAN membership and Layer 2
forwarding successfully validated.

## 6. Issue 04 - PoE Available but No Ethernet Link

### Symptoms

An endpoint received Power over Ethernet but failed
to establish a physical Ethernet connection.

Observed characteristics included:

- PoE administrative mode enabled.
- Powered device initially detected.
- No established Ethernet link.
- No dynamically learned MAC address.

### Diagnostic Commands

```text
show power inline
show power inline gi1/0/1 detail
show interfaces gi1/0/1 status
show interfaces gi1/0/1
show mac address-table interface gi1/0/1
show logging | include ILPOWER
```

### Analysis

PoE delivery and Ethernet data communication are
related but independently validated functions.

An endpoint can receive power without establishing
a functional Ethernet data connection.

Potential causes include:

- Damaged Ethernet cable
- Defective RJ45 termination
- Endpoint Ethernet hardware failure
- Endpoint startup issues
- Intermittent PoE circuitry
- Switch interface hardware issues

### Corrective Action

A controlled remote PoE power cycle was performed
on the affected endpoint.

```text
configure terminal
interface GigabitEthernet1/0/1
 power inline never
end
```

After allowing sufficient time for the endpoint
to power down:

```text
configure terminal
interface GigabitEthernet1/0/1
 power inline auto
end
```

The endpoint was subsequently monitored for
PoE detection, physical link establishment
and MAC address learning.

### Result

RECOVERED - Ethernet connectivity and dynamic MAC
address learning were observed during final validation.

The underlying cause of the intermittent behaviour
was not conclusively established.

## 7. Issue 05 - Physical Link Up but No MAC Address

### Symptoms

An endpoint established a physical Ethernet link
but did not initially appear in the dynamic MAC table.

### Investigation

A physical link confirms Ethernet signaling between
connected interfaces, but does not guarantee that
the endpoint is transmitting valid Ethernet frames.

### Diagnostic Commands

```text
show interfaces gi1/0/2
show interfaces gi1/0/2 counters errors
show mac address-table interface gi1/0/2
show spanning-tree interface gi1/0/2
show power inline gi1/0/2 detail
```

### Findings

- Physical Ethernet link established.
- PoE power available.
- Limited incoming network traffic.
- CRC and FCS errors observed.
- Spanning-tree forwarding enabled.
- Dynamic MAC address initially absent.

### Potential Causes

- Physical-layer signal degradation
- Damaged cable or connector
- Endpoint startup problems
- Endpoint hardware instability
- Intermittent Ethernet communication

Incorrect VLAN assignment was not supported by
the verified interface configuration.

### Result

RECOVERED - A dynamic MAC address was subsequently
learned on the affected interface.

Continued monitoring was recommended to determine
whether interface errors increased over time.

## 8. Issue 06 - Ethernet Cable Diagnostics Using TDR

### Purpose

Time Domain Reflectometry (TDR) was used to investigate
potential physical-layer cable abnormalities.

TDR sends diagnostic signals through Ethernet cable
pairs and analyzes reflections to identify possible faults.

### Diagnostic Commands

```text
test cable-diagnostics tdr interface gi1/0/1
show cable-diagnostics tdr interface gi1/0/1
```

TDR testing may temporarily disrupt connectivity.

### Cable Pair Status Interpretation

| Status | Interpretation |
|---|---|
| Normal | No detected pair abnormality |
| Open | Possible disconnected or broken pair |
| Short | Possible short circuit |
| Impedance Mismatch | Possible termination or cable issue |
| Not Completed | Test incomplete or inconclusive |

### Illustrative Diagnostic Result

The following measurements are fictional examples
representing common TDR diagnostic patterns.

#### Endpoint A

| Cable Pair | Approximate Distance | Status |
|---|---|---|
| Pair A | 40 m | Open |
| Pair B | 42 m | Open |
| Pair C | 41 m | Open |
| Pair D | 40 m | Open |

All four pairs reporting open circuits at similar
distances may indicate a disconnected endpoint,
damaged connector or a fault near the cable end.

#### Endpoint B

| Cable Pair | Approximate Distance | Status |
|---|---|---|
| Pair A | 25 m | Normal |
| Pair B | 26 m | Normal |
| Pair C | 25 m | Short |
| Pair D | 24 m | Short |

An endpoint operating at 100 Mbps may establish
a data link using only two Ethernet cable pairs.

Connected endpoint circuitry and unused cable pairs
can influence TDR measurements.

### Important Limitations

TDR results are not definitive proof of cable damage.

Additional testing may require:

- Disconnecting the remote endpoint
- Testing cable continuity
- Inspecting Ethernet connectors
- Using a dedicated cable certification tester
- Testing with a known-good Ethernet cable
- Verifying the endpoint Ethernet interface

### Result

Potential physical-layer abnormalities were identified.

Cable damage was not conclusively confirmed,
and the findings were escalated for further inspection.

## 9. Issue 07 - Intermittent PoE Connectivity

### Symptoms

Multiple endpoints experienced intermittent
PoE detection and disconnection events.

### Diagnostic Commands

```text
show power inline
show power inline gi1/0/1 detail
show environment all
show logging | include ILPOWER
show logging | include LINK-|LINEPROTO-
```

### Log Analysis

Relevant Cisco system message identifiers included:

| Message | Meaning |
|---|---|
| ILPOWER-5-DETECT | Powered device detected |
| ILPOWER-5-POWER_GRANTED | Power supplied to endpoint |
| ILPOWER-5-IEEE_DISCONNECT | Powered device disconnected |
| ILPOWER-5-PD_ENTRY_REMOVAL | Powered device entry removed |

Repeated detection and disconnection events
indicated intermittent PoE availability.

### Troubleshooting Considerations

- Available switch PoE budget
- Endpoint power requirements
- Cable and connector integrity
- Endpoint PoE circuitry
- Switch power supply health
- PoE controller behaviour
- IOS XE software compatibility

Available PoE capacity was sufficient, and the
inspected port did not report power denial,
overcurrent or invalid signature errors.

This reduced the likelihood of insufficient power
allocation but did not conclusively eliminate
switch-side or endpoint-side hardware issues.

### Result

RECOVERED - All monitored endpoints were receiving
power during the final validation.

Long-term stability remained subject to monitoring.

## 10. Troubleshooting Decision Tree

```mermaid
flowchart TD
    A[Endpoint connectivity issue] --> B{Physical link up?}
    B -->|No| C{PoE detected?}
    C -->|No| D[Check PoE settings and cable]
    C -->|Yes| E[Check endpoint and data pairs]
    D --> F[Inspect connectors and test cable]
    E --> F
    B -->|Yes| G{Correct VLAN?}
    G -->|No| H[Correct access VLAN]
    G -->|Yes| I{MAC address learned?}
    H --> I
    I -->|No| J[Check errors and endpoint traffic]
    I -->|Yes| K[Verify IP connectivity]
    F --> L[Recheck link and PoE]
    J --> L
    L --> B
    K --> M[Verify application availability]
    M --> N[Document results]
```

## 11. Final Validation

| Validation Check | Result |
|---|---|
| Fiber Uplink | Operational |
| Trunk Forwarding | Verified |
| Spanning Tree | Forwarding |
| Management Connectivity | Verified |
| Endpoint VLAN Assignment | Verified |
| Camera Ethernet Links | 4/4 at final check |
| Camera PoE Availability | 4/4 at final check |
| Camera MAC Address Learning | 4/4 at final check |
| Long-Term PoE Stability | Monitoring required |
| Optical Power Warning | Further investigation required |
| Application Availability | Independent verification required |

## 12. Issue Resolution Summary

| Issue | Status |
|---|---|
| Fiber Negotiation Failure | Resolved |
| Optical Receive Power Warning | Open |
| Endpoint VLAN Assignment | Resolved |
| PoE Without Ethernet Link | Recovered |
| Missing Dynamic MAC Address | Recovered |
| Potential Cable Abnormalities | Escalated |
| Intermittent PoE Connectivity | Recovered at final check |

Recovered indicates that functionality was observed
during final validation, without claiming permanent
resolution of the underlying cause.

## 13. Key Engineering Lessons

- Troubleshooting should follow a structured methodology.
- Configuration changes should be evidence-driven.
- PoE availability does not guarantee Ethernet connectivity.
- Physical link status does not guarantee application health.
- Dynamic MAC learning confirms observed Layer 2 traffic.
- VLAN issues must be distinguished from physical-layer faults.
- TDR results require careful interpretation.
- Optical warnings should not be ignored simply because
  an interface is operational.
- Intermittent issues require continued monitoring.
- Restored functionality does not always establish root cause.
- Escalation and documentation are essential components
  of enterprise infrastructure support.

## 14. Technical Skills Demonstrated

- Root Cause Analysis
- Cisco IOS and IOS XE Diagnostics
- OSI Model Troubleshooting
- Fiber Optic Networking
- SFP Transceiver Diagnostics
- Digital Optical Monitoring
- VLAN and Trunk Troubleshooting
- Spanning Tree Verification
- Ethernet MAC Address Analysis
- Power over Ethernet Diagnostics
- Time Domain Reflectometry
- CRC and FCS Error Analysis
- System Log Analysis
- Incident Documentation
- Technical Escalation
- Network Infrastructure Validation

## Disclaimer

This document is based on practical network engineering
experience and is intended for educational and
professional portfolio purposes.

All interface assignments, VLAN identifiers and
illustrative cable measurements are fictional examples.

No actual production configurations, organizational
identifiers, internal addresses, credentials or
confidential infrastructure details are included.
