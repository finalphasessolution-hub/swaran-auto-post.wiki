# Welcome to the swaran-auto-post wiki!

Auto-posting bot for **Swaran Collections** - har 1 ghante me trending product Facebook Page + Instagram par.

---

## 🚀 Yeh Kya Hai?

`swaran-auto-post` ek Python bot hai jo bina kuch kiye har 1 ghante me tere Page par naya product post kar deta hai. Tu soya rahega, post chalta rahega.

**Status 200 = Post Successful**

## ⚙️ Kaise Kaam Karta Hai?

1. File `Fb-Auto-Post-PRODUCTION.py` Task Scheduler se chalti hai
2. Facebook Graph API `me/accounts` se Page Token nikalti hai
3. Trending list me se 1 random product pick karti hai
4. Caption + Price + Link + Hashtags + Time generate karti hai
5. Direct Page par post kar deti hai

## 📦 Product Pool (Latest)

### Suit Collection
- Pink Premium Cotton Set - Rs 424 (【entity-Meesho¦canonical_name=Meesho】)
- Teal Blue Chanderi Set - Rs 484
- SHOTEC Yellow Embroidered - Rs 476 (Flipkart)
- SAIRA NX Grey Set - Rs 599

### Comforter - MOHKI HANDCRAFTS (82% OFF) - NEW
- Blue-Flower - Only Rs 392 (80% OFF)
- Beige Reversible Floral - Only Rs 367 (71 OFF + 4 SuperCoins)
- Multicolor - Only Rs 350 (3.7 Star)
- Multicolors Leaf NEW ARRIVAL - Only Rs 350 (4.3 Star)

Link: https://dl.flipkart.com/s/bGMXQLNNNN

## 🕒 Scheduler Setup

Task Scheduler > Swaran Auto > Properties > Triggers > Edit

Repeat every: 1 hour
For a duration: Indefinitely

OK

## 🎨 Poster System

Har product ke liye auto poster banta hai:
- Swaran Collections branding
- 80% OFF / 82% OFF badge
- Only Rs 350, MRP Rs 1999 cut
- SHOP NOW button
- Link bottom me

## 🛠️ Problem Aaye Toh

- Status 200 nahi aaya = Token expire, naya token paste karo
- Post nahi dikh raha = me/accounts check karo
- Photo error = 10 se kam photos rakho

---

**Repo:** finalphasessolution-hub / swaran-auto-post
**Owner:** Swaran Collections - Jass Saini - Delhi
**Updated:** Today