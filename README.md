# My-Repository

## scripts/genimg

Generate an image from a text prompt via [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/).

```bash
export CLOUDFLARE_ACCOUNT_ID=...   # dash.cloudflare.com -> Workers & Pages -> Account ID
export CLOUDFLARE_API_TOKEN=...    # token with "Workers AI : Read"

scripts/genimg "a red maple on a misty lake at dawn" lake.jpg 8
```

| arg | default | notes |
| --- | --- | --- |
| `prompt` | *required* | text description |
| `out` | `image.jpg` | output path |
| `steps` | `8` | flux-1-schnell caps at 8 |
| `model` | `@cf/black-forest-labs/flux-1-schnell` | see below |

Output is a 1024x1024 JPEG.

### Cost

The free allowance is **10,000 neurons/day** (~170 images), no card required.
Only `@cf/...` models draw on it:

- `@cf/black-forest-labs/flux-1-schnell`
- `@cf/stabilityai/stable-diffusion-xl-base-1.0`

Partner models (`flux-2-pro`, `seedream-4.0`, `recraft/*`) are billed per image
in USD and are **not** covered. See the [pricing page](https://developers.cloudflare.com/workers-ai/platform/pricing/).

`CLOUDFLARE_API_TOKEN` may be omitted where an egress proxy injects the
`Authorization` header for `api.cloudflare.com`.

## docs/

Reference figures for 9 mm magazine compatibility between AK-pattern and AR-9 hosts.

| File | What it is |
| --- | --- |
| `images/mag-compatibility.png` | Schematic comparing the Draco NAK-9 (Glock well), Draco 9S (CZ Scorpion well) and Spike's ST-9 (Glock well), with a per-host verdict table |
| `images/st9-promag-composite.png` | Photo composite: ProMag AK-A24 (32 rd) seated in a Spike's ST-9 Factory SBR |
| `images/st9-promag-annotated.png` | The same composite, annotated with the collar interference and insertion-depth problem |
| `mag-compatibility.html` | Source for the schematic. Self-contained — open in a browser, or screenshot it to regenerate the PNG |

### Caveats

These are **visualisations, not fitment tests**. The composite is assembled from two
manufacturer product photos shot at different angles and lighting. Insertion depth,
magazine-catch engagement and feed-lip height are not verified and cannot be verified
from photographs.

The open question is the ProMag's collar: it is roughly 31% wider than the magazine
body above it, so only the straight Glock-pattern section can enter a magazine well.
Whether that section is long enough to reach the feed lips and engage the ST-9's
magazine catch before the collar bottoms out is a dimension neither manufacturer
publishes. Confirm with ProMag before buying.

Product photographs are the property of Spike's Tactical and ProMag Industries and are
included here for reference only.
