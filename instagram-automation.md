---
description: Build Instagram automation scripts and bots safely and effectively
---

# 📸 Instagram Automation Workflow

This workflow guides the implementation of Instagram automation tools, ensuring compliance, safety, and reliability while adapting to the user's preferred technology stack.

## 1. 🎯 Understand Requirements and Constraints

Ask the user to clarify their automation goals:
- **Primary Use Case:** What are you trying to automate? (e.g., content scheduling, data scraping, engagement/liking, DM auto-responses, follower analysis)
- **Tech Stack Preferences:** Do you have a preferred language/framework? (e.g., Python with `instagrapi` or `selenium`, Node.js with `puppeteer` or `playwright`, or official Instagram Graph API)
- **Scale and Frequency:** How often will this run, and what is the expected volume of actions?
- **Authentication:** Will this run on a single specific account or as a multi-user SaaS application?

*Wait for the user's response before proceeding.*

## 2. 🛡️ Choose the Right Approach

Based on the user's answers, propose the most suitable approach:
- **Official Instagram Graph API:** Best for business accounts, scheduling, reading comments, and DM responses. Safest, but limited functionality.
- **Browser Automation (Playwright/Puppeteer):** Good for mimicking human behavior. Higher risk of bans, requires managing sessions/cookies.
- **Private API Wrappers (e.g., Python's `instagrapi`):** Extensive functionality. High risk of bans if misused. Requires proxy and delay management.
- **Mobile Emulation (Appium):** Very safe but complex. Good for heavy automation.

## 3. 🏗️ Setup & Infrastructure

Set up the project foundation:
- Initialize the project with the chosen stack (e.g., `npm init`, `poetry init`, or `python -m venv`).
- Install required dependencies.
- Create a configuration file (e.g., `.env`) for credentials, proxies, and settings. **Remind the user NEVER to commit this file.**
- Create a `.gitignore` to exclude `.env`, `node_modules`, `__pycache__`, session files, and logs.

## 4. 🧠 Core Implementation Best Practices

Implement the automation with the following safety and reliability principles:
- **Session Management:** Save and load cookies/session files to avoid repeated logins, which trigger security flags.
- **Human-like Delays:** Implement randomized delays (e.g., random sleep between 5-15 seconds) between actions. Do not perform actions with robotic precision.
- **Error Handling & Retry Logic:** Handle rate limits (`429 Too Many Requests`), challenge required errors, and network errors gracefully.
- **Proxies:** If scaling or using private APIs, implement proxy rotation (residential or 4G mobile proxies are heavily recommended for Instagram).
- **Logging:** Add robust logging to track automation progress, track actions taken per day, and record failure points.

## 5. 🛠️ Development & Testing

- Write the core automation script in modular, single-responsibility functions.
- Instruct the user to **test the script using a burn/test account first**, not their primary or valuable account.
- Validate that session resumption works correctly to avoid repeated logins.
- Verify rate limit handling and error logging.

## 6. 🚀 Deployment & Monitoring

- Guide the user on deploying the script. Options include:
  - Local execution (cron jobs or Windows Task Scheduler).
  - headless VPS (Virtual Private Server) with a process manager like PM2, screen, or systemd.
  - Serverless functions (only practical if using the official graph API).
- Set up alerting (e.g., Discord/Slack/Telegram webhooks) for when the script encounters blocks, requires a re-login challenge, or completes its daily quota.
