# Route X

**[Open Route X — GitHub Pages](https://vedantsaxena631-debug.github.io/routex/)** · Requires initial Pages activation.

A responsive smart-city bus tracking and ticketing prototype for Gwalior.

## Run locally

Open `dist/index.html` in a modern browser, or serve the project:

```bash
python -m http.server 8000 --directory dist
```

Visit http://localhost:8000. No build step or API keys are required.

## Demo

Select **Sign in** or **Switch role** to explore passenger, driver, conductor, operator, government, ticket counter, smart bus stop and student services interfaces.

The app includes simulated moving buses, ETA estimation, ticket booking and PDF export, ticket ID validation, refund processing, occupancy updates, service alerts, student passes, feedback and accessibility controls.

## Tests

```bash
node test.cjs
```

## Limitations

This is a browser-local prototype, not a production transportation service. Maps are schematic, GPS and payments are simulated, arrival predictions use a mathematical baseline, and demo role switching is not real authentication. No payment, OTP, government or emergency-service integration is active. Data remains in local browser storage.
