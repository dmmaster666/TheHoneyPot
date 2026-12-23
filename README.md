# 🍯 The Honey Pot — Easy Setup Guide for Streamers

**The Honey Pot** is a live, draining tip bar that sits neatly along the **right side** of your Chaturbate stream (below the Chaturbate logo and above the bottom buttons, so it never covers your face or the Lovense menu).

Your whole room works together to fill the pot, climb through **5 levels**, trigger **Bonus Freezes & Surge Bonuses**, and keep the bar from draining back down!

---

## 📊 How the Levels Work

| Level | Tokens in Pot | Drain Speed | Intensity |
| :--- | :---: | :---: | :--- |
| **EMPTY** | `0` | `0 / s` | Waiting for first tip |
| **DRIP** | `1 – 99` | `-4 / s` | Low / Tease |
| **WARM** | `100 – 299` | `-5 / s` | Medium |
| **HOT** | `300 – 699` | `-6 / s` | High |
| **OVERDRIVE** | `700 – 1000+` | `-6 / s` | Max Intensity! |

* **🔥 Overflow Buzz:** The bar fills to `100%` at `1000` tokens, and extra tips **still count**! While above `1000`, it shows `🔥 OVERFLOW!` and the 🍯 honey pot on top buzzes intensely until the extra tokens drain back down to `1000`.
* **❄️ Bonus Freeze (`400+` tokens):** Any single tip of **`400` or more** pauses the drain for **`+15` seconds** (stacks up to **`30` seconds** max).
* **⚡ Honey Surge (Pot Boost):** If a `400+` tip lands while the freeze is already near or at `30s`, the extra freeze seconds automatically add **Bonus Honey** straight to the meter (`+3` Bonus Honey per extra second — up to **`+45` Pot Boost**) with a golden burst animation!
* **💬 Viewer Help Command (`!pot`):** Viewers can type **`!pot`** in chat at any time to receive a private summary of the rules and current pot level (no chat spam!). You can also turn on **Auto-Chat Reminders** in the Chaturbate App settings to periodically remind the room that The Honey Pot is running.

---

## 🚀 Step-by-Step Setup (2 Minutes, No Coding!)

Follow these steps in order so you only have to copy and paste once:

### Step 1: Add the Bar in OBS Studio
1. Open **OBS Studio** and select your main stream scene.
2. Under **Sources**, click **`+`** → **Browser**.
3. Name it `The Honey Pot` and click **OK**.
4. Uncheck **Local file**.
5. Set the canvas size:
   - **Width:** `1920`
   - **Height:** `1080`
6. Copy and paste this **starting link** into the **URL** box — **do not click OK yet** (leave the cursor at the very end right after `&api=`):
   ```text
   https://dmmaster666.github.io/TheHoneyPot/?obs=1&api=
   ```

---

### Step 2: Paste Your Chaturbate Events API Link
1. In your browser, open your Chaturbate **Broadcaster Dashboard → Apps & Bots / API** (or your **Events API** page).
2. Find **Events API** and click **Copy**.
   > [!IMPORTANT]
   > Copy **Events API** — **NOT** *Stats API* and **NOT** *Events API (public)*. Never show this link on camera.
3. Go straight back to the open OBS **URL** box and **Paste** it right after `&api=` (no spaces!).
   - Your finished URL should look like:
     ```text
     https://dmmaster666.github.io/TheHoneyPot/?obs=1&api=https://eventsapi.chaturbate.com/events/yourname/your-secret-token/
     ```
4. Click **OK** in OBS! Your Honey Pot bar is now live on your stream.

---

### Step 3: Turn On the Chaturbate App
1. Open your Chaturbate **Broadcaster Dashboard** and launch **The Honey Pot** app.
2. Leave all settings on their defaults — they already match your OBS bar (`1 / 100 / 300 / 700`, `1000` cap, `400` freeze tip / `15s`).
   - *(Optional: Turn on **Auto-Chat Reminders** in the app settings if you want automatic chat prompts every `90` seconds.)*

---

### Step 4 (Optional - Highly recommended for the room): Connect Your Lovense Lush or Domi
Want **The Honey Pot** to automatically control your Lush or Domi so your toy gets stronger as the bar climbs?

1. **Turn off normal Lovense tips** so they don't collide: open **Lovense Stream Master** (or Lovense Extension) → Chaturbate settings → switch **Tip-to-Vibrate OFF**.
2. **Turn on Game Mode:** open **Lovense Remote** or **Lovense Connect** → **Settings → Game Mode → ON**, and note the local address (usually `http://127.0.0.1:20010` on PC, or your phone's Wi-Fi IP like `http://192.168.1.50:20010`).
3. In OBS, right-click **The Honey Pot** → **Properties**, click at the very end of your **URL** box, and add:
   ```text
   &lovense=http://127.0.0.1:20010
   ```
4. Click **OK**! Your toy will now follow the Honey Pot automatically (`DRIP` → `WARM` → `HOT` → `OVERDRIVE`).

---

## 🎨 Optional Tweaks (Add to the End of Your OBS URL)

| Add to End of URL | What It Does | Example |
| :--- | :--- | :--- |
| `&scale=1.2` | Makes the whole bar bigger (`1.2`) or smaller (`0.8`) | `&scale=1.15` |
| `&side=left` | Moves the bar to the **left** edge instead of the right | `&side=left` |
| `&chat=1` | Shows a mini on-screen tip/status feed next to the bar | `&chat=1` |
| `&cap=1000` | Changes the `100%` full mark on the bar | `&cap=1500` |
| `&barWidth=64` | Makes the honey tube thicker or thinner (default `56`) | `&barWidth=64` |

---

## ❓ Quick Troubleshooting

* **OBS still shows an old version after an update:**
  Right-click **The Honey Pot** in OBS → **Properties** → scroll to the bottom → click **Refresh cache of current page**.
* **Tips aren't moving the bar:**
  1. Make sure there are **no spaces** in your OBS URL and that you pasted **Events API** (not *Stats API* or *Events API (public)*).
  2. To test in Chrome/Edge, paste your link without `&obs=1`, press **`F12`**, and check the **Console** or **Network** tab for red errors.
* **My Lush / Domi isn't vibrating:**
  1. Make sure **Game Mode** is **ON** in Lovense Remote / Connect.
  2. If your toy is connected to your phone, make sure your phone and streaming PC are on the **same Wi-Fi** and use the phone's IP shown in Game Mode.
  3. Make sure normal Lovense tips are turned **OFF** in Stream Master.
* **Want to preview the bar & animations before going live?**
  Open [this link](https://dmmaster666.github.io/TheHoneyPot/) in your browser and click the **Test Mode** buttons at the bottom-left (click `+400` three times in a row to preview the Freeze, Surge burst, and Overflow buzz!).
