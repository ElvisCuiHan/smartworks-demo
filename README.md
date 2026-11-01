# SMARTWorks browser demonstration

Website: https://elviscuihan.github.io/smartworks-demo/

This repository contains only the static research demonstration: the visual SMART design editor, browser template exports, saved synthetic preference results, and saved protocol/SAP examples. Numerical fitting and AI generation require the separate Python applications. Do not upload clinical participant records here.

The original SMARTWorks, SEQUOIA, and manuscript development repositories are separate and remain private. This repository does not contain their Git histories, Python backend, private protocols, company SAP templates, or credentials.

The `docs/` directory is the reviewed publication output. Its `publication-manifest.json` records file hashes and the browser-only scope. Original MIT, Apache-2.0, and frontend dependency notices are in `docs/licenses/`.

The public export uses base path `/smartworks-demo/`. The source build uses `VITE_PUBLIC_DEMO=1` and Vite base `/smartworks-demo/design/`; the allowlisted export uses `--base-path /smartworks-demo/`.

Authors: Elvis Han Cui and Yating Zou. Contact: elviscuihan@g.ucla.edu.
