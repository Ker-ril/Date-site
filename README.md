# Date Invitation 💌: an interactive invite page

A small single-page web app for inviting someone on a date: instead of typing a reply, they pick a day and an evening plan with a few clicks. On confirmation, the page can send a Telegram notification to the organizer and offers a one-click "Add to Google Calendar" link.

**Live demo:** https://ker-ril.github.io/YOUR-REPO-NAME/

![Screenshot](screenshot.png) *The UI is in Ukrainian.

## How it works

1. **Pick a date** from the next 7 days, or choose a custom one
2. **Pick a plan** (movie, walk, dinner, picnic...) or type your own idea
3. **Confirmation** screen with a summary and an "Add to Google Calendar" button
4. A floating 🎁 button shows a random compliment

## Tech stack

- Plain **HTML, CSS and JavaScript**: no frameworks, no build step
- CSS animations (floating hearts, transitions, pulsing button)
- Google Fonts: Caveat, Fraunces, Quicksand
- Simple state management with a single state object and step-based rendering

## Integrations

- **Telegram Bot API**: sends a notification when a choice is confirmed
- **Google Calendar**: generates a pre-filled event link (no API key needed)

## Run locally

Open `index.html` in a browser. The page is fully self-contained and needs no server.

## Configuration (optional Telegram notifications)

In the `CONFIG` section of `index.html`, set your own values:

```js
TELEGRAM_BOT_TOKEN: 'YOUR_BOT_TOKEN',
TELEGRAM_CHAT_ID: 'YOUR_CHAT_ID',
```

Create a bot with [@BotFather](https://t.me/BotFather) to get the token. To find your chat ID, send `/start` to your bot and open `https://api.telegram.org/bot<TOKEN>/getUpdates`.

If the placeholders are left unchanged, the notification is skipped and the rest of the app works as usual.

> **Security note:** this is a client-side page, so any token placed in the code is visible to anyone who opens it. For anything beyond a personal project, send notifications through a small server-side proxy (e.g. a serverless function) and keep the token in environment variables.
