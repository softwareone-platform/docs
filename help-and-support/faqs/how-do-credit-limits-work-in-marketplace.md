---
hidden: true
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

# How do credit limits work in Marketplace?

Your credit limit is the maximum amount of credit available to your organization for purchases, subscription changes, and renewals in SoftwareOne Marketplace.

Marketplace shows your available limit so you can check whether you have enough credit before you submit an order.

### View your available credit

Marketplace shows your available credit and how much of your credit limit is already in use when you create a new order.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/credit-limit.png" alt=""><figcaption><p>Available credit is shown when creating a new order.</p></figcaption></figure></div>

Marketplace also displays your available credit when you change an existing subscription.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/credit-limit-1.png" alt=""><figcaption><p>Available credit is shown when changing a subscription</p></figcaption></figure></div>

Changes that affect your available credit are reflected in real time. For example, increasing a subscription's quantity may reduce your available credit.

You can also view your credit limit on the **seller details** page. Credit limits are set for each buyer–seller relationship, so if you buy from more than one seller, you can have a different credit limit for each one.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/credit-limit-2.png" alt=""><figcaption><p>Seller details page showing your credit limit and available credit.</p></figcaption></figure></div>

### Orders that exceed your available credit

If an order exceeds your available credit:

1. Marketplace sets the order to **Pending** status and automatically submits a request for a credit limit increase. You don’t need to submit the request yourself.
2. SoftwareOne Finance reviews the request. The order stays in **Pending** status during the review. You can track its status on the **order details** page. For details, see [Track a pending order](../../modules-and-features/marketplace/orders/view-orders.md#track-a-pending-order).
3. If the request is approved, the order continues processing automatically. If the request is rejected, the order fails, and you receive a notification email.

### Subscription renewals

Marketplace also checks your available credit before a subscription renews.

If more credit is needed, Marketplace automatically submits a credit limit increase request and notifies you via email.

{% hint style="success" %}
Paying off outstanding invoices can reduce credit utilization and increase available credit. This helps ensure your subscription renews without delays or service interruptions.
{% endhint %}
