# SIKLAS Control Center

Prototype dashboard for SIKLAS (Sistem Konversi Limbah Agro-Sawit), a black soldier fly rearing system for palm oil mill residues.

> **All data are simulated.** No field or laboratory data are included. This repository shows the dashboard interface only. It is not evidence of system performance.

## Contents
- `index.html`: single-page 3D dashboard of one rearing rack
- `assets/siklas-bsf-rack.glb`: 3D model
- `vendor/`: three.js and Draco decoder (third party)

Not included: ESP32 firmware, n8n workflows, vision model, real data.

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## License
Code: MIT (see `LICENSE`).
