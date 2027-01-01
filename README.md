# AnadoLogic TCP/IP Offload

**Open TCP connections and move byte streams directly from FPGA logic.** The application issues LISTEN or CONNECT, then reads and writes AXI4-Stream. The core handles the handshake, acknowledgments, retransmission, flow control and the orderly close. UDP, ARP and ping are included.

`anl_tcpip_offload` · **Version 1.1.0** · 1 January 2027 · [Commercial license](LICENSE)

[Product datasheet (PDF)](docs/anl_tcpip_offload_datasheet.pdf) · [Release notes](CHANGELOG.md)

[Native integration](docs/native.md) · [AXI4-Lite registers](docs/axil.md) · [Verification and timing](reports/verification.md) · [Hardware validation](reports/validation.md) · [Vivado IP Catalog](reports/ip_catalog.md)

All 106 tests passed in QuestaSim and Vivado XSim and covered every state transition. The core tests rejected 381 of [420 injected faults](reports/verification.md#injected-faults), and the other 39 are explained. On an [AXKU3 board](reports/validation.md) the core worked with the unmodified TCP stack of Windows 11 at 10, 100 and 1,000 Mb/s, also with frames dropped on purpose. Recovery after unplugging the cable has not been tested on the board.

![TCP and UDP paths between the application and a separately supplied Ethernet MAC](docs/images/architecture.svg)

## Speed

| Gigabit Ethernet, payload rate | Sending | Receiving |
| --- | ---: | ---: |
| Simulation with an ideal peer | 949 Mb/s | 948 Mb/s |
| AXKU3 and Windows 11 PC, 64 KiB buffers | 707 to 940 Mb/s | 514 to 696 Mb/s |

Ethernet itself allows 949 Mb/s at this segment size. A connection can have one buffer of data on its way per round trip, so the response time of the PC limits reception. The [hardware report](reports/validation.md#speed) has all figures.

## Hardware validation

<a href="docs/images/axku3-rgmii.jpg"><img src="docs/images/axku3-rgmii.jpg" width="180" alt="Powered AXKU3 with the onboard Ethernet jack, JTAG ribbon and UART connected."></a>

AXKU3 with RGMII, photographed during the tests of the AnadoLogic UDP core. The TCP tests used the same connections. The [results](reports/axku3.csv) list every run. The example uses the separately licensed [tri-speed Ethernet MAC](https://github.com/anadologic/anl_ethernet_10_100_1000_docs).

## Integration choices

| | Native | AXI4-Lite |
| --- | --- | --- |
| Network settings and commands | Direct ports | Register bank |
| TCP, UDP and MAC data | 32-bit AXI4-Stream | 32-bit AXI4-Stream |
| Status | State, events and counters | The same plus sticky causes and an interrupt |
| Processor | Optional | A bus master configures registers |
| Vivado IP Catalog | No, VHDL source | Yes, [checked in nine AMD families](reports/ip_catalog.md) |
| Size with one connection on Artix-7 | 7,584 LUTs, 12.5 block RAMs | 8,293 LUTs, 12.5 block RAMs |

Both variants are vendor-independent VHDL-93 with one clock. The core connects to the [10/100 Ethernet MAC](https://github.com/anadologic/anl_ethernet_10_100_docs), the [tri-speed Ethernet MAC](https://github.com/anadologic/anl_ethernet_10_100_1000_docs) or another MAC with a [compatible frame interface](docs/native.md#connecting-the-mac). The MAC is a separate component.

## Protocol profile

- One to four TCP connections, each as server or client, with separate streams and buffers of 2 to 64 KiB per direction.
- Retransmission after a timeout, fast retransmission after three duplicate acknowledgments, storage of received data behind a gap, window probes and the reset checks of RFC 5961.
- Unicast UDP with 0 to 1,472 payload bytes and 1 to 32 receive ports.
- Static IPv4 address, subnet and gateway, ARP cache, ICMP echo replies and 31 counters.

## Limits

- The core is meant for local and dedicated links. It has no congestion control, selective acknowledgment, window scaling or keepalive.
- The core keeps the data behind one gap. Several losses within one window slow the transfer down, while the data stays correct. The [hardware report](reports/validation.md#loss) gives measured rates.
- Untagged Ethernet and unfragmented IPv4 without options. No DHCP, IPv6, VLAN tags, multicast or jumbo frames.

## Commercial package

The licensed package includes the VHDL-93 source, a Vivado IP Catalog package, self-checking tests, build scripts, the board example and the PC test programs. The Ethernet MACs are separate products. Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it.

The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law. This public repository contains documentation and test results.

[Documentation notice](NOTICE.md) · [AnadoLogic](https://www.anadologic.com/) · [Contact engineering](mailto:info@anadologic.com)
