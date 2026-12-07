# Products on partnership proposals

Before moving a Partnership Opportunity or Partnership Agreement to **Presented Proposal**, add a qualifying partnership product to each committed season’s Opportunity. If the sponsor has given you a budget but you are still working out which assets to sell, you can use **Placeholder - Corporate Spend** for Akron, Jacksonville, or Lancaster in the 2026 and 2027 seasons.

| Stage you want to save | What each season needs |
| --- | --- |
| Earlier than Presented Proposal | Products are optional. You can enter an estimate for an eligible season. |
| Presented Proposal | At least one actual partnership product or a positive corporate spend estimate. You can use both if some assets are still undecided. |
| Verbal Agreement or Closed Won | At least one actual partnership product and every placeholder removed. Adding a real product while keeping the estimate still blocks the move. |
| Closed Lost | No product minimum. Closing a lost deal clears its estimate. |

## Enter an estimate

1. Open the **seasonal Partnership Opportunity** and select **Add estimated corporate spend**.
2. Enter the corporate dollars you expect for that season and select **Save products**. To change the amount later, select **Edit estimated spend**.
3. Check the **Partnership Proposal Corporate Revenue** report in Salesforce. **Estimated Corporate Spend** shows how much of the corporate revenue still comes from estimates. That amount is already included in corporate revenue. Entering only a deal amount does not create a corporate product line.

For example, if the proposal includes $9,000 in sponsorship and $3,000 in tickets, enter $9,000 as the corporate estimate and book the ticket portion separately. If Salesforce asks you to reconcile the proposal, compare the priced lines with the deal value and correct the amounts before advancing.

## Replace an estimate and advance

1. On the seasonal Opportunity, choose **Replace estimated spend**. Select the actual product and rate, then enter the units. If you already booked the actual products, leave the product selection blank.
2. Enter the **Estimated corporate spend remaining after replacement**. Use zero for a full replacement. A positive balance can stay at Presented Proposal.
3. Select **Review replacement**, check the revenue amounts, and select **Confirm replacement**. For a multi-season Agreement, repeat for each committed season.
4. Move the Opportunity or Agreement to **Verbal Agreement** or **Closed Won**. If an Agreement is blocked, its validation message identifies the season to correct.

## When an existing deal needs attention

In Lightning, **Partnership products need attention** explains what to fix. Open **View products** on the seasonal Opportunity to check its lines. You can still save unrelated edits, such as a description change. Managers can find affected deals in the **Partnership Product Exceptions** report.

The same stage rules apply when Claude or another integration updates Salesforce through the API or MCP. A blocked save returns a Salesforce validation error to the tool, and the deal stays at its previous stage. Ask Claude for the Salesforce error and the affected season, correct the products, then retry. The on-screen warning appears in Lightning.
