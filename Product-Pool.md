# Product Pool - Current Trending Products

Ye list bot har 1 ghante me randomly pick karta hai auto-post ke liye.

## 1. Suit Collection (Swaran Collections Main)

| Product Name | Price | Source | Status |
|--------------|-------|--------|--------|
| Pink Premium Cotton Set | Rs 424 | 【entity-Meesho¦canonical_name=Meesho】 | Active |
| Teal Blue Chanderi Set | Rs 484 | 【entity-Meesho¦canonical_name=Meesho】 | Active |
| SHOTEC Yellow Embroidered | Rs 476 | 【entity-Flipkart¦canonical_name=Flipkart】 | Active |
| SAIRA NX Grey Set | Rs 599 | 【entity-Flipkart¦canonical_name=Flipkart】 | Active |

Caption Style: Ethnic Wear, Office Wear, Daily Wear

## 2. Comforter Collection - MOHKI HANDCRAFTS (NEW - 82% OFF)

**Common Link:** https://dl.flipkart.com/s/bGMXQLNNNN

| Color / Design | Price | MRP | Offer | Rating | Extra |
|----------------|-------|-----|-------|--------|-------|
| Blue-Flower | Rs 392 | Rs 1999 | 80% OFF | 3.2* (21) | Rs 75 OFF |
| Beige - Reversible Floral | Rs 367 | Rs 1999 | 82% OFF | - | Rs 71 OFF + 4 SuperCoins |
| Multicolor - Green Border | Rs 350 | Rs 1999 | 82% OFF | 3.7* (6) | Rs 67 OFF |
| Multicolors Leaf - NEW ARRIVAL | Rs 350 | Rs 1999 | 82% OFF | 4.3* (9) | Rs 67 OFF |

Features:
- All Season Comfort
- Microfiber
- Soft & Lightweight / Soft & Breathable
- Double Bed Size
- Reversible Floral Print

## How Bot Picks?

```python
# Fb-Auto-Post-PRODUCTION.py
products = [suit1, suit2, suit3, suit4, comforter1, comforter2, comforter3, comforter4]
selected = random.choice(products)
post_to_facebook(selected)