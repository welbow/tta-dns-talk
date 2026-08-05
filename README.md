# DNS Talks

A two-part talk on DNS, presented at [TechTalk Augusta](https://techtalkaugusta.com/).

Slides are written in [Marp](https://marp.app/) markdown and exported to PowerPoint.

## Part 1 — What Is DNS?

*A (brief) history and how your computer knows where everything is.*

| | |
| --- | --- |
| Slides (source) | [talk1.md](talk1.md) |
| Slides (PowerPoint) | [tta-dns-talk1.pptx](tta-dns-talk1.pptx) |

Covers the era of `HOSTS.TXT` and why it stopped scaling, Paul Mockapetris and
the RFCs that defined DNS, the domain hierarchy, how a recursive lookup actually
works, caching and TTLs, and the common record types — A, CNAME, MX, NS, SOA and
TXT.

## Part 2 — Troubleshooting DNS

*The tools, the failure modes, and why it's always DNS.*

| | |
| --- | --- |
| Slides (source) | [talk2.md](talk2.md) |
| Slides (PowerPoint) | [tta-dns-talk2.pptx](tta-dns-talk2.pptx) |

Covers proving a problem is actually name resolution, the cross-platform
toolkit, reading a `dig` response and its status codes, and the failure modes
that cause most real incidents — stale caches, negative caching, search domains,
the hosts file, split-horizon DNS and VPNs, browser DNS-over-HTTPS, and blocked
port 53. Ends with two worked scenarios and a section on troubleshooting a domain
you host yourself.

## Building the slides

Both decks use the external [Rosé Pine](https://rosepinetheme.com/) Marp theme by
RAINBOWFLESH: <https://rainbowflesh.github.io/css/rose-pine-moon.css>

**VS Code** — install the [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
extension and register the theme in your settings:

```jsonc
"markdown.marp.themes": [
    "https://rainbowflesh.github.io/css/rose-pine-moon.css"
]
```

Then use *Marp: Export Slide Deck…* from the command palette.

**Command line** — download the theme CSS locally, then:

```sh
npx @marp-team/marp-cli talk2.md \
    --theme-set rose-pine-moon.css \
    --pptx -o tta-dns-talk2.pptx
```

PowerPoint export renders each slide as an image, so the resulting decks are not
editable as text.

## Author

Jason Wellband — [welbow](https://github.com/welbow/)
