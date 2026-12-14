# Flight Flux: draft page for foac.info

Paste-ready copy for a standalone Squarespace page (suggested URL slug: `/flight-flux`).
Each `##` heading is a Text block heading; `[Image: …]` lines mark where an image or video
block goes. The one line marked **CONFIRM** is a guess about why you started the project, so
check it before publishing.

---

# Flight Flux

**Every long-haul flight in the air right now, colored by the weather it left and the weather it's flying into.**

[Button: Launch Flight Flux → https://flightflux.brandonisaacjames.workers.dev]

[Image: hero video or GIF of the globe spinning, about 10 seconds, looped]

## Where it came from

When I was in college in Los Angeles, my roommate lived in Chicago. And if there's one thing you need to know about these cities and winter, it's that January is brutally cold in Chicago and can be perfectly pleasant in LA. In early 2014, there was the Polar Vortex in the American Midwest and LA was it's usual warm self. 

My memory is that on the day he flew back to LA, the temperature swing from takeoff to landing was 100 degrees Farenheit which only really makes sense for January 6th and there's no reason he would have returned a full week before classes resumed. 

Spotty memory aside, I remember thinking when he shared this with me that it'd be interesting know which flights had the biggest temperature swings from takeoff to landing given the differences in climates between the two cities. 

That curiosity sat dormant for several years before I returned to it and built Flight Flux to answer this question.

## What you're looking at

Flight Flux is a slowly turning globe with about 150 long-haul flights on it, all of them in the air right now. Each route is a line that blends from the temperature where the plane took off to the forecast temperature where and when it's going to land.

- **Blue** is cold, **red** is hot, and a mild-to-mild flight stays a calm gray (the scale is centered on 15°C, which felt like the "neither" point).
- The part of the route already flown is solid and the part still ahead is translucent, so you can tell at a glance how far along each plane is.
- Hover a line for the numbers, or click it and the camera flies down into a stylized cockpit that rides along the route with a little glass-cockpit display.
- There's also a sortable list of every flight on the globe, a leaderboard of the biggest temperature swings from the last day, week and month, and a replay for flights that have already landed.

[Image: hover tooltip over a route]
[Image: cockpit view with the HUD]

## Picking 150 flights out of thousands

At any moment there are somewhere around 6,000 aircraft being tracked worldwide, which is way too many lines for a globe to stay readable. So the app keeps a curated set:

- Only flights over 2,500 km, since long arcs are what look good on a globe.
- Ranked by how big the temperature change is, with some spread across regions so it isn't all North Atlantic.
- A flight that's already on the globe stays put unless a newcomer is clearly better (about 5° more dramatic), and there's a cap on swaps per hour so lines don't flicker in and out.

Search works on everything the server knows about though, so if your flight isn't one of the 150 you can still find it.

## Making it feel like an instrument

The design rule I kept coming back to was that color only ever means temperature. Everything else on screen (buttons, panels, text) is cool grays, so the routes are always the most vivid thing in the frame and blue/red never doubles as "this is a link". I checked the color scale so colorblind viewers can still tell the cold and hot ends apart, and every number on screen also shows up as an actual number so color is never the only signal.

It's dark only, because the glow on the lines, the city lights and the atmosphere just don't work on a light background. Numbers are set in a monospaced font (Geist Mono) so they read like instruments, and only animations that served a clear purpose were built. The globe spins because the data is live, the dashes on the route flow because that's the direction of travel, and so on.

My favorite piece is the loading screen, which I called the "Thermal Boot". When the app loads, a wireframe globe draws itself, planes ping in as positions arrive, routes trace out in gray, and then each line floods with color from the origin outward like a thermal camera warming up. It's tied to real loading progress, so it never fakes being done and it plays faster on repeat visits when the data is cached.

[Image: GIF of the Thermal Boot sequence]

## The parts that fought back

The whole thing runs on free tiers (live positions from OpenSky Network, routes from adsbdb, temperatures from Open-Meteo, and Cloudflare for hosting), which kept it fun but also meant most of the build ended up being about working around limits. A few of the more memorable ones:

- **Cloudflare couldn't reach the flight data.** The plan was for a small Cloudflare server to fetch positions for everyone. It turned out OpenSky simply doesn't answer requests coming from Cloudflare's network, from any data center I tried. So positions are fetched by a short job on GitHub Actions instead (about 35 seconds, every 5 minutes), which hands them off to Cloudflare for everything else.
- **The scheduled job that never ran.** GitHub's own scheduler ran that job every 3 to 7 hours instead of every 5 minutes, and a Cloudflare cron I set up never fired at all. What ended up working was having the server's own alarm kick off each run.
- **Running out of reads at 8:40pm UTC.** The free database tier allows 5 million row reads a day, and the first version reloaded everything every time it woke up. It hit the cap one evening and the app was down until midnight UTC. Now it reads only what it needs (2 to 5 rows on most wake-ups) and pauses itself before it gets near the limit.
- **Flights showing up late.** For a while a flight could be in the air for over an hour before it appeared. Some of that is unavoidable (there are no receivers in the middle of the ocean), but a lot of it was how the world was being swept for new planes. The fix I like best is a "departure watch": the app remembers when flights usually take off and takes a quick look around that airport right after, which costs almost nothing compared to sweeping the whole region.

None of this shows up on screen, which I think is kind of the point. It just looks like a globe of planes.

## How I built it

I built Flight Flux with Claude Code . I wrote the plan first (what it should look like, the design rules, which free data sources to use), and then worked through it in phases: the server, the globe, the hover and detail panel, the cockpit, the loading sequence and the polish. The first full version came together in a couple of hours, and the following days were mostly measuring how it behaved live and tuning it.

## What's next

Flight Flux is a hobby project meant to be educational and entertaining. It's non-commercial by design because the free data it depends on is licensed for non-commercial use. I'll keep tuning how quickly new flights show up, and I'd like to get it running smoothly on more phones.

[Button: Launch Flight Flux → https://flightflux.brandonisaacjames.workers.dev]

*Data from OpenSky Network, adsbdb, Open-Meteo (CC BY 4.0) and Natural Earth. Full credits are in the app's Data sources sheet.*
