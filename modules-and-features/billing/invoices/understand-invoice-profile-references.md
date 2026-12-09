---
description: Learn how the references in your invoice profiles appear on your invoices.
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

# Understand invoice profile references

[Invoice profiles](../../settings/invoice-profiles/) store the billing references you want on your invoices, such as purchase order numbers and references like cost center, department, or contract identifier.&#x20;

In the Marketplace, you can [create an invoice profile](../../settings/invoice-profiles/create-invoice-profile.md) for each buyer and enter these billing references only once. After you save a profile, you can select it when you place an order. The billing references saved in the profile automatically appear on the invoices for that agreement.&#x20;

Invoice profiles help ensure your billing references appear consistently on your invoices so you can match and reconcile them easily.&#x20;

This page explains how these references appear on your invoices and what happens when you update them.

### Invoice profile references

Your invoice displays the following references from an invoice profile:

<table><thead><tr><th width="251.22216796875">Invoice field</th><th>Comes from</th></tr></thead><tbody><tr><td><strong>PO No.</strong></td><td>The Purchase order reference in the invoice profile.</td></tr><tr><td><strong>External Document No.</strong></td><td>The Additional information reference in the invoice profile. If the profile doesn't contain a value, a dash (–) appears.</td></tr><tr><td><strong>Your Reference</strong></td><td>The statement ID.</td></tr></tbody></table>

For more information about other fields on your invoice, see [Understand your billing documents](../understand-your-billing-documents/).

All references appear in capital letters and are limited to 20 characters.&#x20;

If a purchase order number is longer than 20 characters, the invoice shows only its first 20 characters. This can happen when a purchase order number comes from an agreement.

### When invoice references are updated

We use the references saved in your invoice profile when we create a statement for a billing period.&#x20;

If you change an invoice profile after we've created a statement, the statement keeps the original references. Your changes appear on the next statement.

The same applies if you link the agreement to a different invoice profile.

If you disable an invoice profile, agreements linked to it keep using its references. To change the references for an agreement, link it to a different invoice profile.&#x20;

### Special cases

#### Agreements without an invoice profile

If an agreement doesn't have an invoice profile:

* **PO No**. shows the **Additional client ID** for the agreement, or a dash (–) if no value exists. For details on adding or updating additional client IDs, see [Add or update additional client ID](../../marketplace/agreements/edit-agreement-id.md).
* **External Document No**. shows a dash (–).

Purchase order numbers from active agreements are available in your invoice profiles, so your invoices continue to show the same purchase order numbers as before.

#### Agreements with split billing

For agreements with split billing, the references depend on the buyer:

* **Owner buyer** – Their invoices use the agreement's invoice profile.
* **Other buyers** – Their invoices use the Client ID set for them on the **Split billing** tab within the agreement details page.&#x20;
* **Buyers without a Client ID** – Their invoices use the purchase order number from the agreement's invoice profile. The **External Document No.** shows a dash (–).

#### Credit memos and manual invoices

Credit memos follow the same rules as invoices. For invoices created manually by our billing team, the references entered by the team are used instead.

### View the invoice profile used for a statement

The invoice profile used for a statement is listed on the **Details** tab in the statement details page. This tab displays the following information:

* The invoice profile being used.
* The references used for its invoice.
* Whether the purchase order number is longer than 20 characters and has been shortened on the invoice.

If the statement doesn't use an invoice profile, the **Details** tab shows **No invoice profile**. For more information, see [View statements](../statements/view-statements.md).
