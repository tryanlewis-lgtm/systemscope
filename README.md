[README.md](https://github.com/user-attachments/files/36339375/README.md)
# SystemScope · EAS Support Tool

An interactive troubleshooting simulator for networked live-sound systems. A support engineer rebuilds a customer's system on a canvas: console, system processor, network switches, d&b bridges, processing engines and amplifiers. They set each device the way the customer has it, and watch audio pass, drop out or stop. A ranked, checklist-style report can then go back to the customer.

It is one self-contained HTML file: no build step, no server, no external scripts.

## Run it

- **Locally:** download `index.html` and open it in any modern browser (Chrome, Edge, Safari, Firefox).
- **GitHub Pages:** in the repository, go to *Settings › Pages*, set *Source* to *Deploy from a branch*, and pick `main` / `/ (root)`. The tool is then served at `https://<user>.github.io/<repo>/`.

Systems and custom devices are saved in the browser's local storage, so each browser (and each URL) keeps its own.

## What it does

- **Drag-and-drop canvas.** Drag devices from the Library, then drag from a device's blue ● to another device to connect them. Choose the connection type and the cable:
  - Connection types: Dante, Milan, AES67, MADI, AES3, analog, USB, or an Ethernet trunk between switches.
  - Cables: shielded / unshielded Ethernet, fiber, MADI coax or optical, 110 Ω AES, and so on.
- **Device library** built from manufacturer datasheets:
  - d&b amplifiers (5D, 5DM, 10D, 30D, 25D, 40D, D20, D25, D40, D80, D90) with model-correct inputs.
  - d&b DS10, DS20, DS22, DS1, DS100, DS100M and DS110.
  - d&b DN1 and DN2 switches, plus generic managed switches.
  - DirectOut PRODIGY.MP, PRODIGY.MC and MAVEN.A with per-slot module selection.
  - Consoles, stageboxes, laptops, and generic third-party and analog devices.
- **Custom devices.** *Library › + Create custom device* defines any product's inputs, outputs and key settings without code. Custom devices travel with shared systems.
- **Simulation engine:**
  - port compatibility;
  - Dante (subscriptions, sample rate, clock lock, EEE, IGMP / querier, latency, QoS);
  - Milan (AVB domain, Media Clock Domain, stream format, presentation time vs hop count, Dynamic Mapping, redundancy wiring);
  - MADI frame / channel mode and processor clocking;
  - DirectOut MILAN.IO rules;
  - cable length and condition.
- **Signal tab:** a stage-by-stage explanation of where audio stops and why.
- **Troubleshoot tab:** questions and likely causes follow what is in the system (Dante, Milan, MADI, processors, bridges, amps). Answers re-rank the causes, and there is a field checklist.
- **Faults tab:** every fault the current system can have, plus a mystery-fault practice mode.
- **Dante Controller and Milan controller views**, and a **customer report** that can be copied formatted (Outlook / Word) or as text.

## Example systems

The `examples/` folder holds ready-made systems. Open the tool, go to the *System* tab, paste the file's contents into *Load pasted system*, and click **Load pasted system**.

| File | System |
|---|---|
| `dante-madi-prodigy-ds10-40d.json` | Console → (MADI) DirectOut PRODIGY.MP → (Dante) FOH switch → (fiber) amp switch → DS10 → 4 × 40D. This is the built-in default. |
| `milan-ds22-dn1-d40.json` | Console → (AES3) DS22 → (Milan) DN1 → (fiber) DN1 → 8 × D40 |
| `milan-prodigy-milanio-dn1-d90.json` | Console → (MADI) PRODIGY.MP with MILAN.IO → DN1 → DN1 → 4 × D90 |

## System file format

*Copy system* in the tool produces this JSON, and *Load pasted system* reads it.

```json
{
  "name": "Venue – short description",
  "symptom": "What the customer reports",
  "custom": { "c_console_x": { "label": "Console X", "sub": "Dante card", "ins": [], "outs": ["Dante", "MADI"], "toggles": ["Output patch set"], "notes": "" } },
  "devices": [
    { "id": "con", "type": "c_console_x", "name": "Console X", "sub": "FOH", "count": 1, "x": 30, "y": 150, "set": {} },
    { "id": "amp", "type": "amp", "name": "d&b D90", "count": 6, "x": 300, "y": 150, "set": { "model": "D90", "input": "Milan" } }
  ],
  "links": [ { "f": "con", "t": "amp", "m": "Milan", "cable": "stp", "len": 5 } ]
}
```

- **`type`:** `console`, `stagebox`, `computer`, `prodigy_mp`, `prodigy_mc`, `maven_a`, `switch`, `dn1`, `dn2`, `ds10`, `ds20`, `ds22`, `ds1`, `ds100`, `ds100m`, `ds110`, `amp`, `dsp`, `analog`, or a custom `c_…` key.
- **`m` (connection type):** `Dante`, `Milan`, `AES67`, `Network`, `MADI`, `AES3`, `Analog`, `USB`.
- **`cable`:**
  - Ethernet: `stp`, `utp`, `fiber`
  - MADI: `coax`, `optical`, `sfp`
  - AES3: `aes`, `mic`
  - Analog: `xlr`
  - USB: `usb`
- **`set`** overrides any setting:
  - Dante: `sr`, `latency`, `flow`, `syncExt`, `pref`, `sub`
  - Milan: `msr`, `mpt`, `msub`, `mclk`, `mfmt`, `mmap`, `mred`
  - MADI: `mframe`, `mch`

## Adding a built-in device type

Most products can be added as **custom devices** in the page. A device that needs its own behaviour (slot modules, model-dependent inputs, special faults) gets an entry in the `LIB` object near the top of the script in `index.html`. The entry defines:

- `label` and `group`
- `settings`
- `io(m)`: the device's ports, which may depend on its settings
- `gates(m, ctx)`: conditions that block audio, cause dropouts, raise an error or add a note
- `faults` and `check` (checklist) text

Dante, Milan and MADI behaviour comes automatically from `io`. If you change the saved-system format, bump `KEY` (the local-storage key).

## Reference notes

- [`docs/device-notes.md`](docs/device-notes.md): device facts (d&b amplifiers, bridges, engines, DN1/DN2, DirectOut slot layouts, cable limits) with source links.
- [`docs/milan-notes.md`](docs/milan-notes.md): a Milan knowledge base with a step-by-step triage order. It is distilled from d&b TI 370 (Milan) v1.3, the Avnu Milan white paper and the DirectOut MILAN.IO manual.

## Notes

- The simulation models common failure behaviour to guide troubleshooting. It is not a substitute for manufacturer documentation or on-site measurement.
- Product names and trademarks belong to their owners.
- This repository ships without a license file. Add one, or keep the repository private, depending on who should be able to use it.
