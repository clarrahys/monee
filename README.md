# Beranda Screen - Android Vector Drawable

`res/drawable/beranda.xml` is an Android Vector Drawable (AVD) representing the
"Beranda" (Home) screen of a mobile app UI, exported from a design tool (Figma/Sketch).

## Notes / known issues
- File was originally named `Beranda.html.xml`; it is **not** HTML — it is an AVD
  (`<vector>` root) and belongs in `res/drawable/` with a lowercase name.
- 8-digit `fillColor` values (e.g. `#33FF3D00`, `#0DFFFFFF`, `#870B0B0B`) encode
  alpha (AARRGGBB). They render translucent only on API 24+. On API 21–23 the alpha
  is ignored (treated as opaque).
- Header logo: the large black circle nearly covers the green circle, leaving only a
  thin green crescent on the left — verify this matches the intended design.
