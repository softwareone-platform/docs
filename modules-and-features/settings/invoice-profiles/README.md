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

An invoice profile is a profile that contains reference numbers you want on your SoftwareOne invoices. These references can include your purchase order number, cost center, department, or contract identifier.&#x20;

By creating a profile and setting these references once, you can reuse them across your agreements instead of re-entering them each time you place orders.

Invoice profiles allow you to:

* **Match invoices to your records** – The references you provide appear on the invoice. This helps your accounts payable team match SoftwareOne invoices to your own procurement system.
* **Update a reference in one place** – If a purchase order number changes, you can change it in the profile directly instead of modifying every agreement that uses it.
* **Bill by segment** – Separate profiles enable you to maintain different references for various\
  departments, cost centres, or projects under the same buyer.

### Access invoice profile

Invoice profiles are assigned to buyers. Each buyer can have multiple invoice profiles, allowing you to maintain separate references for different departments, cost centres, projects, or billing entities.

To access invoice profiles, you must belong to a group that has access to the **Account Management** module. The **Account Management** module is also required to access buyer details under **Settings** > **Buyers**.

To view a buyer's invoice profile:

1. Go to **Settings** > **Buyers**.&#x20;
2. Select the relevant buyer.
3. On the buyer details page, select the **Invoice profiles** tab.

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/invoice-profiles.png" alt=""><figcaption><p>Use the <strong>Invoice profiles</strong> tab to add, view, and manage profiles.</p></figcaption></figure></div>

On this tab, you can add a new invoice profile and manage existing profiles. You can also select a profile name to open its details page, or use the **Actions** column to access the available management options.

Additionally, you can set a default invoice profile for each buyer. Setting a default profile means that this profile will be automatically preselected in workflows where you need to choose a profile. For more information, see [Set the default invoice profile](set-a-default-invoice-profile.md).

Note that some invoice profiles are created automatically from purchase order references on existing agreements. You can manage these profiles in the same way as the new profiles you create.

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
