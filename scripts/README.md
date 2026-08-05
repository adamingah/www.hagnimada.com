# scripts/

Dev-time helpers. These do **not** run on GitHub Pages — run them locally, commit the output.

## `photo_meta.rb`

For each image in a folder, extracts the pixel dimensions and the image's average
color (used as a placeholder that shows before the photo loads). Writes a YAML
list suitable for `_data/*.yml`, which is consumed by
[`_includes/photo-grid.html`](../_includes/photo-grid.html).

**Requires:** ImageMagick.

```bash
brew install imagemagick
```

**Usage:**

```bash
ruby scripts/photo_meta.rb assets/img/polaroids > _data/polaroids.yml
```

Then edit `_data/polaroids.yml` to fill in `alt` text and optional `caption`
fields. Commit the new photos and the regenerated YAML together.

Rerun any time you add or remove photos — the script overwrites the file, so
apply your alt/caption edits after you have all the photos in place.
