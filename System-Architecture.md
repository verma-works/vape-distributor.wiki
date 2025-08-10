# System Architecture

## **Architecture Overview**

The B2B Wholesale Ordering System follows a modern microservices architecture with clear separation between customer-facing interfaces, business logic, and data management layers.

---

## **System Architecture Diagram**

```mermaid
graph TB
    %% Customer Experience Layer
    subgraph CEL["🖥️ Customer Experience Layer"]
        iPad["iPad Interface"]
        Catalog["Product Catalog Browser"]
        Order["Order Management"]
    end
    
    %% Business Operations Core
    subgraph BOC["⚙️ Business Operations Core"]
        CustMgmt["Customer Management"]
        CreditEng["Credit Management Engine"]
        Compliance["Compliance & Licensing"]
    end
    
    %% Inventory & Fulfillment
    subgraph INV["📦 Inventory & Fulfillment"]
        InvMgmt["Inventory Management"]
        OrderProc["Order Processing Engine"]
    end
    
    %% Financial Management
    subgraph FIN["💰 Financial Management"]
        Billing["Billing & Invoicing"]
        Reports["Financial Reporting"]
    end
    
    %% Communication & Notifications
    subgraph COMM["📧 Communication & Notifications"]
        NotifyEng["Notification Engine"]
        MgmtReport["Management Reporting"]
    end
    
    %% External Systems
    subgraph EXT["🔗 External Systems"]
        POS["Sales Register/POS"]
        ERP["Accounting/ERP"]
        Email["Email/SMS Platform"]
    end
    
    %% User Flows
    iPad --> Catalog
    Catalog --> Order
    Order --> CustMgmt
    Order --> CreditEng
    Order --> Compliance
    
    CreditEng -.->|Validates| Order
    Compliance -.->|Blocks/Allows| Order
    
    Order --> OrderProc
    OrderProc --> InvMgmt
    OrderProc --> Billing
    
    Billing --> NotifyEng
    InvMgmt --> POS
    Billing --> ERP
    NotifyEng --> Email
    
    CustMgmt --> MgmtReport
    Billing --> Reports
    InvMgmt --> Reports
    
    %% Styling
    classDef customerLayer fill:#e1f5fe
    classDef businessLayer fill:#f3e5f5
    classDef inventoryLayer fill:#e8f5e8
    classDef financialLayer fill:#fff3e0
    classDef commLayer fill:#fce4ec
    classDef externalLayer fill:#f5f5f5
    
    class CEL customerLayer
    class BOC businessLayer
    class INV inventoryLayer
    class FIN financialLayer
    class COMM commLayer
    class EXT externalLayer
```

---

## **Architectural Layers**

### **1. 🖥️ Customer Experience Layer**
**Purpose:** User-facing interfaces and interaction components

**Components:**
- **iPad Interface**
  - Native iOS application for customer self-service
  - Offline capability for uninterrupted service
  - Touch-optimized interface design
  - Session management and security

- **Product Catalog Browser**
  - Category-based product navigation
  - Search and filtering capabilities
  - Real-time pricing and availability display
  - Visual product presentation with images

- **Order Management Interface**
  - Shopping cart functionality
  - Quantity adjustment and bulk ordering
  - Order review and confirmation workflow
  - Customer account selection and validation

### **2. ⚙️ Business Operations Core**
**Purpose:** Business rule enforcement and customer relationship management

**Components:**
- **Customer Management System**
  - B2B retailer profile management
  - Business relationship tracking
  - Account status and preferences
  - Contact information and communication settings

- **Credit Management Engine**
  - Real-time credit limit validation
  - Outstanding balance calculation
  - Payment terms enforcement
  - Credit utilization monitoring and alerts

- **Compliance & Licensing System**
  - Business license expiration tracking
  - Automatic sales restriction enforcement
  - Management override capabilities (limited to 2 per customer)
  - License renewal reminder notifications

### **3. 📦 Inventory & Fulfillment**
**Purpose:** Order processing and inventory management

**Components:**
- **Inventory Management**
  - Real-time stock level tracking
  - Product catalog synchronization
  - Automatic inventory reservation and deduction
  - Low stock alerts and reorder notifications

- **Order Processing Engine**
  - Order validation and business rule application
  - Workflow automation and status tracking
  - Integration with sales register/POS systems
  - Order fulfillment coordination

### **4. 💰 Financial Management**
**Purpose:** Automated billing and financial operations

**Components:**
- **Billing & Invoicing System**
  - Automated invoice generation upon order completion
  - PDF creation and email delivery
  - Monthly statement consolidation
  - Payment processing integration

- **Financial Reporting**
  - Customer payment history tracking
  - Outstanding receivables management
  - Credit aging reports and analytics
  - Revenue and sales performance metrics

### **5. 📧 Communication & Notifications**
**Purpose:** Automated customer communication and management reporting

**Components:**
- **Notification Engine**
  - Email invoice delivery system
  - License expiration alerts
  - Payment reminder automation
  - Order confirmation messages

- **Management Reporting**
  - Operational dashboards and metrics
  - Business performance analytics
  - Compliance monitoring reports
  - System health and status notifications

---

## **Data Flow Architecture**

### **Order Processing Flow**
```mermaid
sequenceDiagram
    participant Customer
    participant iPad
    participant OrderAPI
    participant CreditEngine
    participant ComplianceSystem
    participant InventoryAPI
    participant POS
    participant BillingAPI
    
    Customer->>iPad: Browse Products & Add to Cart
    iPad->>OrderAPI: Submit Order Request
    OrderAPI->>CreditEngine: Validate Credit Limit
    CreditEngine-->>OrderAPI: Credit Status (Approved/Denied)
    OrderAPI->>ComplianceSystem: Check License Status
    ComplianceSystem-->>OrderAPI: License Status (Valid/Expired)
    
    alt Credit & License Valid
        OrderAPI->>InventoryAPI: Reserve Inventory
        InventoryAPI->>POS: Sync Order to Sales Register
        OrderAPI->>BillingAPI: Generate Invoice
        BillingAPI->>Customer: Email Invoice
        OrderAPI-->>iPad: Order Confirmed
    else Credit/License Invalid
        OrderAPI-->>iPad: Order Rejected with Reason
    end
```

### **Data Synchronization Points**
1. **Real-time Inventory Sync** - iPad ↔ Inventory Management ↔ POS
2. **Customer Data Sync** - Customer Management ↔ Sales Register ↔ ERP
3. **Financial Data Sync** - Billing System ↔ Accounting/ERP
4. **Notification Triggers** - All systems → Notification Engine → Email/SMS

---

## **Integration Architecture**

### **Internal System Integrations**
```mermaid
graph LR
    subgraph "New System"
        API[API Gateway]
        Services[Microservices]
        DB[(Database)]
    end
    
    subgraph "Existing Systems"
        POS[Sales Register/POS]
        INV[Inventory System]
        ERP[Accounting/ERP]
        EMAIL[Email Platform]
    end
    
    API <--> POS
    API <--> INV
    API <--> ERP
    API <--> EMAIL
    
    Services <--> DB
    API <--> Services
```

### **Integration Patterns**
- **Real-time APIs** - For inventory, customer, and order data
- **Batch Processing** - For financial reconciliation and reporting
- **Event-driven** - For notifications and status updates
- **Message Queues** - For asynchronous processing and reliability

---

## **Security Architecture**

### **Security Layers**
1. **Network Security**
   - SSL/TLS encryption for all communications
   - VPN access for internal system integrations
   - Firewall rules and network segmentation

2. **Application Security**
   - OAuth2 authentication and authorization
   - JWT tokens for session management
   - Role-based access control (RBAC)
   - API rate limiting and throttling

3. **Data Security**
   - Encryption at rest for sensitive data
   - PII data protection and anonymization
   - Audit logging for all financial transactions
   - Backup encryption and secure storage

### **User Access Patterns**
- **B2B Customers** - Limited access to catalog and ordering functions
- **Store Staff** - Order assistance and basic customer service functions
- **Management** - Override capabilities and operational reporting
- **Administrators** - Full system configuration and maintenance access

---

## **Scalability & Performance**

### **Performance Requirements**
- **Response Time** - API responses under 500ms
- **Throughput** - Support 100+ concurrent iPad sessions
- **Availability** - 99.5% uptime during business hours
- **Data Consistency** - Real-time inventory accuracy across all systems

### **Scalability Strategy**
- **Horizontal Scaling** - Load-balanced microservices
- **Database Optimization** - Read replicas and caching layers
- **CDN Integration** - Static content delivery optimization
- **Auto-scaling** - Dynamic resource allocation based on demand

---

## **Technology Stack Overview**

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | Native iOS (Swift) | iPad application development |
| **API Gateway** | AWS API Gateway | Request routing and security |
| **Backend Services** | Java Spring Boot | Microservices implementation |
| **Database** | PostgreSQL + Redis + MongoDB | Data persistence and caching |
| **Cloud Platform** | AWS (ECS, RDS, S3) | Infrastructure and hosting |
| **Integration** | REST APIs + Message Queues | System connectivity |
| **Monitoring** | CloudWatch + ELK Stack | Logging and performance monitoring |

---

## **Deployment Architecture**

### **Environment Strategy**
- **Development** - Local development and unit testing
- **Staging** - Integration testing and UAT
- **Production** - Live system with high availability

### **Infrastructure Components**
- **Load Balancers** - Traffic distribution and failover
- **Container Orchestration** - Docker + ECS for microservices
- **Database Clusters** - Primary/replica setup for reliability
- **Backup Systems** - Automated backup and disaster recovery

---

**Next:** [Feature Specifications](Feature-Specifications) - Detailed feature requirements and user stories