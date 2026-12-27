SAP SD – Order-to-Cash (OTC) Process

1. Introduction

Order-to-Cash (OTC) is an end-to-end business process in SAP Sales and Distribution (SD), starting from customer inquiry or sales order creation and continuing through delivery, billing, accounting integration and customer payment.

The process integrates SAP SD with Materials Management (MM) and Financial Accounting (FI).

2. End-to-End OTC Process Flow

Customer Inquiry → Quotation → Sales Order → Availability Check → Outbound Delivery → Picking → Packing → Post Goods Issue → Billing → Accounting Document → Customer Payment → Clearing.

Process Explanation

Step| Business Activity| SAP Transaction
1| Create Inquiry| VA11
2| Create Quotation| VA21
3| Create Sales Order| VA01
4| Change Sales Order| VA02
5| Display Sales Order| VA03
6| Check Stock Availability| CO09
7| Create Outbound Delivery| VL01N
8| Change Outbound Delivery| VL02N
9| Display Outbound Delivery| VL03N
10| Create Billing Document| VF01
11| Display Billing Document| VF03
12| Customer Payment| F-28

Transaction availability can vary by SAP release and implementation.

3. Enterprise Structure in SAP SD

The main organizational units involved in OTC are:

- Company Code
- Sales Organization
- Distribution Channel
- Division
- Sales Area
- Plant
- Storage Location
- Shipping Point

Important Organizational Assignments

1. Sales Organization is assigned to Company Code.
2. Distribution Channel and Division are assigned to Sales Organization.
3. Sales Area consists of Sales Organization, Distribution Channel and Division.
4. Plant is assigned to Sales Organization and Distribution Channel.
5. Shipping Point is determined based on shipping conditions, loading group and delivering plant.

4. Master Data in OTC

Customer Master

Important customer information includes:

- General Data
- Company Code Data
- Sales Area Data
- Partner Functions
- Shipping Conditions
- Payment Terms
- Customer Account Assignment Group

Material Master

Important sales-related information includes:

- Material Description
- Sales Organization Data
- Distribution Channel Data
- Delivering Plant
- Loading Group
- Item Category Group
- Tax Classification
- Transportation Group

5. Sales Order Processing

Sales order creation is the first major transactional step in OTC.

Transaction: VA01

Important information maintained in the sales order:

- Order Type
- Sales Area
- Sold-to Party
- Ship-to Party
- Material
- Order Quantity
- Plant
- Requested Delivery Date
- Payment Terms
- Pricing Conditions

Important Sales Document Types

Document Type| Description
OR| Standard Order
QT| Quotation
IN| Inquiry
RE| Returns
CR| Credit Memo Request
DR| Debit Memo Request

Document types are configurable and may differ in individual systems.

6. Important Sales Order Determinations

A. Item Category Determination

Item category determines how an item behaves in a sales document.

Determination generally depends on:

- Sales Document Type
- Item Category Group
- Item Usage
- Higher-Level Item Category

Configuration Transaction: VOV7

B. Schedule Line Category Determination

Schedule line category controls delivery relevance, movement type and availability-related behavior.

Determination generally depends on:

- Item Category
- MRP Type

Configuration Transaction: VOV6

C. Partner Determination

Common partner functions:

Partner| Description
SP| Sold-to Party
SH| Ship-to Party
BP| Bill-to Party
PY| Payer

Partner determination ensures that the correct customer partners are available in the sales document.

7. Pricing Procedure

Pricing determines the selling price, discounts, surcharges, freight and taxes.

Important pricing elements:

- PR00 – Base Price
- K004 – Material Discount
- K007 – Customer Discount
- KF00 – Freight Condition
- MWST – Tax Condition

Pricing Procedure Determination

Pricing procedure determination generally depends on:

1. Sales Area
2. Customer Pricing Procedure
3. Document Pricing Procedure

Configuration Transactions:

- V/06 – Condition Types
- V/07 – Access Sequences
- V/08 – Pricing Procedure
- VK11 – Create Condition Records
- VK12 – Change Condition Records

Actual condition types depend on the project configuration.

8. Availability Check

Availability Check (ATP) checks whether the required material quantity can be confirmed for the requested delivery date.

Important factors:

- Available Stock
- Existing Sales Requirements
- Incoming Stock
- Replenishment Lead Time
- Checking Group
- Checking Rule

Important transaction: CO09

9. Delivery and Shipping

After the sales order is eligible for delivery, an outbound delivery is created.

Important activities:

1. Delivery Creation
2. Picking
3. Packing
4. Transportation Processing
5. Post Goods Issue (PGI)

Shipping Point Determination

Shipping point determination generally depends on:

- Shipping Condition
- Loading Group
- Delivering Plant

Configuration Transaction: OVL2

Post Goods Issue

PGI confirms that goods have been issued from inventory.

Business impact:

- Inventory quantity is reduced.
- Material document is generated.
- Relevant accounting entries are generated, depending on valuation and process.
- Delivery status is updated.
- Billing can proceed when the relevant requirements are met.

10. Billing Processing

Billing creates the customer invoice based on the relevant sales or delivery reference.

Important billing types:

Billing Type| Description
F2| Invoice
G2| Credit Memo
L2| Debit Memo
S1| Cancellation Invoice

Important transactions:

- VF01 – Create Billing
- VF02 – Change Billing
- VF03 – Display Billing
- VF04 – Billing Due List

Account Determination

Revenue account determination transfers relevant billing values to Financial Accounting.

Important factors include:

- Chart of Accounts
- Sales Organization
- Customer Account Assignment Group
- Material Account Assignment Group
- Account Key

Configuration Transaction: VKOA

11. SD–MM and SD–FI Integration

SD–MM Integration

SAP SD integrates with MM during:

- Material availability checking
- Plant determination
- Delivery processing
- Picking
- Post Goods Issue
- Inventory management

SD–FI Integration

SAP SD integrates with FI during billing and accounting posting.

Illustrative accounting entries:

At PGI:

- Debit: Cost of Goods Sold
- Credit: Inventory

At Billing:

- Debit: Customer Receivables
- Credit: Sales Revenue
- Credit: Output Tax, where applicable

At Customer Payment:

- Debit: Bank
- Credit: Customer Receivables

Actual postings depend on account determination, valuation and tax configuration.

12. Important SAP Tables

Table| Description
VBAK| Sales Document Header
VBAP| Sales Document Item
VBEP| Sales Document Schedule Line
VBFA| Sales Document Flow
VBPA| Sales Document Partners
VBKD| Sales Document Business Data
LIKP| Delivery Header
LIPS| Delivery Item
VBRK| Billing Document Header
VBRP| Billing Document Item
KNA1| Customer General Data
KNVV| Customer Sales Area Data
MARA| Material General Data
MVKE| Material Sales Data
PRCD_ELEMENTS| Pricing Elements in S/4HANA
BKPF| Accounting Document Header
ACDOCA| Universal Journal in S/4HANA

Note: In SAP ECC, KONV is commonly used for pricing conditions. In S/4HANA, PRCD_ELEMENTS stores pricing elements.

13. OTC Troubleshooting Scenarios

Scenario 1: Sales Order Cannot Be Created

Possible causes:

- Customer master data issue.
- Material sales data missing.
- Invalid sales area.
- Missing pricing or partner data.
- Incomplete configuration.

Investigation:

1. Check the sales area.
2. Verify customer master data.
3. Check material sales views.
4. Review error messages.
5. Check relevant configuration.
6. Correct the identified issue.
7. Retest sales order creation.

Scenario 2: Incorrect Pricing in Sales Order

Possible causes:

- Condition record missing.
- Incorrect access sequence.
- Pricing procedure determination issue.
- Incorrect validity dates.
- Incorrect condition exclusion or requirement.

Investigation:

1. Open sales order using VA03.
2. Navigate to item conditions.
3. Analyse pricing details.
4. Identify the missing or incorrect condition.
5. Check condition records using VK13.
6. Review pricing configuration.
7. Retest pricing.

Scenario 3: Delivery Cannot Be Created

Possible causes:

- Delivery block.
- Material availability issue.
- Incomplete sales order.
- Incorrect shipping point.
- Delivery schedule not due.

Investigation:

1. Check the sales order in VA03.
2. Review delivery status.
3. Check confirmed schedule lines.
4. Verify shipping point determination.
5. Check delivery block.
6. Correct the root cause.
7. Retry delivery creation.

Scenario 4: Billing Document Cannot Be Created

Possible causes:

- PGI not completed.
- Billing block.
- Copy control issue.
- Incomplete billing data.
- Incorrect billing relevance.

Investigation:

1. Check delivery status.
2. Verify PGI completion.
3. Check billing due list.
4. Review billing blocks.
5. Check copy control.
6. Review error analysis.
7. Retest billing creation.

Scenario 5: Accounting Document Not Generated

Possible causes:

- Revenue account determination missing.
- Incorrect account assignment.
- Tax configuration issue.
- Posting or account determination error.

Investigation:

1. Open billing document in VF03.
2. Check accounting status.
3. Analyse the accounting error.
4. Review VKOA configuration.
5. Coordinate with FI team where required.
6. Correct the identified issue.
7. Retest accounting transfer.

14. OTC Testing Scenarios

Test Case| Expected Result
Create standard sales order| Sales order generated
Check pricing| Correct pricing conditions determined
Check ATP| Confirmed quantity and date determined
Create delivery| Outbound delivery generated
Perform PGI| Goods issue posted
Create invoice| Billing document generated
Transfer to FI| Accounting document generated
Post customer payment| Payment document generated and receivables cleared

15. My SAP SD Consultant Responsibilities

In implementation and support projects, SAP SD functional responsibilities may include:

- Understanding business requirements.
- Analysing OTC business processes.
- Supporting SAP SD configuration.
- Validating master data and transactional data.
- Preparing functional specifications.
- Performing unit and integration testing.
- Analysing production incidents.
- Conducting root-cause analysis.
- Coordinating with ABAP, MM and FI teams.
- Supporting UAT and business users.

The actual responsibilities performed should be explained according to individual project involvement.

16. Conclusion

The Order-to-Cash process is one of the most important business processes in SAP SD. It connects sales order management, inventory, shipping, billing and financial accounting.

A strong understanding of OTC helps SAP SD consultants handle implementation activities, production support, integration issues and business requirements effectively.
