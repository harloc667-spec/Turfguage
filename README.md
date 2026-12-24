# TurfGauge

This is the first installable web-app prototype for TurfGauge.

## What's included
- Home and Profile tabs with a fixed bottom navigation bar.
- Live 7-day forecast from Open-Meteo.
- Uses device location when permission is granted; otherwise falls back to Mount Gambier, South Australia.
- Daily GDD estimate from forecast high/low temperatures.
- Editable grass type, PGR product, lawn size, GDD base, target, starting GDD and temperature units.
- Profile settings saved locally on the device.
- Refreshes weather every 30 minutes while the app is open.

## Important
The default base temperature (10°C), target (200 GDD) and starting GDD (108) are placeholders for the prototype, not validated PGR advice. Verify the correct settings for the chosen grass and product using local turf guidance and the product label. The spray-condition notes are reminders, not a substitute for label directions.

Weather is supplied by Open-Meteo. Internet access is required for fresh forecasts. Geolocation and service workers require HTTPS when hosted.

## Put it on an iPhone Home Screen
1. Upload the contents of this folder to an HTTPS static host (for example, GitHub Pages).
2. Open the published HTTPS address in Safari on the iPhone.
3. Tap Share, then Add to Home Screen.
4. Name it TurfGauge and tap Add.

The app files are ready, but this ZIP is not itself a hosted website. A public HTTPS address is needed before iPhone's Add to Home Screen feature can install it.
