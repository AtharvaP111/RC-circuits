# RC Circuits — Interactive Simulators

Browser-based simulators for RC circuits: transient waveforms, animated schematics and live node voltages. Everything runs client-side in plain HTML + JavaScript — no build step, no dependencies.

**Live site:** https://atharvap111.github.io/RC-circuits/

## Simulators

| Simulator | What it shows | Link |
|---|---|---|
| R–2C series / R–C shunt transient | Step, ramp and impulse response with animated current flow, capacitor charge and polarity, live node voltages and a time scrubber. τ = (4/3)RC | [Open](https://atharvap111.github.io/RC-circuits/r2c-rc-transient/) |

## Repository layout

```
RC-circuits/
├── index.html              ← landing page linking to every simulator
├── README.md
└── r2c-rc-transient/
    └── index.html          ← simulator (single self-contained file)
```

## Adding a new simulator

1. Create a folder named after the circuit (for example `rc-low-pass-bode/`) and save the simulator inside it as `index.html`.
2. In the root `index.html`, copy the existing `<a class="card" ...>` block, then change its `href`, title, description and tags.
3. Add a row to the table above.
4. Commit to `main`. GitHub Pages redeploys automatically in a minute or two, and the new simulator is live at `https://atharvap111.github.io/RC-circuits/<folder-name>/`.
