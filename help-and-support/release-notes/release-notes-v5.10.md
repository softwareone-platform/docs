---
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

# Release notes v5.10

**Release Date: 12 November 2026**

We are pleased to announce the v5.10 release of the SoftwareOne Marketplace, bringing new functionality to the platform.

### Scheduled Reminder Notifications

To help you stay informed about upcoming renewals and other important events, SoftwareOne Marketplace now supports automatic reminder notifications.

These reminders are sent automatically based on predefined intervals configured by SoftwareOne. For example, you might receive a renewal reminder 28 days before the subscription renewal date and again 7 days before renewal.&#x20;

Reminders are enabled by default. However, administrators can disable them under **Settings** > **Notifications** > **Reminders**. For details, see [Manage reminder notifications](../../modules-and-features/settings/notifications/manage-reminder-notifications.md).

To receive renewal reminders, you must be a recipient in the **Renewals** notification category under **Settings** > **Notifications** > **Subscriber**. If you aren't a recipient, contact your administrator. For details, see [Configure recipients](../../modules-and-features/settings/notifications/configure-recipients.md).

### Browse the Catalog by Licensee

A new licensee selector is now available across the [Catalog](../../modules-and-features/catalog/) module. This new selector allows you to select a licensee and browse catalog content available to that licensee. The content you see depends on the licensee's connected buyers and sellers.

Global search results aren't filtered by the selected licensee, so they can return products and items that aren't available to that licensee. If you open an unavailable product, Marketplace displays a message indicating that the product isn't available to the selected licensee.

### Export Data from Grids&#xD;

You can now export data directly from grids using the **Export** option in the grid toolbar. When exporting, you can also choose your preferred format, such as CSV or XLSX.&#x20;

Once your file is ready, Marketplace displays a confirmation message. You can download the file by selecting **Download** in the message. For details, see [Customize the data grid](../../marketplace-platform/getting-started/customize-the-data-grid.md).
