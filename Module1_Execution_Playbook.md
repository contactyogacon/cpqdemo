# Module 1 Execution Playbook: Order Activation Deep Dive
## Step-by-Step Implementation Guide

### Execution Overview
This playbook provides the exact steps to execute the order activation scenario, including all SOQL queries, configuration checks, and verification steps needed to demonstrate complete CPQ and Billing mastery.

---

## Phase 1: Pre-Execution Configuration Verification

### Step 1.1: Verify Legal Entity and Finance Book Setup
```sql
-- Query: Confirm Legal Entity Configuration
SELECT Id, Name, blng__Active__c, blng__Company__c, blng__Company__r.Name
FROM blng__LegalEntity__c 
WHERE Name = 'RetailCo USA'

-- Expected Result: Active legal entity with proper company linkage
```

### Step 1.2: Verify Custom GL Account Structure  
```sql
-- Query: Confirm Custom GL Accounts Exist
SELECT Id, Name, blng__GLAccountNumber__c, blng__Type__c, blng__Active__c
FROM blng__GLAccount__c 
WHERE Name LIKE '%Retail Co USA%'
ORDER BY blng__GLAccountNumber__c

-- Expected Results:
-- ✓ Retail Co USA Accounts Receivable
-- ✓ Retail Co USA Subscription Revenue  
-- ✓ Retail Co USA Usage Revenue
-- ✓ RetailCo USA Deferred Revenue
-- ✓ Retail Co USA Sales Tax Payable
```

### Step 1.3: Verify Billing Treatment Configuration
```sql
-- Query: Confirm Custom Billing Treatments
SELECT Id, Name, blng__Active__c, blng__BillingGLRule__r.Name
FROM blng__BillingTreatment__c 
WHERE Name LIKE '%RetailCo USA%' AND blng__Active__c = true

-- Expected Results:
-- ✓ RetailCo USA Subscription Billing Treatment → RetailCo USA Subscription Rev Rule
-- ✓ RetailCo USA Usage Billing Treatment → RetailCo USA Usage Rev Rule
```

### Step 1.4: Verify Product Configuration
```sql
-- Query: Confirm H&W Products and Their Billing Setup
SELECT Id, Name, blng__BillingTreatment__c, blng__BillingTreatment__r.Name,
       blng__RevenueRecognitionTreatment__c, blng__RevenueRecognitionTreatment__r.Name
FROM Product2 
WHERE Name LIKE 'H&W%'

-- Expected Results:
-- ✓ H&W Data Analytics Subscription linked to subscription billing treatment
-- ✓ H&W API Calls linked to usage billing treatment
```

---

## Phase 2: Pre-Activation Baseline Documentation

### Step 2.1: Document Current Order Status
```sql
-- Query: Current Order Information
SELECT Id, OrderNumber, Status, TotalAmount, EffectiveDate, 
       Account.Name, Account.Id
FROM Order 
WHERE Account.Name = 'June Health'
ORDER BY CreatedDate DESC

-- Expected Results:
-- ✓ Order 00006264: $120,000 - DRAFT (target)
-- ✓ Order 00006263: $2,400 - ACTIVATED (comparison)
```

### Step 2.2: Document Current Order Items
```sql
-- Query: Order Line Items Detail
SELECT Id, OrderId, Order.OrderNumber, Product2.Name, 
       Quantity, UnitPrice, TotalPrice,
       blng__BillingTreatment__c, blng__BillingTreatment__r.Name
FROM OrderItem 
WHERE Order.Account.Name = 'June Health'
ORDER BY Order.CreatedDate DESC, CreatedDate

-- Expected Results: Clear view of products and their billing configurations
```

### Step 2.3: Establish Financial Baseline (Pre-Activation)
```sql
-- Query 1: Count Existing Invoices
SELECT COUNT() 
FROM blng__Invoice__c 
WHERE blng__Account__r.Name = 'June Health'
-- Expected: 0

-- Query 2: Count Existing Revenue Transactions  
SELECT COUNT()
FROM blng__RevenueTransaction__c 
WHERE blng__Account__r.Name = 'June Health'
-- Expected: 0

-- Query 3: Count Existing Billing Schedules
SELECT COUNT()
FROM blng__BillingSchedule__c 
WHERE blng__Order__r.Account.Name = 'June Health'
-- Expected: 0 for new order

-- Query 4: Count Finance Transactions
SELECT COUNT()
FROM FinanceTransaction 
WHERE ReferenceEntityId IN (SELECT Id FROM Order WHERE Account.Name = 'June Health')
-- Expected: 0 for draft order
```

---

## Phase 3: Order Activation Execution

### Step 3.1: The Critical Activation Moment
```apex
// Method 1: Using SFDX CLI
sfdx data:update:record --sobject Order --record-id 801KZ000000sprqYAA --values "Status='Activated'"

// Method 2: Using Salesforce UI
// Navigate to Order → Edit → Change Status to "Activated" → Save

// Method 3: Using Apex (for automation)
Order orderToActivate = [SELECT Id FROM Order WHERE Id = '801KZ000000sprqYAA'];
orderToActivate.Status = 'Activated';
update orderToActivate;
```

### Step 3.2: Immediate Verification of Order Change
```sql
-- Query: Confirm Order Status Change
SELECT Id, OrderNumber, Status, ActivatedDate, ActivatedById
FROM Order 
WHERE Id = '801KZ000000sprqYAA'

-- Expected Result: Status = 'Activated', ActivatedDate populated
```

---

## Phase 4: Post-Activation Impact Analysis

### Step 4.1: Billing Schedule Creation Verification
```sql
-- Query: New Billing Schedules Created
SELECT Id, Name, blng__Order__r.OrderNumber, blng__Product__r.Name,
       blng__BillingTreatment__r.Name, blng__Active__c,
       blng__BillingDayOfMonth__c, blng__NextBillingDate__c
FROM blng__BillingSchedule__c 
WHERE blng__Order__r.Account.Name = 'June Health'
  AND blng__Order__r.OrderNumber = '00006264'

-- Expected: New billing schedule for H&W Data Analytics Subscription
```

### Step 4.2: Revenue Schedule Creation Verification  
```sql
-- Query: Revenue Schedules Generated
SELECT Id, Name, blng__OrderProduct__r.Product2.Name,
       blng__RevenueRecognitionTreatment__r.Name,
       blng__StartDate__c, blng__EndDate__c, blng__TotalAmount__c
FROM blng__RevenueSchedule__c
WHERE blng__OrderProduct__r.Order.Account.Name = 'June Health'
  AND blng__OrderProduct__r.Order.OrderNumber = '00006264'

-- Expected: Revenue schedule with monthly recognition pattern
```

### Step 4.3: Invoice Generation Check
```sql
-- Query: Check for Auto-Generated Invoices
SELECT Id, Name, blng__InvoiceStatus__c, blng__TotalAmount__c,
       blng__InvoiceDate__c, blng__Order__r.OrderNumber
FROM blng__Invoice__c 
WHERE blng__Account__r.Name = 'June Health'
  AND blng__Order__r.OrderNumber = '00006264'

-- Note: May be 0 if billing schedule is set for future dates
```

### Step 4.4: Revenue Transaction Analysis
```sql
-- Query: Revenue Recognition Transactions
SELECT Id, Name, blng__RevenueTransactionAmount__c,
       blng__RevenueRecognitionDate__c, blng__Type__c,
       blng__FinanceBook__r.Name, blng__LegalEntity__r.Name
FROM blng__RevenueTransaction__c 
WHERE blng__Account__r.Name = 'June Health'
  AND CreatedDate = TODAY

-- Expected: Initial revenue recognition entries if immediate recognition is configured
```

### Step 4.5: Finance Transaction (GL Impact) Verification
```sql
-- Query: Finance Transactions Created
SELECT Id, EventType, SourceEntity, ReferenceEntityType,
       FinanceBalanceSnapshot.FinanceBalance,
       CreatedDate
FROM FinanceTransaction 
WHERE ReferenceEntityId = '801KZ000000sprqYAA'
ORDER BY CreatedDate DESC

-- Expected: GL transactions reflecting the financial impact
```

---

## Phase 5: Business Impact Analysis and Learning Points

### Step 5.1: Compare Before vs. After State
```markdown
| Metric | Before Activation | After Activation | Delta |
|--------|------------------|------------------|-------|
| Order Status | Draft | Activated | ✓ Changed |
| Billing Schedules | 0 | 1+ | ✓ Created |
| Revenue Schedules | 0 | 1+ | ✓ Created |
| Invoices | 0 | 0 or 1+ | Depends on config |
| Revenue Transactions | 0 | 0 or 1+ | Depends on timing |
| Finance Transactions | 0 | 1+ | ✓ Created |
```

### Step 5.2: Configuration-to-Outcome Mapping
```markdown
**Configuration Impact Chain:**
1. Product → H&W Data Analytics Subscription
2. Billing Treatment → RetailCo USA Subscription Billing Treatment  
3. GL Rule → RetailCo USA Subscription Rev Rule
4. GL Accounts → Retail Co USA Subscription Revenue, Deferred Revenue
5. Result → All transactions flow to correct Retail Co USA accounts
```

### Step 5.3: Key Learning Outcomes
1. **Automation Trigger**: Order activation is the key trigger for downstream billing automation
2. **Configuration Hierarchy**: Product → Billing Treatment → GL Rule → GL Account
3. **Timing Control**: Billing and revenue recognition timing controlled by schedule configuration
4. **Legal Entity Separation**: Transactions properly segregated by legal entity
5. **Audit Trail**: Complete record of who, what, when for compliance

---

## Phase 6: Troubleshooting Common Issues

### Issue 1: No Billing Schedule Created
**Root Cause**: Product missing billing treatment assignment
**Resolution**: Verify Product2.blng__BillingTreatment__c is populated

### Issue 2: Wrong GL Accounts Used  
**Root Cause**: Billing treatment using generic GL rule instead of custom
**Resolution**: Update Billing Treatment to use RetailCo USA GL rules

### Issue 3: No Revenue Recognition
**Root Cause**: Missing revenue recognition treatment on product
**Resolution**: Assign appropriate revenue recognition treatment

### Issue 4: Incorrect Finance Book
**Root Cause**: Legal entity not properly configured with finance book
**Resolution**: Verify Legal Entity setup and finance book assignment

---

## Assessment Questions for Students

1. **Configuration Question**: What would happen if we changed the billing treatment on the H&W Data Analytics Subscription product?

2. **Business Impact Question**: How would the GL entries differ if this were a one-time product vs. a subscription?

3. **Troubleshooting Question**: If no billing schedule was created after activation, what are the top 3 configuration items to check?

4. **Process Question**: At what point in the process would you expect to see revenue recognition transactions, and what drives the timing?

5. **Enterprise Question**: How would you modify this setup to support both USD and EUR pricing for the same product?

---

*This playbook ensures students can replicate the exact scenario and understand every aspect of the CPQ and Billing automation.*
