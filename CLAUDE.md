# Force Logger: notes for making changes

- The whole app is `index.html` (markup, styles and one module script); there is no build step. GitHub Pages serves this folder from `main`.
- Every change that is published must bump the version in **three** places to the same new value (format `YYYY.MM.DD-N`):
  1. `const VERSION = '…'` near the top of the script in `index.html`
  2. `version.json`
  3. `const CACHE = 'force-logger-…'` in `sw.js`
  Open copies of the app compare `version.json` with their own `VERSION` and offer a reload when they differ.
- Sensor protocol: PASCO Wireless Force Acceleration Sensor (PS-3202) over Web Bluetooth; see the comments above `class PascoSensor`. Calibrations and runs are stored in IndexedDB (`force-logger` database), so keep the store names and the calibration format (`version: 2`) compatible, or users lose their saved data.
- Test in Demo mode before publishing; the page must work in Chrome and Edge.
