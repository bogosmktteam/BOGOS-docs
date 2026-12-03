---
description: >-
  Sync your BOGOS-created Free Gift offers with your TikTok Shop. Less setup
  effort and a more seamless, platform-native shopping experience.
---

# TikTok Shop

By connecting BOGOS with TikTok Shop, merchants can create and manage Free Gift offers directly in BOGOS and sync eligible promotions to TikTok Shop, making it easier to run gift campaigns while delivering a smoother shopping experience for TikTok customers.

### How to Integrate BOGOS with TikTok

{% hint style="success" %}
If you run into any issues, just contact our support team and we'll be happy to help!
{% endhint %}

<mark style="background-color:$info;">**Step 1: Install BOGOS and Set Up Your Gift Offers**</mark>

First, install[ BOGOS from the Shopify App Store](https://apps.shopify.com/freegifts?utm_source=HelpDoc\&utm_medium=Integration\&utm_campaign=TikTok).

Once installed, open the BOGOS app and create your desired Free Gift offers.

{% hint style="warning" %}
Make sure your Free Gift offers are set to **Active** so they can be synced to TikTok Shop after the integration is enabled.
{% endhint %}

![](<../.gitbook/assets/Pasted image 2026-11-30 03.47.51.png>)

<mark style="background-color:$info;">**Step 2: Install**</mark> [<mark style="background-color:$info;">**TikTok from the Shopify App Store**</mark>](https://apps.shopify.com/tiktok?utm_source=integration\&utm_medium=BOGOS_app)

<mark style="background-color:$info;">**Step 3: Enable the BOGOS–TikTok Integration**</mark>

* Open the BOGOS app in your Shopify admin.
* Navigate to **Integration** page.
* Find TikTok and click Connect.
* Select I have already installed.

![](<../.gitbook/assets/Pasted image 2026-11-30 03.47.56.png>)

* Click Connect TikTok Shop.

![](<../.gitbook/assets/Pasted image 2026-11-30 03.48.01.png>)

You will be redirected to the TikTok Shop connection page.

* Enter the requested information (optional).
* Click Install to proceed.

![](<../.gitbook/assets/Pasted image 2026-11-30 03.48.06.png>)

* Review the consent terms and tick the consent checkbox.
* Click Authorize to grant the required permissions.

![](<../.gitbook/assets/Pasted image 2026-11-30 03.48.09.png>)

Once authorization is complete, the BOGOS–TikTok integration will be successfully activated.

![](<../.gitbook/assets/Pasted image 2026-11-30 03.48.14.png>)

You will then be redirected to the integration management page in BOGOS, where you can manage your TikTok integration.

![](<../.gitbook/assets/Pasted image 2026-11-30 03.48.21.png>)

### How to Check Your Synced Free Gift Offers

After enabling the integration, your active Free Gift offers created in BOGOS will be synced to TikTok Shop.

To check whether your promotions have been successfully synced:

1. Open TikTok Shop Seller Center.
2. Navigate to Shop & Promotions.
3. Select Promotions.
4. Go to Manage Promotions.

You can find and review the promotional offers synced from BOGOS in this section.

### Which BOGOS Offers Sync to TikTok Shop

#### 3 TikTok Promotion Types

BOGOS offers sync to TikTok Shop as one of three TikTok promotion types. A product can belong to only one TikTok promotion at a time, so not every BOGOS offer can be synced.

* **Gift with Purchase (GWP)**: TikTok adds the gifts to the cart automatically. Used when every gift is 100% free, all gifts are auto-added, and each gift is 1 unit with no "for every…" repeat.
* **Buy X Get Y (BXGY)**: the customer adds the gift to the cart. Used in all other gift cases: gift discounted by a whole-number % or a fixed amount, customer chooses the gift, or a "for every…" repeat. TikTok has no gift-selection pop-up.
* **Free shipping**: no gift. TikTok removes the shipping fee at checkout.

| **BOGOS offer setup**                                                  | **Syncs when**                                                                                  | **Not synced when**                                                                | **TikTok promotion**                          | **To trigger on TikTok**                                 |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------- | -------------------------------------------------------- |
| Spend X Get Gift: 100% free gifts, all auto-added, 1 unit each         | A single minimum spend                                                                          | A maximum spend is set, or a product purchase condition is added                   | GWP (Customer spends $X)                      | Reach the minimum spend; gifts are added automatically   |
| Spend X Get Gift: discounted gift, customer _chooses_, or "for every…" | Same as above                                                                                   | Same as above                                                                      | BXGY (Minimum purchase amount)                | Reach the minimum spend, then add the gift to the cart   |
| Several shop-wide Spend X offers with different thresholds             | Only 1 offer syncs: the one with higher priority, or the one created first if priority is equal | The other offers are Skipped                                                       | Depends on the gift setup of the synced offer | Same as that type                                        |
| Buy X Get Y: 100% free gifts, all auto-added, 1 unit each              | All variants of the condition products are selected                                             | Only one color or size is selected                                                 | GWP (Customer buys N units)                   | Buy the required quantity; gifts are added automatically |
| Buy X Get Y: discounted gift, customer chooses, or "for every…"        | Up to 10 condition products, all variants selected                                              | More than 10 condition products, or only one color or size selected                | BXGY                                          | Buy the required quantity, then add the gift to the cart |
| BOGO (gift is the same as the condition product)                       | —                                                                                               | Never synced                                                                       | —                                             | —                                                        |
| Free shipping                                                          | Whole shop, or specific products with no threshold                                              | Specific products with a threshold; % off shipping; fixed amount off shipping (US) | Free shipping                                 | Shipping fee is waived at checkout                       |

#### **General Conditions**

* **Gifts**: No decimal % or fixed-price gifts, no more than 20 gifts per order, and every gift must already be listed on TikTok Shop. A specific gift variant can be chosen only when the gift is 100% free and auto-added.
* **Targeting**: Whole shop or specific products only. Collections, tags, vendors and exclusions are not supported. The offer must be Active and have no sub-conditions.
* **Overlapping products**: If two offers share a product, the offer with higher priority is kept, or the one created first if priority is equal. The other offer is Skipped.

#### Known limitations

* **Mobile app only for automatic gifts**: Gift with Purchase gifts are added to the cart in the TikTok mobile app. On the TikTok desktop/web shop, the gift is not added to the cart.
* **One-way sync**: Offers sync from BOGOS to TikTok Shop only. Changes made to a synced promotion in TikTok Shop Seller Center are not synced back to BOGOS, so always edit the offer in BOGOS.
* **One shop-wide offer at a time**: If several shop-wide offers are active at the same time, only one is synced (higher priority, or the one created first if priority is equal). The other offers are Skipped. Turn on shop-wide offers one at a time.
* **Tiered offers**: Only one tier is synced to TikTok Shop for now.
* **TikTok orders in Shopify**: The TikTok promotion appears in the Shopify order as one discount named “Seller discount”, spread across the order lines (not shown on the gift line). Free shipping appears as $0 shipping, without the original shipping fee.

{% include "../.gitbook/includes/need-help-with-bogos.md" %}
