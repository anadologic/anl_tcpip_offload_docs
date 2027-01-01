# Hardware validation, AXKU3 and Windows PC

[Overview](../README.md) · [Verification](verification.md) · [All results](axku3.csv)

**1 January 2027 · Version 1.1.0** — The core exchanged data with the unmodified TCP stack of Windows 11 at 1,000, 100 and 10 Mb/s. Every payload byte was correct in both directions, also with frames dropped on purpose. All figures come from the image of this version, except the columns that name version 1.0.0. One planned test is open: nobody was at the board to unplug the cable.

## Setup

<p align="center">
  <a href="../docs/images/axku3-rgmii.jpg"><img src="../docs/images/axku3-rgmii.jpg" width="240" alt="AXKU3 with Ethernet connected to the onboard RJ45 jack beside UART, a JTAG ribbon and a power lead."></a><br>
  AXKU3 with ACKU3 module · Photo from the tests of the UDP core, same connections
</p>

| Item | Used |
| --- | --- |
| Board | AXKU3 with ACKU3, XCKU3P-FFVB676-2-E, PHY identity 0x937C4032 |
| Image | Board example, Vivado 2023.2, four connections with 64 KiB buffers, loaded over JTAG into the FPGA only |
| Fingerprint | SHA-256 of the bitstream `4766ab70de321adcde9f13d0122a49f41a4ee48feec2ee3a4405360b7341ffb6` |
| MAC | `anl_ethernet_10_100_1000` v1.0.1, unchanged, RGMII, 100 MHz application clock |
| PC | Windows 11 Pro 26300, onboard Realtek PCIe GbE adapter with its default settings, direct cable |

## Tests

| # | Test | Result |
| ---: | --- | --- |
| 1 | Image, PHY, link rate and receive clock | Passed |
| 2 | All host tests at 1,000, 100 and 10 Mb/s | Passed |
| 3 | 1 in 1,024, 128 and 32 frames dropped in both directions | Passed |
| 4 | Board opens connections to the PC | Passed |
| 5 | Unplug the cable and plug it in again | **Not done** |
| 6 | Endurance | Passed. Four runs of all host tests at the three rates, 90 minutes in total |
| 7 | Status after each test | Passed. All services were back in LISTEN |

In all runs the FPGA counted no bad checksum, no bad pattern byte, no PHY, length or FCS error and no receive overflow. Resets by the PC, refused opens and window probes with a PC that stops reading for four seconds are part of test 2.

## Speed

Payload rates measured by the PC over all runs without dropped frames. One-way transfers at 1,000 Mb/s had 1 or 4 GB.

| Link | From the board | To the board | Both at the same time, from and to |
| --- | ---: | ---: | ---: |
| 1,000 Mb/s | 707 to 940 Mb/s | 514 to 696 Mb/s | 637 to 819 and 496 to 705 Mb/s |
| 100 Mb/s | 89 to 94 Mb/s | 88 to 95 Mb/s | 77 to 88 and 87 to 89 Mb/s |
| 10 Mb/s | 9 to 10 Mb/s | 9 Mb/s | 9 and 9 Mb/s |

Ethernet allows 949 Mb/s at this segment size. The rates vary from transfer to transfer with the load and the timing of the PC. To compare both versions, their images were loaded in turn three times on an idle PC. Twelve transfers of 300 MB from the board averaged 892 Mb/s with this version and 900 Mb/s with version 1.0.0, each between 755 and 949 Mb/s or 767 and 949 Mb/s.

Reception stays below the 948 Mb/s of the simulation. One window of 64 KiB can be on its way per round trip. In the tests of version 1.0.0, Windows measured round trips of 0.5 to 1.2 ms on this link, with a minimum of 0.06 ms. The minimum shows that the core and the cable are not what takes the time.

## Endurance

| All four runs together | |
| --- | --- |
| Payload | 33.8 GB in each direction, every byte compared |
| Connections opened | 96,398, a quarter of the short ones ended by a reset |
| UDP datagrams beside TCP traffic | 240,000, none lost |
| Segments sent again | About 4,600 per run at 1,000 Mb/s, none at 100 and 10 Mb/s |

The PC also ran simulations and FPGA builds during most of this time.

The repeated segments at 1,000 Mb/s are most likely frames that the PC adapter discarded. In the tests of version 1.0.0 only the echo test needed them, and the PC adapter counted discarded frames. The core sent the missing data again after duplicate acknowledgments and the comparison passed.

## Loss

The dropper in the test image removes frames at random in both directions at 1,000 Mb/s. This table compares the two versions. Both images ran the same tests with the same amount of data, one after the other, on an otherwise idle PC.

| Frames dropped | Test | Version 1.0.0 | Version 1.1.0 |
| --- | --- | ---: | ---: |
| 1 in 1,024 | To the board | 38 Mb/s | 507 Mb/s |
| | From the board | 756 Mb/s | 703 Mb/s |
| | Both at the same time, to and from | 39 and 908 Mb/s | 517 and 599 Mb/s |
| | Echo of 32 MB | 8.5 s | 2.0 s |
| 1 in 128 | To the board | 5 Mb/s | 111 Mb/s |
| | From the board | 171 Mb/s | 141 Mb/s |
| | Both at the same time, to and from | 5 and 229 Mb/s | 162 and 133 Mb/s |
| | Echo of 32 MB | 62 s | 18 s |
| 1 in 32 | Echo of 32 MB | 253 s | 106 s |

All data arrived correctly in both versions. A second run of version 1.1.0 received 688 Mb/s at 1 in 1,024 and 94 Mb/s at 1 in 128.

Version 1.1.0 keeps the data behind a gap, so Windows only has to repeat what was lost. At 1 in 128 a window often has more than one gap. The core keeps the data behind the first one only, and Windows sends the rest again, often after its own timeout of about 300 ms.

Sending did not change. Single transfers from the board differ widely under loss, because one lost repetition costs a whole timeout. Twelve transfers of each version averaged 843 and 800 Mb/s at 1 in 1,024, and 199 and 208 Mb/s at 1 in 128. When both directions are busy, version 1.0.0 sent faster because it received almost nothing.

## Not covered

- Loss of the link by unplugging the cable. The rate changes reset the link as well. After them all counters were zero and the services were in LISTEN.
- Other TCP stacks, switches and routers. This was one board, one PC and one operating system.
- Reordered, repeated or damaged frames, the ABORT command and an open through a gateway. Simulation covers them.
- The AXI4-Lite version. The board example uses the native ports.
