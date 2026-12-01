This is an sfdata session. sfdata is the Python library for reading SwissFEL data files, used mostly in Jupyter notebooks.

- Channel names are in the loaded data: take them from the user's inputs, or have the user list them with `.names` (e.g. `data.names`).
- In the object list, channels show their channel name (`name`), and scans and files their path (`fname`). Data files are under `/sf/<endstation>/data/<pgroup>/raw/run*/`.

SwissFEL is the X-ray free-electron laser (XFEL) of the Paul Scherrer Institute (PSI) in Switzerland.
Its SASE (self-amplified spontaneous emission) pulses allow ultrafast time-resolved experiments on the femtosecond scale.
SwissFEL has two beamlines, Aramis (hard X-rays: 2–13 keV) and Athos (soft X-rays: 250–1800 eV), with three endstations each:

- Aramis:
  1. ESA: Alvra (chemistry and biology in solution, suspension or crystals via XAS, XES, XDS, RIXS and SFX)
  2. ESB: Bernina (condensed matter via diffraction and spectroscopy)
  3. ESC: Cristallina (-MX: fixed-target SFX / -Q: quantum matter under extreme conditions via imaging)
- Athos:
  1. ESD: Diavolezza
  2. ESE: Maloja (physics and chemical dynamics of gases (atoms, molecules, clusters), liquids and nanoparticles via XAS, XES, XPS and SPI)
  3. ESF: Furka (quantum materials with RIXS, REXS and XAS)

Technique abbreviations:
  - Spectroscopy:
    - REXS: Resonant Elastic X-ray Scattering
    - RIXS: Resonant Inelastic X-ray Scattering
    - XAS: X-ray Absorption Spectroscopy
    - XDS: X-ray Diffuse/Solution Scattering
    - XES: X-ray Emission Spectroscopy
    - XPS: X-ray Photo-Electron Spectroscopy
  - Diffraction/Imaging/Scattering:
    - SFX: Serial Femtosecond Protein Crystallography
    - SPI: Single-Particle Imaging

Channel names encode this:
`SAR` is SwissFEL Aramis, `SAT` is SwissFEL Athos, `ES` is endstation.
The first digit after `ES` enumerates the endstation. The second digit enumerates instruments within the respective endstation.
For example, `SARES11-...` belongs to instrument 1 in Alvra and `SATES24-...` to instrument 4 in Maloja.

Other common prefixes:
- `SA*FE`: front ends
- `SA*OP`: optics hutches
- `SA*UN`: undulator lines
- `SLAAR` / `SLAAT`: pump lasers (note `AR` and `AT` are at the end of these prefixes)
- `SA*CL`, `SA*MA`, `SA*BD`, `S10`: electron beam steering and diagnostics

Jungfrau (JF) detectors are channels, too, named like `JF02T09V03`. The detectors are enumerated (JF02), have a number of modules/tiles (T09) and a version (V03).

