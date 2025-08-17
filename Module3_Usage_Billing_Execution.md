# Module 3: Usage Billing Execution Playbook

## Business Context
**Company**: Retail Co (using June Health as customer)  
**Product**: H&W API Calls (Usage-based service)  
**Billing Model**: $0.10 per API call, billed monthly  
**Customer**: June Health (Account: 001KZ00000CFttsYAD)

## Objectives
After completing this module, you will:
1. Configure usage-based products and pricing
2. Set up automated usage summary generation
3. Execute monthly usage billing cycles
4. Understand usage data flow and validation
5. Troubleshoot usage billing issues

---

## Phase 1: Usage Product Configuration Analysis

### 1.1 Current Usage Product Setup Verification

First, let's examine the existing H&W API Calls product configuration:

```sql
-- SOQL: Verify usage product configuration
SELECT Id, Name, ProductCode, 
       SBQQ__BillingType__c, SBQQ__SubscriptionType__c,
       SBQQ__ChargeType__c, SBQQ__BillingFrequency__c
FROM Product2 
WHERE Name LIKE '%API%' OR ProductCode LIKE '%API%'
```

**Expected Results Analysis:**
- Product Name: H&W API Calls
- Billing Type: Usage
- Subscription Type: Renewable
- Charge Type: Usage
- Billing Frequency: Monthly

### 1.2 Price Book Entry Verification

```sql
-- SOQL: Check price book entries for usage products
SELECT Id, Product2Id, Product2.Name, UnitPrice, 
       UseStandardPrice, IsActive, Pricebook2Id
FROM PricebookEntry 
WHERE Product2.Name LIKE '%API%'
```

**Configuration Insights:**
- Unit Price: $0.10 per API call
- This represents the per-unit charge for usage-based billing
- Price book must be active for usage billing to function

### 1.3 Usage Billing Treatment Configuration

```sql
-- SOQL: Verify billing treatment for usage products
SELECT Id, Name, BillingTreatment__c, Product__c, Product__r.Name,
       Finance_Book__c, GL_Rule__c
FROM blng__BillingTreatment__c 
WHERE Product__r.Name LIKE '%API%'
```

**Key Configuration Elements:**
- Billing Treatment links usage product to GL accounts
- Finance Book determines revenue allocation
- GL Rule defines journal entry structure

---

## Phase 2: Usage Data Flow and Collection

### 2.1 Understanding Usage Summary Object

The Usage Summary object (`blng__UsageSummary__c`) is the central component for usage billing:

```sql
-- SOQL: Examine usage summary structure
SELECT Id, Name, Account__c, SubscriptionCharge__c, Product__c,
       Quantity__c, StartDate__c, EndDate__c, 
       MatchingAttribute__c, Status__c, TotalAmount__c
FROM blng__UsageSummary__c 
WHERE Account__c = '001KZ00000CFttsYAD'
ORDER BY CreatedDate DESC
LIMIT 5
```

**Usage Summary Fields Explained:**
- **Quantity__c**: Number of API calls consumed
- **StartDate__c/EndDate__c**: Billing period
- **MatchingAttribute__c**: Links to subscription charge
- **Status__c**: Processing status (Draft, Processed, etc.)
- **TotalAmount__c**: Calculated billing amount

### 2.2 Subscription Charge Linkage

```sql
-- SOQL: Verify subscription charge for usage product
SELECT Id, Name, Product__c, ProductName__c, 
       Account__c, Subscription__c, PricingMethod__c,
       BillingType__c, ChargeType__c
FROM SBQQ__SubscriptionCharge__c 
WHERE Account__c = '001KZ00000CFttsYAD'
AND ProductName__c LIKE '%API%'
```

**Subscription Charge Role:**
- Links usage product to customer subscription
- Provides pricing method and billing rules
- Acts as template for usage summary generation

---

## Phase 3: Monthly Usage Billing Execution

### 3.1 Scenario: June 2025 Usage Processing

**Business Scenario:**
- Billing Period: June 1-30, 2025
- API Calls Consumed: 15,000 calls
- Rate: $0.10 per call
- Expected Invoice Amount: $1,500

### 3.2 Usage Summary Creation Process

#### Step 1: Manual Usage Summary Creation (Demo)

Navigate to: **App Launcher → Billing → Usage Summaries → New**

**Configuration Values:**
- Account: June Health
- Product: H&W API Calls
- Subscription Charge: [Link to API Calls subscription charge]
- Start Date: 2025-06-01
- End Date: 2025-06-30
- Quantity: 15000
- Matching Attribute: [Same as subscription charge]

#### Step 2: Usage Summary Validation

```sql
-- SOQL: Verify created usage summary
SELECT Id, Name, Account__r.Name, Product__r.Name,
       Quantity__c, StartDate__c, EndDate__c, 
       UnitPrice__c, TotalAmount__c, Status__c
FROM blng__UsageSummary__c 
WHERE Account__c = '001KZ00000CFttsYAD'
AND StartDate__c = 2025-06-01
AND EndDate__c = 2025-06-30
```

**Expected Results:**
- Quantity: 15,000
- Unit Price: $0.10
- Total Amount: $1,500
- Status: Draft (ready for processing)

### 3.3 Usage Invoice Generation

#### Step 3: Process Usage Summary to Invoice

**Process Flow:**
1. Usage Summary status changes from Draft → Processed
2. Invoice line item created automatically
3. GL transaction generated
4. Revenue recognition triggered (if applicable)

#### Step 4: Verify Invoice Creation

```sql
-- SOQL: Check generated usage invoice
SELECT Id, Name, Account__c, Account__r.Name,
       InvoiceDate__c, DueDate__c, TotalAmount__c,
       Status__c, InvoiceRunBatch__c
FROM blng__Invoice__c 
WHERE Account__c = '001KZ00000CFttsYAD'
AND InvoiceDate__c >= 2025-07-01
ORDER BY CreatedDate DESC
```

#### Step 5: Validate Invoice Line Items

```sql
-- SOQL: Examine usage invoice line items
SELECT Id, Invoice__c, Product__c, Product__r.Name,
       Quantity__c, UnitPrice__c, TotalPrice__c,
       ChargeType__c, UsageSummary__c
FROM blng__InvoiceLine__c 
WHERE Invoice__r.Account__c = '001KZ00000CFttsYAD'
AND Product__r.Name LIKE '%API%'
ORDER BY CreatedDate DESC
```

---

## Phase 4: GL Impact and Revenue Recognition

### 4.1 Usage Billing GL Transaction Analysis

```sql
-- SOQL: Monitor GL transactions for usage billing
SELECT Id, Type__c, Status__c, Amount__c, 
       DebitGLAccount__c, DebitGLAccount__r.Name,
       CreditGLAccount__c, CreditGLAccount__r.Name,
       ReferenceEntityId__c, EffectiveDate__c
FROM blng__GLTransaction__c 
WHERE ReferenceEntityId__c IN (
    SELECT Id FROM blng__Invoice__c 
    WHERE Account__c = '001KZ00000CFttsYAD'
    AND InvoiceDate__c >= 2025-07-01
)
ORDER BY CreatedDate DESC
```

**Expected GL Entries for Usage Billing:**
```
Journal Entry for $1,500 Usage Invoice:
DR: Retail Co USA Accounts Receivable    $1,500
CR: Retail Co USA Usage Revenue          $1,500
```

### 4.2 Usage Revenue Recognition Patterns

Unlike subscription revenue, usage revenue is typically recognized immediately:

```sql
-- SOQL: Check immediate revenue recognition for usage
SELECT Id, Account__c, Product__c, 
       StartDate__c, EndDate__c, Amount__c,
       MonthlyAmount__c, Status__c
FROM blng__RevenueSchedule__c 
WHERE Account__c = '001KZ00000CFttsYAD'
AND Product__r.Name LIKE '%API%'
ORDER BY CreatedDate DESC
```

**Usage Revenue Characteristics:**
- **Immediate Recognition**: Revenue recognized when invoice is generated
- **No Deferral**: Unlike subscriptions, no deferred revenue created
- **Variable Amount**: Revenue varies based on actual usage

---

## Phase 5: Advanced Usage Billing Scenarios

### 5.1 Overage Billing Configuration

**Business Scenario**: Tiered usage with overage charges
- Base Plan: 10,000 API calls included
- Overage Rate: $0.15 per call above 10,000

**Implementation Approach:**
1. Base subscription includes 10,000 calls
2. Usage summary captures total consumption
3. Overage calculation: (Total - Included) × Overage Rate

### 5.2 Usage Aggregation Across Multiple Services

```sql
-- SOQL: Aggregate usage across product families
SELECT Account__c, Account__r.Name,
       SUM(Quantity__c) as TotalUsage,
       SUM(TotalAmount__c) as TotalCharges,
       CALENDAR_MONTH(StartDate__c) as BillingMonth
FROM blng__UsageSummary__c 
WHERE Account__c = '001KZ00000CFttsYAD'
AND StartDate__c >= 2025-01-01
GROUP BY Account__c, Account__r.Name, CALENDAR_MONTH(StartDate__c)
ORDER BY BillingMonth DESC
```

### 5.3 Usage Data Integration Patterns

**Common Integration Sources:**
1. **API Gateway Logs**: Real-time API call tracking
2. **Application Metrics**: Service consumption data
3. **Third-party Systems**: External usage measurement tools

**Data Flow Architecture:**
```
External System → Salesforce Integration → Usage Summary → Invoice
```

---

## Phase 6: Usage Billing Troubleshooting

### 6.1 Common Issues and Resolutions

#### Issue 1: Usage Summary Not Creating Invoice

**Diagnosis Queries:**
```sql
-- Check usage summary status
SELECT Id, Name, Status__c, ErrorMessage__c
FROM blng__UsageSummary__c 
WHERE Status__c = 'Error'

-- Verify subscription charge configuration
SELECT Id, Name, BillingType__c, PricingMethod__c
FROM SBQQ__SubscriptionCharge__c 
WHERE ProductName__c LIKE '%API%'
```

**Resolution Steps:**
1. Verify subscription charge is active
2. Check pricing method configuration
3. Validate usage summary matching attribute
4. Ensure billing treatment exists for product

#### Issue 2: Incorrect Usage Pricing

**Validation Query:**
```sql
-- Compare usage summary vs. price book pricing
SELECT us.Id, us.UnitPrice__c, pbe.UnitPrice
FROM blng__UsageSummary__c us
JOIN PricebookEntry pbe ON us.Product__c = pbe.Product2Id
WHERE us.Account__c = '001KZ00000CFttsYAD'
AND us.UnitPrice__c != pbe.UnitPrice
```

**Resolution:**
1. Update price book entry if incorrect
2. Regenerate usage summary with correct pricing
3. Verify billing treatment GL account mapping

#### Issue 3: Missing GL Transactions

**Diagnosis:**
```sql
-- Check for missing GL transactions
SELECT i.Id, i.Name, i.TotalAmount__c, 
       COUNT(gl.Id) as GLTransactionCount
FROM blng__Invoice__c i
LEFT JOIN blng__GLTransaction__c gl ON i.Id = gl.ReferenceEntityId__c
WHERE i.Account__c = '001KZ00000CFttsYAD'
GROUP BY i.Id, i.Name, i.TotalAmount__c
HAVING COUNT(gl.Id) = 0
```

**Resolution:**
1. Verify GL rules configuration
2. Check finance book assignment
3. Run GL transaction generation manually if needed

---

## Phase 7: Usage Billing Automation

### 7.1 Automated Usage Summary Generation

**Configuration Options:**
1. **Scheduled Apex**: Automated monthly processing
2. **Flow Automation**: Event-driven usage processing
3. **Integration APIs**: Real-time usage data ingestion

### 7.2 Usage Data Validation Rules

**Key Validations:**
- Quantity must be positive
- Start date cannot be in the future
- End date must be after start date
- Account must have active subscription

### 7.3 Performance Considerations

**Best Practices:**
1. **Batch Processing**: Handle large usage volumes efficiently
2. **Error Handling**: Robust exception management
3. **Data Archival**: Historical usage data management

---

## Summary and Key Takeaways

**Usage Billing Mastery Points:**
1. **Product Configuration**: Proper usage product setup is critical
2. **Data Flow**: Understanding usage summary → invoice flow
3. **GL Integration**: Immediate revenue recognition for usage
4. **Troubleshooting**: Common issues and resolution patterns
5. **Automation**: Scalable usage processing implementation

**Business Impact:**
- Accurate usage-based revenue capture
- Automated billing for variable consumption
- Real-time revenue recognition
- Scalable billing operations

**Next Steps:**
- Module 4: Complex Amendment Scenarios
- Module 5: Multi-Currency Usage Billing
- Module 6: Enterprise Integration Patterns

---

*This module provides comprehensive hands-on experience with usage billing, from basic configuration to advanced automation scenarios.*
