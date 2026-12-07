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

## Refresh after a Toast change

After saving a change in Toast, select **Refresh from Toast** on the opportunity’s Revenue tab. Salesforce queues a fresh lookup. You can leave the page and return. **Last checked** shows when Salesforce last received a result.

- **Before linking**, a refresh updates the preview. Review it and select **Link order and post revenue** when you are ready.
- **After linking**, a refresh checks the same Toast order and updates its existing revenue lines when the amounts change. Compare **Food revenue** and **Beverage revenue** with **Posted food** and **Posted beverage**. If Salesforce shows **Needs attention**, read the message before changing any amounts.

## What a formal Salesforce BEO still needs

Linking revenue works without creating a Salesforce BEO. Keep the operations plan in Toast if that is what your event team uses. If your team also needs an issued Salesforce BEO, review these items in **Approval & Documents**.

| Salesforce requires | What to check |
| --- | --- |
| Guaranteed guests | Confirm the guarantee with the client. Toast’s **Guest count** alone does not establish that the number is guaranteed. |
| Event, client and contact names, locations, start and end times, and time zone | Review the details copied from the Salesforce opportunity or agreement. Check the rooms and local time zone against the Toast event. |
| Menu notes or operating detail lines | Review the operational instructions. For each detail line, choose its charge basis. Additional charges and consumption estimates need quantity and unit price. Resolve any **To be confirmed** pricing before issuing. |
| Internal approval and source agreement | Record the internal approver’s name. Verify the Salesforce agreement is executed or document the authorized exception reason. |

To record **customer acceptance** after issue, Salesforce also requires the customer approver’s name and an evidence reference, such as the approval email date. The Toast revenue link populates revenue lines only. [Prepare, issue and record approval](./prepare-issue).

## If the lookup needs attention

Salesforce checks linked orders for changes about once an hour. **Posted food** and **Posted beverage** show the amounts recorded in Salesforce. Keep editing the BEO in Toast.

| What you see | What to do |
| --- | --- |
| Zero or multiple matches | Recheck the location, business date and **Order #** on the BEO, then select **Look up order** again. |
| Expired preview | Select **Refresh from Toast** and review the fresh amounts before linking. |
| Existing revenue or a manually edited line | Review the opportunity’s Revenue tab with your event lead before posting. The lookup protects existing entries from being counted twice. |
| **Needs attention** after linking | Read the message on the Revenue tab. A refund, an unrecognized menu category or a locked event may require reconciliation. Compare the latest Toast amounts with the posted amounts. |
