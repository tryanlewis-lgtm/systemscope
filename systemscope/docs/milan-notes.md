# Milan troubleshooting notes

Distilled from documents Ryan supplied:
- d&b **TI 370 "Media Integrated Local Area Networking (Milan™)" v1.3** (10/2024)
- **Milan White Paper "Milan: A Networked AV System Architecture"** (Avnu, 2020; authors from Meyer Sound, d&b, L-Acoustics and PreSonus)
- **DirectOut MILAN.IO User's Manual v1.0** (module SW 0.15 / HW 0.09, Hive 1.3.0)

Lectures he recommended:
- https://www.youtube.com/watch?v=hydphfAgJvQ (preferred)
- https://www.youtube.com/watch?v=Xs0UvCOjpnU

## What Milan is
- An Avnu protocol (2018) on top of IEEE AVB, which is the Pro AV profile of TSN.
- Adds mandatory agreements on stream format, media clocking, redundancy and controller behaviour, verified by certification.
- Layer 2: no IP addresses are involved in audio transport or gPTP.
- The control and media traffic can share one converged network.

## Clocking: two separate clocks
1. **gPTP (the "wall clock")**
   - A profile of PTPv2, peer-to-peer: every switch must be *time-aware*.
   - The Grandmaster is elected automatically by BTCA, and switches are favoured over endstations.
   - Timing stays within fractions of a µs even under heavy load.
2. **Media Clock** (the sample rate)
   - Choose a **Media Clock Reference** by hand. It sends a CRF (Clock Reference Format) stream, and the endstations subscribed to it form a **Media Clock Domain**.
   - Simple listeners can instead take their media clock from a received audio stream, joining the talker's domain.
   - **Audio can only be exchanged within the same Media Clock Domain.** Several domains at different sample rates can share one gPTP domain; only special devices with internal SRC bridge domains.

**A legacy (non-AVB) switch splits the gPTP domain in two.** No sync and no audio pass between the two halves, even though the devices may still be visible over IP. In Hive this shows red: "connected but not in same AVB domain".

## Streams and bandwidth
- Audio travels in **streams**, always multicast: a talker sends once for any number of listeners.
- Milan baseline format: AAF, 1/2/4/6/8 ch, 48, 96 or 192 kHz, 32-bit.
- Stream counts per device vary with make and model, so they matter in design.
- **SRP bandwidth reservation:**
  1. The talker advertises the stream.
  2. Each switch reserves bandwidth on the path, or returns **Talker Failed** if it can't.
  3. The listener answers Listener Ready, and the stream starts.
  4. A reservation, once made, can't be taken by other traffic.
- **Up to 75% of a link** can be reserved for AVB; at least 25% stays free for other traffic.
- Example: 128 ch at 96 kHz / 24-bit uses under 400 Mbit/s (under 40% of 1 GbE).
- Switches use a Credit Based Shaper plus a strict priority scheduler, so there are no bursts and latency stays bounded.

## Dynamic Mapping
- Every Milan listener has an internal router from listener stream channels to physical outputs (or amplifier inputs).
- Talker-side mapping is optional.
- One stream can feed several outputs, for example L/R/SUB/FILL to every amp.
- **Check or clear Dynamic Mapping before patching.** Leftover mappings give unexpected routing or silence.

## Latency, presentation time and hops
- The talker sets the latency (presentation time): **125 µs to 2 ms**. Packets that arrive after the presentation time are late, which means dropouts.

| | 100 Mbit/s | 1 Gbit/s |
|---|---|---|
| Worst-case latency per hop | 280 µs | 140 µs |
| Max hops within 2 ms | 7 | 14 |
| Max switches talker → listener within 2 ms | 6 | 13 |

- **Formula (1 GbE): latency ≥ (switches between talker and farthest listener + 1) × 140 µs.** Set the talker to this value or the next one higher.
- Controllers warn when the MSRP latency exceeds the presentation time. Hive shows this as a green dot with a red ring: "MSRP Latency exceeds Presentation Time".
- A realistic system (FOH switch plus a switch in each amp city) rarely exceeds 5 hops; 1 ms covers almost everything.

## Redundancy
- Optional per device. PRI and SEC interfaces go to **separate physical networks**.
- **Most AVB switches support only one gPTP domain per switch**, so redundancy using two VLANs on the same switch doesn't work.
- Redundancy doesn't double the stream count: a device with 2 listener streams has 2 per interface, not 4 on PRI.
- **Redundancy test:**
  1. With audio playing, unplug PRI at the talker; audio must continue.
  2. Reconnect it and wait at least 10 s to resync.
  3. Unplug SEC; audio must continue.
- The d&b DN1 detects PRI and SEC traffic per port and indicates miswiring.

## Best-practice setup (TI 370 §4)
1. **Topology**
   - Use only **AVB-certified switches**; some need "AVB mode" turned on.
   - Use a star topology with central switches at FOH and in every amp city. Don't daisy-chain racks.
   - Use fiber FOH → stage, since 80–100 m is the copper limit.
   - Prefer etherCON connectors, and don't run PRI and SEC in the same cable path.
2. **Talker latency:** set it from the hop-count formula above.
3. **Sampling rate:** set it *before* patching. Changing it later interrupts audio.
4. **Media clock:** put all endstations that exchange audio into the same Media Clock Domain (subscribe them to the same CRF / Media Clock Reference).
5. **Patching:** prefer stream patching (for example L/R/SUB/FILL to every amp, then route the inputs in the amp). Check Dynamic Mapping first.

## Controllers
- **Milan Manager** (d&b + L-Acoustics, free): the main controller.
- **Hive** (ATDECC): legacy and developer tool, still used for firmware updates on some endstations. It needs the right network interface selected and no IP setup, and the firewall must not block it.
- An endstation can only be reconfigured (sample rate, latency, formats) when **no streams are connected** to it. Disconnect first, then change, then reconnect.
- **Hive matrix colours:**

| Colour | Meaning |
|---|---|
| Green | Connected, no error |
| Green with dot | Connected and media locked (Milan) |
| Red | Not in the same AVB domain (legacy switch, or a different gPTP domain) |
| Yellow | Stream format mismatch |
| Blue | A network interface is down |
| Orange | Talker offline |
| Purple | Redundant pair partly connected |
| Red header arrow | Input connected but not media locked |
| Green dot, red ring | MSRP latency exceeds presentation time |

## DirectOut MILAN.IO (Milan module for PRODIGY)
- Set up in its web UI (default IP on Port 1: 192.168.0.1). Stream connections are made in Hive or another ATDECC controller.
- **Ports:** 3 ports (2 × RJ45 + SFP) on two NICs.
  - Port 1 is fixed to NIC 1; Ports 2 and 3 can go to NIC 1 or NIC 2.
  - **If NIC 1 and NIC 2 connect to the same switch, they must be on different IP subnets.**
- **No daisy-chaining:** the onboard switch timestamps between ports and NICs, so it **can't be used to chain other gPTP/Milan devices** onto the network. Connect every gPTP device directly to the system switch.
- **Clock master:** Stream, Module or Prodigy.
  - "Stream" takes the clock from a selected Module Clock Sync stream; "Module" is internal.
  - Sample rate options: 44.1–192 kHz.
  - Sync LED: green = locked and in sync; blinking green = locked, not in sync with the clock master; blinking red = no lock.
- **gPTP mode:** auto, preferred master (grandmaster) or slave only. Use preferred master only on the intended grandmaster.
- **Streams:**
  - Up to 32 in and 32 out, 1–8 ch each, 128 ch maximum per direction. **16 streams are enabled by factory default**; changing this needs a reboot.
  - An input stream LED **blinking means activated but not receiving data**; yellow means received but not as patched in Hive.
  - Stream state "offset min" must not go negative. A high "offset max" means the source's media offset doesn't match.
  - Counters to watch: connection lost, packet lost, wrong timestamp.
- **Output streams:** presentation time 0.25 / 0.5 / 1 / 2 ms (default 2 ms); format L16 / L24 / L32.
- **Auto Mute:** mutes the module when it loses sync.
- **Firmware:** back up with Save Preset before any update.

## Quick Milan triage (in this order)
1. Are both devices in the same **AVB / gPTP domain**? Look for a non-AVB switch in the path (Hive shows red).
2. Is the **listener connected** to the right talker stream, and media locked? (A red header arrow means not locked.)
3. Are they in the **same Media Clock Domain**, with the Media Clock Reference set and the sample rate matched?
4. Does the **stream format** match (Hive yellow)? Is the endstation reconfigured only while it has no connections?
5. Is the **presentation time** at least (switches + 1) × 140 µs? Is there a Hive latency warning?
6. Does **Dynamic Mapping** route the stream to the physical outputs / amp inputs?
7. Is there **bandwidth**: Talker Failed, over 75% reserved, a 100 Mbit link in the path?
8. **Redundancy:** PRI and SEC on separate networks, never two VLANs on one switch. Run the redundancy test.
9. **DirectOut MILAN.IO:** NIC subnets, no chaining through module ports, clock master, enabled stream count, blinking input LEDs.
