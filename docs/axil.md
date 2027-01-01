# AXI4-Lite control

[Overview](../README.md) · [Packet and stream interfaces](native.md)

`anl_tcpip_offload_axil` adds a register interface to the native core. The Ethernet streams, the UDP descriptor ports and the UDP streams are the same. Every TCP connection has its own pair of AXI4-Stream interfaces, `s_axis_tcp0_tx` and `m_axis_tcp0_rx` for connection 0. Leave the streams from number `C_TCP_CONNS` on open.

The 32-bit AXI4-Lite port has 10-bit byte addresses and shares `clk` and `rstn` with the core. AW and W may arrive in either order. Each direction allows one outstanding response. Unaligned, unmapped and forbidden accesses return SLVERR. WSTRB selects individual bytes.

## Starting a session

1. Keep control bit 0 clear. Program station MAC, local IPv4, subnet, gateway, TTL and one or more nonzero receive ports. Network register writes while enabled return SLVERR.
2. Drive the companion MAC station filter from `local_mac_o`. Enable broadcast for ARP. Use `enable_o` to qualify the MAC link. Supply synchronized MAC stream availability on `link_up_i`.
3. Write 7 to control for UDP, ping and acceptance of omitted IPv4 UDP checksums. Use 3 to require a UDP checksum on every received packet.
4. Wait for status bit 1. Reset the application streams with `session_rstn_o`. Make sure disabling or losing the link also resets both MAC queues. Never feed the session reset back into the PHY manager.

Configuration and interrupt causes survive link loss. The packet queues, TCP connections, ARP cache and counters restart with the session. A global reset also restores configuration defaults.

## Using a connection

1. Write the local port. For CONNECT also write the remote address and port. For LISTEN they are filters, and zero accepts every peer.
2. Write the command code to the command register. Bit 31 reads 1 until the core has taken it. The parameters are locked for that time.
3. Watch the state register or the events. `tcp_state_o` and `tcp_events_o` carry the same information for logic.

A command without an active session returns SLVERR, and so does a second command while the first one waits. Codes, states and events are listed in the [native description](native.md#tcp-connections).

## Vivado IP Catalog

The folder `ip/` contains this wrapper as `anadologic.com:ip:anl_tcpip_offload_axil:1.0`. Add it as an IP repository in Vivado. It appears as **AnadoLogic TCP/IP Offload**.

* All interfaces share the clock `clk` and the active-low reset `rstn`. The interrupt is active high and level sensitive. `session_rstn_o` is an active-low reset output in the same clock domain.
* The dialog sets the [generics](native.md#parameters). It shows only the streams of the selected number of connections. Set the clock frequency to the actual rate of `clk`, because it determines all timers.

## Register map

All addresses are hexadecimal offsets.

| Offset | Access | Meaning |
| --- | --- | --- |
| 000 | RO | ID 0x54435001 |
| 004 | RW | Enable bit 0, ping bit 1, accept omitted UDP checksum bit 2. Reset 6 |
| 008, 00C | RW | Station address low 32 and high 16 bits. Reset 02:00:00:00:00:01 |
| 010 | RW | Local IPv4 address, reset 0 |
| 014 | RW | Subnet mask, reset 0xFFFFFF00 |
| 018 | RW | Gateway, reset 0 |
| 01C | RW | Time to live in the low byte, reset 64 |
| 020 | RW | Interrupt enables in bits 28–0, reset 0 |
| 024 | W1C | Event causes in bits 28–0. A new event wins over a simultaneous clear |
| 028 | RO | MAC link bit 0, active session bit 1. Bits 11–8 show the connections with a pending enabled cause |
| 02C | RO | ARP entries in the high half, UDP receive ports in the low half |
| 030 | WO | Write bit 0 to clear the counters. Reads return zero |
| 034 | RO | Connections in bits 7–0, `C_TCP_TX_BUF_LOG2` in 15–8, `C_TCP_RX_BUF_LOG2` in 23–16 |
| 038 | RO | Maximum segment size |
| 040 + 4 × i | RW | UDP receive port i in the low 16 bits. Reset 0 |
| 100 + 4 × i | RO | Counter i, 0 through 30 |
| 200 + 40 × c | | Block of connection c, see below |

The registers 008 to 01C and the UDP ports are writable only while the core is disabled.

| Offset in the block | Access | Meaning |
| --- | --- | --- |
| 00 | RW | Command in bits 1–0. Bit 31 reads 1 while the command waits |
| 04 | RW | Local port |
| 08 | RW | Remote IPv4 address |
| 0C | RW | Remote port |
| 10 | RW | Bit 0: listen again after a connection has ended |
| 14 | RO | State |
| 18 | RO | Address of the peer |
| 1C | RO | Port of the peer |
| 20 | RW | Interrupt enables of the eight connection events, reset 0 |
| 24 | W1C | Causes of the eight connection events |

## Events and counters

Event i increments counter i and latches cause bit i. `irq_o` is high while an enabled cause is pending, in register 024 or in a connection block. Counters wrap modulo 2³². The TCP counters cover all connections.

| i | Event |
| ---: | --- |
| 0 | UDP TX accepted by MAC |
| 1 | Valid UDP RX committed to a slot |
| 2 | Malformed application TX |
| 3 | ARP cache miss |
| 4 | ARP retries exhausted |
| 5 | ARP request sent |
| 6 | ARP reply sent |
| 7 | ICMP echo reply sent |
| 8 | Destination, protocol or port filtered |
| 9 | Malformed or unsupported packet format |
| 10 | Invalid IPv4 header checksum |
| 11 | Invalid UDP checksum or missing checksum under strict policy |
| 12 | Invalid ICMP checksum |
| 13 | UDP or control reply buffer full |
| 14 | Invalid destination or no route |
| 15 | Accepted UDP packet with omitted checksum |
| 16, 17 | TX and RX UDP payload byte totals. No interrupt bits |
| 18 | TCP segment sent |
| 19 | Valid TCP segment received |
| 20 | TCP segment sent again |
| 21 | Fast retransmission after duplicate acknowledgments |
| 22 | Duplicate acknowledgment received |
| 23 | TCP segment received out of order |
| 24 | Invalid TCP checksum |
| 25 | TCP reset sent |
| 26 | TCP reset received that ended a connection |
| 27 | Connection established |
| 28 | Connection failed by timeout, refusal or reset |
| 29, 30 | TX and RX TCP payload byte totals. TX includes retransmissions. No interrupt bits |
