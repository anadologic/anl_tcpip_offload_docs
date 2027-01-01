# AnadoLogic TCP/IP Offload release notes

## 1.1.0 · 1 January 2027

The core now keeps data that arrives behind a gap. After a lost frame the peer repeats only the missing segment, and the stream goes on at once. In v1.0.0 the peer had to send everything behind the gap again.

- **Reception on links that lose frames.** With 1 of 1,024 frames dropped on purpose, the AXKU3 received 507 to 688 Mb/s from a Windows 11 PC. With v1.0.0 it was 38 Mb/s under the same conditions. Without loss the speed is unchanged in both directions. See the [measurements](reports/validation.md#loss).
- **Limits.** Each connection keeps one run of data, up to the size of its receive buffer. Data behind a second gap is dropped as before. See the [limits](docs/native.md#limits).
- **Counters and events.** Counter 23 counts every TCP segment that arrives out of order, including those that are now kept. The event RX_DROP no longer reports kept data.
- **Compatibility.** Ports, parameters, register addresses and defaults are unchanged. The core with one connection needs 160 to 350 more LUTs, depending on the FPGA family. Designs take the change by replacing the RTL. The Vivado IP Catalog entry keeps version 1.0 and has core revision 2.
- **Tests.** Two new simulations bring the regression to 106, and 100 more injected faults check the new logic. All hardware tests were repeated with the new core, except unplugging the cable, which is still open. See the [verification report](reports/verification.md).

## 1.0.0 · 31 December 2026

[Product datasheet](docs/anl_tcpip_offload_datasheet.pdf) · [Integration](docs/native.md) · [Registers](docs/axil.md) · [Test results](reports/validation.md)

The first release provides TCP, UDP and IPv4 as VHDL-93 with 32-bit AXI4-Stream data and a choice of direct control or AXI4-Lite registers. One to four TCP connections work as server or client. The UDP part, the ARP cache and the ping replies come from AnadoLogic UDP/IPv4 Offload v1.0.1.

### Evidence

| Configuration | Evidence |
| --- | --- |
| Core, native and AXI4-Lite | [77 core tests](reports/verification.md) in QuestaSim and Vivado XSim, every state transition, 320 injected faults |
| With the AnadoLogic MACs | 27 tests over RMII, GMII/MII and RGMII at every rate |
| AXKU3 · RGMII | [Windows 11 as the peer](reports/validation.md) at 10, 100 and 1,000 Mb/s, with frame loss and an endurance run |
| Vivado IP Catalog | The AXI4-Lite version [placed and routed in nine AMD families](reports/ip_catalog.md) |

### Integration boundaries

- The Ethernet MACs are separately licensed companion packages. The board example uses the tri-speed MAC v1.0.1.
- Reset the core, the application endpoints and the MAC queues together on link loss. This was tested in simulation. Unplugging the cable has not been tested on the board.
- The AXI4-Lite version was tested in simulation only.
- Congestion control, storage of out-of-order segments, selective acknowledgment, window scaling and keepalive are not part of this version. See the [limits](docs/native.md#limits).
