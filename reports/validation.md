# Hardware validation, AXKU3 and Windows PC

[Overview](../README.md) · [Verification](verification.md) · [All results](axku3.csv)

**31 December 2026 · Version 1.0.0** — The core exchanged data with the unmodified TCP stack of Windows 11 at 1,000, 100 and 10 Mb/s. Every payload byte was correct in both directions, also with frames dropped on purpose. One planned test is open: nobody was at the board to unplug the cable.

## Setup

<p align="center">
  <a href="../docs/images/axku3-rgmii.jpg"><img src="../docs/images/axku3-rgmii.jpg" width="240" alt="AXKU3 with Ethernet connected to the onboard RJ45 jack beside UART, a JTAG ribbon and a power lead."></a><br>
  AXKU3 with ACKU3 module · Photo from the tests of the UDP core, same connections
</p>

| Item | Used |
| --- | --- |
| Board | AXKU3 with ACKU3, XCKU3P-FFVB676-2-E, PHY identity 0x937C4032 |
| Image | Board example, Vivado 2023.2, four connections with 64 KiB buffers, loaded over JTAG into the FPGA only |
| Fingerprint | SHA-256 of the bitstream `d5cd79de8b06a70f25b6ff7c16c5556884b2e91fef613a3afc887a288cc08390` |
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
| 6 | Endurance | Passed. Four runs of all host tests at the three rates, 92 minutes in total |
| 7 | Status after each test | Passed. All services were back in LISTEN |

In all runs the FPGA counted no bad checksum, no bad pattern byte, no PHY, length or FCS error and no receive overflow. Resets by the PC, refused opens and window probes with a PC that stops reading for four seconds are part of test 2.

## Speed

Payload rates measured by the PC with no other heavy program running, 4 GB per transfer at 1,000 Mb/s, 400 MB at 100 Mb/s and 40 MB at 10 Mb/s.

| Link | From the board | To the board | Both at the same time, from and to |
| --- | ---: | ---: | ---: |
| 1,000 Mb/s | 800 to 900 Mb/s | 449 to 505 Mb/s | 841 to 885 and 442 to 551 Mb/s |
| 100 Mb/s | 90 to 93 Mb/s | 91 to 92 Mb/s | 80 to 87 and 81 to 89 Mb/s |
| 10 Mb/s | 9 Mb/s | 9 Mb/s | 9 and 9 Mb/s |

These are the endurance runs 2 to 4. Single transfers of 500 MB reached 918 to 940 Mb/s from the board and 471 to 634 Mb/s to it.

Sending comes close to the 949 Mb/s that Ethernet allows. Reception stays below the 948 Mb/s of the simulation. One window of 64 KiB can be on its way per round trip, and Windows measured round trips of 0.5 to 1.2 ms on this link, with a minimum of 0.06 ms. The minimum shows that the core and the cable are not what takes the time.

## Endurance

| All four runs together | |
| --- | --- |
| Payload | 33.8 GB in each direction, every byte compared |
| Connections opened | 96,402, a quarter of the short ones ended by a reset |
| UDP datagrams beside TCP traffic | 240,000, none lost |
| Segments sent again | About 4,700 per run at 1,000 Mb/s, none at 100 and 10 Mb/s |

The PC also ran simulations during the first run and was otherwise idle.

The repeated segments come from the echo test. In two short repetitions of five tests at 1,000 Mb/s only the echo test needed them, about 130 times each. Both times the PC adapter counted about 970 received frames that it had discarded. The core sent the missing data again after duplicate acknowledgments and the comparison passed.

## Loss

The dropper in the test image removes frames at random in both directions at 1,000 Mb/s. The PC was busy with simulations in this run.

| Frames dropped | To the board | From the board | Both at the same time |
| --- | ---: | ---: | ---: |
| 1 in 1,024 | 32 Mb/s | 509 Mb/s | 45 and 612 Mb/s |
| 1 in 128 | 5 Mb/s | 130 Mb/s | 7 and 106 Mb/s |
| 1 in 32 | Echo of 3.3 MB in 33 s | | |

All data arrived correctly. The low rate towards the board has two causes. The core does not store segments behind a gap, as specified for v1.0, so Windows repeats all of them. And Windows often waits for its own timeout then. Pauses of 320 to 420 ms were measured at 1 in 1,024. The counters of both sides agree: in one measurement the core rejected 1,202 out-of-order segments and Windows received 1,198 duplicate acknowledgments, the rest having been dropped on the way.

## Not covered

- Loss of the link by unplugging the cable. The rate changes reset the link as well. After them all counters were zero and the services were in LISTEN.
- Other TCP stacks, switches and routers. This was one board, one PC and one operating system.
- Reordered, repeated or damaged frames, the ABORT command and an open through a gateway. Simulation covers them.
- The AXI4-Lite version. The board example uses the native ports.
