# Chat Hoops

A Twitch chat interactive basketball overlay. Viewers throw spinning coins into a moving basket by sending messages in chat. Designed as an OBS browser source overlay.

## How to use

1. **Open the setup page** — visit `index.html` (or the GitHub Pages URL for your fork).
2. **Fill in your channel name** and choose your trigger type and background.
3. **Copy the generated URL** and paste it into OBS as a Browser Source at **1920×1080**.
4. Set the browser source background to transparent in OBS (check "Allow transparency").

### Trigger options

| Setting | Behavior |
|---|---|
| Every message | Any chat message throws a ball |
| Emotes only | Only messages containing a Twitch emote throw a ball |
| Custom command | Only messages starting with e.g. `!shoot` throw a ball |
