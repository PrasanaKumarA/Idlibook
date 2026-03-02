# Idli Book - Complete System Documentation

> **Version**: 1.0

---

## Table of Contents

1. [Module Overview](#1-module-overview)
2. [DocTypes Reference](#2-doctypes-reference)

---

## 1. Module Overview

Idli Book is a minimal yet powerful accounting application built on the Frappe Framework. It provides essential features for managing sales, purchases, inventory, and accounts without the complexity of full-featured ERP systems.

### Core Modules

| Module | Purpose | Key Features |
|--------|---------|--------------|
| **Sales** | Manage customer transactions | Estimates, Sales Orders, Sales Invoices |
| **Purchase** | Handle vendor transactions | Purchase Orders, Purchase Bills |
| **Inventory** | Track stock levels | Item management, stock tracking |
| **Accounting** | Financial management | Chart of Accounts, Journal Entries, GL |
| **Payments** | Payment processing | UPI QR Codes, Payment tracking |
| **Banking** | Bank account & reconciliation | Bank Accounts, Transactions, Reconciliation |
| **Reports** | Business intelligence | 27 Financial & operational reports |

### Architecture Overview

```
idli_book/
├── idli_book/
│   ├── api/                   # REST APIs
│   │   ├── banking.py         # Banking endpoints
│   │   ├── workflow.py        # Estimate workflow (Accept/Reject)
│   │   ├── email_tracker.py   # Email status tracking
│   │   ├── hsn_data.py        # HSN code data
│   │   └── tax_api.py         # Tax calculations
│   ├── idli_book/
│   │   ├── doctype/           # 33 DocTypes
│   │   ├── report/            # 27 Reports
│   │   ├── workspace/         # 15 Workspaces
│   │   ├── dashboard_chart/   # 7 Dashboard Charts
│   │   ├── number_card/       # 11 Number Cards
│   │   ├── page/              # 3 Custom Pages
│   │   └── www/               # Public web pages
│   ├── utils/                 # Utility functions
│   ├── templates/             # Email templates
│   ├── public/                # Static assets
│   └── www/                   # Public pages (invoice_payment)
└── docs/                      # Documentation
```

---

## 2. DocTypes Reference

**Total DocTypes: 33**

### DocType Summary

| Category | Count | DocTypes |
|----------|-------|----------|
| Core Masters | 3 | IB Currency, IB UOM, IB Country |
| Master Data | 9 | IB Organization, IB Customer, IB Vendor, IB Item, IB Tax, IB State, IB HSN Code, IB SAC Code, IB Payment Settings |
| Transactions | 9 | IB Estimate, IB Sales Order, IB Sales Invoice, IB Purchase Order, IB Purchase Bill, IB Credit Note, IB Debit Note, IB Payment, IB Journal Entry |
| Accounting | 2 | IB Chart of Accounts, IB GL Entry |
| Banking | 4 | IB Bank Account, IB Bank Transaction, IB Bank Reconciliation, IB Bank Statement |
| Child Tables | 6 | IB Invoice Item, IB Purchase Item, IB Payment Reference, IB Journal Entry Account, IB Bank Transaction Item, IB Bank Reconciliation Entry |

---

### 2.1 Core Master DocTypes

#### IB Currency
**Purpose**: Independent currency master (no external dependencies).

| Field Name | Type | Purpose |
|------------|------|---------|
| `currency_code` | Data | ISO 4217 code (e.g., INR, USD) - Naming field |
| `currency_name` | Data | Full currency name |
| `symbol` | Data | Currency symbol |
| `fraction` | Data | Smallest unit name |
| `number_format` | Data | Display format pattern |
| `smallest_currency_fraction_value` | Float | Minimum decimal value |
| `is_active` | Check | Enable/disable |

**Pre-loaded Data**: 50+ global currencies including INR, USD, EUR, GBP, JPY, CNY, AED, and more.

---

#### IB UOM
**Purpose**: Unit of Measurement master (independent).

| Field Name | Type | Purpose |
|------------|------|---------|
| `uom_name` | Data | UOM name - Naming field |
| `uom_abbreviation` | Data | Short form (e.g., Kg, Ltr) |
| `uom_type` | Select | Quantity/Weight/Length/Volume/Area/Time/Other |
| `is_active` | Check | Enable/disable |

**Pre-loaded Data**: 17 common UOMs (Nos, Kg, Ltr, Box, Meter, etc.)

---

#### IB Country
**Purpose**: Country master (independent).

| Field Name | Type | Purpose |
|------------|------|---------|
| `country_name` | Data | Country name - Naming field |
| `country_code` | Data | ISO 3166-1 alpha-2 code |
| `is_active` | Check | Enable/disable |

**Pre-loaded Data**: 60 major countries worldwide.

---

### 2.2 Master Data DocTypes

#### IB Organization
**Purpose**: Single DocType storing organization-level settings and defaults.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `organization_name` | Data | Company name | - |
| `gstin` | Data | GST Number | - |
| `address_line1` | Data | Address | - |
| `address_line2` | Data | Address continuation | - |
| `city` | Data | City | - |
| `state` | Link | State | IB State |
| `country` | Link | Country | IB Country |
| `pincode` | Data | PIN Code | - |
| `email` | Data | Organization email | - |
| `phone` | Data | Contact number | - |
| `base_currency` | Link | Default currency | IB Currency |
| `financial_year_start` | Date | FY start date | - |
| `financial_year_end` | Date | FY end date | - |
| `default_receivable_account` | Link | AR default | IB Chart of Accounts |
| `default_payable_account` | Link | AP default | IB Chart of Accounts |
| `default_income_account` | Link | Income default | IB Chart of Accounts |
| `default_expense_account` | Link | Expense default | IB Chart of Accounts |
| `default_bank_account` | Link | Bank default | IB Chart of Accounts |

**Key Features**:
- Single record for entire organization
- Provides defaults for all financial transactions
- Links to master Chart of Accounts

---

#### IB Customer
**Purpose**: Store customer master data and defaults.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `customer_name` | Data | Customer display name | - |
| `email` | Data | Contact email | - |
| `phone` | Data | Phone number | - |
| `gstin` | Data | Customer GST number | - |
| `billing_address` | Text | Billing address | - |
| `shipping_address` | Text | Shipping address (if different) | - |
| `city` | Data | City | - |
| `state` | Link | State | IB State |
| `pincode` | Data | PIN Code | - |
| `default_receivable_account` | Link | Customer AR account | IB Chart of Accounts |
| `credit_limit` | Currency | Maximum credit allowed | - |
| `payment_terms` | Data | Payment terms | - |

**Auto-Creation Feature**:
- When saved, automatically creates a dedicated receivable account: `[Customer Name] - Receivable`
- Links this account to the customer record

---

#### IB Vendor
**Purpose**: Store vendor/supplier master data.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `vendor_name` | Data | Vendor display name | - |
| `email` | Data | Contact email | - |
| `phone` | Data | Phone number | - |
| `gstin` | Data | Vendor GST number | - |
| `address` | Text | Vendor address | - |
| `city` | Data | City | - |
| `state` | Link | State | IB State |
| `pincode` | Data | PIN Code | - |
| `default_payable_account` | Link | Vendor AP account | IB Chart of Accounts |
| `payment_terms` | Data | Payment terms | - |

**Auto-Creation Feature**:
- Creates dedicated payable account: `[Vendor Name] - Payable`
- Auto-links to vendor record

---

#### IB Item
**Purpose**: Product/Service master with inventory tracking.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `item_name` | Data | Product/service name | - |
| `item_code` | Data | Unique identifier | - |
| `description` | Text | Item description | - |
| `item_type` | Select | Product/Service | - |
| `track_inventory` | Check | Enable stock tracking | - |
| `current_stock` | Float | Available quantity | - |
| `reorder_level` | Float | Low stock alert level | - |
| `unit_of_measurement` | Link | UOM | IB UOM |
| `standard_rate` | Currency | Selling price | - |
| `purchase_rate` | Currency | Buy price | - |
| `hsn_code` | Link | HSN/SAC code | IB HSN Code |
| `tax_rate` | Float | Applicable GST % | - |
| `is_active` | Check | Active status | - |

**Inventory Tracking**:
- Stock updated on Sales Invoice/Purchase Bill submission
- Debit Note/Credit Note reverse stock movements

---

---

#### IB Payment Settings
**Purpose**: Payment gateway and UPI configuration (Single DocType).

| Field Name | Type | Purpose |
|------------|------|---------|
| `enable_payment_gateway` | Check | Enable Razorpay |
| `razorpay_key_id` | Data | API Key |
| `razorpay_key_secret` | Password | API Secret |
| `enable_upi_qr` | Check | Enable UPI QR |
| `upi_id` | Data | UPI VPA |
| `payee_name` | Data | UPI payee name |

---

#### IB Tax
**Purpose**: Tax rate master (CGST, SGST, IGST).

| Field Name | Type | Purpose |
|------------|------|---------|
| `tax_name` | Data | Tax name |
| `tax_rate` | Float | Tax percentage |
| `account` | Link | Tax GL account |

---

#### IB State
**Purpose**: State master for GST (CGST+SGST vs IGST logic).

| Field Name | Type | Purpose |
|------------|------|---------|
| `state_name` | Data | State name |
| `state_code` | Data | GST state code |

---

#### IB HSN Code / IB SAC Code
**Purpose**: HSN/SAC code masters for GST compliance.

| Field Name | Type | Purpose |
|------------|------|---------|
| `code` | Data | HSN/SAC code |
| `description` | Text | Code description |
| `tax_rate` | Float | Default tax rate |

---

### 2.3 Transaction DocTypes

#### IB Estimate
**Purpose**: Quotation/Proforma invoice for customers with email workflow.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `customer` | Link | Customer | IB Customer |
| `estimate_date` | Date | Quote date | - |
| `valid_till` | Date | Validity period | - |
| `status` | Select | Draft/Submitted/Accepted/Halted/Cancelled/Ordered | - |
| `customer_opinion` | Select | Pending/Accepted/Declined | - |
| `items` | Table | Line items | IB Invoice Item |
| `subtotal` | Currency | Pre-tax total | - |
| `tax_total` | Currency | Total tax | - |
| `grand_total` | Currency | Final amount | - |
| `notes` | Text | Terms & conditions | - |
| `email_delivery_status` | Data | Email sent status | - |

**Status Flow**: Draft → Submitted → Accepted/Halted → Ordered/Cancelled

**Email Workflow Features**:
- Auto-sends approval email on submit
- Customer can Accept or Reject via secure email links
- Accepted estimates auto-create Sales Orders
- Token-based security for email links

---

#### IB Sales Order
**Purpose**: Confirmed customer order.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `customer` | Link | Customer | IB Customer |
| `order_date` | Date | SO date | - |
| `delivery_date` | Date | Expected delivery | - |
| `status` | Select | Draft/Confirmed/Billed | - |
| `items` | Table | Line items | IB Invoice Item |
| `subtotal` | Currency | Pre-tax total | - |
| `tax_total` | Currency | Total tax | - |
| `grand_total` | Currency | Final amount | - |
| `estimate_ref` | Link | Source estimate (optional) | IB Estimate |

**Status Flow**: Draft → Confirmed → Billed (via Sales Invoice)

---

#### IB Sales Invoice
**Purpose**: Final bill to customer with accounting integration.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `customer` | Link | Customer | IB Customer |
| `invoice_date` | Date | Invoice date | - |
| `due_date` | Date | Payment due date | - |
| `status` | Select | Draft/Submitted/Paid/Partial | - |
| `items` | Table | Line items | IB Invoice Item |
| `subtotal` | Currency | Pre-tax total | - |
| `tax_total` | Currency | Total tax | - |
| `grand_total` | Currency | Final amount | - |
| `paid_amount` | Currency | Amount received | - |
| `outstanding_amount` | Currency | Balance due | - |
| `sales_order` | Link | Source SO (optional) | IB Sales Order |
| `email_delivery_status` | Data | Email sent status | - |

**Key Features**:
- Creates GL entries on submission (DR: AR, CR: Income + Tax)
- Updates stock for tracked items
- Sends email with UPI payment link
- Auto-updates status based on payments

---

#### IB Purchase Order
**Purpose**: Order placed with vendor.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `vendor` | Link | Vendor | IB Vendor |
| `order_date` | Date | PO date | - |
| `delivery_date` | Date | Expected delivery | - |
| `status` | Select | Draft/Confirmed/Billed | - |
| `items` | Table | Line items | IB Purchase Item |
| `subtotal` | Currency | Pre-tax total | - |
| `tax_total` | Currency | Total tax | - |
| `grand_total` | Currency | Final amount | - |

---

#### IB Purchase Bill
**Purpose**: Vendor invoice with accounting integration.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `vendor` | Link | Vendor | IB Vendor |
| `bill_date` | Date | Bill date | - |
| `due_date` | Date | Payment due date | - |
| `status` | Select | Status | - |
| `items` | Table | Line items | IB Purchase Item |
| `subtotal` | Currency | Pre-tax total | - |
| `tax_total` | Currency | Total tax | - |
| `grand_total` | Currency | Final amount | - |
| `paid_amount` | Currency | Amount paid | - |
| `outstanding_amount` | Currency | Balance | - |
| `purchase_order` | Link | Source PO (optional) | IB Purchase Order |

**Key Features**:
- Creates GL entries: DR: Expense + Tax, CR: AP
- Updates stock for tracked items

---

#### IB Credit Note
**Purpose**: Sales return/reversal document.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `customer` | Link | Customer | IB Customer |
| `sales_invoice` | Link | Original invoice | IB Sales Invoice |
| `credit_note_date` | Date | CN date | - |
| `items` | Table | Return items | IB Invoice Item |
| `total_amount` | Currency | Credit amount | - |
| `reason` | Text | Return reason | - |

**Effects**:
- Reverses Sales Invoice GL entries
- Reduces receivable
- Reverses stock (if tracked)

---

#### IB Debit Note
**Purpose**: Purchase return/reversal document.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `vendor` | Link | Vendor | IB Vendor |
| `purchase_bill` | Link | Original bill | IB Purchase Bill |
| `debit_note_date` | Date | DN date | - |
| `items` | Table | Return items | IB Purchase Item |
| `total_amount` | Currency | Debit amount | - |
| `reason` | Text | Return reason | - |

**Effects**:
- Reverses Purchase Bill GL entries
- Reduces payable
- Reverses stock (if tracked)

---

### 2.4 Accounting DocTypes

#### IB Chart of Accounts
**Purpose**: Ledger account master.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `account_name` | Data | Account name (also ID) | - |
| `account_number` | Data | Account code | - |
| `account_type` | Select | Asset/Liability/Income/Expense/etc. | - |
| `root_type` | Select | Balance Sheet / P&L | - |
| `is_group` | Check | Group/Ledger | - |
| `parent_account` | Link | Parent group | IB Chart of Accounts |

**Account Types**:
- Asset, Liability, Equity, Income, Expense
- Bank, Cash, Receivable, Payable
- Tax

**Auto-Creation**:
- Customer receivable accounts
- Vendor payable accounts

---

#### IB GL Entry
**Purpose**: General ledger transaction record.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `posting_date` | Date | Transaction date | - |
| `account` | Link | Account affected | IB Chart of Accounts |
| `debit` | Currency | Debit amount | - |
| `credit` | Currency | Credit amount | - |
| `voucher_type` | Link | Source DocType | - |
| `voucher_no` | Dynamic Link | Source document | - |
| `remarks` | Text | Description | - |
| `is_cancelled` | Check | Reversal flag | - |

**Created By**:
- Sales Invoice
- Purchase Bill
- Payment Entry
- Journal Entry
- Debit/Credit Notes

---

#### IB Payment
**Purpose**: Customer/Vendor payment record.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `payment_type` | Select | Receive/Pay | - |
| `party_type` | Select | Customer/Vendor | - |
| `party` | Dynamic Link | Customer/Vendor | IB Customer/Vendor |
| `payment_date` | Date | Payment date | - |
| `amount` | Currency | Payment amount | - |
| `mode_of_payment` | Select | Cash/Bank/UPI | - |
| `reference_no` | Data | Cheque/UTR number | - |
| `paid_from_account` | Link | Source account (for Pay) | IB Chart of Accounts |
| `paid_to_account` | Link | Destination account (for Receive) | IB Chart of Accounts |
| `references` | Table | Invoice allocations | IB Payment Reference |

**Key Features**:
- Creates GL entries: DR/CR based on payment type
- Updates invoice `paid_amount` and `outstanding_amount`
- Updates invoice status (Paid/Partially Paid)

---

#### IB Journal Entry
**Purpose**: Manual accounting adjustments.

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `posting_date` | Date | JE date | - |
| `voucher_type` | Select | Journal Entry type | - |
| `accounts` | Table | Account entries | IB Journal Entry Account |
| `total_debit` | Currency | Sum of debits | - |
| `total_credit` | Currency | Sum of credits | - |
| `remarks` | Text | Description | - |

**Child Table (IB Journal Entry Account)**:
- `account`: Link to IB Chart of Accounts
- `debit`: Debit amount
- `credit`: Credit amount

---

### 2.5 Child Table DocTypes

#### IB Invoice Item
**Child of**: Estimate, Sales Order, Sales Invoice, Credit Note

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `item` | Link | Product/Service | IB Item |
| `description` | Text | Item description | - |
| `quantity` | Float | Qty | - |
| `rate` | Currency | Unit price | - |
| `amount` | Currency | Line total (qty × rate) | - |
| `tax_rate` | Float | GST % | - |
| `tax_amount` | Currency | Tax value | - |

---

#### IB Purchase Item
**Child of**: Purchase Order, Purchase Bill, Debit Note

Similar to IB Invoice Item, tailored for purchase documents.

---

#### IB Payment Reference
**Child of**: IB Payment

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `reference_doctype` | Link | Invoice type | DocType |
| `reference_name` | Dynamic Link | Invoice ID | Sales Invoice/Purchase Bill |
| `allocated_amount` | Currency | Payment allocation | - |
| `outstanding_amount` | Currency | Invoice balance | - |

---

#### IB Journal Entry Account
**Child of**: IB Journal Entry

| Field Name | Type | Purpose | Links To |
|------------|------|---------|----------|
| `account` | Link | Account | IB Chart of Accounts |
| `debit` | Currency | Debit amount | - |
| `credit` | Currency | Credit amount | - |

---
