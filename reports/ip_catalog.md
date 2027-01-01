# Vivado IP Catalog package

[Overview](../README.md) · [Verification](verification.md) · [AXI4-Lite registers](../docs/axil.md)

The customer package contains the AXI4-Lite version as a catalog entry in its `ip/` folder.

| Catalog name | Identifier |
| --- | --- |
| AnadoLogic TCP/IP Offload | `anadologic.com:ip:anl_tcpip_offload_axil:1.0` |

It carries byte copies of the VHDL in `rtl/`. The release packager stops if they differ. The native core is supplied as VHDL source.

## Placed and routed in nine families

On 1 January 2027, Vivado 2023.2 placed and routed the entry with default parameters out of context for one part per family. The defaults are one TCP connection with 16 KiB buffers. LUT and register counts are routed. All designs had zero routing errors and met timing.

| Family | Part | Clock | LUTs | Registers | Setup slack (ns) | Hold slack (ns) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 100 MHz | 8,317 | 7,334 | +0.281 | +0.098 |
| Zynq-7000 | `xc7z020clg484-1` | 100 MHz | 8,312 | 7,334 | +0.282 | +0.085 |
| Spartan-7 | `xc7s50csga324-1` | 100 MHz | 8,284 | 7,334 | +0.265 | +0.072 |
| Kintex-7 | `xc7k70tfbv676-1` | 100 MHz | 8,273 | 7,334 | +1.543 | +0.057 |
| Virtex-7 | `xc7vx485tffg1157-1` | 100 MHz | 8,265 | 7,334 | +0.957 | +0.067 |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 100 MHz | 8,452 | 7,332 | +2.883 | +0.053 |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 100 MHz | 8,450 | 7,332 | +4.683 | +0.026 |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 100 MHz | 8,453 | 7,332 | +4.411 | +0.035 |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 100 MHz | 8,450 | 7,332 | +3.768 | +0.026 |

Each design uses 12.5 block RAM tiles and no DSPs. All nine runs used Vivado's default directives.

These figures cover paths between registers. Paths through the ports are excluded, so slack in a complete design will differ. More connections and larger buffers need more resources and leave less slack, see the [other configurations](verification.md#standalone-implementation). The runs make no claim about hardware behavior. The native core ran on a Kintex UltraScale+ [board](validation.md). The AXI4-Lite version was tested in simulation only.

## Configuration dialog

The dialog accepted the lowest and the highest value of all 17 parameters in the [parameter table](../docs/native.md#parameters). It rejected the values next to them and text. For one, two and four connections the entry shows two, four and eight TCP streams.

## Block design

One Vivado block design contained the entry with two connections behind an AMD SmartConnect. An AMD AXI4-Stream Data FIFO per connection, reset by the session output, returned the received bytes to the transmit stream. Vivado validated the design and recognized the register map, the clock, the resets and the level-sensitive interrupt. The UDP ports were left open. The block design was not simulated and is not part of the delivery.

## Simulation of the packaged core

The core that Vivado generated from the catalog entry passed 21 scripts of the TCP bench in XSim. They cover opening and closing, loss, data behind a gap, windows, resets, options and damaged frames through the registers.
