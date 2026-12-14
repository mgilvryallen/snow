# Snowpack

Snow piles up the screen to this winter's depth at a mountain snow station, with a faint dashed line where it usually sits on this date. If it snowed since the day before, it's snowing on the screen too.

**Use it:** https://mgilvryallen.github.io/snow/

- Starts on Big Red Mountain, the SNOTEL station on the Siskiyou crest a few miles west of Mount Ashland. Tap the station name to pick any SNOTEL station in the West, by name or nearest to you.
- Tap the snow for the details: snow water against its median, the deepest it's been this winter and on record, and a chart of this winter against the usual.
- The faint layers in the snow are this winter's storms.
- The sky follows the time of day.
- Now and then a bird or animal of that station's mountains passes by, picked by region, elevation and season: a Clark's nutcracker or Canada jay, a snowshoe hare, a marten, a fox, elk, a pika popping up in summer. It's rare on purpose. Add `?visit=any` to the link to call one up sooner.
- To link straight to a station, add its number, state and network: `mgilvryallen.github.io/snow/#341:OR:SNTL`.

## Put it on your phone

- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, tap the menu, then **Install app** (or **Add to Home screen**).

It then opens like a regular app. Offline it shows the last readings it loaded.

## Where the numbers come from

Daily readings from the USDA Natural Resources Conservation Service [SNOTEL network](https://www.nrcs.usda.gov/programs-initiatives/sswsf-snow-survey-and-water-supply-forecasting-program), read straight from its public Air and Water Database API (no key needed). Readings are provisional and post about once a day. The usual depth is the median depth on that date over the station's own past winters (Big Red Mountain's go back to 2000). Snow water is compared with its official 1991 to 2020 median. Place names typed in the station search (a town, a peak, a lake) are looked up on [OpenStreetMap](https://www.openstreetmap.org/copyright) through komoot's free [Photon](https://photon.komoot.io) search, which sends it what you type.

## Make your own copy

Click **Use this template** on GitHub, change `DEFAULT_STATION` in `index.html` to your own station, then go to **Settings → Pages**, set the source to the `main` branch, and GitHub hosts it for free at `your-username.github.io/snow/`. No build step.

Made by [M'Gilvry Allen](https://mgilvryallen.com).
