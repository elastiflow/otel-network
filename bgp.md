# BGP (Border Gateway Protocol)

## `bgp`

BGP is a protocol for exchanging routing and reachability information between independent networks, known as Autonomous Systems (AS). It functions to determine paths for data packet transmission across large-scale networks. Core Router Functions in BGP are:

- **Session Establishment:** The router establishes peering sessions with other routers over a TCP connection using port 179.
- **Database Management:** The BGP process maintains a Routing Information Base (RIB) containing reachable network prefixes and the specific paths required to reach them.
- **Path Selection:** When multiple routes exist to a destination, the router uses an algorithm based on path attributes, such as AS Path length and Local Preference, to select the preferred route.
- **Policy Application:** BGP enforces configured routing policies, determining which routes the router accepts from peers and which routes it advertises to other networks.
- **State Maintenance:** After the initial exchange of complete routing tables, the BGP process sends incremental updates only when network topologies change, and it uses periodic keepalive messages to verify peer availability.

### attributes

| Role        | Key                           | Stability                                                      | Requirement Level        | Value Type | Description | Example Values |
|-------------|-------------------------------|----------------------------------------------------------------|--------------------------|------------|-------------|----------------|
| Identity    | `network.bgp.local.router_id` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`               | string     |             | ``; ``         |
| Identity    | `network.vrf.id`***           | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |             | ``; ``         |
| Identity    | `network.vrf.name`***         | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |             | ``; ``         |
| Description | `network.bgp.local.asn`       | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     |             | ``; ``         |
| Description | `network.bgp.versions`        | ![Development](https://img.shields.io/badge/-development-blue) | `Opt-In`                 | string     |             | ``; ``         |

## `bgp.peer`

`network.bgp.peer.local|remote.`
`network.bgp_peer.local|remote.`
`network.local|peer.bgp.`

A BGP (Border Gateway Protocol) peer is a router that has established a connection with another router to exchange network routing information. BGP is the primary routing protocol that directs data traffic across the internet. To become peers, two routers must be explicitly configured with each other's IP addresses. They communicate over a reliable TCP connection using port 179.

There are two types of BGP Peer:

- **eBGP (External BGP):** Peers that belong to different Autonomous Systems (AS). They connect distinct administrative networks, such as a corporate network and an Internet Service Provider.
- **iBGP (Internal BGP):** Peers that belong to the same Autonomous System. They distribute routing data within a single organization's network to ensure all internal routers have a consistent view of the external routing paths.

Once two peers establish a session, they exchange their complete routing tables. Afterward, they only send incremental updates when there is a change in the network topology, rather than repeatedly transmitting the entire table. Periodic "keepalive" messages are sent between the peers to verify that the connection remains active.

### attributes

Using `network.bgp.peer.local|remote.`:

| Role        | Key                                  | Stability                                                      | Requirement Level        | Value Type | Description                                                                                                             | Example Values             |
|-------------|--------------------------------------|----------------------------------------------------------------|--------------------------|------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------|
| Identity    | `network.bgp.peer.remote.address`    | ![Development](https://img.shields.io/badge/-development-blue) | `Required`               | string     | The remote IP address of this BGP peer connection.                                                                      | `192.0.2.1`; `2001:db8::1` |
| Identity    | `network.vrf.id`***                  | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `1`                        |
| Identity    | `network.vrf.name`***                | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `vfr1`                     |
| Description | `network.bgp.peer.remote.port`       | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | int        | The remote port for the TCP connection between the BGP peers.                                                           | `179`                      |
| Description | `network.bgp.peer.remote.router_id`  | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of this entry's BGP peer. (RFC 4271, Section 4.2 'BGP Identifier')                                   | `2`; `0.0.0.2`             |
| Description | `network.bgp.peer.remote.asn`        | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The remote autonomous system number received in the BGP OPEN message. (RFC 4271, Section 4.2)                           | `1234`                     |
| Description | `network.bgp.peer.local.address`     | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The local IP address of the BGP peer connection.                                                                        | `192.0.2.2`; `2001:db8::2` |
| Description | `network.bgp.peer.local.port`        | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | int        | The local port for the TCP connection between the BGP peers.                                                            | `179`                      |
| Description | `network.bgp.peer.local.router_id`   | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of the local system. (RFC 4271, Section 4.2)                                                         | `1`; `0.0.0.1`             |
| Description | `network.bgp.peer.local.asn`         | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The AS that this peering session is representing itself as to the remote peer. (RFC 4271, Section 4.2 'BGP Identifier') | `5678`                     |
| Description | `network.bgp.peer.admin_state`       | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The administrative, or desired, state of the BGP peer connection. (RFC 4271, Section 8.1.2)                             | `stop`; `start`            |
| Description | `network.bgp.peer.operational_state` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP peer connection operational state. (RFC 4271, Section 8.2.2)                                                    | `established`; `opensent`  |
| Description | `network.bgp.peer.version`           | ![Development](https://img.shields.io/badge/-development-blue) | `Opt-In`                 | string     | The negotiated version of BGP running between the two peers. (RFC 4271, Section 4.2; RFC 4271, Section 7)               | `0`; `4`                   |

Using `network.bgp_peer.local|remote.`:

| Role        | Key                                  | Stability                                                      | Requirement Level        | Value Type | Description                                                                                                             | Example Values             |
|-------------|--------------------------------------|----------------------------------------------------------------|--------------------------|------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------|
| Identity    | `network.bgp_peer.remote.address`    | ![Development](https://img.shields.io/badge/-development-blue) | `Required`               | string     | The remote IP address of this BGP peer connection.                                                                      | `192.0.2.1`; `2001:db8::1` |
| Identity    | `network.vrf.id`***                  | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `1`                        |
| Identity    | `network.vrf.name`***                | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `vfr1`                     |
| Description | `network.bgp_peer.remote.port`       | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | int        | The remote port for the TCP connection between the BGP peers.                                                           | `179`                      |
| Description | `network.bgp_peer.remote.router_id`  | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of this entry's BGP peer. (RFC 4271, Section 4.2 'BGP Identifier')                                   | `2`; `0.0.0.2`             |
| Description | `network.bgp_peer.remote.asn`        | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The remote autonomous system number received in the BGP OPEN message. (RFC 4271, Section 4.2)                           | `1234`                     |
| Description | `network.bgp_peer.local.address`     | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The local IP address of the BGP peer connection.                                                                        | `192.0.2.2`; `2001:db8::2` |
| Description | `network.bgp_peer.local.port`        | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | int        | The local port for the TCP connection between the BGP peers.                                                            | `179`                      |
| Description | `network.bgp_peer.local.router_id`   | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of the local system. (RFC 4271, Section 4.2)                                                         | `1`; `0.0.0.1`             |
| Description | `network.bgp_peer.local.asn`         | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The AS that this peering session is representing itself as to the remote peer. (RFC 4271, Section 4.2 'BGP Identifier') | `5678`                     |
| Description | `network.bgp_peer.admin_state`       | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The administrative, or desired, state of the BGP peer connection. (RFC 4271, Section 8.1.2)                             | `stop`; `start`            |
| Description | `network.bgp_peer.operational_state` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP peer connection operational state. (RFC 4271, Section 8.2.2)                                                    | `established`; `opensent`  |
| Description | `network.bgp_peer.version`           | ![Development](https://img.shields.io/badge/-development-blue) | `Opt-In`                 | string     | The negotiated version of BGP running between the two peers. (RFC 4271, Section 4.2; RFC 4271, Section 7)               | `0`; `4`                   |

Using `network.local|peer.bgp.`:

| Role        | Key                                  | Stability                                                      | Requirement Level        | Value Type | Description                                                                                                             | Example Values             |
|-------------|--------------------------------------|----------------------------------------------------------------|--------------------------|------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------|
| Identity    | `network.peer.address`               | ![Stable](https://img.shields.io/badge/-stable-lightgreen) | `Required`               | string     | The remote IP address of this BGP peer connection.                                                                      | `192.0.2.1`; `2001:db8::1` |
| Identity    | `network.vrf.id`***                  | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `1`                        |
| Identity    | `network.vrf.name`***                | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `vfr1`                     |
| Description | `network.peer.port`                  | ![Stable](https://img.shields.io/badge/-stable-lightgreen) | `Recommended`            | int        | The remote port for the TCP connection between the BGP peers.                                                           | `179`                      |
| Description | `network.peer.bgp.router_id`         | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of this entry's BGP peer. (RFC 4271, Section 4.2 'BGP Identifier')                                   | `2`; `0.0.0.2`             |
| Description | `network.peer.asn`                   | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The remote autonomous system number received in the BGP OPEN message. (RFC 4271, Section 4.2)                           | `1234`                     |
| Description | `network.local.address`              | ![Stable](https://img.shields.io/badge/-stable-lightgreen) | `Recommended`            | string     | The local IP address of the BGP peer connection.                                                                        | `192.0.2.2`; `2001:db8::2` |
| Description | `network.local.port`                 | ![Stable](https://img.shields.io/badge/-stable-lightgreen) | `Recommended`            | int        | The local port for the TCP connection between the BGP peers.                                                            | `179`                      |
| Description | `network.local.bgp.router_id`        | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of the local system. (RFC 4271, Section 4.2)                                                         | `1`; `0.0.0.1`             |
| Description | `network.local.asn`                  | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The AS that this peering session is representing itself as to the remote peer. (RFC 4271, Section 4.2 'BGP Identifier') | `5678`                     |
| Description | `network.peer.bgp.admin_state`       | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The administrative, or desired, state of the BGP peer connection. (RFC 4271, Section 8.1.2)                             | `stop`; `start`            |
| Description | `network.peer.bgp.operational_state` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP peer connection operational state. (RFC 4271, Section 8.2.2)                                                    | `established`; `opensent`  |
| Description | `network.peer.bgp.version`           | ![Development](https://img.shields.io/badge/-development-blue) | `Opt-In`                 | string     | The negotiated version of BGP running between the two peers. (RFC 4271, Section 4.2; RFC 4271, Section 7)               | `0`; `4`                   |

Using a mix of `network.local|peer.` (only for attributes that already exist) and `network.bgp_peer.local|remote.`:

| Role        | Key                                  | Stability                                                      | Requirement Level        | Value Type | Description                                                                                                             | Example Values             |
|-------------|--------------------------------------|----------------------------------------------------------------|--------------------------|------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------|
| Identity    | `network.peer.address`               | ![Stable](https://img.shields.io/badge/-stable-lightgreen)     | `Required`               | string     | The remote IP address of this BGP peer connection.                                                                      | `192.0.2.1`; `2001:db8::1` |
| Identity    | `network.vrf.id`***                  | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `1`                        |
| Identity    | `network.vrf.name`***                | ![Development](https://img.shields.io/badge/-development-blue) | `Conditionally Required` | string     |                                                                                                                         | `vfr1`                     |
| Description | `network.peer.port`                  | ![Stable](https://img.shields.io/badge/-stable-lightgreen)     | `Recommended`            | int        | The remote port for the TCP connection between the BGP peers.                                                           | `179`                      |
| Description | `network.bgp_peer.remote.router_id`  | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of this entry's BGP peer. (RFC 4271, Section 4.2 'BGP Identifier')                                   | `2`; `0.0.0.2`             |
| Description | `network.peer.asn`                   | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The remote autonomous system number received in the BGP OPEN message. (RFC 4271, Section 4.2)                           | `1234`                     |
| Description | `network.local.address`              | ![Stable](https://img.shields.io/badge/-stable-lightgreen)     | `Recommended`            | string     | The local IP address of the BGP peer connection.                                                                        | `192.0.2.2`; `2001:db8::2` |
| Description | `network.local.port`                 | ![Stable](https://img.shields.io/badge/-stable-lightgreen)     | `Recommended`            | int        | The local port for the TCP connection between the BGP peers.                                                            | `179`                      |
| Description | `network.bgp_peer.local.router_id`   | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP Identifier of the local system. (RFC 4271, Section 4.2)                                                         | `1`; `0.0.0.1`             |
| Description | `network.local.asn`                  | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The AS that this peering session is representing itself as to the remote peer. (RFC 4271, Section 4.2 'BGP Identifier') | `5678`                     |
| Description | `network.bgp_peer.admin_state`       | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The administrative, or desired, state of the BGP peer connection. (RFC 4271, Section 8.1.2)                             | `stop`; `start`            |
| Description | `network.bgp_peer.operational_state` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`            | string     | The BGP peer connection operational state. (RFC 4271, Section 8.2.2)                                                    | `established`; `opensent`  |
| Description | `network.bgp_peer.version`           | ![Development](https://img.shields.io/badge/-development-blue) | `Opt-In`                 | string     | The negotiated version of BGP running between the two peers. (RFC 4271, Section 4.2; RFC 4271, Section 7)               | `0`; `4`                   |

### metrics

#### Metric: `network.bgp.messages_total`

This metric is [recommended].

| Name                         | Instrument Type | Unit (UCUM) | Description                                                                                                 | Stability                                                      | Entity Associations |
|------------------------------|-----------------|-------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|---------------------|
| `network.bgp.messages_total` | Counter         | `messages`  | The total number of messages of all types to/from the remote peer on this connection. (RFC 4271, Section 4) | ![Development](https://img.shields.io/badge/-development-blue) | `network.bgp.peer`  |

**Attributes:**

| Key                               | Stability                                                           | Value Type | Description                                                                                                                                                                                                     | Example Values        |
|-----------------------------------|---------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| `network.bgp.local.router_id`     | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.bgp.peer.remote.address` | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.id`                  | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.name`                | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.io.direction`            | ![Release Candidate](https://img.shields.io/badge/-rc-mediumorchid) | string     | The direction of traffic from the perspective of the observing host's physical or virtual network interface. It should not be used to represent the logical direction of a stateful connection or network flow. | `receive`; `transmit` |

#### Metric: `network.bgp.message_update`

This metric is [recommended].

| Name                         | Instrument Type | Unit (UCUM) | Description                                                                                           | Stability                                                      | Entity Associations |
|------------------------------|-----------------|-------------|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|---------------------|
| `network.bgp.message_update` | Counter         | `messages`  | The number of BGP UPDATE messages to/from the remote peer on this connection. (RFC 4271, Section 4.3) | ![Development](https://img.shields.io/badge/-development-blue) | `network.bgp.peer`  |

**Attributes:**

| Key                               | Stability                                                           | Value Type | Description                                                                                                                                                                                                     | Example Values        |
|-----------------------------------|---------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| `network.bgp.local.router_id`     | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.bgp.peer.remote.address` | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.id`                  | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.name`                | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.io.direction`            | ![Release Candidate](https://img.shields.io/badge/-rc-mediumorchid) | string     | The direction of traffic from the perspective of the observing host's physical or virtual network interface. It should not be used to represent the logical direction of a stateful connection or network flow. | `receive`; `transmit` |

```yaml
BGP4-MIB::bgpPeerEntry:
  attributes:
    bgpPeerLastError:
      oid: .1.3.6.1.2.1.15.3.1.14
      name: bgp.peer.last_error.octets
      syntax: OctetString

    bgpPeerFsmEstablishedTransitions:
      oid: .1.3.6.1.2.1.15.3.1.15
      name: bgp.peer.fsm.established.transitions
      syntax: Counter32
      metric: counter
    bgpPeerFsmEstablishedTime:
      oid: .1.3.6.1.2.1.15.3.1.16
      name: bgp.peer.fsm.established.duration
      syntax: Gauge32
      metric: gauge
    bgpPeerConnectRetryInterval:
      oid: .1.3.6.1.2.1.15.3.1.17
      name: bgp.peer.connect_retry.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerHoldTime:
      oid: .1.3.6.1.2.1.15.3.1.18
      name: bgp.peer.hold_time.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerKeepAlive:
      oid: .1.3.6.1.2.1.15.3.1.19
      name: bgp.peer.keep_alive.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerHoldTimeConfigured:
      oid: .1.3.6.1.2.1.15.3.1.20
      name: bgp.peer.hold_time.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerKeepAliveConfigured:
      oid: .1.3.6.1.2.1.15.3.1.21
      name: bgp.peer.keep_alive.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerMinASOriginationInterval:
      oid: .1.3.6.1.2.1.15.3.1.22
      name: bgp.peer.min_as_origin.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerMinRouteAdvertisementInterval:
      oid: .1.3.6.1.2.1.15.3.1.23
      name: bgp.peer.min_route_advert.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerInUpdateElapsedTime:
      oid: .1.3.6.1.2.1.15.3.1.24
      name: bgp.peer.last_update.elapsed
      syntax: Gauge32
      metric: gauge

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerEntry:

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerErrorsEntry:
  augments: BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerEntry
  attributes:
    jnxBgpM2PeerLastErrorReceived:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.1
      name: bgp.peer.last_error.in
      syntax: OctetString
    jnxBgpM2PeerLastErrorSent:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.2
      name: bgp.peer.last_error.out
      syntax: OctetString
    jnxBgpM2PeerLastErrorReceivedTime:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.3
      name: bgp.peer.last_error.time.in
      syntax: TimeTicks
      metric: counter
    jnxBgpM2PeerLastErrorSentTime:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.4
      name: bgp.peer.last_error.time.out
      syntax: TimeTicks
      metric: counter
    jnxBgpM2PeerLastErrorReceivedText:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.5
      name: bgp.peer.last_error.text.in
      syntax: DisplayString # SnmpAdminString
    jnxBgpM2PeerLastErrorSentText:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.6
      name: bgp.peer.last_error.text.out
      syntax: DisplayString # SnmpAdminString
    jnxBgpM2PeerLastErrorReceivedData:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.7
      name: bgp.peer.last_error.data.in
      syntax: OctetString
    jnxBgpM2PeerLastErrorSentData:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.2.1.1.8
      name: bgp.peer.last_error.data.out
      syntax: OctetString

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerAuthEntry:
  attributes:
    jnxBgpM2PeerAuthSent:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.3.1.1.1
      name: bgp.peer.auth.sent
      syntax: TruthValue
    jnxBgpM2PeerAuthSentCode:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.3.1.1.2
      name: bgp.peer.auth.code.out
      syntax: Unsigned32
    jnxBgpM2PeerAuthSentValue:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.3.1.1.3
      name: bgp.peer.auth.value.out
      syntax: OctetString
    jnxBgpM2PeerAuthRcvd:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.3.1.1.4
      name: bgp.peer.auth.rcvd
      syntax: TruthValue
    jnxBgpM2PeerAuthRcvdCode:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.3.1.1.5
      name: bgp.peer.auth.code.in
      syntax: Unsigned32
    jnxBgpM2PeerAuthRcvdValue:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.3.1.1.6
      name: bgp.peer.auth.value.in
      syntax: OctetString

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerEventTimesEntry:
  attributes:
    jnxBgpM2PeerFsmEstablishedTime:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.1.1.1
      name: bgp.peer.fsm.established.duration
      syntax: Gauge32
      metric: gauge
    jnxBgpM2PeerInUpdatesElapsedTime:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.1.1.2
      name: bgp.peer.last_update.elapsed
      syntax: Gauge32
      metric: gauge

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerConfiguredTimersEntry:
  attributes:
    jnxBgpM2PeerConnectRetryInterval:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.2.1.1
      name: bgp.peer.connect_retry.config.interval
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PeerHoldTimeConfigured:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.2.1.2
      name: bgp.peer.hold_time.config.interval
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PeerKeepAliveConfigured:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.2.1.3
      name: bgp.peer.keep_alive.config.interval
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PeerMinASOrigInterval:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.2.1.4
      name: bgp.peer.min_as_origin.config.interval
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PeerMinRouteAdverInterval:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.2.1.5
      name: bgp.peer.min_route_advert.config.interval
      syntax: Unsigned32
      metric: gauge

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerNegotiatedTimersEntry:
  attributes:
    jnxBgpM2PeerHoldTime:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.3.1.1
      name: bgp.peer.hold_time.interval
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PeerKeepAlive:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.4.3.1.2
      name: bgp.peer.keep_alive.interval
      syntax: Unsigned32
      metric: gauge

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerCountersEntry:
  attributes:
    jnxBgpM2PeerFsmEstablishedTrans:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.1.1.5
      name: bgp.peer.fsm.established.transitions
      syntax: Counter32
      metric: counter

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerReflectorClientEntry:
  attributes:
    jnxBgpM2PeerReflectorClient:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.7.1.2796.1.1.1
      name: bgp.peer.route_reflect.client
      syntax: EnumInteger

BGP4-V2-MIB-JUNIPER::jnxBgpM2PeerConfedMemberEntry:
  attributes:
    jnxBgpM2PeerConfedMember:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.7.1.3065.1.1.1
      name: bgp.peer.as_confed.member
      syntax: TruthValue


ARISTA-BGP4V2-MIB::aristaBgp4V2DiscontinuityEntry:
  attributes:
    aristaBgp4V2DiscontinuityTime:
      oid: .1.3.6.1.4.1.30065.4.1.1.1.1.1
      name: bgp.peer.discontinuity_time
      syntax: TimeStamp
      metric: counter

ARISTA-BGP4V2-MIB::aristaBgp4V2PeerEntry:
  attributes:
    aristaBgp4V2PeerDescription:
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.14
      name: bgp.peer.descr
      syntax: DisplayString # SnmpAdminString

ARISTA-BGP4V2-MIB::aristaBgp4V2PeerErrorsEntry:
  augments: ARISTA-BGP4V2-MIB::aristaBgp4V2PeerEntry
  attributes:
    aristaBgp4V2PeerLastErrorCodeReceived:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.1
      name: bgp.peer.last_error.code.in
      syntax: Unsigned32
    aristaBgp4V2PeerLastErrorSubCodeReceived:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.2
      name: bgp.peer.last_error.subcode.in
      syntax: Unsigned32
    aristaBgp4V2PeerLastErrorReceivedTime:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.3
      name: bgp.peer.last_error.time.in
      syntax: TimeStamp
      metric: counter
    aristaBgp4V2PeerLastErrorReceivedText:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.4
      name: bgp.peer.last_error.text.in
      syntax: DisplayString # SnmpAdminString
    aristaBgp4V2PeerLastErrorReceivedData:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.5
      name: bgp.peer.last_error.data.in
      syntax: OctetString
    aristaBgp4V2PeerLastErrorCodeSent:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.6
      name: bgp.peer.last_error.code.out
      syntax: Unsigned32
    aristaBgp4V2PeerLastErrorSubCodeSent:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.7
      name: bgp.peer.last_error.subcode.out
      syntax: Unsigned32
    aristaBgp4V2PeerLastErrorSentTime:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.8
      name: bgp.peer.last_error.time.out
      syntax: TimeStamp
      metric: counter
    aristaBgp4V2PeerLastErrorSentText:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.9
      name: bgp.peer.last_error.text.out
      syntax: DisplayString # SnmpAdminString
    aristaBgp4V2PeerLastErrorSentData:
      oid: .1.3.6.1.4.1.30065.4.1.1.3.1.10
      name: bgp.peer.last_error.data.out
      syntax: OctetString

ARISTA-BGP4V2-MIB::aristaBgp4V2PeerEventTimesEntry:
  augments: ARISTA-BGP4V2-MIB::aristaBgp4V2PeerEntry
  attributes:
    aristaBgp4V2PeerFsmEstablishedTime:
      oid: .1.3.6.1.4.1.30065.4.1.1.4.1.1
      name: bgp.peer.fsm.established.duration
      syntax: Gauge32
      metric: gauge
    aristaBgp4V2PeerInUpdatesElapsedTime:
      oid: .1.3.6.1.4.1.30065.4.1.1.4.1.2
      name: bgp.peer.last_update.elapsed
      syntax: Gauge32
      metric: gauge

ARISTA-BGP4V2-MIB::aristaBgp4V2PeerConfiguredTimersEntry:
  augments: ARISTA-BGP4V2-MIB::aristaBgp4V2PeerEntry
  attributes:
    aristaBgp4V2PeerConnectRetryInterval:
      oid: .1.3.6.1.4.1.30065.4.1.1.5.1.1
      name: bgp.peer.connect_retry.config.interval
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2PeerHoldTimeConfigured:
      oid: .1.3.6.1.4.1.30065.4.1.1.5.1.2
      name: bgp.peer.hold_time.config.interval
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2PeerKeepAliveConfigured:
      oid: .1.3.6.1.4.1.30065.4.1.1.5.1.3
      name: bgp.peer.keep_alive.config.interval
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2PeerMinASOrigInterval:
      oid: .1.3.6.1.4.1.30065.4.1.1.5.1.4
      name: bgp.peer.min_as_origin.config.interval
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2PeerMinRouteAdverInterval:
      oid: .1.3.6.1.4.1.30065.4.1.1.5.1.5
      name: bgp.peer.min_route_advert.config.interval
      syntax: Unsigned32
      metric: gauge

ARISTA-BGP4V2-MIB::aristaBgp4V2PeerNegotiatedTimersEntry:
  augments: ARISTA-BGP4V2-MIB::aristaBgp4V2PeerEntry
  attributes:
    aristaBgp4V2PeerHoldTime:
      oid: .1.3.6.1.4.1.30065.4.1.1.6.1.1
      name: bgp.peer.hold_time.interval
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2PeerKeepAlive:
      oid: .1.3.6.1.4.1.30065.4.1.1.6.1.2
      name: bgp.peer.keep_alive.interval
      syntax: Unsigned32
      metric: gauge

ARISTA-BGP4V2-MIB::aristaBgp4V2PeerCountersEntry:
  attributes:
    aristaBgp4V2PeerFsmEstablishedTransitions:
      oid: .1.3.6.1.4.1.30065.4.1.1.7.1.5
      name: bgp.peer.fsm.established.transitions
      syntax: Counter32
      metric: counter

CISCO-BGP4-MIB::cbgpPeerEntry:
  attributes:
    cbgpPeerPrefixAccepted:
      oid: .1.3.6.1.4.1.9.9.187.1.2.1.1.1
      name: bgp.peer.prefixes.accept
      syntax: Counter32
      metric: counter
    cbgpPeerPrefixDenied:
      oid: .1.3.6.1.4.1.9.9.187.1.2.1.1.2
      name: bgp.peer.prefixes.deny
      syntax: Counter32
      metric: counter
    cbgpPeerPrefixLimit:
      oid: .1.3.6.1.4.1.9.9.187.1.2.1.1.3
      name: bgp.peer.prefixes.max
      syntax: Unsigned32
      metric: gauge
    cbgpPeerPrefixAdvertised:
      oid: .1.3.6.1.4.1.9.9.187.1.2.1.1.4
      name: bgp.peer.prefixes.advert
      syntax: Counter32
      metric: counter
    cbgpPeerPrefixSuppressed:
      oid: .1.3.6.1.4.1.9.9.187.1.2.1.1.5
      name: bgp.peer.prefixes.suppress
      syntax: Counter32
      metric: counter
    cbgpPeerPrefixWithdrawn:
      oid: .1.3.6.1.4.1.9.9.187.1.2.1.1.6
      name: bgp.peer.prefixes.withdraw
      syntax: Counter32
      metric: counter
    cbgpPeerLastErrorTxt:
      oid: .1.3.6.1.4.1.9.9.187.1.2.1.1.7
      name: bgp.peer.last_error.msg
      syntax: DisplayString # SnmpAdminString

CISCO-BGP4-MIB::cbgpPeer2Entry:
  attributes:
    cbgpPeer2LastError:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.17
      name: bgp.peer.last_error.octets
      syntax: OctetString
    cbgpPeer2FsmEstablishedTransitions:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.18
      name: bgp.peer.fsm.established.transitions
      syntax: Counter32
      metric: counter
    cbgpPeer2FsmEstablishedTime:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.19
      name: bgp.peer.fsm.established.duration
      syntax: Gauge32
      metric: gauge
    cbgpPeer2ConnectRetryInterval:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.20
      name: bgp.peer.connect_retry.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2HoldTime:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.21
      name: bgp.peer.hold_time.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2KeepAlive:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.22
      name: bgp.peer.keep_alive.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2HoldTimeConfigured:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.23
      name: bgp.peer.hold_time.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2KeepAliveConfigured:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.24
      name: bgp.peer.keep_alive.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2MinASOriginationInterval:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.25
      name: bgp.peer.min_as_origin.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2MinRouteAdvertisementInterval:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.26
      name: bgp.peer.min_route_advert.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2InUpdateElapsedTime:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.27
      name: bgp.peer.last_update.elapsed
      syntax: Gauge32
      metric: gauge
    cbgpPeer2LastErrorTxt:
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.28
      name: bgp.peer.last_error.msg
      syntax: DisplayString # SnmpAdminString

CISCO-BGP4-MIB::cbgpPeer2AddrFamilyPrefixEntry:
  index:
    - type: Integer
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.1
      name: bgp.peer.remote.ip.type.id # cbgpPeer2Type
      syntax: skip
    - type: OctetString
      oid: .1.3.6.1.4.1.9.9.187.1.2.5.1.2
      name: bgp.peer.remote.ip.addr # cbgpPeer2RemoteAddr
      syntax: IpAddressNoSuffix
    - type: Integer
      oid: .1.3.6.1.4.1.9.9.187.1.2.7.1.1
      name: bgp.afi # cbgpPeer2AddrFamilyAfi
      syntax: InetAddressType
    - type: Integer
      oid: .1.3.6.1.4.1.9.9.187.1.2.7.1.2
      name: bgp.safi # cbgpPeer2AddrFamilySafi
      syntax: IanaSafi
  attributes:
    cbgpPeer2AcceptedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.8.1.1
      name: bgp.peer.prefixes.accept
      syntax: Counter32
      metric: counter
    cbgpPeer2DeniedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.8.1.2
      name: bgp.peer.prefixes.deny
      syntax: Counter32
      metric: counter
    cbgpPeer2PrefixAdminLimit:
      oid: .1.3.6.1.4.1.9.9.187.1.2.8.1.3
      name: bgp.peer.prefixes.max
      syntax: Unsigned32
      metric: gauge
    cbgpPeer2AdvertisedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.8.1.6
      name: bgp.peer.prefixes.advert
      syntax: Counter32
      metric: counter
    cbgpPeer2SuppressedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.8.1.7
      name: bgp.peer.prefixes.suppress
      syntax: Counter32
      metric: counter
    cbgpPeer2WithdrawnPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.8.1.8
      name: bgp.peer.prefixes.withdraw
      syntax: Counter32
      metric: counter

CISCO-BGP4-MIB::cbgpPeer3Entry:
  attributes:
    cbgpPeer3LastError:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.19
      name: bgp.peer.last_error.octets
      syntax: OctetString
    cbgpPeer3FsmEstablishedTransitions:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.20
      name: bgp.peer.fsm.established.transitions
      syntax: Counter32
      metric: counter
    cbgpPeer3FsmEstablishedTime:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.21
      name: bgp.peer.fsm.established.duration
      syntax: Gauge32
      metric: gauge
    cbgpPeer3ConnectRetryInterval:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.22
      name: bgp.peer.connect_retry.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer3HoldTime:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.23
      name: bgp.peer.hold_time.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer3KeepAlive:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.24
      name: bgp.peer.keep_alive.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer3HoldTimeConfigured:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.25
      name: bgp.peer.hold_time.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer3KeepAliveConfigured:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.26
      name: bgp.peer.keep_alive.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer3MinASOriginationInterval:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.27
      name: bgp.peer.min_as_origin.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer3MinRouteAdvertisementInterval:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.28
      name: bgp.peer.min_route_advert.config.interval
      syntax: Unsigned32
      metric: gauge
    cbgpPeer3InUpdateElapsedTime:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.29
      name: bgp.peer.last_update.elapsed
      syntax: Gauge32
      metric: gauge
    cbgpPeer3LastErrorTxt:
      oid: .1.3.6.1.4.1.9.9.187.1.2.9.1.30
      name: bgp.peer.last_error.msg
      syntax: DisplayString # SnmpAdminString

CUMULUS-BGPUN-MIB::bgpPeerEntry:
  attributes:
    bgpPeerLastError:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.14
      name: bgp.peer.last_error.octets
      syntax: OctetString
    bgpPeerFsmEstablishedTransitions:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.15
      name: bgp.peer.fsm.established.transitions
      syntax: Counter32
      metric: counter
    bgpPeerFsmEstablishedTime:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.16
      name: bgp.peer.fsm.established.duration
      syntax: Gauge32
      metric: gauge
    bgpPeerConnectRetryInterval:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.17
      name: bgp.peer.connect_retry.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerHoldTime:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.18
      name: bgp.peer.hold_time.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerKeepAlive:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.19
      name: bgp.peer.keep_alive.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerHoldTimeConfigured:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.20
      name: bgp.peer.hold_time.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerKeepAliveConfigured:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.21
      name: bgp.peer.keep_alive.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerMinASOriginationInterval:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.22
      name: bgp.peer.min_as_origin.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerMinRouteAdvertisementInterval:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.23
      name: bgp.peer.min_route_advert.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerInUpdateElapsedTime:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.24
      name: bgp.peer.last_update.elapsed
      syntax: Gauge32
      metric: gauge
    bgpPeerIface:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.25
      name: cumulus.bgpPeerIface
      syntax: DisplayString
    bgpPeerDesc:
      oid: .1.3.6.1.4.1.40310.4.3.1.1.26
      name: cumulus.bgpPeerDesc
      syntax: DisplayString

CUMULUS-BGPVRF-MIB::bgpPeerEntry:
  index:
    - type: Integer
      oid: .1.3.6.1.4.1.40310.7.3.1.1.28
      name: cumulus.bgpPeerIdType
      syntax: EnumInteger
    - type: Integer
      oid: .1.3.6.1.4.1.40310.7.3.1.1.27
      name: cumulus.bgpPeerIfindex
      syntax: IntegerAsID
  attributes:
    bgpPeerLastError:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.14
      name: bgp.peer.last_error.octets
      syntax: OctetString
    bgpPeerFsmEstablishedTransitions:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.15
      name: bgp.peer.fsm.established.transitions
      syntax: Counter32
      metric: counter
    bgpPeerFsmEstablishedTime:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.16
      name: bgp.peer.fsm.established.duration
      syntax: Gauge32
      metric: gauge
    bgpPeerConnectRetryInterval:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.17
      name: bgp.peer.connect_retry.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerHoldTime:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.18
      name: bgp.peer.hold_time.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerKeepAlive:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.19
      name: bgp.peer.keep_alive.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerHoldTimeConfigured:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.20
      name: bgp.peer.hold_time.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerKeepAliveConfigured:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.21
      name: bgp.peer.keep_alive.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerMinRouteAdvertisementInterval:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.23
      name: bgp.peer.min_route_advert.config.interval
      syntax: Unsigned32
      metric: gauge
    bgpPeerInUpdateElapsedTime:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.24
      name: bgp.peer.last_update.elapsed
      syntax: Gauge32
      metric: gauge
    bgpPeerIface:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.25
      name: cumulus.bgpPeerIface
      syntax: DisplayString
    bgpPeerDesc:
      oid: .1.3.6.1.4.1.40310.7.3.1.1.26
      name: cumulus.bgpPeerDesc
      syntax: DisplayString
```

#### Metric: `network.bgp.`

This metric is [recommended].

| Name           | Instrument Type | Unit (UCUM) | Description | Stability                                                      | Entity Associations |
|----------------|-----------------|-------------|-------------|----------------------------------------------------------------|---------------------|
| `network.bgp.` | Counter         | ``          |             | ![Development](https://img.shields.io/badge/-development-blue) | `network.bgp.peer`  |
| ``             |                 | ``          |             |                                                                |                     |

**Attributes:**

| Key                               | Stability                                                           | Value Type | Description                                                                                                                                                                                                     | Example Values        |
|-----------------------------------|---------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| `network.bgp.local.router_id`     | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.bgp.peer.remote.address` | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.id`                  | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.name`                | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.io.direction`            | ![Release Candidate](https://img.shields.io/badge/-rc-mediumorchid) | string     | The direction of traffic from the perspective of the observing host's physical or virtual network interface. It should not be used to represent the logical direction of a stateful connection or network flow. | `receive`; `transmit` |

#### Metric: `network.bgp.`

This metric is [recommended].

| Name           | Instrument Type | Unit (UCUM) | Description | Stability                                                      | Entity Associations |
|----------------|-----------------|-------------|-------------|----------------------------------------------------------------|---------------------|
| `network.bgp.` | Counter         | ``          |             | ![Development](https://img.shields.io/badge/-development-blue) | `network.bgp.peer`  |
| ``             |                 | ``          |             |                                                                |                     |

**Attributes:**

| Key                               | Stability                                                           | Value Type | Description                                                                                                                                                                                                     | Example Values        |
|-----------------------------------|---------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| `network.bgp.local.router_id`     | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.bgp.peer.remote.address` | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.id`                  | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.vrf.name`                | ![Development](https://img.shields.io/badge/-development-blue)      | string     |                                                                                                                                                                                                                 | ``; ``                |
| `network.io.direction`            | ![Release Candidate](https://img.shields.io/badge/-rc-mediumorchid) | string     | The direction of traffic from the perspective of the observing host's physical or virtual network interface. It should not be used to represent the logical direction of a stateful connection or network flow. | `receive`; `transmit` |






## `bgp.path.`

### attributes

| Role        | Key            | Stability                                                      | Requirement Level | Value Type | Description | Example Values |
|-------------|----------------|----------------------------------------------------------------|-------------------|------------|-------------|----------------|
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |

```yaml
BGP4-MIB::bgp4PathAttrEntry:
  index:
    - type: IpAddress
      oid: .1.3.6.1.2.1.15.6.1.3
      name: bgp.path_attr.ip.subnet.prefix
      syntax: IpAddressNoSuffix
    - type: Integer32
      oid: .1.3.6.1.2.1.15.6.1.2
      name: bgp.path_attr.ip.subnet.mask_size
      syntax: Integer32
    - type: IpAddress
      oid: .1.3.6.1.2.1.15.6.1.1
      name: bgp.path_attr.peer.ip.addr
      syntax: IpAddressNoSuffix
  attributes:
    bgp4PathAttrOrigin:
      oid: .1.3.6.1.2.1.15.6.1.4
      name: bgp.path_attr.origin
      syntax: EnumInteger
    bgp4PathAttrASPathSegment:
      oid: .1.3.6.1.2.1.15.6.1.5
      name: bgp.path_attr.as_path.segment
      syntax: OctetString
    bgp4PathAttrNextHop:
      oid: .1.3.6.1.2.1.15.6.1.6
      name: bgp.path_attr.next_hop.ip.addr
      syntax: IpAddressNoSuffix
    bgp4PathAttrMultiExitDisc:
      oid: .1.3.6.1.2.1.15.6.1.7
      name: bgp.path_attr.multi_exit_disc
      syntax: Integer32
      metric: gauge
    bgp4PathAttrLocalPref:
      oid: .1.3.6.1.2.1.15.6.1.8
      name: bgp.path_attr.local_pref
      syntax: Integer32
      metric: gauge
    bgp4PathAttrAtomicAggregate:
      oid: .1.3.6.1.2.1.15.6.1.9
      name: bgp.path_attr.atomic_aggregate
      syntax: EnumInteger
    bgp4PathAttrAggregatorAS:
      oid: .1.3.6.1.2.1.15.6.1.10
      name: bgp.path_attr.aggregator.as.asn
      syntax: IntegerAsID
    bgp4PathAttrAggregatorAddr:
      oid: .1.3.6.1.2.1.15.6.1.11
      name: bgp.path_attr.aggregator.ip.addr
      syntax: IpAddressNoSuffix
    bgp4PathAttrCalcLocalPref:
      oid: .1.3.6.1.2.1.15.6.1.12
      name: bgp.path_attr.local_pref_calc
      syntax: Integer32
      metric: gauge
    bgp4PathAttrBest:
      oid: .1.3.6.1.2.1.15.6.1.13
      name: bgp.path_attr.best
      syntax: EnumInteger
    bgp4PathAttrUnknown:
      oid: .1.3.6.1.2.1.15.6.1.14
      name: bgp.path_attr.unknown
      syntax: OctetString

BGP4-V2-MIB-JUNIPER::jnxBgpM2PathAttrEntry:
  index:
    - type: Unsigned32
      oid: .1.3.6.1.4.1.2636.5.1.1.3.1.1.8
      name: bgp.nlri.path_attr.index # jnxBgpM2PathAttrIndex
      syntax: UnsignedAsID
  attributes:
    jnxBgpM2PathAttrOrigin:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.1
      name: bgp.nlri.path_attr.origin.type
      syntax: EnumInteger
    jnxBgpM2PathAttrNextHop:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.3
      name: bgp.nlri.path_attr.next_hop.ip.addr
      syntax: IpAddressNoSuffix
    jnxBgpM2PathAttrMed:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.5
      name: bgp.nlri.path_attr.med
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PathAttrLocalPref:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.7
      name: bgp.nlri.path_attr.local_pref
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PathAttrAtomicAggregate:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.8
      name: bgp.nlri.path_attr.atomic_aggregate
      syntax: TruthValue
    jnxBgpM2PathAttrAggregatorAS:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.9
      name: bgp.aggregator.as.asn
      syntax: UnsignedAsID
    jnxBgpM2PathAttrAggregatorAddr:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.10
      name: bgp.aggregator.ip.addr
      syntax: IpAddressNoSuffix
    jnxBgpM2AsPathCalcLength:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.11
      name: bgp.as_path.hop_count
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2AsPathString:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.12
      name: bgp.as_path.path
      syntax: DisplayString # SnmpAdminString
    jnxBgpM2AsPathIndex:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.4.1.13
      name: bgp.as_path.index
      syntax: UnsignedAsID

BGP4-V2-MIB-JUNIPER::jnxBgpM2AsPath4byteEntry:
  augments: BGP4-V2-MIB-JUNIPER::jnxBgpM2PathAttrEntry
  attributes:
    jnxBgpM2AsPath4byteAggregatorAS:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.5.1.2
      name: bgp.aggregator.as.asn
      syntax: UnsignedAsID
      overrides:
              attribute: jnxBgpM2PathAttrAggregatorAS
    jnxBgpM2AsPath4byteCalcLength:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.5.1.3
      name: bgp.as_path.hop_count
      syntax: Unsigned32
      metric: gauge
      overrides:
              attribute: jnxBgpM2AsPathCalcLength
    jnxBgpM2AsPath4byteString:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.5.1.4
      name: bgp.as_path.path
      syntax: DisplayString # SnmpAdminString
      overrides:
              attribute: jnxBgpM2AsPathString
    jnxBgpM2AsPath4byteIndex:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.5.1.5
      name: bgp.as_path.index
      syntax: UnsignedAsID
      overrides:
              attribute: jnxBgpM2AsPathIndex

BGP4-V2-MIB-JUNIPER::jnxBgpM2PathAttrOriginatorIdEntry:
  augments: BGP4-V2-MIB-JUNIPER::jnxBgpM2PathAttrEntry
  attributes:
    jnxBgpM2PathAttrOriginatorId:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.8.1.2796.1.1.1
      name: bgp.nlri.path_attr.origin.id
      syntax: IpAddressAsID

BGP4-V2-MIB-JUNIPER::jnxBgpM2LinkLocalNextHopEntry:
  augments: BGP4-V2-MIB-JUNIPER::jnxBgpM2PathAttrEntry
  attributes:
    jnxBgpM2LinkLocalNextHop:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.8.1.2545.1.2
      name: bgp.nlri.path_attr.link_local.next_hop.ip.addr
      syntax: IpAddressNoSuffix

CUMULUS-BGPUN-MIB::bgp4PathAttrEntry:
  index:
    - type: OctetString
      oid: .1.3.6.1.4.1.40310.4.5.1.3
      name: bgp.path_attr.ip.subnet.prefix
      syntax: IpAddressNoSuffix
    - type: Integer32
      oid: .1.3.6.1.4.1.40310.4.5.1.2
      name: bgp.path_attr.ip.subnet.mask_size
      syntax: Integer32
    - type: OctetString
      oid: .1.3.6.1.4.1.40310.4.5.1.1
      name: bgp.path_attr.peer.ip.addr
      syntax: IpAddressNoSuffix
  attributes:
    bgp4PathAttrOrigin:
      oid: .1.3.6.1.4.1.40310.4.5.1.4
      name: bgp.path_attr.origin
      syntax: EnumInteger
    bgp4PathAttrASPathSegment:
      oid: .1.3.6.1.4.1.40310.4.5.1.5
      name: bgp.path_attr.as_path.segment
      syntax: OctetString
    bgp4PathAttrNextHop:
      oid: .1.3.6.1.4.1.40310.4.5.1.6
      name: bgp.path_attr.next_hop.ip.addr
      syntax: IpAddressNoSuffix
    bgp4PathAttrMultiExitDisc:
      oid: .1.3.6.1.4.1.40310.4.5.1.7
      name: bgp.path_attr.multi_exit_disc
      syntax: Integer32
      metric: gauge
    bgp4PathAttrLocalPref:
      oid: .1.3.6.1.4.1.40310.4.5.1.8
      name: bgp.path_attr.local_pref
      syntax: Integer32
      metric: gauge
    bgp4PathAttrAtomicAggregate:
      oid: .1.3.6.1.4.1.40310.4.5.1.9
      name: bgp.path_attr.atomic_aggregate
      syntax: EnumInteger
    bgp4PathAttrAggregatorAS:
      oid: .1.3.6.1.4.1.40310.4.5.1.10
      name: bgp.path_attr.aggregator.as.asn
      syntax: IntegerAsID
    bgp4PathAttrAggregatorAddr:
      oid: .1.3.6.1.4.1.40310.4.5.1.11
      name: bgp.path_attr.aggregator.ip.addr
      syntax: IpAddressNoSuffix
    bgp4PathAttrCalcLocalPref:
      oid: .1.3.6.1.4.1.40310.4.5.1.12
      name: bgp.path_attr.local_pref_calc
      syntax: Integer32
      metric: gauge
    bgp4PathAttrBest:
      oid: .1.3.6.1.4.1.40310.4.5.1.13
      name: bgp.path_attr.best
      syntax: EnumInteger
    bgp4PathAttrUnknown:
      oid: .1.3.6.1.4.1.40310.4.5.1.14
      name: bgp.path_attr.unknown
      syntax: OctetString

CUMULUS-BGPVRF-MIB::bgp4PathAttrEntry:
  index:
    - type: OctetString
      oid: .1.3.6.1.4.1.40310.7.5.1.3
      name: bgp.path_attr.ip.subnet.prefix
      syntax: IpAddressNoSuffix
    - type: Integer32
      oid: .1.3.6.1.4.1.40310.7.5.1.2
      name: bgp.path_attr.ip.subnet.mask_size
      syntax: Integer32
    - type: OctetString
      oid: .1.3.6.1.4.1.40310.7.5.1.1
      name: bgp.path_attr.peer.ip.addr
      syntax: IpAddressNoSuffix
  attributes:
    bgp4PathAttrOrigin:
      oid: .1.3.6.1.4.1.40310.7.5.1.4
      name: bgp.path_attr.origin
      syntax: EnumInteger
    bgp4PathAttrASPathSegment:
      oid: .1.3.6.1.4.1.40310.7.5.1.5
      name: bgp.path_attr.as_path.segment
      syntax: OctetString
    bgp4PathAttrNextHop:
      oid: .1.3.6.1.4.1.40310.7.5.1.6
      name: bgp.path_attr.next_hop.ip.addr
      syntax: IpAddressNoSuffix
    bgp4PathAttrMultiExitDisc:
      oid: .1.3.6.1.4.1.40310.7.5.1.7
      name: bgp.path_attr.multi_exit_disc
      syntax: Integer32
      metric: gauge
    bgp4PathAttrLocalPref:
      oid: .1.3.6.1.4.1.40310.7.5.1.8
      name: bgp.path_attr.local_pref
      syntax: Integer32
      metric: gauge
    bgp4PathAttrAtomicAggregate:
      oid: .1.3.6.1.4.1.40310.7.5.1.9
      name: bgp.path_attr.atomic_aggregate
      syntax: EnumInteger
    bgp4PathAttrAggregatorAS:
      oid: .1.3.6.1.4.1.40310.7.5.1.10
      name: bgp.path_attr.aggregator.as.asn
      syntax: IntegerAsID
    bgp4PathAttrAggregatorAddr:
      oid: .1.3.6.1.4.1.40310.7.5.1.11
      name: bgp.path_attr.aggregator.ip.addr
      syntax: IpAddressNoSuffix
    bgp4PathAttrCalcLocalPref:
      oid: .1.3.6.1.4.1.40310.7.5.1.12
      name: bgp.path_attr.local_pref_calc
      syntax: Integer32
      metric: gauge
    bgp4PathAttrBest:
      oid: .1.3.6.1.4.1.40310.7.5.1.13
      name: bgp.path_attr.best
      syntax: EnumInteger
    bgp4PathAttrUnknown:
      oid: .1.3.6.1.4.1.40310.7.5.1.14
      name: bgp.path_attr.unknown
      syntax: OctetString
```

## `bgp.prefix.`

### attributes

| Role        | Key            | Stability                                                      | Requirement Level | Value Type | Description | Example Values |
|-------------|----------------|----------------------------------------------------------------|-------------------|------------|-------------|----------------|
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |

```yaml
BGP4-V2-MIB-JUNIPER::jnxBgpM2PrefixCountersEntry:
  index:
    - type: Unsigned32
      oid: .1.3.6.1.4.1.2636.5.1.1.2.1.1.1.14
      name: bgp.peer.index # jnxBgpM2PeerIndex
      syntax: UnsignedAsID
    - type: Integer
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.2.1.1
      name: bgp.afi # jnxBgpM2PrefixCountersAfi
      syntax: InetAddressType
    - type: Integer
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.2.1.2
      name: bgp.safi # jnxBgpM2PrefixCountersSafi
      syntax: IanaSafi
  attributes:
    jnxBgpM2PrefixInPrefixes:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.2.1.7
      name: bgp.prefixes.in
      syntax: Gauge32
      metric: gauge
    jnxBgpM2PrefixInPrefixesAccepted:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.2.1.8
      name: bgp.prefixes.accept.in
      syntax: Gauge32
      metric: gauge
    jnxBgpM2PrefixInPrefixesRejected:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.2.1.9
      name: bgp.prefixes.reject.in
      syntax: Gauge32
      metric: gauge
    jnxBgpM2PrefixOutPrefixes:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.2.1.10
      name: bgp.prefixes.out
      syntax: Gauge32
      metric: gauge
    jnxBgpM2PrefixInPrefixesActive:
      oid: .1.3.6.1.4.1.2636.5.1.1.2.6.2.1.11
      name: bgp.prefixes.active.in
      syntax: Gauge32
      metric: gauge

ARISTA-BGP4V2-MIB::aristaBgp4V2PrefixGaugesEntry:
  index:
    - type: Unsigned32
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.1
      name: bgp.peer.index # aristaBgp4V2PeerInstance
      syntax: UnsignedAsID
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.4
      name: bgp.peer.remote.ip.type.id # aristaBgp4V2PeerRemoteAddrType
      syntax: skip
    - type: OctetString
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.5
      name: bgp.peer.remote.ip.addr # aristaBgp4V2PeerRemoteAddr
      syntax: IpAddressNoSuffix
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.8.1.1
      name: bgp.afi # aristaBgp4V2PrefixGaugesAfi
      syntax: EnumInteger
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.8.1.2
      name: bgp.safi # aristaBgp4V2PrefixGaugesSafi
      syntax: IanaSafi
  attributes:
    aristaBgp4V2PrefixInPrefixes:
      oid: .1.3.6.1.4.1.30065.4.1.1.8.1.3
      name: bgp.prefixes.in
      syntax: Gauge32
      metric: gauge
    aristaBgp4V2PrefixInPrefixesAccepted:
      oid: .1.3.6.1.4.1.30065.4.1.1.8.1.4
      name: bgp.prefixes.accept.in
      syntax: Gauge32
      metric: gauge
    aristaBgp4V2PrefixOutPrefixes:
      oid: .1.3.6.1.4.1.30065.4.1.1.8.1.5
      name: bgp.prefixes.out
      syntax: Gauge32
      metric: gauge

CISCO-BGP4-MIB::cbgpPeerAddrFamilyPrefixEntry:
  index:
    - type: IpAddress
      oid: .1.3.6.1.2.1.15.3.1.7
      name: bgp.peer.remote.ip.addr # bgpPeerRemoteAddr
      syntax: IpAddressNoSuffix
    - type: Integer
      oid: .1.3.6.1.4.1.9.9.187.1.2.3.1.1
      name: bgp.afi # cbgpPeerAddrFamilyAfi
      syntax: InetAddressType
    - type: Integer
      oid: .1.3.6.1.4.1.9.9.187.1.2.3.1.2
      name: bgp.safi # cbgpPeerAddrFamilySafi
      syntax: IanaSafi
  attributes:
    cbgpPeerAcceptedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.4.1.1
      name: bgp.peer.prefixes.accept
      syntax: Counter32
      metric: counter
    cbgpPeerDeniedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.4.1.2
      name: bgp.peer.prefixes.deny
      syntax: Counter32
      metric: counter
    cbgpPeerPrefixAdminLimit:
      oid: .1.3.6.1.4.1.9.9.187.1.2.4.1.3
      name: bgp.peer.prefixes.max
      syntax: Unsigned32
      metric: gauge
    cbgpPeerAdvertisedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.4.1.6
      name: bgp.peer.prefixes.advert
      syntax: Counter32
      metric: counter
    cbgpPeerSuppressedPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.4.1.7
      name: bgp.peer.prefixes.suppress
      syntax: Counter32
      metric: counter
    cbgpPeerWithdrawnPrefixes:
      oid: .1.3.6.1.4.1.9.9.187.1.2.4.1.8
      name: bgp.peer.prefixes.withdraw
      syntax: Counter32
      metric: counter

```

## `bgp.nlri.`

### attributes

| Role        | Key            | Stability                                                      | Requirement Level | Value Type | Description | Example Values |
|-------------|----------------|----------------------------------------------------------------|-------------------|------------|-------------|----------------|
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |

```yaml
BGP4-V2-MIB-JUNIPER::jnxBgpM2NlriEntry:
  index:
    - type: Unsigned32
      oid: .1.3.6.1.4.1.2636.5.1.1.2.1.1.1.14
      name: bgp.peer.index # jnxBgpM2PeerIndex
      syntax: UnsignedAsID
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.2
      name: bgp.afi # jnxBgpM2NlriAfi
      syntax: InetAddressType
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.3
      name: bgp.safi # jnxBgpM2NlriSafi
      syntax: IanaSafi
    - type: OctetString
      oid: .1.3.6.1.4.1.2636.5.1.1.3.1.1.4
      name: bgp.nlri.ip.subnet.prefix # jnxBgpM2NlriPrefix
      syntax: IpAddressNoSuffix
    - type: Unsigned32
      oid: .1.3.6.1.4.1.2636.5.1.1.3.1.1.5
      name: bgp.nlri.ip.subnet.mask_size # jnxBgpM2NlriPrefixLen
      syntax: Unsigned32
    - type: Unsigned32
      oid: .1.3.6.1.4.1.2636.5.1.1.3.1.1.1
      name: bgp.nlri.index # jnxBgpM2NlriIndex
      syntax: UnsignedAsID
  attributes:
    jnxBgpM2NlriBest:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.1.1.6
      name: bgp.nlri.best
      syntax: TruthValue
    jnxBgpM2NlriCalcLocalPref:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.1.1.7
      name: bgp.nlri.local_pref_calc
      syntax: Unsigned32
      metric: gauge
    jnxBgpM2PathAttrIndex:
      oid: .1.3.6.1.4.1.2636.5.1.1.3.1.1.8
      tag: true
      name: bgp.nlri.path_attr.index
      syntax: UnsignedAsID

ARISTA-BGP4V2-MIB::aristaBgp4V2NlriEntry:
  index:
    - type: Unsigned32
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.1
      name: bgp.peer.index # aristaBgp4V2PeerInstance
      syntax: UnsignedAsID
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.2
      name: bgp.afi # aristaBgp4V2NlriAfi
      syntax: EnumInteger
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.3
      name: bgp.safi # aristaBgp4V2NlriSafi
      syntax: IanaSafi
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.4
      name: bgp.nlri.ip.subnet.type.id # aristaBgp4V2NlriPrefixType
      syntax: skip
    - type: OctetString
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.5
      name: bgp.nlri.ip.subnet.prefix # aristaBgp4V2NlriPrefix
      syntax: IpAddressNoSuffix
    - type: Unsigned32
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.6
      name: bgp.nlri.ip.subnet.mask_size # aristaBgp4V2NlriPrefixLen
      syntax: Unsigned32
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.4
      name: bgp.peer.remote.ip.type.id # aristaBgp4V2PeerRemoteAddrType
      syntax: skip
    - type: OctetString
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.5
      name: bgp.peer.remote.ip.addr # aristaBgp4V2PeerRemoteAddr
      syntax: IpAddressNoSuffix
    - type: Unsigned32
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.1
      name: bgp.nlri.index # aristaBgp4V2NlriIndex
      syntax: UnsignedAsID
  attributes:
    aristaBgp4V2NlriBest:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.7
      name: bgp.nlri.best
      syntax: TruthValue
    aristaBgp4V2NlriCalcLocalPref:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.8
      name: bgp.nlri.local_pref_calc
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2NlriOrigin:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.9
      name: bgp.nlri.path_attr.origin.type
      syntax: EnumInteger
    aristaBgp4V2NlriNextHopAddr:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.11
      name: bgp.nlri.path_attr.next_hop.ip.addr
      syntax: IpAddressNoSuffix
    aristaBgp4V2NlriLinkLocalNextHopAddr:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.13
      name: bgp.nlri.path_attr.link_local.next_hop.ip.addr
      syntax: IpAddressNoSuffix
    aristaBgp4V2NlriLocalPref:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.15
      name: bgp.nlri.path_attr.local_pref
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2NlriMed:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.17
      name: bgp.nlri.path_attr.med
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2NlriAtomicAggregate:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.18
      name: bgp.nlri.path_attr.atomic_aggregate
      syntax: TruthValue
    aristaBgp4V2NlriAggregatorAS:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.20
      name: bgp.aggregator.as.asn
      syntax: UnsignedAsID
    aristaBgp4V2NlriAggregatorAddr:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.21
      name: bgp.aggregator.ip.addr
      syntax: IpAddressNoSuffix
    aristaBgp4V2NlriAsPathCalcLength:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.22
      name: bgp.as_path.hop_count
      syntax: Unsigned32
      metric: gauge
    aristaBgp4V2NlriAsPathString:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.23
      name: bgp.as_path.path
      syntax: DisplayString # SnmpAdminString
    aristaBgp4V2NlriAsPath:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.24
      name: bgp.as_path.raw
      syntax: OctetString
    aristaBgp4V2NlriPathAttrUnknown:
      oid: .1.3.6.1.4.1.30065.4.1.1.9.1.25
      name: bgp.as_path.attr_unk
      syntax: OctetString

ARISTA-BGP4V2-MIB::aristaBgp4V2PrefixEvpnNlriGaugesEntry:
  index:
    - type: Unsigned32
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.1
      name: bgp.peer.index # aristaBgp4V2PeerInstance
      syntax: UnsignedAsID
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.4
      name: bgp.peer.remote.ip.type.id # aristaBgp4V2PeerRemoteAddrType
      syntax: skip
    - type: OctetString
      oid: .1.3.6.1.4.1.30065.4.1.1.2.1.5
      name: bgp.peer.remote.ip.addr # aristaBgp4V2PeerRemoteAddr
      syntax: IpAddressNoSuffix
    - type: Integer
      oid: .1.3.6.1.4.1.30065.4.1.1.11.1.1
      name: bgp.evpn_nlri.type # aristaBgp4V2PrefixGaugesNlri
      syntax: EnumInteger
  attributes:
    aristaBgp4V2PrefixNlriInPrefixes:
      oid: .1.3.6.1.4.1.30065.4.1.1.11.1.2
      name: bgp.evpn_nlri.prefixes.in
      syntax: Gauge32
      metric: gauge
    aristaBgp4V2PrefixNlriInPrefixesAccepted:
      oid: .1.3.6.1.4.1.30065.4.1.1.11.1.3
      name: bgp.evpn_nlri.prefixes.accept.in
      syntax: Gauge32
      metric: gauge

```









## `bgp.peer.`

### attributes

| Role        | Key            | Stability                                                      | Requirement Level | Value Type | Description | Example Values |
|-------------|----------------|----------------------------------------------------------------|-------------------|------------|-------------|----------------|
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Identity    | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Required`        | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |
| Description | `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue) | `Recommended`     | string     |             | ``; ``         |

`network.bgp.` has the following list of values assigned by the Internet Assigned Numbers Authority (IANA).

| Value | Description | Stability                                                      |
|-------|-------------|----------------------------------------------------------------|
| ``    | (1)         | ![Development](https://img.shields.io/badge/-development-blue) |
| ``    | (2)         | ![Development](https://img.shields.io/badge/-development-blue) |
| ``    | (3)         | ![Development](https://img.shields.io/badge/-development-blue) |

```yaml
```


### metrics

#### Metric: `network.bgp.`

This metric is [recommended].

| Name           | Instrument Type | Unit (UCUM) | Description | Stability                                                      | Entity Associations |
|----------------|-----------------|-------------|-------------|----------------------------------------------------------------|---------------------|
| `network.bgp.` | Counter         | ``          |             | ![Development](https://img.shields.io/badge/-development-blue) | `network.bgp.`      |

**Attributes:**

| Key            | Stability                                                           | Value Type | Description | Example Values |
|----------------|---------------------------------------------------------------------|------------|-------------|----------------|
| `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue)      | string     |             | ``; ``         |
| `network.bgp.` | ![Release Candidate](https://img.shields.io/badge/-rc-mediumorchid) | string     |             | ``; ``         |



### metrics

#### Metric: `network.bgp.`

This metric is [recommended].

| Name           | Instrument Type | Unit (UCUM) | Description | Stability                                                      | Entity Associations |
|----------------|-----------------|-------------|-------------|----------------------------------------------------------------|---------------------|
| `network.bgp.` | Counter         | ``          |             | ![Development](https://img.shields.io/badge/-development-blue) | `network.bgp.`      |

**Attributes:**

| Key            | Stability                                                           | Value Type | Description | Example Values |
|----------------|---------------------------------------------------------------------|------------|-------------|----------------|
| `network.bgp.` | ![Development](https://img.shields.io/badge/-development-blue)      | string     |             | ``; ``         |
| `network.bgp.` | ![Release Candidate](https://img.shields.io/badge/-rc-mediumorchid) | string     |             | ``; ``         |

