# n8n Workflows

Import-ready **n8n 1.x** automation workflows covering payment onboarding, scheduled inbox digests, and automated social publishing.

---

## Overview

This repository contains sanitized, import-ready `.json` workflow definitions designed for self-hosted or cloud n8n instances—keeping all credentials and secrets externalized.

## Workflows Included

1. **Telegram Invite After Payment (`workflows/telegram-invite-after-payment.json`)**
   Razorpay webhook → verifies captured payment → generates a single-use Telegram invite link (48-hour expiry, 1 member) → emails the invite link to the buyer.
2. **Zoho Important-Mail Digest (`workflows/zoho-important-mail-digest.json`)**
   Runs every 8 hours → searches Zoho inbox → filters for customer, payment, brand deal, program, or security messages → sends a concise digest to Telegram.
3. **Instagram Post to Story (`workflows/instagram-post-to-story.json`)**
   Checks every 30 minutes → locates the newest post published ~2 hours ago → publishes it to Instagram Stories via the Instagram Graph API (exactly once per post).

## Technology Stack

- **Automation Engine:** n8n (1.x workflow JSON format)
- **Integrations:** Webhooks, REST APIs, Razorpay, Telegram Bot API, Zoho Mail OAuth2, Instagram Graph API

## How It Works

Each JSON file defines triggers (cron schedules or webhooks), conditional filters, and HTTP/API nodes that connect services cleanly without storing credentials in source control.

## Setup & Usage

1. Open **n8n → Workflows → Import from File** and select a file from `workflows/*.json`.
2. Configure your own credentials in n8n (no secrets are stored in this repository):
   - Razorpay webhook secret (workflow 1)
   - Telegram bot token and chat ID (workflows 1 & 2)
   - Zoho Mail OAuth2 / API token (workflow 2)
   - Instagram Graph API token and user ID (workflow 3)
3. Replace placeholder IDs (`YOUR_ZOHO_ACCOUNT_ID`, `YOUR_IG_USER_ID`, `YOUR_TELEGRAM_CHAT_ID`) and toggle the workflow **Active**.

## Project Status

- **Status:** Active collection of reusable n8n automation templates

## Contributing & License

- **Contributions:** Suggestions, workflow improvements, and bug fixes are welcome via pull request. Never include real tokens or secrets in PRs.
- **License:** No open-source license file is currently specified in the repository.
