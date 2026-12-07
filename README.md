# n8n Workflows

The n8n automations behind AIwithDPK — running on my own n8n instance at n8n.aiwithdpk.com (self-hosted on AWS EC2, Mumbai).

## Workflows

### 1. Telegram invite after course payment
`workflows/telegram-invite-after-payment.json`
Razorpay webhook → check payment is captured → create a **single-use Telegram invite link** (48-hour expiry, 1 member) → email the link to the buyer from contact@aiwithdpk.com.

Honest note: the live production flow for this currently runs on Make.com. This file is the n8n port of the same flow, same steps, same 48-hour single-use invite.

### 2. Zoho important-mail digest
`workflows/zoho-important-mail-digest.json`
Runs every 8 hours → searches the Zoho inbox → keeps only mail about customers, payments, brand deals, programs or security → sends a short digest to Telegram. Everything else is skipped.

### 3. Instagram post to story after 2h
`workflows/instagram-post-to-story.json`
Checks every 30 minutes → finds the newest post published about 2 hours ago → shares it to Stories via the Instagram Graph API (create media container, then publish). Each post is storied exactly once.

## Setup

1. Import a file: n8n → Workflows → Import from File.
2. Add your own credentials (nothing secret is in this repo):
   - Razorpay webhook secret (workflow 1)
   - Telegram bot token + your chat ID (workflows 1 and 2)
   - Zoho Mail OAuth2 / API token (workflow 2)
   - Instagram Graph API token + your IG user ID (workflow 3) — replace `YOUR_ZOHO_ACCOUNT_ID`, `YOUR_IG_USER_ID` and `YOUR_TELEGRAM_CHAT_ID`.
3. Set each workflow Active.

## Files

- `workflows/*.json` — import-ready n8n workflow files (n8n 1.x format).
