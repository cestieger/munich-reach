# Munich Reach

A map of how far you get in Munich on foot, by bike or by public transport in a given time.

- Tap the map, drag the pin or search to set a starting place.
- One travel mode shows three time bands. Several modes are shown together, one colour each.
- Add a second place to see the area within reach of both.
- Transit depends on the day and time, always entered in Munich time.

It is one static page with no build step, account or API key. Host the folder anywhere that serves HTTPS, such as GitHub Pages.

## How it works

| Part | Service |
| --- | --- |
| Transit arrival times at stops | [Transitous](https://transitous.org) ([sources](https://transitous.org/sources/)) |
| Walking and cycling areas | [Valhalla](https://valhalla.openstreetmap.de), run by FOSSGIS |
| Search | [Photon](https://photon.komoot.io) |
| Map | [OpenStreetMap](https://www.openstreetmap.org/copyright) |

From each stop reached, the app walks on in a circle for the time left, at 4.8 km/h with a 30% detour allowance. This ignores rivers and railway lines, so the edges are estimates.

These are free, community-run or fair-use services. Keep this app non-commercial and light on requests. [Transitous asks to be contacted](https://transitous.org/api/) before heavier use, such as more than 720 requests a day.

Questions or problems: open an issue in this repository.

## Licence

MIT
