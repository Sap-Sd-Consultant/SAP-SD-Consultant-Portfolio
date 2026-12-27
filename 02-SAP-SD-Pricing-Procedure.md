SAP SD – Pricing Procedure Configuration

1. Introduction

Pricing in SAP SD determines the selling price of products and services in sales documents. It calculates the final value based on condition types, access sequences and pricing procedures.

2. Important Pricing Components

1. Condition Table
2. Access Sequence
3. Condition Type
4. Pricing Procedure
5. Condition Record
6. Pricing Procedure Determination

3. Common Pricing Condition Types

Condition Type| Description
PR00| Base Price
K004| Material Discount
K007| Customer Discount
K005| Customer/Material Discount
KF00| Freight
MWST| Output Tax

Note: Condition types and their use depend on the SAP system configuration.

4. Pricing Procedure Determination

Pricing procedure determination is based on:

1. Sales Area
2. Document Pricing Procedure
3. Customer Pricing Procedure

Transaction: OVKK

5. Important Configuration Transactions

Configuration| Transaction
Condition Tables| V/03
Access Sequences| V/07
Condition Types| V/06
Pricing Procedures| V/08
Pricing Procedure Determination| OVKK
Condition Records| VK11
Display Condition Records| VK13

6. Pricing Troubleshooting

Common pricing issues:

- Condition type is missing.
- Condition record is not maintained.
- Incorrect access sequence.
- Pricing procedure determination issue.
- Incorrect requirement routine.
- Incorrect calculation or condition basis.

Troubleshooting Approach

1. Open the sales order in VA03.
2. Navigate to item pricing conditions.
3. Check the pricing analysis.
4. Identify the missing or inactive condition.
5. Verify the condition record.
6. Check the access sequence.
7. Verify pricing procedure determination.
8. Check relevant configuration.
9. Correct the issue through the authorized process.
10. Retest the sales order.

7. Conclusion

Pricing configuration plays an important role in accurate sales order pricing, discounts, freight and taxation in SAP SD.
