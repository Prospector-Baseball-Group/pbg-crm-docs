# Recent changes and verification

## December 8, 2026 — Link sponsor ticket orders on a Partnership

In **PBG Sales**, open the Partnership opportunity and select **Revenue → Tickets.com Orders**. Find the order by its Tickets.com ID, check the buyer and amount, and select **Link to this opportunity**. The card shows the linked order and its Tickets.com balance. [See the ticket order guide](/ticket-sales/customers/ticket-orders#link-your-tickets-com-orders).

## December 7, 2026 — Products required on partnership proposals

All three clubs can use **Placeholder - Corporate Spend** for 2026 and 2027 proposals. Salesforce requires actual products before Verbal Agreement or Closed Won, including stage changes submitted through the API. Production checks confirmed the corporate allocation for all six club and season combinations and the stage blocks on both Opportunities and Agreements. See [Products on partnership proposals](./proposal-products) for the steps and how to correct an existing deal.

## November 18, 2026 — Product creation and category setup guide

Added [Create a product and edit its categories](./create-product), linking to Agilitek’s product creation instructions and explaining the follow-up Product edit step. The guide distinguishes Reporting Category, Revenue Category, Finance Category, and product families.

**Verification:** inspected the screens using Salesforce Login As for an Akron partnership manager. Product Creator was accessible, and Reporting Category was editable with Concourse available. No product was created and no edit was saved during this check. This is a documentation update; the Salesforce workflow and permissions are unchanged.

## November 16, 2026 — Upsells and add-ons

The new [Upsells and add-ons guide](./upsells-and-add-ons) explains when to choose **Upsell** or **Addon** on a Partnership Opportunity. The examples use Akron's 2027 inventory. Both Type labels were verified in Salesforce.

## November 10, 2026 — Product revenue categories and Pass-Through

Partnership products can explicitly set **Revenue Category**, overriding the family mapping. **Pass-Through** replaces the narrower display label “City pass-through” and covers expense reimbursements as well as city charges. The Revenue tab and updated partnership reports separate net corporate revenue from the full contract value; partnership commissions exclude noncommissionable allocations. Product category changes recalculate existing deals in the background.

See [Product revenue categories and Pass-Through](./product-revenue-categories) for setup steps and a fictional t-shirt reimbursement example.

## October 28, 2026 — Payments tab and splits on the Commission tab (with the payments release)

- Partnership opportunities track payments on the **Payments** tab instead of the Scheduled Payments list. Existing scheduled payments move onto each deal. Barter is a **Trade (Barter)** payment, marked received when the trade is delivered. See [Payments & barter](./payments).
- Revenue splits moved to the **Commission** tab. Owners and division managers edit them until the deal is fully paid; commission admins can edit them any time. Commission is paid on deal value, cash plus barter, and quota credit follows the splits. See [Revenue splits](./opportunity-splits).

**Verification:** checked in a Salesforce sandbox with fictional records on October 28, 2026. The full automated test suite passed. Automated tests also ran the Payments tab, Commission tab, Tickets.com Orders card, Finalize Event, and Ticketing agreement payments as a sales rep with the permissions sellers hold. Screens were reviewed in an administrator browser session; a separate seller browser session was not used. No agreement was sent for signature and no payment was collected. These changes went live in production the night of October 28, 2026.

## October 16, 2026 — Native opportunity revenue splits

Enabled native **Revenue** splits and added **Opportunity Splits** to the Partnership opportunity layout. Existing opportunities were initialized with 100% assigned to their owner. Revenue splits use the standard opportunity **Amount** and must total 100%; Overlay splits are not enabled.

**Verified as a partnership seller:** opened a temporary partnership opportunity in the Agilitek Partnership Module, added another team member in the native editor, and saved a 60% / 40% allocation. Salesforce calculated $600 / $400 on a $1,000 test amount, displayed both saved rows, and recorded the updates under the seller’s user. The editor flagged a total below 100%. The temporary account, opportunity, team membership, and splits were removed after testing.

This verifies entering and saving the allocation. Deductions, separate revenue streams, commission calculations, and integration with existing PBG goal dashboards remain future work.

Follow the [Opportunity revenue splits guide](./opportunity-splits) for the current workflow.
