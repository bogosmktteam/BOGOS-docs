---
description: >-
  Learn how to use Shopify Sidekick with BOGOS to check offer analytics, look up
  existing offers, and create new offers, all from Sidekick chat.
---

# Use BOGOS with Shopify Sidekick

Shopify Sidekick now connects with BOGOS, so you can check offer analytics, look up existing offers, and create new BOGOS offers directly from Sidekick chat.

Shopify Sidekick is Shopify's built-in AI assistant, available on all Shopify plans. To connect Sidekick with BOGOS, you need to have BOGOS: Free Gift Bundle Upsell installed on your store.

Using BOGOS with Shopify Sidekick includes **4 main capabilities:**

1. Grant Sidekick access to BOGOS.
2. Check BOGOS offer analytics.
3. Look up existing BOGOS offers.
4. Create new BOGOS offers.

### 1. Grant Sidekick Access to BOGOS

The first time you ask Sidekick to work with BOGOS, it will ask for your permission to access the app.

![](<../../.gitbook/assets/unknown (395).png>)

Choose one of the following options:

* **Yes:** Grant access for this action only. Sidekick will ask again next time.
* **Yes, and don't ask again:** Grant access permanently, so Sidekick won't ask again.
* **No:** Deny access for this action.
* **Other:** Type your own response.

You only need to grant access once if you select "Yes, and don't ask again."

### 2. Look Up Existing BOGOS Offers

You can ask Sidekick to list your existing BOGOS offers, grouped by offer family (Gift, Bundle, Upsell, Discount). Each offer shows its name, type, and start date, and Sidekick will flag whether it's currently active or deactivated.

![](<../../.gitbook/assets/unknown (396).png>)

Example prompts:

* "Show me all my existing BOGOS offers."
* "List all my Gift offers."
* "Which BOGOS offers are currently deactivated?"

From there, you can ask Sidekick to dig into performance for any specific offer, or open it directly in BOGOS to edit or reactivate.

### 3. Check BOGOS Offer Analytics

You can ask Sidekick to pull performance data for any of your BOGOS offers.

![](<../../.gitbook/assets/unknown (397).png>)

#### What Sidekick can pull:

**For all offer families (Gift, Bundle, Upsell, Discount):**

* Total sales/revenue
* Order count
* Average order value (AOV)

**For Bundle, Upsell, and Discount offers, Sidekick can also pull:**

* Units sold
* Views
* Add-to-cart count
* Average add-to-cart value

#### How you can slice the data:

* By offer family (e.g., all your bundles).
* By a specific offer (e.g., the Blush BOGO offer).
* Across all families at once for a full overview.

#### Time ranges available:

* A custom date range (any start and end date).
* Preset periods: 1, 7, 30, or 90 days.

Example prompts:

* "Show me the sales, order count, and average order value for the Blush BOGO offer over the last 30 days."
* "How are all my bundles performing this week?"
* "Give me a full overview of all BOGOS offers for the last 90 days."

Newly created offers need around 24 hours for data to populate, so figures will show zeros until then.

### 4. Create New BOGOS Offers

![](<../../.gitbook/assets/unknown (398).png>)

Sidekick can create new offers across all 4 BOGOS offer families:

* Gift offers (e.g., BOGO, Free Gift).
* Bundle offers (e.g., Classic Bundle, Bundle as a Product).
* Upsell offers (e.g., Frequently Bought Together, Checkout Upsell).
* Discount offers (e.g., Volume Discount, Cart Discount).

#### How it works:

* Type a plain-language prompt describing the offer you want (e.g., "Create a BOGOS Buy 1 Get 1 offer for Blush").
* Sidekick may ask clarifying questions, such as which product variant the offer should apply to.
* Sidekick opens the matching BOGOS offer builder, pre-filled with your setup (offer name, title, trigger product, gift, discount value, etc.).
* Review and adjust the details in the builder (e.g., widget display, sub-conditions, tiers).
* Click Save to publish the offer. Save = Publish, so the offer goes live once saved.

Example prompts:

* "Create a BOGOS Buy 1 Get 1 offer for Blush. When a shopper purchases 1 Blush, automatically add 1 additional Blush as a free gift."
* "Set up a Frequently Bought Together offer for my skincare collection."
* "Create a 10% cart discount for orders over $100."

{% hint style="warning" %}
As the limitation of the current synced data, some setup may have mistakes. You always need to review the offer carefully before publishing.<br>
{% endhint %}

Sidekick pre-fills the offer as an unsaved draft in the BOGOS builder. Nothing goes live until you review and click Save.

### 5. Check Offers and Orders

When an offer created with BOGOS isn't showing up, an order didn't get the gift or discount, or you want to know whether an offer works with a discount code, Sidekick runs the checks for you and explains what it finds.

#### a) Check why an offer isn't working

Just tell Sidekick the offer isn't working, and it goes through these checks in order, stopping at the first thing it can explain:

* **Offer status:** running, scheduled, expired, deactivated, or failed to save.
* **BOGOS app embed:** whether BOGOS is enabled on your live theme.
* **Offer configuration:** conditions, gifts, products covered, discount tiers, schedule, and priority if more than one offer applies.
* **Gift settings:** shop-wide settings that affect gifts (automatically adding gifts, deducting inventory, draft orders, and more).
* **Product and gift availability:** product status, sales channels, and stock.

Example prompts:

* "Why isn't my BOGO offer showing on my store?"
* "Check offer Summer Bundle."
* "Is my Free Gift offer running right now?"

{% hint style="info" %}
If Sidekick can't identify the issue, the best way is to contact our support team via live chat.
{% endhint %}

#### b) Check whether an offer works with a discount code

Sidekick explains whether your BOGOS offer stacks with discount codes based on how the offer runs (as a cloned gift product, through cart transform, or as a Shopify discount).&#x20;

If you want to change how it combines, Sidekick opens the right editor and, for Volume Discount and Product Discount, pre-fills the combination change, you just click Save.

Example prompts:

* "Does my Free Gift offer work with the SUMMER20 code?"
* "Can I combine my Volume Discount with a shipping code?"

#### c) Check why a specific order didn't get the gift or discount

What Sidekick checks:

* Order date vs the offer's schedule, even if the schedule has been changed since.
* Two orders side by side, to find why one got the gift and the other didn't.
* The gift's inventory right before the order was placed, and inventory changes around that time.

{% hint style="info" %}
Sidekick explains the most likely cause but can't confirm with 100% certainty. For deeper investigation, the best way is to contact our support team via live chat.
{% endhint %}

Example prompts:

* "Why didn't order #1045 get the free gift?"
* "Compare order #1045 and order #1046."

#### d) Hand off to BOGOS support

If Sidekick can't resolve the issue, it opens a Contact BOGOS support chat page with the details pre-filled. You just review and send.

What's pre-filled:

* **Request:** a short summary of the issue.
* **Your question:** the question you asked Sidekick.
* **Already checked by Sidekick:** the checks Sidekick already ran (status, app embed, setup, settings, and more).

![](<../../.gitbook/assets/Pasted image 2026-12-03 03.36.31.png>)

Please follow these steps:

1. Review the pre-filled details on the Contact BOGOS support chat page.
2. Click **Paste to support chat**. The BOGOS support chat window opens with the message already dropped in.
3. Review the message in the chat and edit it if needed.
4. Click **Send** to reach the support team.

![](<../../.gitbook/assets/Pasted image 2026-12-03 03.36.37.png>)

### 6. Edit Offers from Sidekick

Sidekick can enable, disable, or pre-fill edits to your offers. You stay in control, Sidekick proposes the change, you click Apply, review it in the BOGOS editor, and click Save to publish.

![](<../../.gitbook/assets/Pasted image 2026-12-03 03.36.43.png>)

What Sidekick can pre-fill:

* Offer name, start and end time, and discount combination, for all editable offers.
* Discount type and discount value, for Product Discount.
* Discount value for each tier, for Volume Discount.

To edit an offer, please follow these steps:

1. Ask Sidekick to make the change (for example, "Rename Summer Bundle to Summer Collection Bundle" or "Change my Volume Discount Tier 2 to 15% off").
2. Review Sidekick's proposed change in the chat.
3. Click **Apply**.&#x20;
4. Review the change in the editor. If any customer-facing text still shows the old value, Sidekick flags it so you can update it too.
5. Click **Save** to publish.

{% hint style="warning" %}
If you click **Dismiss** on the banner, or click **Discard** in the editor, nothing is saved.
{% endhint %}

Example prompts:

* "Turn off my Winter Sale offer."
* "Extend my Free Gift offer end date to December 31."
* "Change my Product Discount to 20% off."

{% hint style="info" %}
Sidekick cannot delete offers or change shop-wide settings. For those, open BOGOS Settings directly.
{% endhint %}

### Best Practices for Writing Prompts

* Be specific: state the offer type, product/collection, quantity, and discount value clearly.
* Use short, direct sentences to avoid confusion.
* Include extra details like start/end dates or campaign goals when relevant.

### Need Help?

If you need any assistance, feel free to reach out to our customer support team via live chat within our BOGOS app.
