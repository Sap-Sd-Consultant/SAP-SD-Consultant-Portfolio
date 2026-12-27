SAP SD Consultant – Interview Preparation

1. Professional Introduction

I am an SAP SD Consultant with 4.8 years of hands-on experience in SAP Sales and Distribution.

I have worked on one greenfield implementation project and two Application Management Services (AMS) support projects.

My functional experience includes the Order-to-Cash (OTC) cycle, sales order management, pricing, delivery processing, shipping, billing, GST, and integration with FI and MM.

In my projects, I have been involved in requirement understanding, functional configuration activities, issue analysis, testing, documentation, and coordination with technical and cross-functional teams.

Before moving into SAP, I also gained 12 years of experience in sales and marketing, which helped me develop customer communication, business process understanding, and problem-solving skills.

I am looking for an opportunity where I can contribute my SAP SD functional knowledge and continue growing as an SAP S/4HANA consultant.

2. Project Experience

Greenfield Implementation Project

My exposure included:

- Understanding business requirements.
- Studying the existing sales process.
- Supporting business process mapping.
- Participating in SAP SD configuration activities.
- Supporting organizational structure and master data activities.
- Working with sales document types and item categories.
- Understanding pricing procedure determination.
- Supporting delivery and billing configuration.
- Participating in unit testing and integration testing.
- Preparing functional documentation.
- Supporting defect resolution and user acceptance testing.

Important: Explain only the configuration and implementation activities you personally performed. Clearly distinguish your contribution from activities handled by senior consultants.

AMS Support Projects

My support responsibilities included:

- Analysing production incidents and service requests.
- Investigating sales order errors.
- Troubleshooting pricing issues.
- Analysing delivery and billing blocks.
- Checking master data and configuration.
- Identifying root causes.
- Coordinating with ABAP, MM, FI and other teams.
- Performing testing after corrections.
- Updating incident documentation.
- Communicating resolutions to business users.

3. Core SAP SD Interview Questions

Q1. Explain the Order-to-Cash process.

The Order-to-Cash process starts with customer enquiry or quotation and continues through sales order creation, delivery, picking, packing, post goods issue, billing, and accounting integration.

Main transactions:

- VA11 – Create Inquiry
- VA21 – Create Quotation
- VA01 – Create Sales Order
- VL01N – Create Outbound Delivery
- VL02N – Change Outbound Delivery
- VF01 – Create Billing Document
- VF03 – Display Billing Document

Q2. What is pricing procedure determination?

Pricing procedure determination identifies the pricing procedure for a sales document.

It depends on:

- Sales area
- Customer pricing procedure
- Document pricing procedure

The combination is maintained through pricing procedure determination configuration.

Q3. What is an access sequence?

An access sequence determines the search strategy used by the system to find a valid condition record.

It contains one or more condition tables arranged in a specific search order.

Q4. What is the difference between condition type and condition record?

A condition type defines the type of pricing element, such as a price, discount, freight, or tax.

A condition record stores the actual value maintained for that condition type.

Q5. What is shipping point determination?

Shipping point determination identifies the shipping point for an outbound delivery.

It is based on:

- Shipping condition
- Loading group
- Delivering plant

Q6. What is the difference between PGI and billing?

PGI (Post Goods Issue) confirms that goods have been issued from the delivering plant. It updates inventory and creates relevant accounting impacts.

Billing creates the customer invoice and transfers relevant financial information to FI.

Q7. What is account determination in SAP SD?

Account determination identifies the relevant G/L accounts for billing-related financial postings.

In classic SD revenue account determination, VKOA is used to maintain account determination settings.

Q8. What is RICEFW?

RICEFW represents:

- Reports
- Interfaces
- Conversions
- Enhancements
- Forms
- Workflows

These are commonly used categories for identifying custom development requirements in SAP projects.

4. Functional Specification Questions

Q1. What is a Functional Specification?

A Functional Specification (FS) is a document prepared by a functional consultant to explain business requirements and expected system behaviour to the technical development team.

Q2. What does an FS contain?

- Business requirement
- Existing process
- Proposed solution
- Functional logic
- Input and output details
- Validation rules
- Error messages
- Technical considerations
- Test scenarios
- Acceptance criteria

Q3. How do you coordinate with an ABAP developer?

First, I understand the business requirement and analyse whether standard SAP functionality can fulfil it.

If custom development is required, I explain the requirement, expected system behaviour, functional logic, validation rules, and test scenarios to the ABAP developer through an FS.

After development, I participate in functional testing and validate the result against the business requirement.

5. Troubleshooting Methodology

When I receive an SAP SD incident, I follow a systematic approach:

1. Understand the issue from the business user.
2. Collect the sales order, delivery, or billing document number.
3. Reproduce the issue in the system, where appropriate.
4. Check the relevant document status and document flow.
5. Verify customer and material master data.
6. Check relevant configuration.
7. Analyse the error message and determine the root cause.
8. Coordinate with the responsible technical or functional team if required.
9. Test the correction in the appropriate environment.
10. Communicate the resolution and update the incident.

Example: Pricing condition missing

I first check the pricing analysis in the sales order.

Then I verify the condition type, access sequence, condition record validity, key combination, and pricing procedure determination.

After identifying the root cause, I coordinate or perform the authorised correction and retest the sales order.

Example: Delivery creation failure

I check the sales order status, delivery block, schedule line confirmation, shipping point, plant, and delivery relevance.

Based on the error, I identify whether the issue is related to master data, configuration, or document status.

Example: Billing accounting error

I check the billing document and accounting status.

I review the account determination settings, relevant condition account keys, and G/L account assignment.

If the issue relates to FI configuration or account master data, I coordinate with the FI team before retesting.

6. Debugging and Enhancements

Q1. What is debugging?

Debugging is a method used to analyse program execution and identify the root cause of an issue in SAP.

A functional consultant may use debugging to understand where a program is failing and share findings with the ABAP team.

Q2. What is a user exit?

A user exit is a predefined enhancement point that allows additional customer-specific logic to be implemented in standard SAP processing.

Q3. What is the difference between standard functionality and enhancement?

Standard functionality is delivered by SAP. An enhancement adds customer-specific behaviour when standard functionality does not fulfil a business requirement.

Q4. What is your role in custom development?

My role is to understand the business requirement, analyse standard SAP options, prepare or contribute to the FS, explain functional logic to the ABAP developer, review the developed functionality, and perform functional testing.

7. Integration Knowledge

SAP SD and MM

- Material availability
- Plant and storage location
- Stock availability
- Delivery and goods movement
- Third-party and stock transport processes

SAP SD and FI

- Billing and accounting documents
- Revenue account determination
- Customer receivables
- Tax postings
- Reconciliation with FI

8. GST and E-Invoicing

Q1. What are CGST, SGST and IGST?

- CGST: Central Goods and Services Tax.
- SGST: State Goods and Services Tax.
- IGST: Integrated Goods and Services Tax.

The applicable tax depends on the transaction's place-of-supply and other relevant GST rules.

Q2. What is an IRN?

IRN means Invoice Reference Number. It is generated through the Invoice Registration Portal (IRP) for applicable e-invoices.

Q3. What is an e-invoice?

An e-invoice is an invoice whose prescribed data is reported to the authorised IRP, which generates the IRN and signed QR code when the transaction is successfully registered.

9. Questions About Daily Activities

Q1. How do you start your day in an AMS project?

I start by checking emails, incident queues, and pending tickets. I review priority and SLA commitments, identify urgent production issues, and plan my activities.

I then investigate assigned incidents, coordinate with relevant teams, perform testing, update tickets, and communicate progress to business users.

Q2. How do you handle a critical production issue?

I first understand the business impact and priority. I collect the relevant document details, analyse the issue, and involve the required functional or technical teams.

After the correction, I validate the solution and communicate the status to stakeholders.

Q3. How do you handle a requirement you do not know?

I first understand the requirement and check standard SAP functionality and available documentation. If needed, I discuss it with a senior consultant or relevant team member before proposing a solution.

10. Interview Preparation Guidelines

Before attending an interview, prepare genuine examples from your projects:

- One pricing issue you personally investigated.
- One sales order or delivery issue you handled.
- One billing or accounting issue you analysed.
- One greenfield implementation activity you performed.
- One FS you prepared or contributed to.
- One incident where you coordinated with ABAP, MM, or FI.

Important: The examples in this portfolio are interview preparation templates. Replace them with actual project situations and explain your own contribution honestly. Do not claim that you performed configuration, debugging, development, or production corrections unless you actually did so.

11. Career Objective

My objective is to work as an SAP SD Consultant where I can use my 4.8 years of functional experience, implementation exposure, AMS support knowledge, and business understanding to contribute to successful SAP projects.

I am particularly interested in developing my expertise in SAP S/4HANA Sales, end-to-end OTC processes, and customer-focused SAP solutions.
