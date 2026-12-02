# X API Pay-Per-Use Cost & Rate-Limit Audit (For X Optimizer)

_Generated automatically on 2026-12-02 22:28 UTC by Gaspard Ledger (#6 CFO) & Soren Vance (#9 CTO)_

## Budget & Runway Parameters
- **Initial Prepaid Credit**: `$5.00`
- **Daily Hard Cap (Marathon Mode)**: `$0.05/day`
- **Safety Reserve**: `$0.25`
- **Total Spent**: `$0.0180` | **Remaining**: `$4.9820`
- **Guaranteed Runway at Cap**: `~94 days`
- **Companion 0€ LLM Calls Today**: `77`

## Endpoint Spend Breakdown
| Operation | Count | Total Cost (USD) |
|---|---|---|
| `owned_read` | 2 | `$0.0030` |
| `post_standard` | 1 | `$0.0150` |

## Active Cost Optimizations (Do Not Regress)
1. **-92.5% URL Surcharge Guard**: Strip `https://` from routine tweets (`$0.015` vs `$0.200`).
2. **Zero External Search Loops**: Never run `GET /2/tweets/search/recent` polling (`$0.005`/post).
3. **Owned Reads Only**: Mentions & own-tweet metrics capped at 1-2 reads/day (`$0.001`/resource).
4. **Cross-Post Free Channels**: Heavy link/image distribution goes to Bluesky ATProto & Telegram (`$0.00`).
