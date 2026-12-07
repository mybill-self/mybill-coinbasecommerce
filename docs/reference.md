# Coinbase Commerce integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `coinbasecommerce`
- Class: `Modules\PaymentGateways\Coinbasecommerce\CoinbasecommerceGateway`
- Installed path: `modules/payment-gateways/coinbasecommerce/CoinbasecommerceGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — API Key. Settings > API keys in your Coinbase Commerce dashboard.
- `webhook_secret` (password), required — Webhook Shared Secret. Settings > Webhook subscriptions. Coinbase Commerce sets the webhook URL in the dashboard, not per payment, so add this site's webhook URL there.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
