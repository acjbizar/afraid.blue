
# [Who’s Afraid of The Blues](https://afraid.blue/)

Internet artwork **in progress** by [ACJ](http://a22b.com/), 2022. Hommage to [Barnett Newman](https://en.wikipedia.org/wiki/Barnett_Newman).

![Blues.](https://afraid.blue/blues.svg)

## Implementation

The artwork is a static, full-viewport SVG generated from the recorded values in `data.json`. The same Twig partial produces the inline artwork and the standalone `web/blues.svg`; the relative band widths are derived from the recorded user counts. No runtime JavaScript is needed. The stored data are part of the artwork and are not refreshed automatically.

Run `npm run build` to render the existing Twig templates into `web/`, the document root. The icon generation tasks are separate from the artwork build.
