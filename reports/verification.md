# TCP/IP verification and implementation

[Overview](../README.md) · [Questa results](questa.csv) · [State transitions](transitions.csv) · [Hardware validation](validation.md) · [Vivado IP Catalog checks](ip_catalog.md)

**1 January 2027 · Version 1.1.0** — All 106 simulations passed in QuestaSim and in Vivado XSim. The core tests covered every implemented state transition and rejected 381 of 420 injected faults. All three out-of-context configurations met timing at 100 MHz, and so did the AXKU3 image. The [hardware report](validation.md) covers the tests on the board.

## Simulation

QuestaSim 10.7c and Vivado XSim 2023.2 each compiled the design as VHDL-93 and ran the same tests with the same result lines. Merged Questa code coverage of the RTL is **93.68%** over the core tests. XSim supplies no coverage figure here.

The bench reads every frame of the core and checks the headers, lengths, checksums and payload with its own code. These rules hold in every TCP test: the core never sends beyond the window of the peer, never acknowledges data that was not sent, never moves its own window back, repeats bytes unchanged and leaves no gap in its sequence numbers.

### UDP, ARP and registers

| Test | Runs | Checks |
| --- | ---: | --- |
| `tb_udp` | 2 | The 6,567 commands of the UDP core, native and through the wrapper: all payload lengths in both directions, stalls, masks, checksums, address rules and counters |
| `tb_echo` | 1 | 2,625 UDP echoes with gigabit input timing |
| `tb_axil` | 1 | Every register, byte enable and access error, waiting commands, session loss, causes and interrupt |
| `tb_arp` | 1 | Learning, replacement, lifetime, retries, routing |

### One core against a scripted peer

`tb_tcp` runs 34 scripts on the native core and 30 of them again through the AXI4-Lite wrapper.

| Group | Scripts | Checks |
| --- | --- | --- |
| Open | `basic` `passive` `active` `options` `relisten` | Both directions, SYN loss with exact intervals, gateway, missing host, refusal, wrong answers, filters, MSS and all other options including broken ones |
| Data to the peer | `lengths_tx` `windows` `delayed_ack` | Every length up to two segments, peer windows from 1 to 65,535 bytes, closed windows and probes, a peer that waits 200 ms before it acknowledges |
| Data from the peer | `lengths_rx` `receive_window` `zero_window` `delivered` | Every segment length, positions before, across and beyond the window, repetitions, a stalled application, data that outlives the connection |
| Data behind a gap | `held` | All alignments of gap and run, growth at both ends, a segment that fills the gap up to, into, over and beyond the run, a second gap, the window edge, sequence numbers across 2³², a FIN before and behind the gap, the end of the connection while data is held |
| Loss | `recovery` `loss_each` `loss_random` `vanished` | Exact timer intervals, three duplicate acknowledgments, loss of each single segment, random loss, a peer that disappears in every state |
| End | `closing` `aborts` `resets` | Both sides first, simultaneous, half-closed with data, lost FIN and lost last ACK, ABORT, reset and unexpected SYN in every state |
| Damage | `malformed` | Checksums, header lengths, truncation, fragments, IP options |
| Numbers and time | `wrap` `caps` | Data, FIN and ACK across 2³², the longest intervals |
| Reset of the core | `restart` `reset_sweep` | In every state, during transfers and in each clock cycle around an arriving segment, also behind a gap and into it. The clock behind the initial sequence number continues |
| Coincidences | `corners` | Abort during ARP, during a segment and while one is being prepared, a reset with unread data, blocked Ethernet output, a window that closes before a repetition |
| Several connections | `two` `four` `mixed` | Choice of the listener, equal ports, equal turns, one stalled connection beside others, ARP, ping, UDP and foreign frames under full load |
| Sizes | `bulk` `sizes_least` `sizes_most` | Long transfers in both directions with 2 KiB, 16 KiB and 64 KiB buffers and MSS 536 |
| Speed | `goodput` `goodput_loss` | See below |

### Two cores and the released MACs

| Test | Runs | Checks |
| --- | ---: | --- |
| `tb_pair` | 10 | Two cores back to back, 400 connections with about 9 MB of random data, up to 5% loss, repeated, exchanged, damaged and shortened frames |
| `tb_mac` | 17 | The MAC tests of the UDP core: ARP, ping and UDP through `anl_ethernet_10_100` and `anl_ethernet_10_100_1000` at every rate of RMII, GMII/MII and RGMII |
| `tb_mac_tcp` | 10 | The AXKU3 demo through two complete MACs: echo, sink, source and client at every rate, twice with the frame dropper |

## Goodput and delay

Simulation at the wire timing of gigabit Ethernet, 100 MHz clock, MSS 1,460, 64 KiB window and an ideal peer.

| Case | To the peer | From the peer |
| --- | ---: | ---: |
| No loss, one direction | 949 Mb/s | 948 Mb/s |
| No loss, both directions at the same time | 948 Mb/s | 948 Mb/s |
| 1% loss in both directions, 10 ms timeout | 934 Mb/s | 912 Mb/s |

The limit of Ethernet for this segment size is 949 Mb/s. While TCP uses the line fully, the core answered ARP and ping within 1,710 cycles (17 µs) and echoed 1,000-byte datagrams within 2,700 cycles (27 µs).

## Injected faults

A script changes one line of the RTL at a time and runs the core tests on the result. 320 changes were drawn at random per file for version 1.0.0. The other 100 are all possible changes of this kind on the lines that are new in version 1.1.0. A fault is rejected when a check of the bench or a range check of the simulator stops a test. The random draw first held 334 changes. Fourteen of them only changed the length of a slice, so that Questa could not load the design. They were removed.

| Source | Faults | Rejected |
| --- | ---: | ---: |
| Receiver | 42 | 39 |
| Demultiplexer | 34 | 32 |
| Connection logic | 195 | 167 |
| Stream buffers | 6 | 6 |
| TCP transmit staging | 26 | 25 |
| Frame assembly | 35 | 32 |
| Top level and counters | 22 | 21 |
| AXI4-Lite wrapper | 33 | 32 |
| ARP cache | 14 | 14 |
| UDP transmit buffer | 8 | 8 |
| Stream splitter | 5 | 5 |
| **Total** | **420** | **381** |

The 39 surviving faults also passed the longest tests. None of them changes what the peer or the application can rely on. The commercial package gives the reason for each one:

- 32 have no effect at that moment. Most of them change a register that is written again before it is used.
- 4 affect a second check or a safeguard whose case another part of the core already handles.
- 2 concern the choice of the initial sequence number, which is free. One of these lines works in simulation only.
- 1 cancels duplicate acknowledgments that still wait behind a busy transmitter. The acknowledgment that follows has the same number.

A first run for version 1.0.0 had found seven faults that the tests missed: a timer left running after an open, PSH on a repeated segment, unread data after a reset, an open during the preparation of an older segment, unequal turns between connections, one counter, and a sequence number clock that restarts at a reset. The first run for version 1.1.0 found one more, the window that the peer announces in its answer to an active open, and one redundant statement in the new logic, which was removed. The tests now check all these cases. No fault of the core itself came to light.

## Code coverage

The coverage figure includes toggle coverage of all data and counter bits, which is where most of the missing share comes from. A review of the remaining lines found cases that need one exact clock cycle, second checks behind a first one, and branches that the language requires. The commercial package lists them.

## Standalone implementation

Vivado 2023.2, XC7A100T-2FGG484, 100 MHz, routed out of context. The figures cover paths between registers. No latches and no DSP blocks were used, and the core has one clock.

| Configuration | LUTs | Registers | BRAM tiles | Setup slack | Hold slack |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native, one connection, 16 KiB buffers | 7,584 | 6,862 | 12.5 | +0.749 ns | +0.101 ns |
| AXI4-Lite, one connection, 16 KiB buffers | 8,293 | 7,337 | 12.5 | +0.972 ns | +0.068 ns |
| Native, four connections, 64 KiB buffers | 23,831 | 12,303 | 132 | +0.522 ns | +0.062 ns |

The last configuration needs 132 of the 135 block RAMs of this device. Vivado placed a part of its buffers in LUT RAM, which explains some of the LUTs. On a larger device all buffers fit into block RAM.

## AXKU3 image

The board example has four connections, 64 KiB buffers, `anl_ethernet_10_100_1000` v1.0.1 over RGMII and JTAG access. The target is XCKU3P-FFVB676-2-E.

| LUTs | Registers | BRAM tiles | Setup slack | Hold slack | Pulse width slack |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 17,772 | 18,491 | 140.5 | +0.108 ns | +0.010 ns | +0.333 ns |

The five critical CDC-13 reports are the clock selects of the MAC. They are the same as in the images of the MAC and of the UDP core, whose reports explain them. None enters the TCP core.

## Not verified

- Foreign TCP stacks in simulation. The peer is a model or a second copy of the core. The [hardware tests](validation.md) used Windows 11 only.
- Formal proofs. Random tests cover ten seeds.
- Clock rates above 100 MHz on Artix-7.
- Links with long round trips. The core has no congestion control.
