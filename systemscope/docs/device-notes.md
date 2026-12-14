# Device notes for SystemScope

These facts come from manufacturer datasheets and product pages (dbaudio.com, directout.eu and DirectOut dealer listings), checked December 2026. Re-check a datasheet before relying on a detail for a real case. Firmware can add features (for example Milan on D40 / 40D).

## d&b amplifiers (type `amp`, pick the model)

| Model | Inputs | Network audio |
|---|---|---|
| 5D | 4 analog (Euroblock) | **Dante** on 2 × RJ45 (with OCA control) |
| 5DM | 4 analog (Euroblock) | **Milan** on 2 × RJ45 |
| 10D, 30D | 4 analog + 4 AES3 (2 inputs, Euroblock, SRC per pair) | none |
| D20, D80 | 4 analog + 4 AES3 | none |
| 25D, 40D (install) | 4 analog + 4 AES3 | **Milan**, 8 inputs (one redundant listener stream, up to 8 ch) |
| D25, D40, D90 (mobile) | 4 analog + 4 AES3 | **Milan**, 8 inputs, built-in 5-port AVB switch on D40 / D25 |

- All have 0.3 ms DSP latency for analog and AES inputs. The input-to-channel routing must point at the connected input type.
- Milan amps: ETH1/PRI carries Milan and R1 remote control; ETH2/SEC carries Milan redundancy only.
- Without network audio on the amp, use a DS10 (Dante) or DS20 (Milan) to feed AES3.

## d&b processing and bridges

- **DS10 Audio network bridge** (Dante): 16 AES3 outputs (8 × XLR, synced to Dante at 48/96 kHz), 4 AES3 inputs with SRC, integrated 5-port switch (redundancy, VLANs, multicast filtering). Front switch Network / Bypass: in Bypass it acts as an AES3 splitter for its inputs. LEDs: SUBSCRIBED, SYNC.
- **DS20 Audio network bridge** (Milan): 16 AES3 outputs, 4 AES3 inputs, fully AVB-enabled 5-port switch, Bypass mode.
- **DS22 Milan audio bridge**: 16 AES3 inputs, 4 switchable to analog (16 AES3 / 14 + 2 / 12 + 4). 2 Milan talker streams of 8 ch. Milan-AVB 5-port switch (3 PRI, 2 SEC). Usually at FOH, feeding Milan amps from consoles.
- **DS1 USB Milan interface**: USB-C (bus powered) ↔ Milan, 16 ch each way, 2 talker + 2 listener streams of 8 ch, up to 96 kHz, 2 etherCON (PRI / SEC).
- **DS100 Signal Engine**: Dante, Soundscape (En-Scene / En-Space), R1.
- **DS100M Processing Engine**: Milan + MADI, up to 128 × 64, 48/96 kHz, Milan PRI/SEC RJ45 (Gigabit only), word clock in/out.
- **DS110 Processing Engine** (successor to DS100): Dante / AES67 + 4 MADI ports, sizes S 64 × 24, L 64 × 64, XL 128 × 64, 48/96 kHz.

## d&b network switches

- **DN1**: 11 ports (3 front etherCON, 2 with 15 W PoE), Avnu-certified. Milan/AVB, Dante, AES67, AES70/OCA and standard IP at the same time. Zero-configuration; detects primary / secondary Milan traffic per port and indicates miswiring; changes its own IP address for PRI/SEC.
- **DN2**: 8-port Milan-AVB PoE++ switch (up to 90 W per port), preconfigured for U-Series networked loudspeakers; works with R1. Its handling of Dante traffic isn't stated on the product page, so check the manual.

## DirectOut system processors

Slot types (all PRODIGY / MAVEN):
- **A slot**: audio network or multi-port MADI or USB modules: DANTE.IO / DANTE.SRC.IO, MILAN.IO / MILAN.SRC.IO, RAV.IO / RAV.SRC.IO (RAVENNA / AES67), SG.IO (SoundGrid), USB.IO, multi-port MADI.
- **B slot**: single-port MADI, 64 ch: BNC.IO (coax), SC.IO (optical), SFP.IO.
- **C slot**: 8-ch converters: AN8.IO / AN8.I / AN8.O, MIC8.LINE.IO / .I, MIC8.HD.IO / .I, AES4.IO / AES4.SRC.IO.

| Unit | Slots |
|---|---|
| PRODIGY.MP (multifunction processor) | 2 A, 2 B, 4 C |
| PRODIGY.MC (modular converter) | 1 A, 2 B, 8 C |
| MAVEN.A (1 RU smart audio platform) | 1 A (up to 256 ch), 2 C, plus 2 onboard SFP cages for MADI and word clock in/out |

- MAVEN.A is modular (it is not fixed I/O), so SystemScope gives it slot selectors too.
- Clock: the clock source must match the incoming MADI or network, or the input needs SRC (FastSRC license, or an SRC module variant). Otherwise expect clicks.
- MADI: 48k / 96k frame and 56 / 64-channel mode must match on both ends.

## Consoles, stageboxes, laptops
Ask how the console outputs: a Dante card or built-in Dante, a Milan card, MADI (coax or optical), AES3 or analog. Also ask what sample rate it runs at and how the outputs are patched.

## Switches (third-party)
Ask for make and model, whether a Dante or AV profile was applied, IGMP snooping and querier, EEE, QoS, VLANs, and port speed. For Milan, ask whether the switch is AVB-capable and has AVB enabled on every hop.

## Cable rules the engine uses
- Copper Ethernet (shielded or unshielded): 100 m per run. Unshielded is flagged as a note (d&b recommends S/FTP Cat5e or better).
- Fiber (Ethernet or MADI optical / SFP): a dirty connector or mismatched SFP / fiber type means no link.
- MADI coax: about 100 m.
- AES3: about 100 m on 110 Ω cable. Analog mic cable used for AES3 is flagged, and causes dropouts on long runs.
- USB: about 5 m passive.

## Sources
- https://www.dbaudio.com/global/en/products/amplifiers/40d/ · /d40/ · /d90/ · /25d/ · /d25/ · /5d/ · /10d/ · /30d/ and the 5DM datasheet
- https://www.dbaudio.com/global/en/products/processing-and-matrix/ds10/ · /ds20/ · /ds22/ · /ds1/ · /ds100m/ · /ds110/ · /dn1/ · /dn2/
- https://www.dbaudio.com/global/en/solutions/signal-distribution-and-networking/milan/
- DirectOut PRODIGY.MP / PRODIGY.MC / MAVEN.A slot layouts: directout.eu product pages and dealer listings (Sweetwater, Dale Pro Audio)
