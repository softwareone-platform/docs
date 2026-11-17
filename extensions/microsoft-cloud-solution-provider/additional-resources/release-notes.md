# Release notes

This page includes the latest enhancements, fixes, and new features in the Microsoft CSP extension.

## Release Date: 12 November 2026 <a href="#release-date-november-2026" id="release-date-november-2026"></a>

### Enhanced Self-Service CSP-to-CSP Transfers

SoftwareOne Marketplace now supports self-service CSP-to-CSP subscription transfers.&#x20;

When creating a request to transfer subscriptions, you can now select the transfer type and provide the required transfer details directly in Marketplace, including the customer email, current partner information, and target product types to transfer.

After you submit the request, your current CSP partner must approve it within 30 days. If no action is taken within this period, the request expires. You can track your transfer request's progress on the **Order details** page in Marketplace.

For details on how to transfer subscriptions, see [Subscription transfers](../products-and-programs/microsoft-nce/subscription-transfers/) and [Transfer CSP subscriptions to SoftwareOne](../products-and-programs/microsoft-nce/subscription-transfers/transfer-csp-subscriptions-to-softwareone.md).

***

## Release Date: 7 October 2026 <a href="#release-date-7-october-2026" id="release-date-7-october-2026"></a>

### Enhanced Subscription Renewal Experience

The guided subscription renewal workflow in the Marketplace now displays all renewal and cancellation options together in a single step.

Previously, you had to select whether auto-renewal was enabled or disabled before you could select a renewal or cancellation option.

Now, all available options, including **Renew to regular term**, **Renew to Extended Service Terms**, and **Cancel at expiration**, are listed in a single step. This change makes it easier to review and update your renewal settings.

For more information, see [What subscription renewal options are available?](faqs/what-subscription-renewal-options-are-available.md)

### Bulk configuration and termination orders

SoftwareOne Marketplace now supports bulk configuration and termination orders for CSP subscriptions within the same agreement.&#x20;

You can now:

* Configure renewal policies for multiple subscriptions in a single order.
* Terminate multiple subscriptions by submitting a single order.

NCE subscriptions can be terminated within 7 days of purchase or renewal. Azure subscriptions can be terminated at any time. Subscriptions that are not eligible for termination are automatically excluded from the order, and a message explains why they cannot be included.&#x20;

For more details, see [Change renewal policies for CSP subscriptions](../products-and-programs/microsoft-nce/change-renewal-policies-for-csp-subscriptions.md) and [Terminate multiple CSP subscriptions](../products-and-programs/microsoft-nce/terminate-multiple-csp-subscriptions.md).

***

## Release Date: 1 October 2026 <a href="#release-date-1-october-2026" id="release-date-1-october-2026"></a>

### CSP Growth Discounts in Marketplace

SoftwareOne Marketplace now offers CSP growth discounts for eligible Microsoft subscriptions. These discounts provide improved pricing compared to the standard price list.

When a subscription qualifies for a growth discount, the information is displayed in the same way as [NCE promotions](release-notes.md#nce-promotion-details-now-available-in-price-lists), both in the price list and during the ordering process. The discounted price is automatically applied when the eligibility requirements are met.

For details about eligibility, pricing rules, and how growth discounts are displayed in Marketplace, see [How do CSP price benefits work?](faqs/how-do-csp-price-benefits-work.md)

***

## Release Date: 21 September 2026 <a href="#release-date-21-september-2026" id="release-date-21-september-2026"></a>

### CSP Triennial Billing Now Available

SoftwareOne Marketplace now supports CSP subscriptions with a 3-year commitment term and triennial billing for eligible Microsoft products.&#x20;

You can find these offers directly in the Marketplace catalog and purchase them alongside subscriptions with other available billing terms.&#x20;

This enhancement provides greater flexibility for organizations seeking longer-term commitments and billing options.

***

## Release Date: 7 September 2026 <a href="#release-date-7-september-2026" id="release-date-7-september-2026"></a>

### CSP Subscription Upgrades

SoftwareOne Marketplace now supports CSP subscription upgrades, allowing you to move licenses from an existing subscription to an eligible higher plan.&#x20;

Two upgrade options are available:

* **Full upgrade** – Upgrade all licenses in a subscription. All licenses, including any additional licenses, are upgraded together.
* **Partial upgrade** – Upgrade a selected number of licenses.

To support subscription upgrades, Marketplace now includes an **Upgrade subscription** workflow that guides you through selecting an eligible higher plan, reviewing available terms and billing cycles, and specifying the licenses to upgrade.&#x20;

For more information, see [Upgrade Microsoft 365 subscription](microsoft-365/upgrade-microsoft-365-subscription.md).

### Microsoft Accounts for CSP Customers

SoftwareOne Marketplace now includes a **Microsoft Accounts** page in the main menu for clients with Microsoft agreements.

The **Microsoft Accounts** page provides a centralized view of your Microsoft CSP tenants, grouped by market. From a single location, you can:

* View the number of agreements and subscriptions.
* See subscriptions by category, including License-based, Azure, Azure Reservations, Software, and Perpetual.
* Review and manage GDAP relationship status.
* Access Microsoft contact information and special qualification information, including State-Owned Entities status.

For more information, see [Microsoft Accounts](../microsoft-accounts.md).

***

## Release Date: 13 August 2026 <a href="#release-date-13-august-2026" id="release-date-13-august-2026"></a>

### Subscription Renewal Information

To help you manage your subscription renewals more effectively, we've introduced a **Renewal information** tab within subscription details.&#x20;

This new tab displays:

* The current renewal policy for the subscription.
* Any changes that will take effect at renewal, including the SKU, commitment term, billing cycle, and quantity.
* The updated commitment end date, if the subscription's end date has been adjusted to align with other subscriptions or a calendar month.

This enhancement helps you understand what will happen when the subscription renews, review upcoming subscription changes before they take effect, and see the subscription terms that will apply after renewal.

For more information, see [How do I view subscription renewal information?](faqs/how-do-i-view-subscription-renewal-information.md)

***

## Release Date: 26 June 2026 <a href="#release-date-26-june-2026" id="release-date-26-june-2026"></a>

### NCE Promotion Details Now Available in Price Lists <a href="#nce-promotion-details-now-available-in-price-lists" id="nce-promotion-details-now-available-in-price-lists"></a>

The Marketplace now displays Microsoft NCE promotion details directly within the price lists, allowing you to easily identify available promotions.

When a promotion is available, eligible items display an info icon (<i class="fa-circle-info">:circle-info:</i>) that [opens a card](../../../marketplace-platform/getting-started/interface/view-information-cards.md#review-description-cards) showing:

* Discount percentage
* Promotion validity dates
* Minimum and maximum seat requirements
* Microsoft‑defined eligibility rules and criteria

Promotion details are available at the item level within price lists and during order creation. You can access price lists in the Marketplace under **Catalog** > **Price lists**.

Discounted prices are not shown in the price list. Instead, eligible discounts are automatically applied during order creation, based on eligibility. When a discount is applied, the platform displays a message indicating that the item qualifies for a promotional offer and that prices have been adjusted accordingly.

<details>

<summary>View example</summary>

**Price list**

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/Description-card-1.png" alt=""><figcaption><p>Promotion details are displayed for eligible items within the price list.</p></figcaption></figure></div>

**Order creation experience**

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/Description-card-3.png" alt=""><figcaption><p>Promotion details are displayed at the item line level during order creation.</p></figcaption></figure></div>

</details>

***

## Release Date: 22 April 2026 <a href="#release-date-22-april-2026" id="release-date-22-april-2026"></a>

### One‑Time Software Subscription Products <a href="#one-time-software-subscription-products" id="one-time-software-subscription-products"></a>

SoftwareOne Marketplace now supports one-time purchase items within the Software Subscriptions product. This allows you to place and manage one-time orders for selected products directly through the Marketplace.&#x20;

With this update, several products are now available as one-time purchases, including:

**SQL Server 2014 Extended Security Updates (Year 2 EOS)**&#x20;

* ESU for SQL Server 2014 Enterprise, Per Server (Coverage: July 9, 2025 - July 14, 2026)
* ESU for SQL Server 2014 Standard, Per Server (Coverage: July 9, 2025 - July 14, 2026)
* ESU for SQL Server 2014 Enterprise, 2-Core Pack (Coverage: July 9, 2025 - July 14, 2026)
* ESU for SQL Server 2014 Standard, 2-Core Pack (Coverage: July 9, 2025 - July 14, 2026)

**Windows Server 2012 Extended Security Updates (Year 3)**

* Windows Server 2012 Datacenter, 8-Core Pack (Coverage: October 2025 - 2026)
* Windows Server 2012 Datacenter, 2-Core Pack (Coverage: October 2025 - 2026)
* Windows Server 2012 Standard, 8-Core Pack (Coverage: October 2025 - 2026)
* Windows Server 2012 Standard, 2-Core Pack (Coverage: October 2025 - 2026)

You can find and order these ESUs by navigating to **Catalog** > **Products** and selecting **Microsoft Software Subscriptions**. This update simplifies procurement by making it easier to order and manage one-time items, while expanding the range of products available directly through the Marketplace.

***

## Release Date: 8 April 2026 <a href="#release-date-8-april-2026" id="release-date-8-april-2026"></a>

### Extended Service Terms via Self-Service <a href="#extended-service-terms-via-self-service" id="extended-service-terms-via-self-service"></a>

​Starting 8 April 2026, you can convert your existing subscriptions to Extended Service Terms (EST) through self-service in the SoftwareOne Marketplace. Previously, this conversion could only be done by contacting Marketplace Platform Support.

With this update, you have greater flexibility and control over your subscriptions, as you can manage them independently without contacting support.&#x20;

For details on EST subscriptions and how to manage them, see [What subscription renewal options are available?](faqs/what-subscription-renewal-options-are-available.md).

***

## Release Date: 16 February 2026 <a href="#release-date-16-february-2026" id="release-date-16-february-2026"></a>

### New Extended Service Terms <a href="#extended-service-terms-est" id="extended-service-terms-est"></a>

Starting 16 February 202&#x36;**,** Microsoft will offer three options for renewing CSP subscriptions: Renew, Cancel at expiration, or move to Extended Service Terms (EST):

* **Renew the subscription** – This works like it always has, supporting scheduled changes or renewing as is.
* **Cancel at expiration** – This stops the services at the end of the term. Data retention is preserved, but the subscription can't be recovered or reactivated.
* **Move to EST** – This new option converts your subscription into a monthly term that continues until you decide to cancel or convert it to a regular subscription. Licenses can't be modified under EST. Additionally, the extended service term bills monthly at the current monthly term rate plus a 3% uplift (or 23% if no monthly plan exists).

EST applies only to eligible subscriptions that are renewed or expire after 4 May 2026. If you want to move your subscriptions to EST, contact [Marketplace Platform Support](../../../help-and-support/contact-support.md).&#x20;

For information on the eligibility criteria for EST, see [What subscription renewal options are available?](faqs/what-subscription-renewal-options-are-available.md)

***

## Release Date: 26 January 2026 <a href="#release-date-26-january-2026" id="release-date-26-january-2026"></a>

### Subscription Transfer to SoftwareOne

In this release, we are introducing subscription transfer capabilities, allowing you to transfer your existing Microsoft subscriptions across different models and partners to SoftwareOne.&#x20;

Subscription transfers are available for both user-based subscriptions (such as Microsoft 365 and Dynamics) and pay-as-you-go subscriptions (such as Azure).&#x20;

The SoftwareOne Marketplace supports the following subscription transfer scenarios:

* **CSP to CSP** - Transfer subscriptions between different CSP partners.
* **EA to CSP** - Transfer subscriptions from an Enterprise Agreement to CSP (direct or indirect Microsoft business agreements).
* **Microsoft Direct (MCA) to CSP** - Transfer subscriptions from Microsoft Direct (MCA) to the CSP model.

To learn about the transfer process, see [Can I transfer Microsoft subscriptions to SoftwareOne](faqs/how-to-transfer-microsoft-subscriptions-to-softwareone.md).

***

## Release Date: 11 December 2025 <a href="#release-date-11-december-2025" id="release-date-11-december-2025"></a>

### Microsoft Customer Agreement Update

In this release, we have updated the CSP extension to comply with the updated Microsoft Customer Agreement (MCA) requirements, which take effect in January 2026. These new requirements aim to ensure that all end customers read and understand the terms and conditions associated with Microsoft subscriptions and services.

To align with Microsoft’s requirements, the Marketplace Platform now automatically verifies whether the MCA has been accepted. If the acceptance is pending, the order details page provides instructions on how to complete the process. Once the MCA is accepted, the platform automatically detects the acceptance and resumes order processing.

To learn more, see [Microsoft Customer Agreement (MCA)](../products-and-programs/microsoft-customer-agreement-mca.md).

***

## Release Date: 28 November 2025 <a href="#release-date-28-november-2025" id="release-date-28-november-2025"></a>

### Partner of Record (POR) Validation <a href="#new-partner-of-record-por-readiness-resources-available-to-help-distributors-and-indirect-resellers" id="new-partner-of-record-por-readiness-resources-available-to-help-distributors-and-indirect-resellers"></a>

The Marketplace Platform performs a POR validation when you are creating a certificate, or submitting a purchase or change order.&#x20;

If there’s an issue with your Microsoft tenant or MPN ID, the platform displays an error message, which comes directly from Microsoft. This error must be resolved before you can continue; otherwise, you will be unable to create the certificate or submit your order for processing.

For detailed information on Microsoft's POR validation requirements, see the official [Microsoft announcement](https://learn.microsoft.com/en-us/partner-center/announcements/2025-october#new-partner-of-record-por-readiness-resources-available-to-help-distributors-and-indirect-resellers-prepare-for-validation-changes). For guidance on preventing order failures and certificate issues in the Marketplace Platform, see [I'm getting errors when creating certificates or CSP orders](faqs/im-getting-errors-when-creating-certificates-or-csp-orders.md).

***

## Release Date: 19 November 2025 <a href="#release-date-19-november-2025" id="release-date-19-november-2025"></a>

### GDAP Update for Partner Orders

For all CSP orders created by SoftwareOne Partners reselling license-based and software subscription products, the platform no longer waits for GDAP to be signed or for the 4-day signing period to end before completing the order.&#x20;

While GDAP is still requested, the order now moves directly to the **Completed** state, allowing partners to continue transacting under that agreement without any delays.

Azure orders continue to follow the existing process. For these orders, GDAP is still requested, and the order either completes once GDAP is approved or automatically after 4 days if no approval is received.

***

## Release Date: 27 October 2025 <a href="#release-date-27-october-2025" id="release-date-27-october-2025"></a>

### Trial Subscriptions for CSP

Microsoft trial subscriptions are now available through the Marketplace Platform.&#x20;

This update allows you to order a free trial subscription and try it out for 30 days before committing to a paid version. At the end of your trial period, the subscription will automatically expire and will not be renewed.&#x20;

If you choose to purchase the paid version at the end of your trial period, you must place a new order for the corresponding paid product. To learn more about trials, see [Trial subscriptions](../products-and-programs/microsoft-nce/trial-subscriptions.md).

***

## Release Date: 7 October 2025 <a href="#release-date-7-october-2025" id="release-date-7-october-2025"></a>

### Microsoft Customer Agreement Compliance Update

Microsoft has recently updated the Microsoft Customer Agreement (MCA). This update affects all customers whose CSP partner attested to the MCA on their behalf before 1 April 2023.&#x20;

To remain compliant, these customers must review and accept the updated MCA to make new purchases or manage existing subscriptions, including seat increases or decreases, upgrades, and changes to billing plans. Existing online services will remain uninterrupted. For detailed information on these changes, see the official [Microsoft announcement](https://learn.microsoft.com/en-us/partner-center/announcements/2025-august#action-required-microsoft-customer-agreement-reacceptance).

To support this compliance requirement, we have introduced a new feature that automatically checks if the MCA has been accepted during the ordering process. This verification is based on the type of tenant and the individual placing the order. For details, see [What is MCA policy enforcement?](faqs/what-is-mca-policy-enforcement.md)

***

## Release Date: 25 September 2025

### New Azure Subscription Name Field

In this release, we have added a new field called **Azure subscription name**. You can use this field to specify a name for your Azure subscription when ordering it through the Marketplace. For instructions, see [Purchase Azure subscription for an existing tenant](microsoft-azure/order-microsoft-azure-subscription-existing-tenant.md).&#x20;

<figure><img src="../../../.gitbook/assets/subscription-name.png" alt=""><figcaption><p>The new Azure subscription name field in the Purchase Wizard</p></figcaption></figure>

Additionally, if you change the subscription name directly in the Azure Portal, it automatically syncs with the Marketplace during the daily synchronization process. This synchronization ensures that both systems remain aligned.

***

## Release Date: 3 September 2025

### Termination Orders for NCE Subscriptions

Termination orders for NCE subscriptions will only be successful if they fall within the cancellation window. Otherwise, the order will fail.&#x20;

If you want to disable auto-renewal and allow the subscription to expire at the end of the commitment period, you can place a configuration order.&#x20;

***

## Release Date: 26 May 2025

### Cloud Solution Provider (CSP) Partner Program

Clients with partner capabilities can now enroll in the CSP Partner Program through the Marketplace Platform.&#x20;

By enrolling in this program, you can order a range of Microsoft products and services for reselling through SoftwareOne while maintaining your relationship with Microsoft. You also receive support and services, including tools to help you grow your business, simplify go-to-market costs, and reduce complexity.

You can enroll in the program by providing details, like your Microsoft Partner Network ID and email address, and completing all necessary steps. For details, see [How to Enroll in the CSP partner program](../../../marketplace-platform/guides-and-tutorials/marketplace-for-partners/how-to-enroll-in-the-csp-partner-program.md). When the enrollment completes, you receive a certificate, which can be used to associate your reseller information with new Marketplace agreements.

***

## Release Date: 21 May 2025

### Auto-renewal for Microsoft subscriptions

Starting 20 May 2025, you can easily manage the automatic renewal settings for your subscriptions. This can be done by placing a configuration order through the platform.

Auto-renewal can be disabled to ensure that a subscription remains active only until the end of the current commitment period, after which it will expire without incurring further charges. If you disabled auto-renewal previously for a subscription, you can re-enable it at any time before the subscription expires.

Note that only NCE products support auto-renewal. Legacy subscriptions do not support this. subscription.

***

## Release Date: 19 May 2025

### Microsoft subscriptions and FinOps for Cloud

Starting 19 May 2025, we will no longer use PyraCloud Cloud Spend Management for setting up new subscriptions for Microsoft products. Instead, our new solution, [FinOps for Cloud](https://portal.finops.softwareone.com/), will be used.

To start using FinOps for Cloud, you must place a purchase order for the FinOps tool through the Marketplace Platform. For instructions on the ordering process, see the [FinOps for Cloud](../../finops-for-cloud/) help page.

Note that Azure subscriptions purchased through SoftwareOne are included at no extra cost within the FinOps tool. However, if you have Azure subscriptions that were not purchased through SoftwareOne, they can still be connected to FinOps for Cloud, but additional charges will apply.

***

## Release Date: 5 May 2025 <a href="#release-date-20-february-2025" id="release-date-20-february-2025"></a>

### Support for Microsoft 365 Government Community Cloud (GCC)

We are excited to announce the launch of a new product called 'Microsoft 365 Business, Enterprise & Apps - Government' in the Marketplace Platform. This product includes a range of offerings designed to meet the specific needs of US government organizations. See [Microsoft GCC](../products-and-programs/microsoft-gcc.md) to learn more.

With this launch, you can seamlessly create new agreements in the platform and purchase nearly the full suite of Microsoft 365 GCC products through the CSP program. You can also submit different types of orders, such as change orders to increase or decrease the number of licenses, termination orders, and configuration orders.

To order GCC products through the Marketplace, you must already be GCC qualified. If your account isn't qualified, the platform displays a message. You must complete the tenant qualification in the Partner Center, as qualification can't be done through the Marketplace.

Note that this release doesn't include the Microsoft Dynamics catalog for government.

***

## Release Date: 31 March 2025 <a href="#release-date-20-february-2025" id="release-date-20-february-2025"></a>

### Support for Azure Reservations and Savings Plans <a href="#azure-reservations-and-savings-plans" id="azure-reservations-and-savings-plans"></a>

In this release, we are introducing a new feature that allows you to purchase Azure reservations and savings plans directly through the Azure Portal. Reservations and savings plans help you save money by reducing your overall cloud spending.

The new feature is only available for Azure subscriptions ordered through SoftwareOne. When you purchase these two cost-saving options, the charges for these are billed on the date associated with your Azure plan.

Note that to buy reservations and savings plans from the Azure portal, you must have the Owner role on the subscription. To learn more, see [My order contains Azure reservations and savings plan items](faqs/my-order-contains-azure-reservations-and-savings-plan-items.md).

***

## Release Date: 17 March 2025 <a href="#release-date-20-february-2025" id="release-date-20-february-2025"></a>

### Coterminosity for NCE Subscriptions

The Marketplace Platform now supports coterminosity for NCE subscriptions, allowing you to align the end date of a new subscription with that of an existing subscription. When enabled, new subscriptions will automatically synchronize their end dates with the existing subscriptions within the agreement.

You can enable coterminosity when ordering subscriptions under a new agreement. For existing subscriptions, [Marketplace Platform Support](../../../help-and-support/contact-support.md) can assist you in updating the end date in the system. To learn more, see [Align subscription end dates](../products-and-programs/microsoft-nce/about-subscription-coterminosity/).&#x20;

### Azure Lighthouse Onboarding

The onboarding process for [Azure Lighthouse](../azure-lighthouse/) has been enhanced to include the following changes:

* An order no longer remains in a Querying status while the onboarding is being completed. Instead, the activation link for Azure Lighthouse is generated during order processing, and the order is completed thereafter.
* You receive an onboarding email when activating Azure Lighthouse is required. This email includes a link to begin onboarding.
* The onboarding process can be started directly from Marketplace using the **Link to Lighthouse Approval Page** link. This link is available on the **Parameters** tab within the agreement details page.

***

## Release Date: 20 February 2025 <a href="#release-date-20-february-2025" id="release-date-20-february-2025"></a>

### Support for Windows 365 Hybrid Benefit

The Marketplace Platform now supports Windows 365 products with Windows Hybrid Benefit.

As part of this update, a mandatory attestation for Microsoft is now required when ordering a subscription for Windows 365 Business with the Windows Hybrid Benefit. Users of the Client Portal will see the following text on the **Items** page within the purchase wizard:

"By proceeding with this order, I acknowledge that each person using Windows 365 Business with Windows Hybrid Benefit must have a valid copy of Windows 10/11 Pro installed on their primary work device."&#x20;

To learn about offer attestation and how it works, see [What is offer attestation?](faqs/what-is-offer-attestation.md).

***

## Release Date: 12 February 2025 <a href="#release-date-12-february-2025" id="release-date-12-february-2025"></a>

### Software Subscriptions in the Marketplace

We are excited to announce the launch of Microsoft Software Subscriptions in the Marketplace Platform.

With this update, you can create agreements and purchase nearly the entire suite of Microsoft Server Subscriptions directly through the Microsoft CSP program using our platform.&#x20;

You can also place change orders to add more software subscriptions to your existing agreements.&#x20;

{% hint style="info" %}
Software products with one-time payments are not yet supported.
{% endhint %}

***

## Release Date: 3 February 2025 <a href="#release-date-3-february-2025" id="release-date-3-february-2025"></a>

### New Agreement Restrictions for CSP Products

The creation of new agreements for CSP products using the same CSP domain across multiple clients is now restricted.

Additionally, creating additional agreements using the same CSP tenant, product, and licensee is also prohibited. If an agreement already exists, you must update the existing agreement to request new subscriptions instead of creating a new one.

***

## Release Date: 28 January 2025 <a href="#release-date-28-january-2025" id="release-date-28-january-2025"></a>

### NCE Auto-applicable Promotions

Marketplace clients who have an existing CSP tenant can check their eligibility for an automatically applicable NCE promotion.&#x20;

If eligible, the updated price is shown in the order. However, if you qualify but don't meet the minimum or maximum license requirements, a message will inform you of the necessary criteria.

### CSP Relationship Request

If an order remains pending for more than 15 days due to an unresolved CSP reselling relationship, it will now be marked as **Failed**.

***

## Release Date: 23 January 2025

### Microsoft Perpetual Software

We are pleased to announce the release of three new products in the Marketplace Platform: Microsoft Perpetual Software for Commercial, Microsoft Perpetual Software for Education, and Microsoft Perpetual Software for Education for Charity.&#x20;

With this release, you can effortlessly create agreements and purchase the full suite of Microsoft Perpetual Software directly through the CSP program in the Marketplace Platform. You can also place change orders to add more perpetual software products to your existing agreements.

This release further expands our product offerings, reinforcing our commitment to delivering comprehensive software solutions through the Marketplace. To learn more, see [Perpetual software](../products-and-programs/perpetual-software.md) and [Buy perpetual software licenses](perpetual-software/buy-perpetual-software-licenses.md).

***

## Release Date: 9 December 2024

### Azure Lighthouse Onboarding Automation

[Microsoft Azure Lighthouse](../azure-lighthouse/) allows authorized SoftwareOne associates to access your Azure resources seamlessly and securely.&#x20;

As a client, you can authorize SoftwareOne to manage your Azure environment by accepting our Lighthouse access request and completing the necessary onboarding steps. Requests can be accepted by navigating to the **General** tab of a purchase order and following the onboarding instructions. For details, see [Complete Azure Lighthouse onboarding](../azure-lighthouse/complete-the-azure-lighthouse-onboarding.md).

Note that until the onboarding process is complete, any purchase orders for newly provisioned Azure subscriptions will display a **Querying** status on the platform. After completing the Lighthouse access request, be sure to update your order's status to **Processing**. For instructions, see [Change status from Querying to Processing](../../../modules-and-features/marketplace/orders/set-an-order-to-processing.md).

***

## Release Date: 26 November 2024

### State Owned Entity (SOE) Qualification

Global regulatory oversight is increasing, and companies may be required to demonstrate that they have robust policies and processes in place to mitigate the risks of corruption and bribery. A critical first step in this process is the accurate identification of government entities, government-affiliated organizations, and their employees.

To streamline this, Marketplace clients will now have the option to specify whether a company is state-owned in new agreements. A company qualifies as state-owned if it's either directly controlled by the government or performs functions that are considered to be inherently governmental.

To learn about the eligibility criteria for state-owned entities, see[ Microsoft's State-Owned Entity Criteria](https://www.microsoft.com/en-us/legal/compliance/anticorruption/criteria?oneroute=true).

***

## Release Date: 15 October 2024

### New Process Flow

We've updated the provisioning flow for Microsoft product purchase orders. Previously, the process was delayed by Granular Delegated Admin Privileges (GDAP) management, which could take up to 21 days. Now, the provisioning process will no longer wait for GDAP approval to complete the order. A time limit has been set, counting from the order creation in the Microsoft Partner Center, after which the order will be completed regardless of GDAP status.

Note that this does not remove the need for GDAP approval. For cases where approval is delayed or pending, services dependent on GDAP will remain inactive until approval is obtained. The sync process will be updated to handle such cases accordingly.

### Validations and Constraints

To enhance the efficiency and accuracy of purchase and change order fulfillment, updates have been made to the key validation processes. These improvements are designed to streamline the purchasing experience by reducing unnecessary delays and simplifying the workflow for existing users and accounts. The updates include:

* **Cart validation for existing users** - Ensuring that the items in the cart meet the requirements for processing, providing a smoother purchasing and fulfillment experience.
* **Billing profile validation for existing accounts** - Verifying that the Microsoft account billing profile is complete, reducing the risk of fulfillment delays.
* **Microsoft client agreement (MCA) validation** - Ensuring compliance with the Microsoft Client Agreement, allowing for a more efficient order-handling process.
* **Removal of validation on ordering parameters for existing agreements** - This change eliminates redundant checks on established agreements, speeding up order processing for returning clients.

These updates aim to improve the fulfillment process by minimizing manual interventions and enhancing the overall client journey for CSP orders in the Marketplace.

### Support for Vanity (non .onmicrosoft.com) Domains

We have introduced an enhancement for existing CSP clients, creating new agreements. Clients can now use their **vanity domain** (like, `<http://mybusiness.com>`) as the principal domain, instead of the default `mybusiness.onmicrosoft.com`.

This enhancement allows the SoftwareOne Marketplace to support Microsoft’s effort to create a more customized and professional experience by enabling businesses to represent themselves using their branded domain throughout the agreement creation process. This enhances brand consistency but also simplifies domain management for clients with established vanity domains.

### Subscription Fulfillment Parameters

We are introducing new parameters to enhance the subscription fulfillment process, improving tracking, accuracy, and transparency in subscription management. The new parameters are as follows:

* **Last successful sync** - This parameter stores the timestamp of the most recent successful synchronization, making it easier to monitor and resolve any sync-related issues.
* **Current seat quantities** - This parameter tracks the current number of active seats in a subscription, providing real-time visibility into the active usage.
* **Scheduled seat quantities** - This parameter stores the number of seats scheduled for future changes, ensuring that planned adjustments are properly documented and aligned with client expectations.

These updates will streamline subscription management, offering better control and oversight of active and scheduled seat quantities during the fulfillment process.

***

## Release Date: 22 May 2024

### Microsoft Cloud Solution Provider (CSP) Program

The CSP program allows you to purchase Microsoft subscriptions through the Marketplace Platform and self-manage those subscriptions. &#x20;

To learn about the CSP program, see [Microsoft Cloud Solution Provider](../).&#x20;
