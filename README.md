# Coinbase Commerce for MyBill

Crypto payments (BTC, ETH, USDC, LTC and more) through Coinbase Commerce, confirmed by signed webhook and a charge status check.

This is the official Coinbase Commerce payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Coinbase Commerce website: https://commerce.coinbase.com
- Coinbase Commerce API documentation: https://docs.cdp.coinbase.com

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, CAD, AUD, JPY, INR, SGD, ZAR, BRL and NGN

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Coinbase Commerce** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Coinbase Commerce credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Webhook Shared Secret | password | Yes |

- **API Key** — Settings > API keys in your Coinbase Commerce dashboard.
- **Webhook Shared Secret** — Settings > Webhook subscriptions. Coinbase Commerce sets the webhook URL in the dashboard, not per payment, so add this site's webhook URL there.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-coinbasecommerce/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
