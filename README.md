# sunday-best/cdn

Static assets for Sunday Best client sites, served via [jsDelivr](https://www.jsdelivr.com/).

Webflow cannot host `.js` files, so browser-imported modules live here and are
pulled over jsDelivr, which supplies correct MIME types and CORS headers.

**Always import from a version tag, never from `@main`.** Untagged URLs are not
immutable and jsDelivr caches aggressively.

## `the-sanctuary/tullian/`

Tegaki handwriting bundle for the Tullian display font (The Sanctuary).

| File | Purpose |
|---|---|
| `tullian.js` | ES module, **default-exports** the Tegaki bundle. Import this. |
| `tullian.ttf` | Source font. Resolved by `tullian.js` via `import.meta.url` — **must stay in the same folder**. |
| `glyphData.json` | Raw stroke data, inlined into `tullian.js`. Kept for regeneration. |

```js
import tullian from 'https://cdn.jsdelivr.net/gh/sunday-best/cdn@1.1.0/the-sanctuary/tullian/tullian.js';
```

### Font limitations (verified against the bundle)

- **Single-case.** `a–z` map to the same glyph outlines as `A–Z`, so all text
  renders as capitals regardless of the casing typed into the component prop.
- **No `& - ( ) / @ # $ % + = _ ~ < > [ ] { } | ^ \` * `.** These have no glyph and
  render as nothing, silently. Taglines must avoid them — write "and", not "&".
- Available: `A–Z`, `a–z`, `0–9`, space, and `! " ' , . : ; ?` plus curly quotes.

Regenerate at <https://gkurt.com/tegaki/studio/> (upload the `.ttf`). The studio
emits a `.ts` file using import attributes; `tullian.js` here is the
browser-native ESM conversion of that output.

### Rendering settings

Generated with **Euclidean** distance transform and **round** line caps. The studio
 auto-detects `butt` caps for this font, which renders visible comb-tooth artifacts
along every stroke edge. Always set caps to round when regenerating.
