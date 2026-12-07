# Link a Toast order in Lancaster

If you prepare a banquet event order (BEO) in Toast, you can bring its food and beverage revenue into the matching Salesforce opportunity. Open the **Revenue** tab in either **PBG Sales** or **Event Sales**. **Link Toast order** is available to Lancaster users with the **Toast Event Seller** permission set and edit access to the Lancaster Event Sales opportunity.

## Find the number on the BEO

1. In Toast, open the event at the location that owns the order, such as **Silverball** or **Catering**.
2. Select **Order → View details**. At the top of the details window, find **Order #**. For example, if it reads **Order #7 (Open)**, enter **7** in Salesforce.
3. Note the event’s business date and the Toast location. Order numbers can repeat on different dates or at different locations. You can get everything you need here without opening Reports.

A future event can already have a usable order number while the check is **Open** and a balance is due. A draft BEO can show menu items and totals before **View details** appears. If that button is missing, return when Toast shows the POS order. The invoice number and BEO link identify different records.

## Preview and post revenue

1. Open the matching opportunity and select **Revenue → Link Toast order**.
2. Check **Toast location** and **Event business date**. The form starts with **Silverball** and the opportunity’s event date. Change either if the BEO shows a different value.
3. Enter the **Toast order number** and select **Look up order**. The lookup can take a few minutes. You can leave the page and return.
4. When the status reads **Ready**, check the customer, location, date, order number, **Toast total** and **Paid in Toast**. Review **Food revenue** and **Beverage revenue** separately. They use discounted menu prices and exclude deposits, tax, gratuity and service fees. A deposit can count as paid while contributing zero food revenue.
5. If the preview matches the event and the amounts are right, select **Link order and post revenue**. Salesforce posts the food and beverage amounts to the opportunity and keeps the link to that Toast order. You can stop at the preview to check an order without posting revenue.

## If the order changes or the lookup needs attention

Salesforce checks linked orders for changes about once an hour. **Posted food** and **Posted beverage** show the amounts recorded in Salesforce. Keep editing the BEO in Toast.

| What you see | What to do |
| --- | --- |
| Zero or multiple matches | Recheck the location, business date and **Order #** on the BEO, then select **Look up order** again. |
| Expired preview | Run the lookup again and review the fresh amounts before linking. |
| Existing revenue or a manually edited line | Review the opportunity’s Revenue tab with your event lead before posting. The lookup protects existing entries from being counted twice. |
| **Needs attention** after linking | Read the message on the Revenue tab. A refund, an unrecognized menu category or a locked event may require reconciliation. Compare the latest Toast amounts with the posted amounts. |
