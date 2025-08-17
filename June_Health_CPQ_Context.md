# CPQ and Billing Context for June Health & Retail Co Demo

## Company: Retail Co
## Customer: June Health
## Account ID: 001KZ00000CFttsYAD

## Current Setup Overview

### 1. ACCOUNTS & OPPORTUNITIES
- **June Health** (Account): 001KZ00000CFttsYAD
- **Opportunities**:
  - "New Test Opp" (006KZ0000031ktKYAQ): $120,000 - Closed Won
  - "June Health 1st year 06/08/2025" (006KZ000002XYxfYAG): $2,400 - Closed Won

### 2. CPQ QUOTES
- **Q-28614** (a0lKZ0000011e74YAA): $120,000 - Approved - linked to "New Test Opp"
- **Q-28613** (a0lKZ000000DBBgYAO): $2,400 - Approved - linked to "June Health 1st year 06/08/2025"

### 3. ORDERS
- **Order 00006264** (801KZ000000sprqYAA): $120,000 - Draft - Effective Date: 2025-06-22
- **Order 00006263** (801KZ000001hiXoYAI): $2,400 - Activated - Effective Date: 2025-06-08

### 4. H&W PRODUCTS SOLD TO JUNE HEALTH
- **H&W Data Analytics Subscription** (01tKZ000000lYZ6YAM):
  - Order 00006264: $120,000 (1 unit) - Annual subscription
  - Order 00006263: $2,400 (1 unit) - Monthly subscription  
- **H&W API Calls** (01tKZ000000lYqaYAE):
  - Order 00006263: $0 (1 unit) - Usage-based product for API consumption

### 5. FINANCE STRUCTURE

#### Legal Entities:
- **RetailCo USA** (a20KZ0000015yakYAA)
- **CORPORATE-US** (a20KZ0000015xzaYAA)
- **CORPORATE-UK** (a20KZ0000015xzbYAA)

#### Finance Periods (for RetailCo USA):
- Feb 2025-USD-RetailCo USA Revenue-RetailCo USA
- Mar 2025-USD-RetailCo USA Revenue-RetailCo USA
- Apr 2025-USD-RetailCo USA Revenue-RetailCo USA
- May 2025-USD-RetailCo USA Revenue-RetailCo USA
- Jun 2025-USD-RetailCo USA Revenue-RetailCo USA

#### GL Accounts (Your Retail Co USA Setup):
- **Asset Accounts**:
  - Retail Co USA Accounts Receivable
- **Revenue Accounts**:
  - Retail Co USA Subscription Revenue (for H&W Data Analytics Subscription)
  - Retail Co USA Usage Revenue (for H&W API Calls)
- **Liability Accounts**:
  - RetailCo USA Deferred Revenue (for subscription deferrals)
  - Retail Co USA Sales Tax Payable (for tax obligations)

#### Additional System GL Accounts:
- Revenue - Services, Revenue - Sales
- Accounts Receivables (system default)
- Billing Credit/Debit Accounts (US/UK)
- Tax Credit Account - US

## CPQ & BILLING LEARNING PATH

### Phase 1: Understanding the Data Flow
1. **Quote to Order to Invoice Flow**
   - How quotes become orders
   - How orders generate invoices
   - How billing schedules work

2. **Revenue Recognition**
   - How revenue gets recognized over time
   - Finance periods and their role
   - Revenue schedules and transactions

3. **GL Impact**
   - How transactions hit GL accounts
   - Debit/Credit entries for different scenarios
   - Integration with external ERP systems

### Phase 2: Configuration Deep Dive
1. **Billing Treatments**: Control how billing transactions are processed
2. **Revenue Recognition Treatments**: Control how revenue is recognized
3. **GL Rules**: Control how transactions map to GL accounts
4. **Finance Books**: Organize financial data by legal entity/currency

### Phase 3: Business Scenarios to Practice
1. **New Subscription Sale** (like June Health's $120k deal)
2. **Subscription Renewal**
3. **Amendment/Upsell**
4. **Cancellation/Refund**
5. **Usage-based Billing** (like the H&W API Calls product)

### Phase 4: Advanced Concepts
1. **Multi-entity billing**
2. **Multi-currency scenarios**
3. **Complex revenue recognition rules**
4. **Integration patterns**

## Next Steps for Learning
1. Activate the Draft order (00006264) and observe what billing/revenue records get created
2. Set up billing schedules for the subscription products
3. Run billing processes and analyze the resulting GL transactions
4. Create test scenarios for amendments, renewals, and cancellations

## Key Objects to Monitor
- blng__Invoice__c (Invoices)
- blng__RevenueTransaction__c (Revenue Recognition)
- blng__BillingSchedule__c (Billing Schedules)
- FinanceTransaction (Standard GL Transactions)
- blng__Payment__c (Payment tracking)

This setup gives you a solid foundation to practice CPQ and Billing scenarios with real data!
