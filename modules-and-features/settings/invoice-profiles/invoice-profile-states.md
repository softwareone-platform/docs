---
description: Learn about the states of an invoice profile in the Marketplace Platform.
---

# Invoice profile states

An invoice profile contains reference numbers that you want included on your SoftwareOne invoices.&#x20;

It is created in an **Active** state and remains in this state until you choose to **Disable** or Delete it.&#x20;

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/state-diagram-invoice-profile.png" alt=""><figcaption><p>The state transition diagram of an invoice profile.</p></figcaption></figure></div>

The following table describes each state:

<table><thead><tr><th width="146">State</th><th>Definition</th></tr></thead><tbody><tr><td><strong>Active</strong></td><td>The default state of an invoice profile. You can select an active profile for new agreements and orders and set it as the buyer's default profile.</td></tr><tr><td><strong>Disabled</strong></td><td>The profile has been disabled. Disabled profiles cannot be selected for new agreements or orders. You also cannot set it as the buyer's default. However, any existing agreements already linked to this profile aren't affected and are still billed using the same profile. The profile appears on the <strong>Invoice profiles</strong> tab in a <strong>Disabled</strong> state, so you can view historical data.</td></tr><tr><td><strong>Deleted</strong></td><td>The profile is removed from the <strong>Invoice profiles</strong> tab and from all selection lists. You can delete a profile only if it's not used in any agreements and it's not the buyer's default profile. Deleted profiles can't be restored.</td></tr></tbody></table>

{% hint style="info" %}
Disabling a buyer doesn't change the state of its invoice profiles. When a buyer is disabled, you can't create new invoice profiles for it or select any of its existing profiles. When you enable the buyer again, you can use its profiles as before.
{% endhint %}
