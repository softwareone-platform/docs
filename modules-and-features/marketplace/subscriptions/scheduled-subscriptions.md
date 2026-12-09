---
description: Learn about subscriptions that start on a future date.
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

# Scheduled subscriptions

In the SoftwareOne Marketplace, some vendors complete an order before the service starts.&#x20;

When this happens, the vendor creates a subscription with a future start date. The subscription is then added to your agreement in **Scheduled** status and automatically changes to **Active** on its start date. You can view the subscription's start date and time on its details page.&#x20;

For a scheduled subscription, the agreement becomes active when the order is complete, even if all subscriptions in the agreement are still in **Scheduled** status.

If you submit a change order for a scheduled subscription, for example, to adjust the license quantity, both the subscription and agreement status change to **Updating**. Once the order is complete, the subscription either changes back to **Scheduled** if the start date is still in the future, or to **Active** if the start date has already passed.&#x20;

### View scheduled subscriptions

To view a scheduled subscription:

1. Go to **Marketplace** > **Subscriptions**.
2. Filter the list by **Scheduled** status, then select the required subscription.
3. On the subscription details page, a message explains that the subscription is scheduled and when it will become active.
4. Select the **Details** tab to view the subscription's start date and time. The start date and time are shown based on your regional settings. For details, see [Manage your profile](../../../marketplace-platform/getting-started/manage-profile.md).

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/image (38).png" alt=""><figcaption><p>Use the <strong>Details</strong> tab to view the start date and time of a scheduled subscription.</p></figcaption></figure></div>

### Manage scheduled subscriptions

The following table describes the actions available for scheduled subscriptions in the Marketplace:

<table data-search="false"><thead><tr><th width="149.77783203125">Action</th><th width="128.6666259765625">Available</th><th>Notes</th></tr></thead><tbody><tr><td>Edit</td><td>Yes</td><td>Update the subscription to adjust the license quantity.</td></tr><tr><td>Rename</td><td>Yes</td><td>Change the subscription name.</td></tr><tr><td>Configure</td><td>Limited</td><td>You can't turn auto-renewal on or off until the subscription becomes active. However, depending on the product, some vendors may allow you to change renewal settings earlier.</td></tr><tr><td>Terminate</td><td>Yes</td><td>Terminate the subscription or the agreement containing scheduled subscriptions.</td></tr><tr><td>Renewal</td><td>Yes</td><td>Include the subscription in a renewal order. </td></tr><tr><td>Assign client ID</td><td>Yes</td><td>Add or update the client ID for the subscription.</td></tr></tbody></table>
