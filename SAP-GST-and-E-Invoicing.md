SAP SD – GST and E-Invoicing in India

1. Introduction

Goods and Services Tax (GST) is an indirect tax applicable to the supply of goods and services in India.

SAP S/4HANA supports GST calculation, tax determination, billing and integration with Financial Accounting.

2. Types of GST

GST Type| Description
CGST| Central Goods and Services Tax
SGST| State Goods and Services Tax
IGST| Integrated Goods and Services Tax
UTGST| Union Territory Goods and Services Tax

3. GST Determination in SAP

GST determination depends on business and tax-related master data and configuration.

Important factors include:

- Customer GST registration details
- Material tax classification
- Customer tax classification
- Departure and destination locations
- Place of supply
- Tax condition records
- Relevant tax procedure and configuration

4. Common SAP SD Tax Conditions

Examples of commonly used condition types include:

- JOCG – Central GST
- JOSG – State GST
- JOIG – Integrated GST

Note: Exact condition types depend on the SAP system configuration and localization.

5. E-Invoicing in India

E-invoicing is the electronic reporting of specified business invoices to the Invoice Registration Portal (IRP).

The IRP validates invoice information and generates:

- Invoice Reference Number (IRN)
- Digitally signed invoice details
- QR code

6. E-Invoicing Process

1. Create a billing document in SAP.
2. Prepare the required invoice information.
3. Send invoice data to the IRP through the configured integration.
4. IRP validates the submitted information.
5. IRP generates the IRN and signed QR code.
6. Receive the response in SAP.
7. Update the relevant invoice information.
8. Share the compliant invoice with the customer.

7. Important SAP Integration Areas

- SAP SD Billing
- Tax Determination
- SAP FI Integration
- Electronic Document Processing
- Government IRP Integration
- External tax or e-invoicing solutions, where applicable

8. Common GST and E-Invoicing Issues

- Incorrect GSTIN.
- Incorrect place of supply.
- Incorrect tax calculation.
- Missing tax condition record.
- Invalid HSN or SAC information.
- IRN generation failure.
- Incorrect invoice data.
- IRP validation errors.
- QR code not updated.

9. Troubleshooting Approach

1. Check customer GSTIN.
2. Verify material tax classification.
3. Check customer tax classification.
4. Verify place of supply.
5. Review tax condition records.
6. Check billing document tax calculation.
7. Review the e-invoice integration response.
8. Identify IRP validation errors.
9. Coordinate with the technical or integration team.
10. Retest the invoice after correction.

10. Conclusion

GST and e-invoicing integration in SAP S/4HANA helps organizations manage tax calculation, compliant invoicing and financial integration.
