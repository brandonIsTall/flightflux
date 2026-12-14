# Flight Flux: additions to the foac.info Privacy Policy

Draft text for https://www.foac.info/privacy-policy, written to match the existing policy's
voice and structure. Not legal advice.

## 1. Add to the app list in Section 1 (Introduction)

Flight Flux — A web app showing long-haul flights currently in the air, colored by the temperature change from departure to arrival. Available on the web.

## 2. Add as a new subsection at the end of Section 2 (Information We Collect)

**Flight Flux**

Flight Flux does not require an account and does not ask for, collect or store your name, email address, phone number, location or any other personal information. It does not use cookies, advertising or analytics.

**Stored on your device.** To load quickly and remember your settings, Flight Flux stores the following in your web browser. This information stays on your device and is not sent to us:

- Your temperature unit preference (°C or °F).
- A copy of recent flight and weather data, so the globe appears right away on your next visit.
- The app's own files (code, fonts and map data), so it loads quickly and keeps working on a poor connection.

You can remove all of it at any time by clearing your browser's site data for Flight Flux.

**Information processed by our hosting provider.** Flight Flux is hosted on Cloudflare. As with any website, Cloudflare receives your IP address and basic request details (such as the data requested, your browser type and the time) in order to deliver the app. We use your IP address only to limit how many flight searches can be made per minute, so the service stays available for everyone, and we do not keep it. Cloudflare's request logs, which we may review to fix problems, are kept for up to 7 days and can include flight numbers you search for.

**Aircraft photos.** When you open a flight's details, your browser may load a photo of the aircraft directly from the third-party service that hosts it. That service receives your IP address, as with any website you visit.

**Flight and weather data.** Flight positions, routes and temperatures are retrieved by our servers from OpenSky Network, adsbdb and Open-Meteo. Your browser does not contact these services, and no information about you is sent to them.

## 3. Add to Section 8 (Data Retention and Deletion)

Place after the Money Mondays paragraph and before the SMS paragraph, matching the "For [app], …" pattern of the others.

For Flight Flux, which does not use accounts, we do not retain any personal data. Information stored in your web browser stays on your device until you clear your browser's site data, and Cloudflare's request logs are deleted automatically after 7 days. Because we hold nothing that identifies you, there is no Flight Flux data to request deletion of.

## Basis in the code (for keeping this accurate)

| Statement | Source |
|---|---|
| Unit preference in localStorage | `web/src/store.ts` (`ff:units`) |
| Cached API data in IndexedDB | `web/src/main.tsx` (`ff:query-cache`, idb-keyval) |
| IP used only for the search rate limit | `worker/src/index.ts` (`SEARCH_LIMITER`, 10/min), `worker/wrangler.jsonc` |
| Request logs, 7-day retention (Free plan) | `worker/wrangler.jsonc` (`observability.enabled`), `worker/README.md` log note |
| Aircraft photo loaded by the browser | `web/src/ui/DetailPanel.tsx` (`aircraft.photoUrl`) |
| No cookies or analytics | No such code in `web/` or `worker/` |
