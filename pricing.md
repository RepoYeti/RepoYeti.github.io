# RepoYeti pricing

Machine-readable summary for agents and buyers. Plain-language answer: **RepoYeti is free for personal and qualified non-profit use.** Commercial, business and government use requires a license from LunarWerx LLC.

## Product cost

| Item | Cost | Notes |
|---|---|---|
| RepoYeti daemon + dashboard, personal use | $0 | Covers personal use and qualified non-profits; the license defines both. Every feature; nothing is time-limited or feature-gated. |
| RepoYeti commercial license | **US$29/year or US$3/month per installation** | One subscription license per machine running the daemon. The phones and browsers you read it on are not counted. The subscription must remain active and be renewed to continue commercial use; there is no perpetual license. Cancel any time at https://checkout.connections.icu/manage. |
| Account / sign-in | $0, optional | Core git management (repo grid, fetch, commit, push, history, diffs) is fully self-hosted and works offline with no account. "Sign in with Connections" is only needed for the remote tunnel and optional settings sync, and is off by default. |

Buy a commercial license:
- Yearly (US$29/year): https://checkout.connections.icu/licence/9fc37e0d-5929-498d-8dcb-2328b5b35a3a
- Monthly (US$3/month): https://checkout.connections.icu/licence/a046b5de-a5de-41bf-805d-3e0708ec43c0

Checkout is handled by Connections, which is the name that appears on the receipt and the card
statement. Volume pricing for a team is available; ask on Discord (https://lunarwerx.com/discord/repoyeti).

## Costs the user actually bears (bring-your-own)

RepoYeti itself never charges for these; any cost comes from a third-party service the user chooses to connect.

| Feature | What it needs | Who sets the price |
|---|---|---|
| AI Smart Commit | An API key for one of: Groq, OpenAI, Claude, Gemini, OpenRouter, or DeepSeek | The AI provider, not LunarWerx. Groq is the suggested default and has a free tier that covers typical use (about 30 seconds to set up). Usage beyond a provider's free tier is billed by that provider, at that provider's rates. RepoYeti does not mark it up or take a cut. |
| Remote access tunnel | `cloudflared`, installed separately | Cloudflare's free tunnel tier; no RepoYeti charge. |

## What "free" does not include

- Hardware and hosting: RepoYeti runs on hardware the user already owns (their own computer stays on for the daemon to be reachable).
- Any AI provider costs above that provider's free tier, if the user exceeds it.

## License

Proprietary, all rights reserved by LunarWerx LLC. Earlier releases keep the license they came with. Third-party components retain their own licenses. Full text: https://github.com/LunarWerxs/RepoYeti/blob/main/LICENSE

## Current version

v1.7.0, https://github.com/LunarWerxs/RepoYeti/releases

## Links

- Home: https://repoyeti.com/
- Full brief: https://repoyeti.com/llms-full.txt
- Downloads and guides: https://github.com/LunarWerxs/RepoYeti
