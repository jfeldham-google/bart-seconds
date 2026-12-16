# bart-seconds

A phone web app that counts down to BART train arrivals to the second.

BART's real-time API only reports whole minutes. Each reading puts the arrival
inside a 60-second window, and the app overlaps the windows from successive
readings (BART refreshes about every 15 seconds) to narrow the arrival time,
typically to within about ±8 seconds after a couple of minutes. Each countdown
shows its current ± uncertainty.

## Use

Open the GitHub Pages site on your phone and use "Add to Home Screen".
Tap **Stations** to pick stations and direction. Settings are saved on the device.

Everything is in `index.html`; it calls `api.bart.gov` directly from the browser
using BART's public API key (you can enter your own in settings).
