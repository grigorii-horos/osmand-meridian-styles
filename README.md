# Meridian — clean day/night map styles for OsmAnd

Three map styles for [OsmAnd](https://osmand.net) (tested on 5.4) with a calm,
modern basemap palette. Each one has a day and a night variant inside the same
file, and OsmAnd switches between them with its day/night mode.

| Style | Character | Good for |
|---|---|---|
| `meridian_standard` | soft land, blue-grey roads, navy night | everyday browsing, public transport |
| `meridian_navigation` | white roads, strong highways, slate night | driving |
| `meridian_outdoors` | beige land, rich greens, visible trails; navy night | cycling, hiking |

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
3. *Configure map → Map style* and pick **Meridian standard**, **Meridian
   navigation** or **Meridian outdoors**. The style is remembered per profile.

## Palettes

`palettes/*.json` hold the colours by role (land, water, wood, park, roads,
labels, …), each with a `day` and a `night` value. The `.render.xml` files in
`rendering/` are generated from them (the generator is not part of this repository). Every OsmAnd colour attribute is mapped to
one of these roles, so all three styles share one structure and differ only in
colour. Some attributes use a role darkened or lightened by 15 % (outlines,
buildings) or with transparency (outer boundary line).

Where the colours come from:

- The palettes were tuned against widely used web basemap colour schemes
  (Mapbox's public basemaps among them) and then adjusted for OsmAnd's renderer.
- Paths, tracks and cycleways in Outdoors are grey/brown rather than white
  dashes, which OsmAnd would draw invisibly on the beige land.
- The Outdoors night variant is our own, built on the Standard night base.

## Not affiliated

Independent project, not made, endorsed or supported by Mapbox or any other
map provider. No third-party code, data, fonts or icons are included — only
colour values.

## License

MIT — see [LICENSE](LICENSE).
