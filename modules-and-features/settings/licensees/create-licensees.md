---
description: Create a new licensee and map them to buyers and sellers.
---

# Create licensee

In the SoftwareOne Marketplace, you must select a licensee when creating a new agreement or ordering products.

Account administrators can create new licensees and map them to the appropriate buyer and seller entities within the account.

### Before you begin

Before creating a licensee, ensure that:

* Your account contains buyers and sellers.&#x20;
* You have the licensee's required details, including their name.
* The buyer has at least one active invoice profile, if you want to assign a default invoice profile.

### Create a licensee

To create a new licensee:

1. Go to **Settings** > **Licensees**.&#x20;
2. Select **Add**.
3. In the **Add licensee** flow, complete the following steps:
   1. **General** – Provide the following details, then select **Next**:
      * **Logo** – (Optional) Add a logo representing the licensee. You can upload an image by clicking **Select file** or by dragging the image into the field.
      * **Licensee name** – (Required) Provide the licensee's name. This can be your company name, department name, or username.&#x20;
      * **Resale licensee** – (Optional) Select this checkbox if you are a SoftwareOne partner who is transacting through the partner program. Otherwise, leave it clear.
      * **External reference** – (Optional) Provide a reference number or identifier for the licensee.
      * **Licensee description** – (Optional) Add a description for the licensee.
   2. **Buyers** – Choose the buyer for your transactions. You can link a licensee to one buyer only. Select **Next**.
   3. **Sellers** – Choose the SoftwareOne entity that will facilitate transactions. Select **Next**.
   4. **Address** – Choose the licensee's address. You can use the same address as that of the buyer or provide a new one by selecting **Create a new licensee address**.&#x20;
   5. **Invoice profile** – Select the invoice profile to be preselected when this licensee is used. This list includes all active invoice profiles associated with the licensee's buyer, and the buyer's default profile is already selected. To change it, choose a different profile. To continue without a default invoice profile, select **No default invoice profile**.
   6. **Overview** – Review the details, then select **Add**.&#x20;
   7. **Summary** – Select **View details** to open the licensee details page or select **Close**.

The new licensee is created. You can select this licensee when ordering products through the Marketplace.

{% hint style="info" %}
Choosing a default invoice profile for the licensee does not add any references to your invoice. The invoice profile used for billing and invoicing is the one linked to the agreement. To update the invoice profile for the agreement, see [Add or update invoice profile](../../marketplace/agreements/add-or-update-invoice-profile.md).
{% endhint %}
