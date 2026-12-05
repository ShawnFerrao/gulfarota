# Transport icons

27 transport icons, as SVG files, for use on this and future websites.
![All icons](preview.png)

## Three versions of every icon

| Folder | Colour | Use it when |
|---|---|---|
| `gold/` | Gold `#E3BE7A` (accents `#F2DBA8`) | You want the GAS gold. Details are see-through, so it works on any background. |
| `mono/` | `currentColor` | You want any colour. Paste the SVG inline and set `color:` in CSS; accents show at 55% strength. Details are see-through. |
| `original/` | Navy `#28375E`, blue `#3C7BC7`, white details | You want them exactly as in the original pack. Best on white. |

## Icon names

| | | | |
|---|---|---|---|
| `car-front` | `taxi-front` | `car-side-sedan` | `suv-side` |
| `jeep-side` | `moped` | `plane-takeoff` | `plane-top` |
| `truck-front` | `bicycle` | `bicycle-alt` | `motorcycle` |
| `scooter` | `ferry` | `train-front` | `cruise-ship` |
| `sailboat` | `bus-front` | `minibus` | `bus-side` |
| `tram` | `bullet-train` | `steering-wheel` | `metro-front` |
| `sailboat-small` | `car-compact` | `car-side` | |

The GAS Venue page (`elementor/venue.html`) uses `taxi-front`,
`train-front`, `car-front` and `plane-takeoff`, built into the page.

## Using them

- As an image: `<img src=".../gold/taxi-front.svg" alt="" width="32">`
- Inline (needed for `mono/` colours): paste the file's `<svg>` into the
  HTML. Each icon's mask has its own id (`gas-icon-<name>-cut`), so
  several icons can sit on one page. Using the same icon twice inline
  repeats that id; it still displays correctly.

## Source and licence

Converted from the Vecteezy collection "dark blue and white transport
vehicle icons" (asset 75515203). Check the Vecteezy licence before
using them on another site: free-licence assets usually need a visible
"Vecteezy" credit, while Pro-licence assets don't.
