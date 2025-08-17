# Lesson 8: Integration Architecture and Data Flow

## Learning Objectives

By the end of this lesson, you will understand:
- How CPQ and Billing integrates with external systems
- Data synchronization patterns and timing
- API architecture and real-time vs. batch processing
- Error handling and data integrity strategies
- Performance optimization for large-scale integrations

---

## 1. Integration Landscape Overview

### The Modern Quote-to-Cash Ecosystem

Salesforce CPQ and Billing rarely operates in isolation. Understanding the integration landscape is crucial for enterprise success:

**Core Integration Points:**
- **ERP Systems**: SAP, Oracle, NetSuite for financial reconciliation
- **Payment Gateways**: Stripe, PayPal, Authorize.net for transaction processing
- **Tax Engines**: Avalara, Vertex for complex tax calculations
- **Document Generation**: DocuSign, PandaDoc for contract automation
- **CRM Extensions**: Marketing Cloud, Service Cloud for customer lifecycle
- **Data Warehouses**: Tableau, PowerBI for analytics and reporting

### Integration Strategy Framework

**Decision Matrix: Real-Time vs. Batch**

| Scenario | Real-Time | Batch | Reasoning |
|----------|-----------|--------|-----------|
| Tax Calculation | ✓ | | User needs immediate feedback |
| Credit Check | ✓ | | Quote approval dependency |
| GL Account Sync | | ✓ | Financial data consistency |
| Analytics Reporting | | ✓ | Performance optimization |
| Document Generation | ✓ | | User workflow efficiency |

---

## 2. API Architecture Patterns

### REST API Integration

**Salesforce CPQ API Endpoints:**
```
POST /services/apexrest/SBQQ/ServiceRouter
- Calculate pricing
- Apply discounts
- Generate documents

GET /services/data/v58.0/sobjects/SBQQ__Quote__c/
- Retrieve quote data
- Monitor quote status

POST /services/data/v58.0/sobjects/Order/
- Create orders from external systems
- Sync order status updates
```

**Billing API Architecture:**
```
POST /services/apexrest/BLNG/
- Trigger billing runs
- Create invoices
- Process payments

GET /services/data/v58.0/sobjects/blng__Invoice__c/
- Invoice status tracking
- Payment reconciliation
```

### Platform Events for Real-Time Integration

**Quote Lifecycle Events:**
```apex
// Publishing quote status changes
SBQQ__Quote_Status_Change__e quoteEvent = new SBQQ__Quote_Status_Change__e(
    Quote_Id__c = quoteId,
    Status__c = 'Accepted',
    Timestamp__c = System.now()
);
EventBus.publish(quoteEvent);
```

**Billing Process Events:**
```apex
// Invoice generation notification
BLNG__Invoice_Generated__e invoiceEvent = new BLNG__Invoice_Generated__e(
    Invoice_Id__c = invoiceId,
    Customer_Id__c = customerId,
    Amount__c = totalAmount
);
EventBus.publish(invoiceEvent);
```

---

## 3. Data Synchronization Strategies

### Master Data Management

**Product Catalog Synchronization:**
```sql
-- Daily product sync from ERP
SELECT Product_Code__c, Name, Price__c, GL_Account__c
FROM Product_Master
WHERE Last_Modified__c >= YESTERDAY
```

**Customer Data Consistency:**
- Real-time: Credit limits, pricing agreements
- Batch: Address updates, payment terms
- Event-driven: Account status changes

### Financial Data Integration

**GL Account Mapping Strategy:**
```apex
public class GLAccountMapper {
    // Map Salesforce products to ERP GL accounts
    public static Map<Id, String> mapProductsToGLAccounts(Set<Id> productIds) {
        Map<Id, String> mappings = new Map<Id, String>();
        
        for (Product2 product : [SELECT Id, GL_Account_Code__c FROM Product2 WHERE Id IN :productIds]) {
            mappings.put(product.Id, product.GL_Account_Code__c);
        }
        
        return mappings;
    }
}
```

**Revenue Recognition Sync:**
- Daily revenue schedule export to ERP
- Real-time contract modification notifications
- Monthly revenue reconciliation reports

---

## 4. Error Handling and Data Integrity

### Idempotency Patterns

**Safe Invoice Creation:**
```apex
public class IdempotentInvoiceService {
    public static Id createInvoice(String externalId, InvoiceData data) {
        // Check if invoice already exists
        List<blng__Invoice__c> existing = [
            SELECT Id FROM blng__Invoice__c 
            WHERE External_Id__c = :externalId
            LIMIT 1
        ];
        
        if (!existing.isEmpty()) {
            return existing[0].Id;
        }
        
        // Create new invoice only if it doesn't exist
        return createNewInvoice(data);
    }
}
```

### Compensation Patterns

**Failed Payment Handling:**
```apex
public class PaymentFailureHandler {
    @future(callout=true)
    public static void retryFailedPayment(Id paymentId, Integer attemptNumber) {
        if (attemptNumber > 3) {
            // Escalate to manual review
            createPaymentException(paymentId);
            return;
        }
        
        try {
            PaymentService.processPayment(paymentId);
        } catch (Exception e) {
            // Schedule retry with exponential backoff
            scheduleRetry(paymentId, attemptNumber + 1);
        }
    }
}
```

### Data Validation Frameworks

**Cross-System Validation:**
```apex
public class DataValidationFramework {
    public class ValidationResult {
        public Boolean isValid;
        public List<String> errors;
        public String systemSource;
    }
    
    public static ValidationResult validateCustomerData(Id accountId) {
        ValidationResult result = new ValidationResult();
        
        // Validate against multiple systems
        result.errors.addAll(validateAgainstCRM(accountId));
        result.errors.addAll(validateAgainstERP(accountId));
        result.errors.addAll(validateAgainstBilling(accountId));
        
        result.isValid = result.errors.isEmpty();
        return result;
    }
}
```

---

## 5. Performance Optimization Strategies

### Bulk Data Processing

**Efficient Revenue Schedule Creation:**
```apex
public class BulkRevenueProcessor {
    public static void processRevenueSchedules(List<OrderItem> orderItems) {
        List<blng__RevenueSchedule__c> schedules = new List<blng__RevenueSchedule__c>();
        
        // Bulk process without individual SOQL queries
        Map<Id, Product2> productMap = new Map<Id, Product2>([
            SELECT Id, Revenue_Recognition_Rule__c 
            FROM Product2 
            WHERE Id IN :getProductIds(orderItems)
        ]);
        
        for (OrderItem item : orderItems) {
            Product2 product = productMap.get(item.Product2Id);
            if (product != null) {
                schedules.addAll(createRevenueSchedule(item, product));
            }
        }
        
        insert schedules;
    }
}
```

### Caching Strategies

**Product Pricing Cache:**
```apex
public class ProductPricingCache {
    private static Map<String, Decimal> priceCache = new Map<String, Decimal>();
    private static DateTime lastRefresh;
    
    public static Decimal getPrice(Id productId, Id priceBookId) {
        String cacheKey = productId + '_' + priceBookId;
        
        // Refresh cache every 15 minutes
        if (lastRefresh == null || 
            System.now().getTime() - lastRefresh.getTime() > 900000) {
            refreshCache();
        }
        
        return priceCache.get(cacheKey);
    }
}
```

### API Rate Limiting

**Throttled External Calls:**
```apex
public class ThrottledAPIClient {
    private static Integer callCount = 0;
    private static DateTime resetTime = System.now().addMinutes(1);
    
    public static HttpResponse makeThrottledCall(HttpRequest request) {
        // Respect rate limits
        if (callCount >= 100 && System.now() < resetTime) {
            throw new TooManyCallsException('Rate limit exceeded');
        }
        
        if (System.now() >= resetTime) {
            callCount = 0;
            resetTime = System.now().addMinutes(1);
        }
        
        callCount++;
        return new Http().send(request);
    }
}
```

---

## 6. Security and Compliance Considerations

### Data Encryption in Transit

**Secure API Communication:**
```apex
public class SecureAPIClient {
    public static HttpResponse makeSecureCall(String endpoint, String payload) {
        HttpRequest request = new HttpRequest();
        request.setEndpoint(endpoint);
        request.setMethod('POST');
        
        // Add security headers
        request.setHeader('Authorization', 'Bearer ' + getAccessToken());
        request.setHeader('Content-Type', 'application/json');
        request.setHeader('X-API-Version', '2024.1');
        
        // Encrypt sensitive data
        String encryptedPayload = encryptData(payload);
        request.setBody(encryptedPayload);
        
        return new Http().send(request);
    }
}
```

### Audit Trail Implementation

**Integration Audit Framework:**
```apex
public class IntegrationAuditTrail {
    public static void logIntegrationEvent(String systemName, String operation, 
                                         String recordId, String details) {
        Integration_Log__c log = new Integration_Log__c(
            System_Name__c = systemName,
            Operation__c = operation,
            Record_Id__c = recordId,
            Details__c = details,
            Timestamp__c = System.now(),
            User_Id__c = UserInfo.getUserId()
        );
        
        insert log;
    }
}
```

---

## 7. Monitoring and Observability

### Integration Health Monitoring

**System Health Dashboard:**
```apex
public class IntegrationHealthMonitor {
    public class HealthStatus {
        public String systemName;
        public Boolean isHealthy;
        public DateTime lastSuccessfulSync;
        public Integer errorCount;
        public String lastError;
    }
    
    public static List<HealthStatus> getSystemHealth() {
        List<HealthStatus> healthStatuses = new List<HealthStatus>();
        
        // Check each integrated system
        healthStatuses.add(checkERPHealth());
        healthStatuses.add(checkPaymentGatewayHealth());
        healthStatuses.add(checkTaxEngineHealth());
        
        return healthStatuses;
    }
}
```

### Performance Metrics

**Key Performance Indicators:**
- API response times
- Data synchronization lag
- Error rates by system
- Transaction throughput
- System availability

---

## 8. Best Practices and Common Pitfalls

### Integration Best Practices

1. **Design for Failure**: Assume external systems will be unavailable
2. **Implement Circuit Breakers**: Prevent cascade failures
3. **Use Asynchronous Processing**: Don't block user workflows
4. **Maintain Data Lineage**: Track data source and transformations
5. **Version Your APIs**: Enable backward compatibility

### Common Integration Anti-Patterns

❌ **Synchronous External Calls in Triggers**
```apex
// DON'T DO THIS
trigger OrderTrigger on Order (after insert) {
    for (Order ord : Trigger.new) {
        ERPService.syncOrderToERP(ord.Id); // Blocks user transaction
    }
}
```

✅ **Asynchronous Processing**
```apex
// DO THIS INSTEAD
trigger OrderTrigger on Order (after insert) {
    Set<Id> orderIds = new Set<Id>();
    for (Order ord : Trigger.new) {
        orderIds.add(ord.Id);
    }
    
    if (!orderIds.isEmpty()) {
        ERPSyncService.syncOrdersAsync(orderIds);
    }
}
```

---

## Assessment Questions

### Conceptual Understanding

1. **Integration Strategy**: Design an integration architecture for a company that needs to sync CPQ data with SAP, Avalara, and Stripe. What factors determine real-time vs. batch processing for each system?

2. **Error Handling**: A payment integration is failing intermittently. Design a comprehensive error handling and retry strategy that ensures data integrity while providing good user experience.

3. **Performance Optimization**: You're seeing slow quote calculations due to external tax API calls. Propose three different optimization strategies and analyze their trade-offs.

### Practical Application

4. **API Design**: Create a REST API specification for syncing product catalog changes from an external PIM system to Salesforce CPQ.

5. **Security Implementation**: Design a security framework for integrating sensitive financial data between Salesforce and an external ERP system.

### Advanced Scenarios

6. **Conflict Resolution**: Two systems simultaneously update the same customer record. Design a conflict resolution strategy that maintains data integrity.

7. **Disaster Recovery**: Your primary ERP system is down for 4 hours. Design a strategy to maintain quote-to-cash operations during the outage.

---

## Key Takeaways

1. **Integration is Strategic**: Successful CPQ implementations require careful integration planning from day one
2. **Fail Gracefully**: Design systems that degrade gracefully when external dependencies are unavailable
3. **Monitor Everything**: Comprehensive monitoring and alerting are essential for enterprise integrations
4. **Security First**: Always implement proper authentication, authorization, and encryption
5. **Performance Matters**: Optimize for the most common use cases while handling edge cases gracefully

---

*Next: Lesson 9 - Troubleshooting and Diagnostics*
