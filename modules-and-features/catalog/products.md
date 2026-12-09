---
description: Browse purchasable software products in the Marketplace.
---

# Cloud products

A product is a software solution or service offered by a vendor in the Marketplace.&#x20;

Each product includes one or more purchasable items, also called SKUs. Products can also include parameters that collect required order details, such as agreement data, contact details, and quantity.

In Marketplace, the **Cloud products** page shows the products that the selected licensee can buy. You can browse through these products and select any product to view its details. The specific products and pricing shown are determined by the selected licensee.

### Browse products

To browse products:

1. Go to **Catalog** > **Cloud products**.&#x20;
2. Browse the products available to the selected licensee.
3. To browse products for a different licensee, select the **licensee selector**.
4. In the **Select licensee** dialog, choose the required licensee, then select **Select**.&#x20;

{% hint style="info" %}
Only active licensees are available. If the licensee you need isn't listed, check that it's in the **Active** state. If the licensee doesn't exist, select **Add licensee**. Marketplace opens the **Licensees** page, where you can add a licensee. For details, see [Create licensee](../settings/licensees/create-licensees.md).
{% endhint %}

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/catalog-products.png" alt=""><figcaption><p>Select a licensee to view available products.</p></figcaption></figure></div>

5. Select a product to open its details page.

The product details page provides information about the selected product, including items, pricing, vendor information, and purchasing options. You can share the product page URL with another user. When the recipient opens the link, the product opens with the licensee you selected.

{% hint style="info" %}
* Marketplace retains the selected licensee across your session. You can select a different licensee at any time.
* The licensee selector is also available on the **Items** and **Price lists** pages.
* Product availability is based on the selected licensee and its connected buyers and sellers. If a product isn't available to the selected licensee, it doesn't appear on the **Cloud products** page.
* Global search results aren't filtered by the selected license and can return products and items that aren't available to that licensee.&#x20;
* If you open an unavailable product, a message at the top of the product details page indicates that the product isn't available. Select an eligible licensee to purchase it.
{% endhint %}

### Order a product

To start a purchase, open the product details page and select **Buy now**.

The guided purchase flow takes you through the information required to place the order. Depending on the product, this includes:

* Agreement selection
* Licensee information
* Item selection
* Details, including invoice profile selection
* Order review

During the **Details** step, you must select an invoice profile for the buyer associated with the agreement.

If an invoice profile is already linked to the licensee, it's selected by default. You can select another invoice profile belonging to the same buyer.

The selected invoice profile is linked to the agreement and determines which billing references appear on its invoices. Selecting a different profile doesn't change the invoice profile linked to the licensee.

If the buyer doesn't have an invoice profile, you must create one before continuing with the order. For details, see [Create invoice profiles](../settings/invoice-profiles/create-invoice-profile.md). For information about how invoice profile references appear on invoices and what happens when you update them, see [Understand invoice profile references](../billing/invoices/understand-invoice-profile-references.md).

### Related topics

{% content-ref url="cloud-items.md" %}
[cloud-items.md](cloud-items.md)
{% endcontent-ref %}

{% content-ref url="product-profiles/" %}
[product-profiles](product-profiles/)
{% endcontent-ref %}

{% content-ref url="vendor-profiles.md" %}
[vendor-profiles.md](vendor-profiles.md)
{% endcontent-ref %}
