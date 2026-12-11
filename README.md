# Mapbox-like map styles for OsmAnd

Three map styles for [OsmAnd](https://osmand.net) (tested on 5.4) with the
colours of the Mapbox basemaps. Each one has a day and a night variant inside
the same file, and OsmAnd switches between them with its day/night mode.

| Style | Inspired by | Good for |
|---|---|---|
| `mapbox_standard` | Mapbox Standard (day / night light preset) | everyday browsing, public transport |
| `mapbox_navigation` | Mapbox Navigation Day / Night | driving |
| `mapbox_outdoors` | Mapbox Outdoors (night variant is our own, on the Standard night base) | cycling, hiking |

The styles only recolour OsmAnd's default renderer (`depends="default"`): every
object rule, icon, route layer and render setting of the default style keeps
working. The difference is colour only.

## Screenshots

| | Day | Night |
|---|---|---|
| **Standard** | ![](screenshots/standard_day.jpg) | ![](screenshots/standard_night.jpg) |
| **Navigation** | ![](screenshots/navigation_day.jpg) | ![](screenshots/navigation_night.jpg) |
| **Outdoors** | ![](screenshots/outdoors_day.jpg) | ![](screenshots/outdoors_night.jpg) |

## Install

1. Copy the files from `rendering/` to the phone, into OsmAnd's data folder:
   `Android/data/net.osmand.plus/files/rendering/`
   (or `net.osmand` for the free version).
2. Restart OsmAnd.
3. *Configure map → Map style* and pick **Mapbox standard**, **Mapbox
   navigation** or **Mapbox outdoors**. The style is remembered per profile.

## Palettes

`palettes/*.json` hold the colours by role (land, water, wood, park, roads,
labels, …), each with a `day` and a `night` value. The `.render.xml` files in
`rendering/` are generated from them (the generator is not part of this repository). Every OsmAnd colour attribute is mapped to
one of these roles, so all three styles share one structure and differ only in
colour. Some attributes use a role darkened or lightened by 15 % (outlines,
buildings) or with transparency (outer boundary line).

Where the colours come from:

- **Navigation** and **Outdoors (day)** — literal colours from the Mapbox style
  JSON (`navigation-day-v1`, `navigation-night-v1`, `outdoors-v12`), evaluated
  at zoom 15.
- **Standard** — sampled from top-down renders of Mapbox Standard with the
  `day` and `night` light presets.
- Paths, tracks and cycleways in Outdoors are grey/brown instead of Mapbox's
  white dashes, which OsmAnd would draw invisibly on the beige land.

## Not affiliated with Mapbox

This is an independent project. It is not made, endorsed or supported by
Mapbox. "Mapbox" names the visual reference only. No Mapbox code, data, fonts
or icons are included — only colour values.

## License

MIT — see [LICENSE](LICENSE).
