# sing-box-ruleset

Daily pre-compiled binary rule-sets (`.srs`) for [sing-box](https://sing-box.sagernet.org/), built from upstream source rule-sets that only publish JSON.

Compiled binaries are published to the orphan `srs` branch (zero history bloat) and served directly via `raw.githubusercontent.com`:

| Upstream | Binary `.srs` URL |
| --- | --- |
| `ruleset.skk.moe/sing-box/domainset/reject.json` | `https://raw.githubusercontent.com/Kadxy/sing-box-ruleset/srs/sukka/domainset/reject.srs` |
| `ruleset.skk.moe/sing-box/non_ip/reject.json` | `https://raw.githubusercontent.com/Kadxy/sing-box-ruleset/srs/sukka/non_ip/reject.srs` |

Build metadata (version, timestamp, sizes, SHA-256) is recorded in [`manifest.json`](https://raw.githubusercontent.com/Kadxy/sing-box-ruleset/srs/manifest.json).
