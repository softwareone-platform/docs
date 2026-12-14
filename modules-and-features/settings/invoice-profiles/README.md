---
description: Learn about invoice profiles in the Marketplace Platform.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: false
  actions:
    visible: true
  anchors:
    visible: true
tags:
  - tag: new
    primary: true
---

# Invoice profiles

An invoice profile contains reference numbers you want on your SoftwareOne invoices. These references can include your purchase order number, cost center, department, or contract identifier.&#x20;

You create a profile in the Marketplace and set these references once. This allows you to reuse those references across your agreements instead of re-entering them each time you place an order.&#x20;

Invoice profiles allow you to:

* **Match invoices to your records** – The references you provide appear on the invoice. This helps your accounts payable team match SoftwareOne invoices to your own procurement system.
* **Update a reference in one place** – If a purchase order number changes, you can change it in the profile directly instead of modifying every agreement that uses it.
* **Bill by segment** – Separate profiles enable you to maintain different references for various\
  departments, cost centres, or projects under the same buyer.

### How invoice profiles work <a href="#how-invoice-profiles-work" id="how-invoice-profiles-work"></a>

Invoice profiles are set up at the buyer level and then used by agreements and orders:

* Profiles belong to buyers. Each buyer can have multiple invoice profiles, so you can keep separate references for different departments, cost centers, projects, or billing entities.&#x20;
* Each agreement uses a single profile. The profile assigned to the agreement determines which references appear on its invoices. You can assign a profile to an agreement, or select one when you place an order. For details on how to assign a profile to an agreement, see [Add or update invoice profile](../../marketplace/agreements/add-or-update-invoice-profile.md).
* If you have multiple invoice profiles and use different profiles when placing orders in the same invoicing cycle, you won't receive separate invoices for each profile. Instead, your invoice will show the latest purchase order (PO) number from the profile linked to your agreement when the invoice is generated. For details on how invoice profile references appear on your invoices, see [Understand invoice profile references](../../billing/invoices/understand-invoice-profile-references.md).&#x20;
* Some invoice profiles are created from the purchase order references on existing agreements. You can manage them the same way as profiles you create yourself.
* You can set one default invoice profile for each buyer. The default is preselected whenever you need to choose a profile, for example, when you place an order. For details on how to set a default profile, see [Set a default invoice profile](set-a-default-invoice-profile.md).&#x20;

{% hint style="info" %}
Setting a default profile doesn't add it to your existing agreements. If an agreement doesn't have an invoice profile, a message is displayed on the agreement's details page. New purchases on that agreement are blocked until you assign a profile to the agreement. For details, see [Add or update invoice profile](../../marketplace/agreements/add-or-update-invoice-profile.md).
{% endhint %}

### Access invoice profile

To access invoice profiles, you must belong to a group that has access to the **Account Management** module. You also need this module to access **Settings** > **Buyers**.

To view a buyer's invoice profile:

1. Go to **Settings** > **Buyers**.&#x20;
2. Select the relevant buyer.
3. On the buyer details page, select the **Invoice profiles** tab.&#x20;

On this tab, you can add a new invoice profile and manage existing profiles. You can also select a profile name to open its details page, or use the **Actions** column to access the available management options.

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/invoice-profiles.png" alt=""><figcaption><p>Use the <strong>Invoice profiles</strong> tab to add, view, and manage profiles.</p></figcaption></figure></div>

### Related topics

{% content-ref url="create-invoice-profile.md" %}
[create-invoice-profile.md](create-invoice-profile.md)
{% endcontent-ref %}

{% content-ref url="view-invoice-profiles.md" %}
[view-invoice-profiles.md](view-invoice-profiles.md)
{% endcontent-ref %}

{% content-ref url="set-a-default-invoice-profile.md" %}
[set-a-default-invoice-profile.md](set-a-default-invoice-profile.md)
{% endcontent-ref %}

{% content-ref url="edit-invoice-profile.md" %}
[edit-invoice-profile.md](edit-invoice-profile.md)
{% endcontent-ref %}

{% content-ref url="enable-or-disable-invoice-profile.md" %}
[enable-or-disable-invoice-profile.md](enable-or-disable-invoice-profile.md)
{% endcontent-ref %}

{% content-ref url="delete-invoice-profile.md" %}
[delete-invoice-profile.md](delete-invoice-profile.md)
{% endcontent-ref %}
