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

# Release notes v5.11

**Release Date: 9 December 2026**

The latest release of the SoftwareOne Marketplace is here. Version 5.11 contains new features and enhancements designed to further improve your experience.

### Invoice Profiles

To help you match SoftwareOne invoices against your own procurement system, SoftwareOne Marketplace now supports invoice profiles.&#x20;

An invoice profile is a named profile containing reference information that appears on your invoices. The reference information includes your purchase order number and an additional reference, such as a cost centre or contract number. Invoice profiles belong to a buyer, and a buyer can have multiple profiles.&#x20;

Account administrators can create, edit, disable, enable, and delete profiles. They can also set one profile as the buyer's default, which is then preselected when you need to choose a profile in the Marketplace. For details, see [Invoice profiles](../../modules-and-features/settings/invoice-profiles/).

### Invoice Profile References on Your Invoices

The **PO No.** and **External Document No.** on your invoices now come from the invoice profile linked to your agreement:

* **PO No.** shows the purchase order reference.
* **External Document No.** shows the profile's additional reference.&#x20;

The agreement ID remains listed in the line item details on the invoice.

Invoice references are taken from the associated invoice profile when the statement is created. Any changes to a profile take effect from the next statement. To see which invoice profile and references were used, go to the **Details** tab on the statement details page.

Purchase order numbers on your active agreements have been moved to invoice profiles, so they continue to appear on your invoices. For details, see [Understand invoice profile references](../../modules-and-features/billing/invoices/understand-invoice-profile-references.md).

### Invoice Profiles for Orders and Agreements

When creating a purchase order, selecting an invoice profile is now mandatory. If the selected licensee has an invoice profile, Marketplace selects it automatically. However, you can choose a different invoice profile.

If an existing agreement doesn't have an invoice profile, you must select one when you create a change order for that agreement.

You can view the invoice profile associated with an order or agreement from its details page. From the agreement details page, you can also add an invoice profile if it doesn't exist or update the existing profile. For details, see [Add or update invoice profile](../../modules-and-features/marketplace/agreements/add-or-update-invoice-profile.md).

### Newsfeeds

You can now discover and subscribe to newsfeeds to stay up to date with important messages, updates, and announcements from SoftwareOne and other vendors. Newsfeeds are available to all users.

You are automatically subscribed to the Marketplace newsfeed, which includes releases, updates, and essential maintenance information. To browse other available newsfeeds, go to **Chats** and select the **Newsfeeds** icon <i class="fa-compass">:compass:</i>. To subscribe to a newsfeed, select **Subscribe**.&#x20;

Once subscribed, you receive notifications whenever new posts are published. You can mute or unsubscribe from a newsfeed at any time. For details, see [View newsfeeds](../../modules-and-features/chat/view-newsfeeds.md) and [Manage newsfeeds](../../modules-and-features/chat/manage-newsfeeds.md).

### Scheduled Subscriptions

To help you see which subscriptions haven't started yet, SoftwareOne Marketplace now supports a new **Scheduled** subscription status.&#x20;

When a vendor completes your order, but the service starts later, the subscription appears in your agreement as **Scheduled** and becomes **Active** automatically on its start date. You can see the vendor start date and time on the subscription's details page.

You can manage scheduled subscriptions the same way as active subscriptions. However, depending on the product and vendor, you cannot change auto-renewal settings until the subscription becomes active. For details, see [Scheduled subscriptions](../../modules-and-features/marketplace/subscriptions/scheduled-subscriptions.md).

### Scheduled Reminder Notifications

Scheduled reminders are automatic notifications that are sent at predefined intervals to keep you informed about upcoming events and renewals.

You can now manage these notifications in **Settings** > **Notifications** > **Reminders**. Reminders are enabled by default, but administrators can disable them. For details, see [Manage reminder notifications](../../modules-and-features/settings/notifications/manage-reminder-notifications.md).

We've also improved our renewal reminder notifications to minimize unnecessary emails. You'll no longer receive automated renewal reminder emails for subscriptions that renew monthly. Renewal reminders for subscriptions that renew yearly remain unchanged.&#x20;

### New Edit Agreement Window

We've streamlined the agreement editing experience by consolidating all editing options into a single window.

Now, you can easily update your agreement details using the new **Edit agreement** window. To access this window, select the dropdown arrow <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAYAAADimHc4AAAAAXNSR0IArs4c6QAAAopJREFUeF7tmk1OwmAURQvL0f04Z+SaHDF3P7ocNI2pCYZAudx+9z1zGPN+vnN6CaXsJl5RArvodIZPCAhfBAhAQJhAeDwJQECYQHg8CUBAmEB4PAlAQJhAeDwJQECYQHg8CUBAmEB4PAlAQJhAeDwJQECYQHg8CUBAmEB4PAlAQJhAeDwJQECYQHg8CUBAmEB4PAlAQJhAeDwJQECYQHh8JAGHw+vT8fj2GT772fjUTsMFzAc97ffv+9PppYqE5E5DBSwHnaav52nafVSQkN5pmIDzgy7pz0qosNMQAZcPmpVQZafNBVw/aEZCpZ02FbDuoGMlVNtpUwEz2koHrrTL72U34rt4hYNX2OES680TsAxNAkjOvnWBDxOQ+jiqDH9mMlTAaAnV4UcEjJLQAX5MwNYSusCPCthKQif4cQFuCd3glxDgktARfhkBj0roCr+UAFXCXDc/4Pl5xnDrlf35O3onfAuNesf8U9cTfrkEaBLWqK135S9bD78TXoPr/o+ja13rwi+bAF8SasMvL+CxJNSH30KAJqEH/DYC7pPQB34rAesk9ILfTsB1Cf3gtxRwWUJP+G0FnEuYpgp/cVx7f/P3fWVvxNYcaP4Rbn5flT/5rtn5XwlQDlytpnUCqsFU9kGAQs1YgwAjTKUVAhRqxhoEGGEqrRCgUDPWIMAIU2mFAIWasQYBRphKKwQo1Iw1CDDCVFohQKFmrEGAEabSCgEKNWMNAowwlVYIUKgZaxBghKm0QoBCzViDACNMpRUCFGrGGgQYYSqtEKBQM9YgwAhTaYUAhZqxBgFGmEorBCjUjDUIMMJUWiFAoWasQYARptIKAQo1Yw0CjDCVVghQqBlrEGCEqbT6Bgoy2nAnTiZDAAAAAElFTkSuQmCC" alt="" data-size="line">on the agreement details page, then select **Edit**.&#x20;

### Microsoft CSP Updates

The Microsoft CSP extension now supports self-service CSP-to-CSP subscription transfers, allowing you to select the transfer type and provide required transfer details directly in Marketplace. For details, see the [CSP extension release notes](../../extensions/microsoft-cloud-solution-provider/additional-resources/release-notes.md).

### Adobe VIP Marketplace Updates

Our Adobe extension now supports country-specific price lists for South Korea, Türkiye, Brazil, and India. It also provides clear updates on your order while Adobe screens your new account as part of its trade compliance program. For details, see the [Adobe VIP Marketplace release notes](../../extensions/adobe-vip-marketplace/release-notes.md).
