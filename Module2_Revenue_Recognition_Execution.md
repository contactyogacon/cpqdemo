# Module 2: Revenue Recognition Execution Playbook
*Part of the Salesforce CPQ and Billing Mastery Course*

## Scenario Overview
**Objective**: Execute and analyze revenue recognition processes for activated orders, including ASC 606 compliance, performance obligation allocation, and revenue schedule management.

**Business Context**: June Health has activated subscription orders that require proper revenue recognition under ASC 606. We'll examine how Salesforce CPQ handles multi-element arrangements, performance obligations, and revenue timing.

**Prerequisites**: 
- Module 1 (Order Activation) completed
- Understanding of ASC 606 revenue recognition principles
- Activated orders with revenue schedules in the org

---

## Pre-Execution Discovery

### Step 1: Identify Revenue Recognition Configuration
```sql
-- Query revenue recognition settings
SELECT Id, Name, Type__c, Recognition_Method__c, Revenue_Recognition_Rule__c,
       Amortization_Type__c, Number_of_Revenue_Installments__c
FROM SBQQ__Product__c 
WHERE SBQQ__SubscriptionPricing__c = 'Fixed Price'
AND Id IN (SELECT SBQQ__Product__c FROM OpportunityLineItem 
           WHERE OpportunityId IN (SELECT Id FROM Opportunity 
                                   WHERE SBQQ__PrimaryQuote__r.SBQQ__Status__c = 'Approved'))
```

### Step 2: Examine Revenue Schedules
```sql
-- Review existing revenue schedules
SELECT Id, Name, Type, Revenue_Date__c, Revenue_Amount__c, 
       Revenue_Status__c, Order__c, OrderItem__c
FROM Revenue_Schedule__c 
WHERE Order__r.Status = 'Activated'
ORDER BY Revenue_Date__c
```

### Step 3: Check Performance Obligations
```sql
-- Analyze performance obligation allocation
SELECT Id, Name, Total_Price, Performance_Obligation_Status__c,
       Revenue_Recognition_Start_Date__c, Revenue_Recognition_End_Date__c
FROM OrderItem 
WHERE Order.Status = 'Activated'
AND SBQQ__SubscriptionType__c = 'Renewable'
```

---

## Execution Steps

### Phase 1: Revenue Schedule Analysis

#### Step 1: Navigate to Revenue Schedules
1. **Go to App Launcher** → Search "Revenue" → Select "Revenue Schedules"
2. **Filter by Recent Items** or use List View "All Revenue Schedules"
3. **Identify schedules** created from our activated order

**Expected Observation**: Revenue schedules should exist for subscription products with recognition rules

#### Step 2: Examine Schedule Details
1. **Open a Revenue Schedule record**
2. **Review Schedule Lines** (Related List)
3. **Check Recognition Pattern**:
   - Monthly recognition for annual subscriptions
   - Quarterly recognition for multi-year deals
   - Event-based recognition for usage products

**Key Fields to Analyze**:
- `Revenue_Date__c`: When revenue is recognized
- `Revenue_Amount__c`: Amount per period
- `Revenue_Status__c`: Posted, Pending, or Draft
- `GL_Account__c`: Target GL account for posting

#### Step 3: Validate ASC 606 Compliance
1. **Performance Obligation Identification**:
   - Each distinct product = separate performance obligation
   - Bundled products may create combined obligations
   
2. **Transaction Price Allocation**:
   - Standalone selling price methodology
   - Relative fair value allocation for bundles
   
3. **Recognition Timing**:
   - Over time for subscription services
   - Point in time for professional services
   - Usage-based for consumption products

### Phase 2: Revenue Recognition Processing

#### Step 4: Manual Revenue Recognition (if applicable)
1. **Navigate to Revenue Recognition App**
2. **Select Recognition Period** (e.g., June 2024)
3. **Run Recognition Process**:
   - Click "Process Revenue Recognition"
   - Select date range and products
   - Review preview before processing

**System Actions**:
- Creates journal entries
- Updates revenue schedule status
- Posts to general ledger
- Triggers downstream accounting

#### Step 5: Journal Entry Verification
```sql
-- Query generated journal entries
SELECT Id, Name, Transaction_Date__c, Debit_Amount__c, Credit_Amount__c,
       GL_Account__c, Description__c, Revenue_Schedule__c
FROM Journal_Entry__c
WHERE Revenue_Schedule__r.Order__r.Status = 'Activated'
AND Transaction_Date__c = TODAY
```

**Expected Journal Entries**:
```
Debit: Deferred Revenue        $10,000
Credit: Revenue               $10,000
Description: Monthly recognition for June Health subscription
```

### Phase 3: Period-End Processing

#### Step 6: Revenue Recognition Reconciliation
1. **Generate Revenue Recognition Report**
2. **Compare to Finance Expectations**:
   - Total recognized revenue
   - Remaining deferred balance
   - Performance obligation status

3. **Validate Cutoff Accuracy**:
   - June revenue properly included
   - July revenue properly deferred
   - Pro-rata calculations correct

#### Step 7: Multi-Element Arrangement Review
For complex deals with multiple products:

1. **Bundle Analysis**:
   - Identify distinct performance obligations
   - Validate standalone selling prices
   - Confirm allocation methodology

2. **Timing Differences**:
   - Implementation services (point in time)
   - Software licenses (over time)
   - Support services (over contract term)

**Example Allocation**:
```
Total Contract Value: $120,000
- Software License (24 months): $90,000 (75%)
- Implementation (immediate): $20,000 (17%)
- Training (3 months): $10,000 (8%)
```

---

## Advanced Revenue Scenarios

### Scenario A: Contract Modifications
When orders are amended after activation:

1. **Cumulative Catch-Up Method**:
   - Recalculate total performance obligation
   - Adjust future recognition pattern
   - No restatement of prior periods

2. **Prospective Method**:
   - Apply changes to future periods only
   - Used for usage-based modifications

### Scenario B: Variable Consideration
For contracts with usage or performance bonuses:

1. **Constraint Assessment**:
   - Estimate variable amounts
   - Apply constraint if reversal likely
   - Update estimates each period

2. **True-Up Processing**:
   - Compare actual to estimated usage
   - Adjust revenue recognition accordingly

### Scenario C: Contract Combinations
When multiple contracts with same customer should be combined:

1. **Combination Criteria**:
   - Negotiated as single package
   - Interdependent pricing
   - Single commercial objective

2. **System Configuration**:
   - Link orders in Salesforce
   - Allocate consideration across combined performance obligations

---

## Quality Assurance Checklist

### Revenue Recognition Validation
- [ ] All performance obligations identified correctly
- [ ] Transaction price allocated using appropriate method
- [ ] Recognition timing aligns with satisfaction of obligations
- [ ] Variable consideration properly constrained
- [ ] Contract modifications handled according to standard

### System Configuration Review
- [ ] Product recognition rules configured correctly
- [ ] GL account mapping accurate
- [ ] Revenue schedule creation automated
- [ ] Journal entry posting functional
- [ ] Reporting and analytics available

### Compliance Documentation
- [ ] ASC 606 five-step process documented
- [ ] Performance obligation analysis on file
- [ ] Standalone selling price methodology documented
- [ ] Recognition policy consistently applied
- [ ] Audit trail maintained

---

## Common Issues and Troubleshooting

### Issue 1: Missing Revenue Schedules
**Symptoms**: Order activated but no revenue schedule created
**Root Causes**:
- Product missing revenue recognition rule
- Order item has zero price
- Recognition start date in future

**Resolution**:
1. Verify product configuration
2. Check order item pricing
3. Validate recognition date logic

### Issue 2: Incorrect Recognition Timing
**Symptoms**: Revenue recognized too early or too late
**Root Causes**:
- Wrong recognition rule selected
- Incorrect contract start/end dates
- Manual override errors

**Resolution**:
1. Review product recognition settings
2. Validate contract dates
3. Check for manual adjustments

### Issue 3: GL Account Mapping Errors
**Symptoms**: Revenue posted to wrong GL accounts
**Root Causes**:
- Incorrect product-to-GL mapping
- Missing account setup
- Multi-entity configuration issues

**Resolution**:
1. Review GL account configuration
2. Validate product mappings
3. Check entity-specific settings

---

## Executive Summary

**Revenue Recognition Module Outcomes**:
- ✅ ASC 606 compliant revenue recognition process
- ✅ Automated schedule creation and management  
- ✅ Proper performance obligation handling
- ✅ Accurate journal entry generation
- ✅ Period-end reconciliation capabilities

**Business Impact**:
- **Compliance**: Full ASC 606 adherence reduces audit risk
- **Accuracy**: Automated calculations eliminate manual errors
- **Efficiency**: Streamlined period-end close process
- **Visibility**: Real-time revenue recognition reporting
- **Scalability**: Handles complex multi-element arrangements

**Key Learning**: Salesforce CPQ's revenue recognition engine provides sophisticated ASC 606 compliance while maintaining operational efficiency. Proper configuration ensures accurate, auditable revenue reporting that scales with business complexity.

---

*Next Module: [Module 3: Usage-Based Billing Execution](Module3_Usage_Billing_Execution.md)*
*Previous Module: [Module 1: Order Activation](Module1_Execution_Playbook.md)*
*Course Home: [CPQ and Billing Mastery Course](CPQ_Billing_Mastery_Course.md)*
