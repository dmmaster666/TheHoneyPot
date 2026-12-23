# 🍯 The Honey Pot — Easy Setup Guide for Streamers

**The Honey Pot** is a live, draining tip bar that sits neatly along the **right side** of your Chaturbate stream (tucked below the Chaturbate logo and above the bottom buttons, so it never covers your face or the Lovense menu).

Instead of one tip buzzing for a few seconds and stopping, your whole room works together to fill the pot, climb through **5 levels**, trigger **Bonus Freezes & Surge Bonuses**, and keep the bar from draining back down!

---

## 📊 How the Levels Work

| Level | Tokens in Pot | Drain Speed | What It Feels Like |
| :--- | :---: | :---: | :--- |
| **EMPTY** | `0` | `0 / s` | Waiting for the first tip |
| **DRIP** | `1 – 99` | `-4 / s` | Low / Tease |
| **WARM** | `100 – 299` | `-5 / s` | Medium |
| **HOT** | `300 – 699` | `-6 / s` | High |
| **OVERDRIVE** | `700 – 1000+` | `-6 / s` | Max Intensity! |

* **🔥 Overflow Buzz:** The bar fills to `100%` at `1000` tokens, but extra tips **still count**! While the pot is above `1000`, it shows `🔥 OVERFLOW!` and the 🍯 honey pot on top buzzes intensely until the extra tokens drain back down to `1000`.
* **❄️ Bonus Freeze (`400+` tokens):** Any single tip of **`400` or more** pauses the drain for **`+15` seconds** (stacks up to **`30` seconds** max).
* **⚡ Surge Bonus (No Wasted Freezes!):** If a `400+` tip lands while the freeze is already full (`30s`), the extra freeze seconds automatically turn into **FREE bonus tokens** (`+3` tokens per extra second — up to **`+45` free tokens**) with a golden burst animation!

---

## 🛠️ Easy 4-Step Setup (No Coding Needed!)

### Step 1: Turn On the Chaturbate App
1. Open your Chaturbate **Broadcaster Dashboard** and launch **The Honey Pot** app.
2. You can leave all the settings on their defaults — they already match the OBS bar:
   - **Levels:** `1` (DRIP), `100` (WARM), `300` (HOT), `700` (OVERDRIVE)
   - **Pot Cap:** `1000`
   - **Freeze Tip / Time:** `400` tokens / `15` seconds
   - **Auto-Chat Reminders:** Off by default (turn on if you want automatic chat prompts every `90` seconds)

---

### Step 2: Copy Your Chaturbate "Events API" Link
This is the private link that lets the OBS bar see your live tips.

1. Go to your Chaturbate **Broadcaster Dashboard → Apps & Bots / API** (or your **Events API** page).
2. Find **Events API** and click **Copy**.

> [!IMPORTANT]
> Make sure you copy **Events API** — **NOT** *Stats API* and **NOT** *Events API (public)*.
> Keep this link private (like a password) and never show it on camera.

---

### Step 3: (Optional) Connect Your Lush or Domi Directly
Want **The Honey Pot** to automatically control your Lovense Lush or Domi so your toy gets stronger as the bar climbs? Follow these 3 quick steps:

1. **Prevent double-buzzing:** Open **Lovense Stream Master** (or the Lovense Extension) → Chaturbate settings → turn **OFF** normal Tip-to-Vibrate so normal tips don't fight The Honey Pot.
2. **Turn on Game Mode:**
   - Open the **Lovense Remote** or **Lovense Connect** app with your Lush/Domi connected.
   - Go to **Settings → Game Mode** and switch it **ON**.
   - Copy the local address it shows (usually `http://127.0.0.1:20010` on PC, or an IP like `http://192.168.1.50:20010` on your phone).
3. **Add it to your OBS link** in Step 4 by adding `&lovense=YOUR_GAME_MODE_ADDRESS` to the end!

*(Don't want to connect a toy? Just skip Step 3 and leave `&lovense=` out — the bar works great on its own!)*

---

### Step 4: Add the Bar to OBS Studio
1. Open **OBS Studio** and click on your main stream scene.
2. Under **Sources**, click **`+`** → **Browser**.
3. Name it `The Honey Pot` and click **OK**.
4. Uncheck **Local file** and paste this link (replacing `PASTE_EVENTS_API_HERE` with your link from Step 2):
   ```text
   https://dmmaster666.github.io/TheHoneyPot/?api=PASTE_EVENTS_API_HERE&obs=1
   ```
   *If you connected a Lush/Domi in Step 3, add `&lovense=` to the end like this:*
   ```text
   https://dmmaster666.github.io/TheHoneyPot/?api=PASTE_EVENTS_API_HERE&obs=1&lovense=http://127.0.0.1:20010
   ```
5. Set the size to match your stream canvas:
   - **Width:** `1920`
   - **Height:** `1080`
6. Click **OK**! The bar will appear cleanly along the right edge of your stream.

---

## 🎨 Optional Customizations (Just Add to the End of Your OBS Link)

| Add This to URL | What It Does | Example |
| :--- | :--- | :--- |
| `&scale=1.2` | Makes the whole bar bigger (`1.2`) or smaller (`0.8`) | `&scale=1.15` |
| `&side=left` | Moves the bar to the **left** edge instead of the right | `&side=left` |
| `&chat=1` | Shows a mini on-screen tip/status ticker next to the bar | `&chat=1` |
| `&cap=1000` | Changes the `100%` full mark on the bar | `&cap=1500` |
| `&barWidth=64` | Makes the honey tube thicker or thinner (default `56`) | `&barWidth=64` |

---

## ❓ Quick Troubleshooting

* **I updated something, but OBS still looks like the old version:**
  Right-click **The Honey Pot** in OBS → **Properties** → scroll to the bottom → click **Refresh cache of current page**.
* **Tips aren't moving the bar:**
  Double-check that you copied the **Events API** link (not *Stats API* or *Events API (public)*). If you want to test it in Chrome/Edge, paste the link without `&obs=1`, press **`F12`**, and check the **Console** or **Network** tab for red errors.
* **My Lush / Domi isn't vibrating:**
  1. Make sure **Game Mode** is switched **ON** in Lovense Remote / Connect.
  2. If your toy is connected to your **phone**, make sure your phone and streaming PC are on the **same Wi-Fi** and use the phone's IP address shown in Game Mode.
  3. Make sure normal Lovense tips are turned **OFF** in Stream Master so they don't override the Honey Pot.
* **Want to preview the bar & animations before going live?**
  Open [this link](https://dmmaster666.github.io/TheHoneyPot/) in your browser (without `&obs=1`) and click the **Test Mode** buttons at the bottom-left (`+15`, `+100`, `+400` three times to see the Surge burst & Overflow buzz!).
