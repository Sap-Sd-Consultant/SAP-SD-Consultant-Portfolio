SAP SD – Billing and Accounting Integration

1. Introduction

Billing is an important stage in the SAP SD Order-to-Cash process. It enables businesses to generate customer invoices and transfer relevant financial information to SAP Financial Accounting (FI).

2. Billing Process

1. Sales Order Creation
2. Outbound Delivery Creation
3. Picking and Packing
4. Post Goods Issue (PGI)
5. Billing Document Creation
6. Accounting Document Generation
7. Customer Payment and Clearing

3. Common Billing Types

Billing Type| Description
F2| Invoice
G2| Credit Memo
L2| Debit Memo
RE| Credit for Returns
S1| Cancellation Invoice
IV| Intercompany Invoice

4. Important SAP Transactions

Activity| Transaction
Create Billing| VF01
Change Billing| VF02
Display Billing| VF03
Billing Due List| VF04
Cancel Billing| VF11
Display Accounting Document| FB03
Automatic Account Determination| VKOA

5. Billing Configuration Areas

- Define Billing Types
- Copy Control from Sales Order to Billing
- Copy Control from Delivery to Billing
- Billing Relevance
- Number Range Assignment
- Account Determination
- Revenue Account Determination
- Tax Determination

6. Account Determination

Revenue account determination transfers billing values to appropriate General Ledger accounts.

Important factors include:

- Chart of Accounts
- Sales Organization
- Customer Account Assignment Group
- Material Account Assignment Group
- Account Key

Transaction: VKOA

7. SAP SD and FI Integration

When an invoice is successfully released to accounting, SAP creates an accounting document based on account determination.

Typical accounting entries:

Customer Account – Debit

Revenue Account – Credit

Tax Account – Credit (where applicable)

8. Common Billing and Accounting Issues

- Billing document not generated.
- Billing block in sales order.
- Incorrect copy control.
- Missing revenue account determination.
- Accounting document not generated.
- Incorrect tax determination.
- Posting period is closed.
- Incomplete pricing conditions.

9. Troubleshooting Approach

1. Display the billing document in VF03.
2. Check billing status.
3. Verify accounting transfer status.
4. Check the billing document pricing.
5. Verify customer and material account assignment groups.
6. Check account determination in VKOA.
7. Verify the relevant account key.
8. Check FI error messages and posting period.
9. Coordinate with the FI team where required.
10. Test the billing and accounting process again.

10. Conclusion

SAP SD billing integration with FI ensures accurate customer invoicing, revenue recognition and financial accounting.
