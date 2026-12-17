
# [Who’s Afraid of The Blues](https://afraid.blue/)

Internet artwork **in progress** by [ACJ](http://a22b.com/), 2022. Hommage to [Barnett Newman](https://en.wikipedia.org/wiki/Barnett_Newman).

![Blues.](https://afraid.blue/blues.svg)

## Implementation

The artwork is a static, full-viewport SVG generated from the recorded values in `data.json`. The same Twig partial produces the inline artwork and the standalone `web/blues.svg`; the relative band widths are derived from the recorded user counts. No runtime JavaScript is needed. The stored data are part of the artwork and are not refreshed automatically.

Run `npm run build` to render the existing Twig templates into `web/`, the document root. The icon generation tasks are separate from the artwork build.

## Data revision — 2026-12-16

Band widths use worldwide monthly active users in millions. The available figures are not a synchronized census; each entry in `data.json` records its source, observation date and limitations.

| Platform | Millions | Basis | Colour |
| --- | ---: | --- | --- |
| LinkedIn | 433 | [September 2026 extrapolation from EU data](https://www.socialmediatoday.com/news/linkedin-increases-push-against-inauthentic-activity/829385/) | `#0A66C2` |
| Facebook | 3070 | [December 2023, last standalone company disclosure](https://investor.atmeta.com/investor-news/press-release-details/2024/Meta-Reports-Fourth-Quarter-and-Full-Year-2023-Results-Initiates-Quarterly-Dividend/default.aspx) | `#0866FF` |
| X | 600 | [April 2025, rounded executive claim](https://digiday.com/marketing/with-600-million-users-xs-linda-yaccarino-doubles-down-on-dismissing-journalism/) | `#000000` |
| Mimesia | 0 | Existing placeholder, not a measured count | `#2269CA` |

Newer ad-reach estimates, total registered memberships, and combined X/Grok audiences are not substituted for platform MAUs. The artwork remains a static snapshot. The SVG icon follows the updated composition; existing raster icons and external historical screenshot have not been regenerated. The sitemap's last modification date comes from the artwork revision date rather than the build date.
