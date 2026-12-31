# AnadoLogic TCP/IP Offload release notes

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
