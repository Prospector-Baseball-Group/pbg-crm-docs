# Schedule payments

A valid payment schedule explains what the customer owes and when. The Deposit covers the Usage Fee first and may also cover other event charges, such as food and beverage.

The payment terms on an agreement are the opportunity's payments. They also appear on the opportunity's [Payments tab](/general/payments), and they stay with the opportunity if the agreement is revised.

## The rule to remember

**The Deposit may exceed the Usage Fee. Add a Usage Fee Balance only for the part of the fee the Deposit does not cover.**

- Add a **Deposit** only when the customer pays one. There are no $0 payments.
- The **Usage Fee Balance** covers the rest of the fee and must be due **before the event date**. A Deposit equal to or greater than the fee needs no Balance.
- Use at most one of each. Waived payments don't count toward the total.

The opportunity's Payments tab and reports call the Usage Fee Balance a **Balance**. Agreements and PDFs keep the name Usage Fee Balance.

## A worked example

All amounts in this example are fictional.

| Item | Amount | Meaning |
| --- | ---: | --- |
| Usage Fee | $2,400 | Agreed usage fee in Event Details |
| Deposit payment | $600 | First part of the usage fee |
| Usage Fee Balance payment | $1,800 | Remaining usage fee, due before the event |
| Core payment total | **$2,400** | Matches the Usage Fee |

A Deposit of $600 plus a Balance of $2,400 would be incorrect: it totals $3,000. The balance is the remaining amount, not another copy of the full fee.

## When the deposit is larger than the usage fee

For a $2,400 Usage Fee, you can request a $3,000 Deposit to also cover food and beverage. The payment schedule shows the full $3,000 Deposit, and no Usage Fee Balance is needed. Add a note such as "Deposit toward usage fee and food and beverage" to explain what the deposit covers on the agreement.

If the agreement already has an unpaid Usage Fee Balance, remove that row when the Deposit covers the full fee. Do not create a $0 or negative Balance. Keep additional charges under their appropriate payment type and avoid scheduling the same amount twice. A payment with a recorded receipt cannot be deleted; ask an administrator to review it.

A larger Deposit can be saved, approved, and prepared for Adobe Sign when the other required agreement details are complete. It does not change the Usage Fee.

## When the event is priced with products

On an Akron event with [products](../sales/event-products), the Usage Fee is the event's client total, including tax and gratuity. The same rule applies: the Deposit and any Usage Fee Balance must cover it.

While the agreement is a Draft, saving products on the opportunity updates the Usage Fee. When there's a single unpaid Usage Fee Balance, it becomes the client total less the other payments. Otherwise, or when the Deposit already covers the new total, check the line at the top of **Scheduled Payments** and correct the terms yourself. After the agreement is out for signature or signed, product changes don't change its payments; Finalize Event bills or credits the difference after the event.

For a [partnership-covered Duck Club fee](../sales/event-products#when-a-partnership-covers-the-duck-club-fee), apply coverage on the opportunity's **Revenue** tab before sending the agreement. Use **Scheduled Payments** for the remaining charges. A $0 client total requires no Deposit or Usage Fee Balance.

## Add or edit terms

1. Open **Scheduled Payments**. The line at the top compares the Usage Fee with Deposit + Usage Fee Balance.
2. Review the existing **Payment terms** before adding one. A new agreement starts with the opportunity's existing payments, or with a Usage Fee Balance and, when one is charged, a Deposit.
3. Select **Add Payment Term** when the needed type does not already exist.
4. Choose **Payment Type**, enter **Amount** (greater than zero), and set the required **Due Date**.
5. Add invoice or notes information if useful.
6. Select the form's **Add Payment Term** button to create the new row.
7. To change an existing row, edit its fields and wait for autosave.
8. Use **Recheck details** and review the validation banner.

Payment types on the agreement are **Deposit**, **Usage Fee Balance**, **Add-On / Service**, **Food & Beverage**, **Staffing**, and **Other**.

Do not add a second Deposit or a second Usage Fee Balance to correct an amount. Edit the existing core term. If duplicate terms exist, decide which row belongs in the contract and correct the extra row's type, or ask an administrator for help.

![Blank Add payment term form with type, amount, due date, receipt, invoice, and notes fields](/images/agreement-payment-form.jpg)

<p class="caption">Earlier live capture of the blank entry form, cropped. The current form also includes Payment Method and Receipt Reference.</p>

## Record a receipt

When a payment is received, enter **Received Amount**, **Received Date**, **Payment Method**, and **Receipt Reference** (a check number or transaction ID) on its row. All four are required to record a receipt. They record a payment already collected; they don't charge a card or move money.

You can record receipts at any time, including after the agreement is sent or signed.

## After the agreement is sent

Once the agreement is **Out for Signature** or signed, each payment's type, amount, and due date lock, and payments can't be deleted. You can still record receipts and add new payments, such as post-event charges. To change the plan itself, revise the agreement through the correction process.

Charges billed after the event are added with [Finalize Event](../operations/finalize-event), not by editing the signed terms.

## Fix the common blockers

| Message or issue | Correction |
| --- | --- |
| *Add a Usage Fee Balance payment for the $… of the Usage Fee that the Deposit doesn't cover.* | Add one Usage Fee Balance for the remaining amount |
| *Only one Deposit payment is allowed…* or *Only one Usage Fee Balance payment is allowed…* | Correct the extra row's type instead of adding more rows |
| *Deposit + Usage Fee Balance total … but the Usage Fee is … These amounts must match.* | When the Deposit is below the Usage Fee, set the Balance to the remaining fee |
| *The Deposit covers the Usage Fee. No Usage Fee Balance is needed.* | Remove the unpaid Balance, or use the appropriate payment type for other event charges |
| *The Usage Fee Balance must be due before the event date.* | Move the Balance due date before the event |
| *Amount must be greater than zero.* | Payments can't be $0. If no deposit is charged, don't add a Deposit |

Signing does not recalculate payment dates or turn these terms into an external payment transaction.

[Practice the payment check →](../reference/practice)
