# Native TCP and UDP integration

[Overview](../README.md) · [Register interface](axil.md)

The native entity `anl_tcpip_offload` runs without a processor. Supply one stable clock, network settings and a MAC that transfers complete Ethernet frames. Two shared types, `events_t` and `stats_t`, come from the package `anl_tcpip_pkg`.

## Connecting the MAC

| Signal at the core | Connect to |
| --- | --- |
| `clk` | Free-running MAC application clock |
| `rstn` | Synchronous active-low session reset |
| `s_axis_eth_rx_*` | MAC `m_axis_rx_*` |
| `m_axis_eth_tx_*` | MAC `s_axis_tx_*` |
| `local_mac_i[47:0]` | Same unicast address as MAC `station_i` or `mac_i` |
| `local_ip_i[31:0]` | Static unicast IPv4 address |
| `netmask_i[31:0]`, `gateway_i[31:0]` | Connected subnet mask and optional next hop. Zero gateway disables off-subnet TX. |
| `ports_i[16*C_PORTS-1:0]` | Local UDP destination ports, entry 0 in bits 15–0. A zero entry is inactive. |
| `ttl_i[7:0]` | Nonzero TX time to live, default 64 |
| `ping_enable_i` | Answer unicast ICMP echo requests, default 1 |
| `allow_zero_checksum_i` | Accept IPv4 UDP with omitted checksum, default 1 |
| `clear_stats_i` | Clear counters on the rising edge. Events sampled on this edge count in the new interval. |
| `events_o[28:0]`, `stats_o(0 to 30)` | Event pulses and 32-bit wrapping counters in [register order](axil.md#events-and-counters) |

The first MAC and IP octets are the most significant octets of the configuration values. For example, 192.168.50.12 is `0xC0A8320C`. Enable the broadcast filter of the MAC for ARP. The core supplies both MAC addresses, the EtherType and the complete packet. The MAC adds preamble, padding, FCS and interframe gap.

Hold the configuration stable throughout each session. On reset or link loss, reset the core, the application endpoints and the MAC queues together. All TCP connections are then gone without a message to their peers.

## TCP connections

Every port in this section is a vector with one entry per connection. Connection 0 has the low bits. The table gives the width of one entry. All TCP inputs have inactive defaults, so a design that uses only UDP leaves them open.

| Port | Width | Meaning |
| --- | ---: | --- |
| `tcp_cmd_i`, `tcp_cmd_valid_i`, `tcp_cmd_ready_o` | 2, 1, 1 | Command handshake |
| `tcp_local_port_i` | 16 | Local port, sampled with LISTEN and CONNECT |
| `tcp_remote_ip_i`, `tcp_remote_port_i` | 32, 16 | CONNECT: the peer. LISTEN: zero accepts every peer, another value only this one |
| `tcp_relisten_i` | 1 | High: return to LISTEN after a connection has ended |
| `tcp_state_o` | 4 | State |
| `tcp_peer_ip_o`, `tcp_peer_port_o` | 32, 16 | Peer, valid from SYN-SENT or SYN-RECEIVED until CLOSED |
| `tcp_events_o` | 8 | Pulses of one clock |
| `s_axis_tcp_tx_*` | 32, 4, 1, 1, 1 | Bytes to the peer |
| `m_axis_tcp_rx_*` | 32, 4, 1, 1, 1 | Bytes from the peer |

| Code | Command | Effect |
| ---: | --- | --- |
| 0 | LISTEN | Wait for a peer. Accepted without effect unless the connection is CLOSED |
| 1 | CONNECT | Open a connection. Accepted without effect unless the connection is CLOSED |
| 2 | CLOSE | Send everything in the transmit buffer, then FIN. Reception continues until the peer closes too |
| 3 | ABORT | Send RST and return to CLOSED at once |

The command input is ready again when the last frame of the previous connection has left.

| Code | State | Code | State |
| ---: | --- | ---: | --- |
| 0 | CLOSED | 6 | FIN-WAIT-2 |
| 1 | LISTEN | 7 | CLOSE-WAIT |
| 2 | SYN-SENT | 8 | CLOSING |
| 3 | SYN-RECEIVED | 9 | LAST-ACK |
| 4 | ESTABLISHED | 10 | TIME-WAIT |
| 5 | FIN-WAIT-1 | | |

| Bit | Event | Meaning |
| ---: | --- | --- |
| 0 | CONNECTED | The connection is established |
| 1 | PEER_FIN | The peer sends no more data |
| 2 | CLOSED | The connection has ended, for any reason |
| 3 | RESET_RX | The peer has reset the connection |
| 4 | TIMEOUT | No answer after all attempts, or no way to the peer |
| 5 | REFUSED | The peer has refused an open |
| 6 | RETRANSMIT | A segment was sent again |
| 7 | RX_DROP | Received data was dropped because it was beyond the window or behind a second gap. The peer sends it again |

A server typically holds `tcp_relisten_i` high and issues one LISTEN. It answers PEER_FIN with CLOSE when it has nothing more to send. A client issues CONNECT and waits for CONNECTED or CLOSED. FIN-WAIT-2 has no timeout. Use ABORT if a peer never closes its side.

### Byte streams

TCP carries bytes, not packets. The segment boundaries of the peer mean nothing to the application.

- Byte zero is in bits 7–0. `TKEEP` is contiguous from lane zero. Transfer on a rising edge with `TVALID` and `TREADY` high.
- **Transmit.** Use a partial `TKEEP` only together with `TLAST`. `TLAST` means push: a segment that empties the buffer up to here carries PSH. The core sends as soon as data is buffered and the window of the peer allows it. `TREADY` is low while the buffer is full, and in every state except ESTABLISHED and CLOSE-WAIT.
- **Receive.** A beat carries one to four bytes. The core does not wait for a full word. `TLAST` marks the last byte of a segment with PSH or FIN. Data that is already buffered stays readable after the connection has ended, until the next LISTEN or CONNECT.
- If the application stops reading, the receive window closes and the peer stops. Other connections continue.

Data that arrives behind a gap is kept in the receive buffer and acknowledged at once when the gap closes. The core keeps one such run of bytes. Data behind a second gap is dropped, and so is a FIN behind a gap.

The core keeps sent data until the peer has acknowledged it and repeats it after a timeout or three duplicate acknowledgments. The application is not involved. A connection that ends with TIMEOUT or RESET_RX may have lost the last data in both directions. Only an orderly close by both sides proves that everything arrived.

## UDP datagrams

UDP works exactly as in `anl_udp_offload`.

| Direction | Descriptor handshake | Fields | Payload |
| --- | --- | --- | --- |
| TX | `tx_desc_valid_i`, `tx_desc_ready_o` | `tx_dst_ip_i` (32), `tx_src_port_i`, `tx_dst_port_i`, `tx_length_i` (16 each) | `s_axis_udp_tx_*` |
| RX | `rx_desc_valid_o`, `rx_desc_ready_i` | `rx_src_ip_o` (32), `rx_src_port_o`, `rx_dst_port_o`, `rx_length_o` (16 each) | `m_axis_udp_rx_*` |

1. Transfer a descriptor. The byte count covers only the payload.
2. For lengths 1–1,472 transfer exactly one payload packet ending in TLAST. A zero-length descriptor completes without a data beat.
3. Send the next descriptor when ready. Each direction preserves order. The two directions operate independently.

A malformed mask, an excessive size or a length mismatch causes one rejection when TLAST arrives. RX publishes a datagram only after its length and checksums have been verified. Read datagrams promptly. If both receive slots are occupied, the next datagram for the core waits up to 2,048 cycles and delays TCP reception for that time.

## Parameters

| Generic | Default | Supported values |
| --- | ---: | --- |
| `C_PORTS` | 4 | 1–32 UDP receive ports |
| `C_CLK_HZ` | 100000000 | Clock in Hz, 1,000 to 400,000,000. Use a whole multiple of 1,000 for exact timers |
| `C_ARP_ENTRIES` | 8 | 1–32 |
| `C_ARP_RETRY_MS` | 1000 | 1–5,000 ms between requests |
| `C_ARP_ATTEMPTS` | 3 | 1–16 requests |
| `C_ARP_TTL_SEC` | 120 | 1–65,535 s |
| `C_TCP_CONNS` | 1 | 1–4 connections |
| `C_TCP_MSS` | 1460 | 536–1,460 bytes per segment |
| `C_TCP_TX_BUF_LOG2` | 14 | 11–16. 14 means 16 KiB per connection |
| `C_TCP_RX_BUF_LOG2` | 14 | 11–16. The receive window is at most 65,535 bytes |
| `C_TCP_RTO_MS` | 400 | 10–10,000 ms until the first retransmission |
| `C_TCP_RTO_MAX_MS` | 6400 | Up to 120,000 ms, not below `C_TCP_RTO_MS` |
| `C_TCP_RETRIES` | 8 | 1–15 timeouts without progress until the connection is reset |
| `C_TCP_SYN_RTO_MS` | 1000 | 10–10,000 ms |
| `C_TCP_SYN_RETRIES` | 5 | 1–15 repeated SYN segments |
| `C_TCP_PERSIST_MS` | 500 | 10–60,000 ms until the first probe of a closed window |
| `C_TCP_TIMEWAIT_MS` | 1000 | 0–120,000 ms |
| `C_SIM_ISS` | 0 | Simulation only. A fixed initial sequence number |

Intervals double with every attempt. Keep `C_TCP_RTO_MS` above the delayed acknowledgment of the peer, which is up to 200 ms on Windows. Otherwise single segments are repeated for no reason. A short timeout helps on a direct link to a peer that acknowledges at once.

**Buffer sizes.** A transfer cannot be faster than one buffer per round trip. For full gigabit speed the 16 KiB default allows a round trip of about 140 µs, the 64 KiB maximum about 550 µs. The transmit buffer decides for sending, the receive buffer for receiving.

## Limits

The core is meant for local or dedicated links. It has no congestion control, selective acknowledgment, window scaling, keepalive or measured round-trip time. The initial sequence number is not the keyed hash of RFC 6528. Simultaneous open is not supported. The TIME-WAIT state is shorter than the RFC demands.

After a single loss on the way to the core, the peer repeats one segment and the stream goes on, because the data behind the gap is kept. With 1 of 1,024 frames dropped on purpose, the AXKU3 still received about 500 Mb/s from Windows. Several losses within one window leave more than one gap. The core keeps the data behind the first one only, and the peer has to send the rest again, often after its own timeout of 300 ms. With 1 of 128 frames dropped, about 100 Mb/s remained in each direction. A link that regularly loses frames is no place for this core.

Frames are untagged Ethernet II with IPv4 and a 20-byte header. IP options, fragments, VLAN tags, DHCP, IPv6, multicast and jumbo frames are not supported.
