# Magento 2 Extension Customer ID

This Magento 2 Extension adds customer numbers to Magento customer accounts. It is meant for shops where the customer number matters outside the storefront too: in ERP systems, accounting, support, sales teams, exports, and day-to-day B2B communication.

Magento already has internal customer entity IDs, but those are technical IDs. They are not always suitable as customer-facing account numbers. This extension gives merchants a separate customer ID field that can follow their own numbering rules.

## What it is used for

- Assign customer numbers automatically when new accounts are created
- Keep existing customer numbers after a migration from ERP, CRM, or an older shop system
- Let customers log in with their customer number instead of their email address
- Show customer numbers in customer records, orders, emails, and integrations
- Use predictable number formats such as prefixes, padded numbers, or defined ranges

## Typical Magento 2 use cases

- B2B shops where customers already know their account number from invoices or sales documents
- Magento migrations where old customer numbers must not change
- ERP-connected stores that need the same customer reference in Magento and back-office systems
- Support teams that identify customers by number instead of email address
- Multi-website setups where different shops need different number ranges

## Feature overview

The extension supports automatic customer ID assignment, custom formats, number ranges, duplicate checks, and optional login with customer ID.

For example, a merchant can use plain numbers like `100245`, formatted IDs like `CUST-001245`, or a range reserved for one website or customer segment.

## Screenshots

### Customer ID settings

![Magento 2 Customer ID settings](screenshots/customer-id-general-settings.png)

Configure the customer number format, automatic assignment, number ranges, login behavior, and frontend visibility from the Magento admin panel.

### Customer grid with customer numbers

![Magento 2 admin customer grid with customer ID column](screenshots/customer-listing-customer-id-grid.png)

Customer numbers are visible in the admin customer grid, so support and sales teams can identify accounts without opening each customer record.

### Customer account edit form

![Magento 2 customer edit form with customer ID field](screenshots/customer-edit-account-information.png)

Admins can review or adjust the customer number directly on the customer account. This is useful after migrations or when a number has to match an external ERP record.

### Login with customer ID

![Magento 2 storefront login with customer ID](screenshots/login-with-customer-id.png)

Customers can sign in with their customer number instead of their email address when this option is enabled.

### Customer dashboard display

![Magento 2 customer account dashboard showing customer ID](screenshots/account-dashboard-customer-id.png)

The customer number can be shown in the account area, which helps customers find the right reference when they contact support or compare shop data with invoices.

## Installation

This is a commercial Magento 2 Extension. The source code is not published in this repository.

Customers receive Composer access through SoftwareSilo after purchase. Installation and update instructions are available in the customer account and in the documentation.

## Documentation

- Product page: https://softwaresilo.io/en/magento2-extension-customerid
- Documentation: https://kb.softwaresilo.io/customer-id
- Support: https://softwaresilo.io/en/contact

## License

Commercial license. This repository is an information page only and does not grant usage rights for the extension.
