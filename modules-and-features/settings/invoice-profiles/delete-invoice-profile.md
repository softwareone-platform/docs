---
description: Remove an invoice profile that is no longer needed.
---

# Delete invoice profile

If you no longer need an invoice profile, you can delete it.

Deleting a profile removes it from the **Invoice profiles** tab on the buyer details page and from all lists where you can select a profile. Once deleted, the profile is retained internally for audit purposes and to support already issued invoices. However, it's no longer visible in the platform.&#x20;

If you don't want to use a profile for new transactions but want to keep it linked to existing agreements, you must disable it instead. For details, see [Enable or disable invoice profile](enable-or-disable-invoice-profile.md).

### Before you begin

You cannot delete an invoice profile if:

* The profile is set as the buyer's default. In this case, you must set another profile as the buyer's default before deleting it.
* Existing agreements are using the profile. In this case, you must disable it instead. Disabling prevents the profile from being selected for new agreements while leaving existing agreements and their invoices unchanged.&#x20;

If the profile is the default for one or more licensees, you can still delete it. The confirmation message indicates how many licensees will be affected. After deletion, these licensees no longer have a default invoice profile.

### Delete an invoice profile

To delete an invoice profile:

1. Go to **Settings** > **Buyers.**
2. Select the required buyer.
3. On the buyer details page, select the **Invoice profiles** tab.
4. Find the profile you want to delete.
5. Select the actions icon (**•••**), then select **Delete**.

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/delete-default-invoice-profile.png" alt=""><figcaption><p>Select <strong>Delete</strong> to remove the invoice profile.</p></figcaption></figure></div>

6. In the **Delete invoice profile** dialog, select **Delete** to confirm. The profile is deleted and no longer appears on the **Invoice profiles** tab.
