# TheHoneyPot
CB App honeypot

# 🍯 HoneyPot — Interactive Tip Meter for Chaturbate

**HoneyPot** is a dynamic, constantly draining tip meter built for Chaturbate. Instead of a static tip menu, viewers work together to fill the pot, unlock higher **Lovense vibe tiers**, trigger **Bonus Freeze** rounds, and keep the bar from dropping back down.

It comes in two parts that work together (or separately):
1. **Chaturbate Developer Portal App** — Runs natively inside Chaturbate to manage the pot, dynamic drain, chat alerts, and the 3-row room panel.
2. **OBS Top-Edge Overlay (`index.html` / `honeypot-overlay.html`)** — An animated, glossy honey bar that floats along the **top-right edge** of your stream (designed with a built-in left safe zone so it doesn't cover the top-left Lush/Lovense menu).

---

## ✨ Features

* **Tiered Drain Curve:** The higher the pot climbs, the faster it drains—keeping the room engaged without feeling rigged.
* **Drop Warnings & Level-Up Alerts:** Automatic chat/overlay notices warn the room when the pot is about to fall to a lower tier.
* **Bonus Freeze Rounds:** A single large tip pauses the drain while keeping the current intensity locked.
* **Top-Left Safe Zone:** Anchored to the top-right (`safeLeftPx: 340` by default) to stay clear of the standard Lush/Lovense menu.
* **Zero-Code OBS Setup:** Plug your Chaturbate Events API URL into the hosted link using `?api=`—no editing HTML required.
* **Built-In Test Mode:** Open the HTML file locally in a browser to test tips, tiers, and freezes (test buttons hide automatically inside OBS).

---

## 📊 Default Tier Calibration

| Tier | Pot Range (Tokens) | Vibe Level | Drain Rate | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **EMPTY** | `0` | `0 / 20` | `0.0 / s` | Waiting for the first tip |
| **DRIP** | `1 – 99` | `5 / 20` | `0.2 / s` | Easy to start and maintain |
| **WARM** | `100 – 249` | `10 / 20` | `0.5 / s` | Heating up toward HOT |
| **HOT** | `250 – 499` | `15 / 20` | `1.0 / s` | High vibe, steady drain |
| **OVERDRIVE** | `500 – 750` (cap) | `20 / 20` | `2.0 / s` | Max vibe, fast drain |

* **Default Bonus Freeze Trigger:** `100` tokens in a single tip pauses the drain for `60` seconds.

---

## 🚀 Quick Setup for Broadcasters (OBS Overlay)

1. Open **OBS Studio** and go to your main stream scene.
2. Under **Sources**, click **`+`** → **Browser**.
3. Uncheck **Local file** and paste this URL (replacing the placeholder with your personal Chaturbate Events API URL):
   ```text
   https://YOUR_GITHUB_USERNAME.github.io/honeypot/?api=YOUR_EVENTS_API_URL
