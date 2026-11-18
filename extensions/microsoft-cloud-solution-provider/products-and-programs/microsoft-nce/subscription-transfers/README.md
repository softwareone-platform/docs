---
description: Transfer your Microsoft subscriptions to SoftwareOne.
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

# Subscription transfers

Subscription transfers help you bring Microsoft subscriptions purchased through another partner or licensing channel into SoftwareOne.&#x20;

Depending on your current Microsoft relationship, you can transfer subscriptions from another Cloud Solution Provider (CSP) partner or move eligible subscriptions from an Enterprise Agreement (EA), Microsoft Customer Agreement (MCA), or Microsoft Direct relationship to SoftwareOne.

### Supported transfer types

#### Transfer subscriptions from another CSP partner

Transfer eligible Microsoft CSP subscriptions from your current CSP partner to SoftwareOne. Supported products include:

* **Microsoft Azure**
  * Azure subscriptions
  * Azure reservations
  * Azure savings plans
  * Azure Marketplace (third-party) products
* **Microsoft 365** (charity, commercial, education, government)
  * New Commerce Experience (NCE) seat-based online subscriptions
* **Microsoft Dynamics 365** (charity, commercial, education)
  * NCE seat-based online subscriptions
* **Microsoft perpetual software** (charity, commercial, education)
  * Perpetual software licences
* **Microsoft software subscriptions**
  * Software subscriptions

Your current CSP partner must approve this transfer within 30 days. If approval is not received within this period, the transfer request expires.&#x20;

For detailed transfer instructions, see [Transfer CSP subscriptions to SoftwareOne](transfer-csp-subscriptions-to-softwareone.md).

#### Transfer EA, MCA, or Microsoft Direct subscriptions to CSP

Transfer eligible Microsoft subscriptions purchased through an Enterprise Agreement (EA), Microsoft Customer Agreement (MCA), or Microsoft Direct to CSP.

* **EA to CSP** – Allows you to move from an Enterprise Agreement to CSP (direct or indirect Microsoft business agreements).
* **MCA or Microsoft Direct to CSP** – Allows you to transfer eligible subscriptions from Microsoft Customer Agreement (MCA) or Microsoft Direct relationship to the CSP model.

For detailed transfer instructions, see [Transfer EA, MCA, MS Direct subscriptions to CSP](transfer-ea-mca-ms-direct-subscriptions-to-csp.md).

### Before you begin

Before starting the transfer, ensure that:

* The subscriptions you want to transfer are eligible.
* You have access to the customer tenant information.
* You understand the Microsoft transfer requirements and limitations that apply to your subscriptions.
* You have the following information available for CSP-to-CSP transfers:
  * Customer email associated with the existing CSP customer account
  * Current partner name
  * Current partner Microsoft ID (Tenant ID)
  * Products and subscription types you want to transfer to SoftwareOne.

Depending on the transfer scenario, additional information may be required during the transfer process.

### After the transfer

After the transfer is complete, your subscriptions receive new subscription IDs and keep their original pricing and active promotions. You can manage transferred subscriptions through Marketplace.&#x20;

For Azure subscriptions, permissions and access configurations are not transferred. After the transfer is complete, you must set up role-based access, GDAP, and Lighthouse for transferred subscriptions.
