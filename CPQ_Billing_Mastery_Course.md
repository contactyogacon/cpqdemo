# Salesforce CPQ and Billing Mastery Course
## Complete End-to-End Implementation Guide

### Course Overview
This comprehensive course teaches Salesforce CPQ and Billing through real-world scenarios using the **Retail Co** company selling **Health & Wellness (H&W) products** to **June Health** customer. Each scenario provides complete visibility into configuration, automation, and financial impacts.

### Learning Approach
- **Pre-State Analysis**: Understand current configuration and data
- **Action Execution**: Perform business operations with expert guidance
- **Post-State Documentation**: Analyze all downstream impacts
- **Business Insights**: Connect technical implementation to business value

---

## Module 1: Foundation Setup and Order Activation
### Scenario: Activating a $120,000 Annual Subscription Order

#### 1.1 Business Context
**Company**: Retail Co USA  
**Customer**: June Health  
**Product**: H&W Data Analytics Subscription  
**Transaction**: $120,000 annual subscription (currently in Draft status)

**Business Challenge**: Understanding how order activation triggers the entire billing and revenue recognition ecosystem.

#### 1.2 Technical Prerequisites

##### 1.2.1 Legal Entity Structure
```
RetailCo USA (Primary Entity)
├── Finance Book: "RetailCo USA Revenue" 
├── Currency: USD
└── Finance Periods: Feb 2025 - Jun 2025 (Active)
```

##### 1.2.2 Chart of Accounts (GL Structure)
```
Assets:
├── Retail Co USA Accounts Receivable

Revenue:
├── Retail Co USA Subscription Revenue (for H&W subscriptions)
└── Retail Co USA Usage Revenue (for H&W API calls)

Liabilities:
├── RetailCo USA Deferred Revenue (subscription deferrals)
└── Retail Co USA Sales Tax Payable (tax obligations)
```

##### 1.2.3 CPQ and Billing Configuration Framework

**Custom Billing Treatments Created:**
1. **RetailCo USA Subscription Billing Treatment**
   - Purpose: Handles subscription product billing
   - GL Rule: "RetailCo USA Subscription Rev Rule"
   - Usage: Applied to H&W Data Analytics Subscription

2. **RetailCo USA Usage Billing Treatment**
   - Purpose: Handles usage-based billing
   - GL Rule: "RetailCo USA Usage Rev Rule"  
   - Usage: Applied to H&W API Calls

**Custom GL Rules Created:**
1. **RetailCo USA Subscription Rev Rule** - Maps subscription transactions to correct GL accounts
2. **RetailCo USA Usage Rev Rule** - Maps usage transactions to correct GL accounts
3. **RetailCo USA Sales Tax Rule** - Handles tax calculations and GL impact
4. **RetailCo USA Deferred Revenue Rule** - Manages revenue deferral accounting

#### 1.3 Current Data State (Pre-Activation)

##### 1.3.1 Account and Opportunity Structure
```
Account: June Health (001KZ00000CFttsYAD)
├── Opportunity 1: "New Test Opp" - $120,000 (Closed Won)
│   └── Quote: Q-28614 (Approved)
│       └── Order: 00006264 (DRAFT) ← Target for activation
└── Opportunity 2: "June Health 1st year" - $2,400 (Closed Won)
    └── Quote: Q-28613 (Approved)
        └── Order: 00006263 (ACTIVATED) ← For comparison
```

##### 1.3.2 Product Configuration
```
H&W Data Analytics Subscription (01tKZ000000lYZ6YAM)
├── Order 00006264: $120,000 (1 unit) - Annual subscription
├── Order 00006263: $2,400 (1 unit) - Monthly subscription
└── Billing Treatment: RetailCo USA Subscription Billing Treatment

H&W API Calls (01tKZ000000lYqaYAE)
├── Order 00006263: $0 (1 unit) - Usage-based product
└── Billing Treatment: RetailCo USA Usage Billing Treatment
```

##### 1.3.3 Pre-Activation Financial State
```
Invoices for June Health: 0
Revenue Transactions for June Health: 0
Billing Schedules for June Health: 0
Finance Transactions: 0
```

#### 1.4 Expected Automation Flow (Order Activation Impact)

##### 1.4.1 Immediate Order Changes
- Order Status: Draft → Activated
- Order Effective Date: 2025-06-22 (becomes active)
- Contract Creation: Auto-generated subscription contract

##### 1.4.2 Billing Schedule Generation
**Expected Creation:**
```
Billing Schedule for H&W Data Analytics Subscription
├── Billing Frequency: Based on product configuration
├── Start Date: 2025-06-22 (Order effective date)
├── Amount: $120,000
└── Billing Treatment: RetailCo USA Subscription Billing Treatment
```

##### 1.4.3 Revenue Schedule Generation
**Expected Creation:**
```
Revenue Schedule for Subscription Recognition
├── Recognition Method: Based on product revenue recognition rules
├── Start Date: 2025-06-22
├── Total Amount: $120,000
├── Recognition Period: 12 months (annual subscription)
└── Monthly Recognition: $10,000 per month
```

##### 1.4.4 GL Transaction Generation
**Expected Journal Entries:**
```
When Billing Occurs:
DR: Retail Co USA Accounts Receivable    $120,000
CR: RetailCo USA Deferred Revenue        $120,000

When Revenue Recognition Occurs (Monthly):
DR: RetailCo USA Deferred Revenue        $10,000
CR: Retail Co USA Subscription Revenue   $10,000
```

#### 1.5 Business Process Learning Points

##### 1.5.1 Why This Configuration Matters
- **Separation of Concerns**: Different GL accounts for subscription vs. usage revenue
- **Compliance**: Proper revenue recognition per accounting standards (ASC 606)
- **Reporting**: Clean financial reports by product line and legal entity
- **Automation**: Eliminates manual journal entries and reduces errors

##### 1.5.2 Enterprise Best Practices Demonstrated
- **Multi-Entity Support**: Separate treatments for US vs. UK entities
- **Product-Specific Rules**: Different GL treatment based on product type
- **Scalable Configuration**: Reusable rules for future products
- **Audit Trail**: Complete transaction history and automated compliance

---

## Module 2: Advanced Billing Operations
### Scenario: Managing Subscription Changes and Usage Billing

#### 2.1 Subscription Amendment and Proration Execution

##### 2.1.1 Business Context
**Scenario**: June Health wants to upgrade from $120,000 annual subscription to $150,000 mid-contract
**Challenge**: Calculate proration, update billing schedules, adjust revenue recognition
**Timeline**: Amendment effective July 15, 2025 (23 days into billing period)

**Expected Outcomes:**
- Proration calculation: ($150,000 - $120,000) × (342 days remaining / 365 days) = $28,110
- Credit memo for unused portion of original subscription
- New billing schedule for upgraded amount
- Adjusted revenue recognition schedule

##### 2.1.2 Amendment Impact Analysis
```
Original Subscription (June 22, 2025 - June 22, 2026):
├── Annual Amount: $120,000
├── Monthly Recognition: $10,000
└── Revenue Recognized (June 22 - July 15): $23,562

Amendment (July 15, 2025 - June 22, 2026):
├── Additional Annual Amount: $30,000
├── Prorated Amount: $28,110
├── New Monthly Recognition: $12,500
└── Total Contract Value: $150,000
```

##### 2.1.3 GL Impact of Amendment
```
Amendment Journal Entries:
DR: Retail Co USA Accounts Receivable    $28,110
CR: RetailCo USA Deferred Revenue        $28,110

Adjusted Monthly Recognition (Starting July 15):
DR: RetailCo USA Deferred Revenue        $12,500
CR: Retail Co USA Subscription Revenue   $12,500
```

#### 2.2 Usage-Based Billing Execution

##### 2.2.1 H&W API Calls Usage Tracking
**Product**: H&W API Calls (Usage-based pricing)
**Pricing Model**: $0.10 per API call
**Billing Frequency**: Monthly
**Current Usage**: 15,000 API calls in June 2025

##### 2.2.2 Usage Summary Creation Process
```
Usage Summary for June 2025:
├── Product: H&W API Calls
├── Account: June Health
├── Quantity: 15,000 calls
├── Unit Price: $0.10
├── Total Amount: $1,500
└── Billing Date: July 1, 2025
```

##### 2.2.3 Usage Billing Automation Flow
```
Monthly Usage Processing:
1. Usage Summary Generation (automated)
2. Usage Invoice Creation
3. GL Transaction Generation:
   DR: Retail Co USA Accounts Receivable    $1,500
   CR: Retail Co USA Usage Revenue          $1,500
4. Invoice Dispatch to Customer
```

#### 2.3 Renewal Processing and Revenue Recognition

##### 2.3.1 Contract Renewal Scenario
**Original Contract End**: June 22, 2026
**Renewal Quote**: $180,000 for Year 2 (20% increase)
**Renewal Processing**: 60 days before expiration (April 23, 2026)

##### 2.3.2 Renewal Revenue Impact
```
Year 1 Revenue Schedule (Complete):
├── Total Recognized: $150,000 (after amendment)
├── Recognition Period: June 22, 2025 - June 22, 2026
└── Final Monthly Recognition: $12,500

Year 2 Revenue Schedule (New):
├── Total Amount: $180,000
├── Recognition Period: June 22, 2026 - June 22, 2027
├── Monthly Recognition: $15,000
└── Revenue Growth: 20% year-over-year
```

#### 2.4 Cancellation and Refund Handling

##### 2.4.1 Mid-Contract Cancellation Scenario
**Cancellation Date**: March 15, 2026 (9 months into contract)
**Reason**: June Health acquired by larger company
**Refund Policy**: Prorated refund for unused portion

##### 2.4.2 Cancellation Financial Impact
```
Cancellation Analysis:
├── Total Contract Value: $180,000 (Year 2)
├── Revenue Recognized (June 22 - March 15): $135,000 (9 months)
├── Unearned Revenue: $45,000 (3 months remaining)
├── Refund Amount: $45,000
└── GL Reversal Required: Yes

Cancellation Journal Entries:
DR: Retail Co USA Subscription Revenue    $45,000
CR: Retail Co USA Accounts Receivable     $45,000

Credit Memo Generation:
DR: RetailCo USA Deferred Revenue         $45,000
CR: Retail Co USA Accounts Receivable     $45,000
```

#### 2.5 Multi-Currency and Multi-Entity Scenarios

##### 2.5.1 International Expansion Setup
**New Entity**: RetailCo UK Limited
**Currency**: GBP (British Pounds)
**Exchange Rate**: 1 USD = 0.80 GBP (example rate)

##### 2.5.2 UK Entity Configuration
```
RetailCo UK Legal Entity Setup:
├── Finance Book: "RetailCo UK Revenue"
├── Currency: GBP
├── GL Accounts:
│   ├── RetailCo UK Accounts Receivable
│   ├── RetailCo UK Subscription Revenue
│   ├── RetailCo UK Usage Revenue
│   └── RetailCo UK Deferred Revenue
└── Tax Configuration: UK VAT (20%)
```

##### 2.5.3 Multi-Currency Transaction Example
```
UK Customer Subscription (£96,000 annual):
├── USD Equivalent: $120,000 (at 0.80 exchange rate)
├── Revenue Recognition: £8,000 monthly
├── Currency Conversion: Handled by corporate rate tables
└── Consolidation: Automated USD reporting for corporate
```

#### 2.6 Advanced Troubleshooting Scenarios

##### 2.6.1 Common Billing Issues and Resolution
1. **Missing Billing Schedules**
   - Diagnosis: Check billing treatment assignment
   - Resolution: Verify product billing treatment configuration

2. **Incorrect Revenue Recognition**
   - Diagnosis: Review revenue recognition rules
   - Resolution: Update revenue schedule start/end dates

3. **GL Transaction Failures**
   - Diagnosis: Validate GL account mappings
   - Resolution: Update GL rules for correct account assignment

##### 2.6.2 Data Validation Queries
```sql
-- Verify billing schedule generation
SELECT Id, Name, Status__c, BillingAccount__c, StartDate__c, EndDate__c
FROM blng__BillingSchedule__c
WHERE BillingAccount__c = '001KZ00000CFttsYAD'

-- Check revenue schedule creation
SELECT Id, RevenueSource__c, Account__c, StartDate__c, EndDate__c, Amount__c
FROM blng__RevenueSchedule__c
WHERE Account__c = '001KZ00000CFttsYAD'

-- Monitor GL transaction generation
SELECT Id, Type__c, Status__c, Amount__c, DebitGLAccount__c, CreditGLAccount__c
FROM blng__GLTreatment__c
WHERE ReferenceEntityId__c IN (
    SELECT Id FROM blng__Invoice__c WHERE BillingAccount__c = '001KZ00000CFttsYAD'
)
```

---

## Course Learning Outcomes

By completing this course, students will:
1. **Configure** complete CPQ and Billing solutions from scratch
2. **Understand** the entire quote-to-cash process automation
3. **Implement** proper revenue recognition and GL integration
4. **Troubleshoot** billing and revenue recognition issues
5. **Design** scalable, enterprise-grade billing solutions
6. **Demonstrate** compliance with accounting standards
7. **Optimize** billing processes for operational efficiency

---

## Assessment Criteria
- Configuration accuracy and best practices
- Understanding of financial impacts and compliance
- Ability to troubleshoot and resolve issues
- Business process optimization recommendations

---

*This course provides hands-on experience with real Salesforce org data, ensuring practical learning that directly applies to enterprise implementations.*
