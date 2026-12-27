SAP SD – Delivery and Shipping Process

1. Introduction

Outbound delivery is an important part of the SAP SD Order-to-Cash process. It manages the movement of goods from the delivering plant to the customer.

2. Outbound Delivery Process

1. Sales Order Creation
2. Delivery Due List Verification
3. Outbound Delivery Creation
4. Picking
5. Packing
6. Post Goods Issue (PGI)
7. Billing Document Creation

3. Important SAP Transactions

Activity| Transaction
Create Outbound Delivery| VL01N
Change Outbound Delivery| VL02N
Display Outbound Delivery| VL03N
Delivery Due List| VL10A / VL10C
Picking| VL02N
Post Goods Issue| VL02N
Cancel Goods Issue| VL09

4. Shipping Point Determination

Shipping point determination depends on three important factors:

1. Shipping Condition
2. Loading Group
3. Delivering Plant

The shipping point is determined automatically in the sales order or delivery based on configuration.

5. Important Configuration Areas

- Define Shipping Conditions
- Define Loading Groups
- Assign Shipping Points
- Shipping Point Determination
- Route Determination
- Delivery Types
- Delivery Item Categories
- Copy Control

6. Common Delivery Issues

- Shipping point not determined.
- Delivery block in sales order.
- Material availability issue.
- Incorrect shipping condition.
- Incorrect loading group.
- Incomplete delivery data.
- Picking quantity mismatch.
- PGI posting error.

7. Delivery Troubleshooting Approach

1. Check the sales order in VA03.
2. Verify delivery block status.
3. Check shipping point determination.
4. Verify material availability.
5. Check the confirmed schedule line quantity.
6. Review delivery due list eligibility.
7. Check picking and packing status.
8. Review PGI error messages.
9. Coordinate with relevant teams if required.
10. Retest the delivery process.

8. Conclusion

SAP SD delivery and shipping functionality ensures accurate and timely processing of customer orders, goods movement and integration with inventory management.
