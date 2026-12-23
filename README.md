# bshop-wholesale-api-docs
Public docs for the BShop Myanmar Wholesale API — live Robux quotes, Group Payout &amp; Plus Transfer orders, eligibility checks, and wallet balance.
# BShop Myanmar — Wholesale API Documentation

Public overview for the **BShop Myanmar Wholesale API**, allowing approved resellers, storefronts, and bots to quote Robux prices, check Roblox eligibility, place automated Group Payout or Plus Transfer orders, and manage a pre-loaded MMK wallet.

**Full interactive docs (source of truth):** https://bshopmyanmar.com/en/developers  
**Storefront:** https://bshopmyanmar.com/en/ | **Burmese:** https://bshopmyanmar.com/mm/

## Base URL

```text
https://api.bshopmyanmar.com
```

## Authentication

Request access inside the BShop MiniApp / WebApp (**Wallet → Developer API Credentials**) after your wholesale dealer account is approved.

- `X-Wholesale-Key: YOUR_API_KEY` — required on queries and quotes (also accepts `Authorization: Bearer YOUR_API_KEY`).
- `X-Wholesale-Secret: YOUR_API_SECRET` — required on sensitive balance-debiting requests.

Never commit API keys or secrets to public repositories.

## Quickstart

### Get your tier rate (`cURL`)

```bash
curl -s "https://api.bshopmyanmar.com/api/wholesale/robux/rate?delivery_channel=plus" \
  -H "X-Wholesale-Key: YOUR_API_KEY"
```

### Calculate a quote (`Python`)

```python
import os, requests

res = requests.post(
    "https://api.bshopmyanmar.com/api/wholesale/robux/quote",
    headers={"X-Wholesale-Key": os.environ["BSHOP_API_KEY"]},
    json={
        "delivery_channel": "plus",
        "amount_robux": 1000,
        "recipients": [
            {"username": "Player1", "amount_robux": 500},
            {"username": "Player2", "amount_robux": 500},
        ],
    },
    timeout=15,
)
res.raise_for_status()
print(res.json())
```

## Endpoint Overview

| Group | Method | Path | Purpose |
| :--- | :--- | :--- | :--- |
| Auth | `GET` | `/api/wholesale/key` | Inspect & verify API credentials |
| Auth | `POST` | `/api/wholesale/key/generate` | Rotate API credentials |
| Pricing | `GET` | `/api/wholesale/robux/rate` | Get tier unit rate (MMK / Robux) |
| Pricing | `POST` | `/api/wholesale/robux/quote` | Calculate total MMK order quote |
| Orders | `POST` | `/api/wholesale/robux/order` | Place Group Payout or Plus Transfer order |
| Orders | `GET` | `/api/wholesale/robux/orders` | List wholesale orders |
| Orders | `GET` | `/api/wholesale/robux/orders/{order_number}` | Get order & recipient status |
| Orders | `POST` | `/api/wholesale/robux/orders/{order_number}/cancel` | Cancel unsent Plus recipients |
| Eligibility | `GET` / `POST` | `/api/wholesale/eligibility/check` | Check single Roblox account eligibility |
| Eligibility | `POST` | `/api/wholesale/eligibility/batch` | Batch check multiple accounts |
| Groups | `GET` | `/api/wholesale/group-requirements` | List active payout groups & join links |
| Groups | `GET` / `POST` | `/api/wholesale/group-requirements/check` | Check user against group requirements |
| Wallet | `GET` | `/api/wholesale/balance` | Check MMK wallet balance & stock |
| Wallet | `GET` | `/api/wholesale/status` | Check live delivery service status |
| Wallet | `GET` | `/api/wholesale/balance/transactions` | Read wallet transaction ledger |
| Security | `GET` | `/api/wholesale/security/status` | Inspect security settings |
| Security | `POST` | `/api/wholesale/security/allowed-ips` | Update dealer IP whitelist |

*Note: For Group Payout orders, Roblox requires recipients to remain in the payout group for 15 continuous days before payout. Plus Transfer requires a 16+ age-verified account.*

## Rate Limits

- **Orders:** `10 req/min`
- **Holds & Eligibility:** `30 req/min`
- **Quotes:** `60 req/min`

## Official Links

- Storefront (EN): https://bshopmyanmar.com/en/
- Storefront (MM): https://bshopmyanmar.com/mm/
- Full API Docs: https://bshopmyanmar.com/en/developers
- Robux Buying Guide: https://bshopmyanmar.com/en/guides/robux-buy-myanmar
- Telegram: https://t.me/BshopByBlanky
- Facebook: https://www.facebook.com/BshopByBlanky
- TikTok: https://www.tiktok.com/@bshopbyblanky
- YouTube: https://youtube.com/@bshopbyblanky
- Discord: https://discord.gg/4uMkzsesv9
