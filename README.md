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
