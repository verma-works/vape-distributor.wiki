# Technical Architecture

## **Cloud-Agnostic System Architecture**

The B2B Wholesale Ordering System follows a modern microservices architecture with cross-platform capabilities and cloud-agnostic design.

---

## **System Architecture Diagram**

```mermaid
graph TB
    %% Client Layer
    subgraph CLIENT["📱 Client Applications"]
        TABLET["iPad/Android Tablets<br/>(React Native)"]
        WEB["Web Portal<br/>(React.js)"]
        MOBILE["Mobile App<br/>(React Native)"]
    end
    
    %% API Gateway Layer
    subgraph GATEWAY["🌐 API Gateway Layer"]
        SCG["Spring Cloud Gateway<br/>• Load Balancing<br/>• Rate Limiting<br/>• Authentication<br/>• Routing"]
    end
    
    %% Backend Services Layer
    subgraph SERVICES["⚙️ Backend Microservices"]
        AUTH["Authentication Service<br/>(Spring Boot)"]
        CUSTOMER["Customer Service<br/>(Spring Boot)"]
        PRODUCT["Product Service<br/>(Spring Boot)"]
        ORDER["Order Service<br/>(Spring Boot)"]
        CREDIT["Credit Service<br/>(Spring Boot)"]
        COMPLIANCE["Compliance Service<br/>(Spring Boot)"]
        BILLING["Billing Service<br/>(Spring Boot)"]
        NOTIFICATION["Notification Service<br/>(Spring Boot)"]
    end
    
    %% Data Layer
    subgraph DATA["🗄️ Data Layer"]
        POSTGRES["PostgreSQL<br/>Primary Database"]
        REDIS["Redis<br/>Cache & Sessions"]
    end
    
    %% Integration Layer
    subgraph INTEGRATION["🔗 External Integrations"]
        POS["POS/Sales Register"]
        ERP["ERP/Accounting"]
        EMAIL["Email/SMS Services"]
    end
    
    %% Message Queue
    subgraph MESSAGING["📬 Messaging"]
        QUEUE["Message Queue<br/>(RabbitMQ/Apache Kafka)"]
    end
    
    %% Connections
    CLIENT --> SCG
    SCG --> SERVICES
    SERVICES --> DATA
    SERVICES --> QUEUE
    SERVICES --> INTEGRATION
    
    %% Styling
    classDef clientStyle fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    classDef gatewayStyle fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef serviceStyle fill:#e8f5e8,stroke:#388e3c,stroke-width:2px
    classDef dataStyle fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef integrationStyle fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef messagingStyle fill:#f1f8e9,stroke:#689f38,stroke-width:2px
    
    class CLIENT clientStyle
    class GATEWAY gatewayStyle
    class SERVICES serviceStyle
    class DATA dataStyle
    class INTEGRATION integrationStyle
    class MESSAGING messagingStyle
```

---

## **Cloud-Agnostic Technology Stack**

### **Frontend & Mobile Applications**
| Component | Technology | Justification |
|-----------|------------|---------------|
| **Tablet App** | React Native | Cross-platform (iPad + Android tablets) |
| **Web Portal** | React.js + TypeScript | Modern, responsive admin interface |
| **Mobile App** | React Native | Future B2B customer mobile access |
| **State Management** | Redux Toolkit | Predictable state management |
| **Navigation** | React Navigation | Native navigation experience |
| **UI Components** | NativeBase/React Native Elements | Consistent design system |

### **Backend & API Layer**
| Component | Technology | Justification |
|-----------|------------|---------------|
| **API Gateway** | Spring Cloud Gateway | Cloud-agnostic, robust routing & filtering |
| **Microservices** | Java Spring Boot 3.x | Enterprise-grade, scalable architecture |
| **Authentication** | Spring Security + OAuth2 + JWT | Industry-standard security |
| **Service Discovery** | Spring Cloud Consul/Eureka | Dynamic service registration |
| **Configuration** | Spring Cloud Config | Centralized configuration management |
| **Load Balancing** | Spring Cloud LoadBalancer | Client-side load balancing |

### **Data & Persistence**
| Component | Technology | Justification |
|-----------|------------|---------------|
| **Primary Database** | PostgreSQL 15+ | ACID compliance, JSON support, reliability |
| **Caching** | Redis 7+ | Session management, API response caching |
| **Connection Pooling** | HikariCP | High-performance database connections |
| **ORM** | Spring Data JPA + Hibernate | Simplified data access layer |
| **Database Migration** | Flyway | Version-controlled schema management |

### **Messaging & Communication**
| Component | Technology | Justification |
|-----------|------------|---------------|
| **Message Queue** | RabbitMQ (primary) / Apache Kafka | Asynchronous processing, event-driven |
| **Service Communication** | OpenFeign + Circuit Breaker | Resilient inter-service communication |
| **API Documentation** | OpenAPI 3.0 + Swagger UI | Comprehensive API documentation |

### **DevOps & Deployment**
| Component | Technology | Justification |
|-----------|------------|---------------|
| **Containerization** | Docker + Docker Compose | Environment consistency |
| **Container Orchestration** | Kubernetes (cloud-agnostic) | Scalable container management |
| **CI/CD** | Jenkins / GitHub Actions | Automated testing and deployment |
| **Infrastructure as Code** | Terraform | Cloud-agnostic infrastructure provisioning |
| **Monitoring** | Prometheus + Grafana | Cloud-agnostic monitoring stack |
| **Logging** | ELK Stack (Elasticsearch, Logstash, Kibana) | Centralized logging and analysis |

---

## **Cross-Platform Mobile Architecture**

### **React Native Structure**
```javascript
// App structure for tablets and mobile
src/
├── components/           // Reusable UI components
│   ├── common/          // Generic components
│   ├── forms/           // Form components
│   └── charts/          // Data visualization
├── screens/             // Screen components
│   ├── catalog/         // Product browsing
│   ├── orders/          // Order management
│   ├── customer/        // Customer profile
│   └── admin/           // Management screens
├── navigation/          // Navigation configuration
├── services/            // API service calls
├── store/               // Redux store configuration
├── utils/               // Helper functions
└── config/              // App configuration

// Platform-specific styling
styles/
├── tablet.styles.js     // iPad/Android tablet optimized
├── mobile.styles.js     // Phone optimized
└── common.styles.js     // Shared styles
```

### **Responsive Design Strategy**
```javascript
// Platform detection and responsive layout
import { Dimensions, Platform } from 'react-native';

const { width, height } = Dimensions.get('window');
const isTablet = width >= 768;
const isIPad = Platform.OS === 'ios' && isTablet;
const isAndroidTablet = Platform.OS === 'android' && isTablet;

// Adaptive component rendering
const ProductCatalog = () => {
  const numColumns = isTablet ? 4 : 2;
  const itemWidth = isTablet ? width / 4 - 20 : width / 2 - 20;
  
  return (
    <FlatList
      data={products}
      numColumns={numColumns}
      renderItem={({ item }) => (
        <ProductCard 
          product={item} 
          width={itemWidth}
          showDetails={isTablet}
        />
      )}
    />
  );
};
```

---

## **Spring Cloud Gateway Configuration**

### **Gateway Routing & Filters**
```yaml
# application.yml for Spring Cloud Gateway
spring:
  cloud:
    gateway:
      routes:
        # Customer Service Routes
        - id: customer-service
          uri: lb://customer-service
          predicates:
            - Path=/api/v1/customers/**
          filters:
            - StripPrefix=2
            - name: CircuitBreaker
              args:
                name: customer-service
                fallbackUri: forward:/fallback/customer
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100
                redis-rate-limiter.burstCapacity: 200
                key-resolver: "#{@userKeyResolver}"
        
        # Order Service Routes
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/v1/orders/**
          filters:
            - StripPrefix=2
            - name: CircuitBreaker
              args:
                name: order-service
                fallbackUri: forward:/fallback/order
        
        # Product Service Routes
        - id: product-service
          uri: lb://product-service
          predicates:
            - Path=/api/v1/products/**
          filters:
            - StripPrefix=2
            - AddResponseHeader=X-Response-Time, #{T(System).currentTimeMillis()}

      # Global Filters
      default-filters:
        - DedupeResponseHeader=Access-Control-Allow-Credentials Access-Control-Allow-Origin
        - name: GlobalFilter
        - name: LoggingFilter

  # Service Discovery
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: api-gateway
        health-check-path: /actuator/health
        health-check-interval: 15s
```

### **Security Configuration**
```java
@Configuration
@EnableWebFluxSecurity
public class GatewaySecurityConfig {
    
    @Bean
    public SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
        return http
            .cors().and()
            .csrf().disable()
            .authorizeExchange(exchanges -> exchanges
                .pathMatchers("/api/v1/auth/**").permitAll()
                .pathMatchers("/api/v1/health").permitAll()
                .pathMatchers(HttpMethod.GET, "/api/v1/products/**").hasAuthority("SCOPE_product:read")
                .pathMatchers(HttpMethod.POST, "/api/v1/orders/**").hasAuthority("SCOPE_order:create")
                .pathMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyExchange().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtDecoder(jwtDecoder()))
            )
            .build();
    }
}
```

---

## **Deployment Architecture Options**

### **Cloud-Agnostic Kubernetes Deployment**
```yaml
# kubernetes/gateway-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
      - name: api-gateway
        image: wholesale-ordering/api-gateway:latest
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "kubernetes"
        - name: SPRING_CLOUD_CONSUL_HOST
          value: "consul-service"
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway-service
spec:
  selector:
    app: api-gateway
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

---

## **Technology Stack Benefits**

### **Cross-Platform Mobile (React Native)**
✅ **Single Codebase** - 90%+ code sharing between iPad and Android tablets  
✅ **Native Performance** - Near-native performance with platform-specific optimizations  
✅ **Future-Proof** - Easy expansion to phones and other platforms  
✅ **Developer Efficiency** - Faster development and maintenance  
✅ **Rich Ecosystem** - Extensive library support and community

### **Cloud-Agnostic Architecture**
✅ **Vendor Independence** - Deploy on AWS, Azure, GCP, or on-premises  
✅ **Cost Flexibility** - Switch providers based on pricing and features  
✅ **Risk Mitigation** - Avoid vendor lock-in and dependency risks  
✅ **Kubernetes Ready** - Standard container orchestration across clouds  
✅ **Technology Freedom** - Use best-of-breed services regardless of cloud

### **Spring Cloud Gateway Benefits**
✅ **Built for Microservices** - Native Spring ecosystem integration  
✅ **High Performance** - Non-blocking, reactive architecture  
✅ **Rich Feature Set** - Rate limiting, circuit breakers, load balancing  
✅ **Cloud Agnostic** - Works in any environment  
✅ **Developer Friendly** - Familiar Spring configuration and patterns

---

**Next:** [Feature Specifications](Feature-Specifications) - Detailed feature requirements optimized for cross-platform implementation

### **Microservices Framework**
- **Framework:** Java Spring Boot 3.x
- **Architecture Pattern:** Microservices with Domain-Driven Design
- **Communication:** REST APIs + Message Queues (Asynchronous)
- **Configuration:** Spring Cloud Config for centralized configuration management

### **Core Microservices**

#### **1. Customer Service**
```java
@RestController
@RequestMapping("/api/v1/customers")
public class CustomerController {
    
    @GetMapping("/{customerId}")
    public ResponseEntity<CustomerDTO> getCustomer(@PathVariable String customerId) {
        // Customer profile retrieval
    }
    
    @GetMapping("/{customerId}/credit-status")
    public ResponseEntity<CreditStatusDTO> getCreditStatus(@PathVariable String customerId) {
        // Real-time credit limit checking
    }
}
```

**Responsibilities:**
- Customer profile management
- Business relationship tracking
- Contact information and preferences
- Account status management

#### **2. Order Service**
```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    
    @PostMapping
    @PreAuthorize("hasAuthority('SCOPE_order:create')")
    public ResponseEntity<OrderDTO> createOrder(@RequestBody OrderRequest request) {
        // Order validation and processing
    }
    
    @GetMapping("/{orderId}/status")
    public ResponseEntity<OrderStatusDTO> getOrderStatus(@PathVariable String orderId) {
        // Order tracking and status
    }
}
```

**Responsibilities:**
- Order validation and processing
- Shopping cart management
- Order workflow orchestration
- Integration with external systems

#### **3. Inventory Service**
```java
@RestController
@RequestMapping("/api/v1/inventory")
public class InventoryController {
    
    @GetMapping("/products/{productId}/availability")
    public ResponseEntity<InventoryDTO> getProductAvailability(@PathVariable String productId) {
        // Real-time inventory checking
    }
    
    @PostMapping("/reserve")
    public ResponseEntity<ReservationDTO> reserveInventory(@RequestBody ReservationRequest request) {
        // Inventory reservation for orders
    }
}
```

**Responsibilities:**
- Real-time inventory tracking
- Product catalog management
- Inventory reservation and release
- Stock level monitoring and alerts

#### **4. Credit Management Service**
```java
@RestController
@RequestMapping("/api/v1/credit")
public class CreditController {
    
    @GetMapping("/{customerId}/limit-check")
    public ResponseEntity<CreditCheckDTO> checkCreditLimit(
            @PathVariable String customerId, 
            @RequestParam BigDecimal orderAmount) {
        // Real-time credit limit validation
    }
}
```

**Responsibilities:**
- Credit limit enforcement
- Outstanding balance calculation
- Payment terms management
- Credit utilization monitoring

#### **5. Compliance Service**
```java
@RestController
@RequestMapping("/api/v1/compliance")
public class ComplianceController {
    
    @GetMapping("/{customerId}/license-status")
    public ResponseEntity<LicenseStatusDTO> getLicenseStatus(@PathVariable String customerId) {
        // License validity checking
    }
    
    @PostMapping("/{customerId}/override")
    @PreAuthorize("hasRole('MANAGER')")
    public ResponseEntity<OverrideDTO> overrideLicenseRestriction(
            @PathVariable String customerId,
            @RequestBody OverrideRequest request) {
        // Management override capability
    }
}
```

**Responsibilities:**
- License expiration tracking
- Compliance rule enforcement
- Management override processing
- Audit trail maintenance

#### **6. Notification Service**
```java
@RestController
@RequestMapping("/api/v1/notifications")
public class NotificationController {
    
    @PostMapping("/send")
    public ResponseEntity<NotificationDTO> sendNotification(@RequestBody NotificationRequest request) {
        // Email/SMS notification sending
    }
}
```

**Responsibilities:**
- Email and SMS notification delivery
- Notification template management
- Delivery confirmation tracking
- Notification scheduling and batching

---

## **Database Architecture**

### **Simplified Database Strategy**

#### **PostgreSQL (Primary Database)**
**Use Cases:** All application data including transactional, product catalog, and configuration data

```sql
-- Customer Management Schema
CREATE TABLE customers (
    customer_id UUID PRIMARY KEY,
    business_name VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    contact_phone VARCHAR(50),
    business_address TEXT,
    credit_limit DECIMAL(15,2),
    outstanding_balance DECIMAL(15,2) DEFAULT 0,
    payment_terms INTEGER DEFAULT 30,
    license_number VARCHAR(100),
    license_expiry_date DATE,
    license_override_count INTEGER DEFAULT 0,
    license_override_reset_date DATE,
    customer_tier VARCHAR(50) DEFAULT 'STANDARD',
    status VARCHAR(20) DEFAULT 'ACTIVE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Product Catalog Schema
CREATE TABLE product_categories (
    category_id UUID PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL,
    parent_category_id UUID REFERENCES product_categories(category_id),
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    product_id UUID PRIMARY KEY,
    sku VARCHAR(100) UNIQUE NOT NULL,
    product_name VARCHAR(255) NOT NULL,
    description TEXT,
    category_id UUID REFERENCES product_categories(category_id),
    brand VARCHAR(100),
    retail_price DECIMAL(10,2),
    current_stock INTEGER DEFAULT 0,
    reserved_stock INTEGER DEFAULT 0,
    reorder_point INTEGER DEFAULT 10,
    minimum_order_qty INTEGER DEFAULT 1,
    is_active BOOLEAN DEFAULT true,
    image_urls TEXT[], -- PostgreSQL array for multiple images
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Wholesale Pricing Tiers
CREATE TABLE product_pricing_tiers (
    pricing_tier_id UUID PRIMARY KEY,
    product_id UUID REFERENCES products(product_id),
    customer_tier VARCHAR(50),
    min_quantity INTEGER,
    unit_price DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Order Management Schema
CREATE TABLE orders (
    order_id UUID PRIMARY KEY,
    customer_id UUID REFERENCES customers(customer_id),
    order_number VARCHAR(50) UNIQUE NOT NULL,
    order_status VARCHAR(50) DEFAULT 'PENDING',
    subtotal DECIMAL(15,2),
    tax_amount DECIMAL(15,2),
    total_amount DECIMAL(15,2),
    order_notes TEXT,
    created_by VARCHAR(100),
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processed_date TIMESTAMP,
    invoice_generated BOOLEAN DEFAULT false,
    pos_synced BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    order_item_id UUID PRIMARY KEY,
    order_id UUID REFERENCES orders(order_id),
    product_id UUID REFERENCES products(product_id),
    sku VARCHAR(100),
    product_name VARCHAR(255),
    quantity INTEGER NOT NULL,
    unit_price DECIMAL(10,2),
    line_total DECIMAL(15,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Billing and Invoice Schema
CREATE TABLE invoices (
    invoice_id UUID PRIMARY KEY,
    invoice_number VARCHAR(50) UNIQUE NOT NULL,
    order_id UUID REFERENCES orders(order_id),
    customer_id UUID REFERENCES customers(customer_id),
    invoice_date DATE DEFAULT CURRENT_DATE,
    due_date DATE,
    subtotal DECIMAL(15,2),
    tax_amount DECIMAL(15,2),
    total_amount DECIMAL(15,2),
    amount_paid DECIMAL(15,2) DEFAULT 0,
    payment_status VARCHAR(20) DEFAULT 'PENDING',
    invoice_pdf_path VARCHAR(500),
    email_sent BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Audit and Compliance Schema
CREATE TABLE license_overrides (
    override_id UUID PRIMARY KEY,
    customer_id UUID REFERENCES customers(customer_id),
    order_id UUID REFERENCES orders(order_id),
    override_reason TEXT,
    authorized_by VARCHAR(100),
    authorized_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    license_expiry_date DATE
);

-- System Configuration
CREATE TABLE system_config (
    config_key VARCHAR(100) PRIMARY KEY,
    config_value TEXT,
    description TEXT,
    updated_by VARCHAR(100),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Notification Templates
CREATE TABLE notification_templates (
    template_id UUID PRIMARY KEY,
    template_name VARCHAR(100) UNIQUE NOT NULL,
    template_type VARCHAR(50), -- EMAIL, SMS
    subject VARCHAR(200),
    content TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### **Redis (Caching Layer Only)**
**Use Cases:** Session management, API response caching, rate limiting

```java
@Service
public class CacheService {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    // Cache product catalog for fast iPad access
    public void cacheProductsByCategory(String categoryId, List<Product> products) {
        String key = "products:category:" + categoryId;
        redisTemplate.opsForValue().set(key, products, Duration.ofMinutes(30));
    }
    
    // Cache customer credit status for real-time validation
    public void cacheCreditStatus(String customerId, CreditStatus status) {
        String key = "credit:status:" + customerId;
        redisTemplate.opsForValue().set(key, status, Duration.ofMinutes(5));
    }
    
    // Session management for iPad users
    public void cacheUserSession(String sessionId, UserSession session) {
        String key = "session:" + sessionId;
        redisTemplate.opsForValue().set(key, session, Duration.ofMinutes(30));
    }
    
    // Rate limiting for API calls
    public boolean isRateLimited(String clientId, int maxRequests, Duration window) {
        String key = "rate_limit:" + clientId;
        String currentCount = (String) redisTemplate.opsForValue().get(key);
        
        if (currentCount == null) {
            redisTemplate.opsForValue().set(key, "1", window);
            return false;
        }
        
        int count = Integer.parseInt(currentCount);
        if (count >= maxRequests) {
            return true;
        }
        
        redisTemplate.opsForValue().increment(key);
        return false;
    }
}
```

### **PostgreSQL Advanced Features Usage**

#### **JSON Columns for Flexible Data**
```sql
-- Product metadata and configurations
ALTER TABLE products ADD COLUMN metadata JSONB;

-- Example: Store product specifications as JSON
UPDATE products SET metadata = '{
  "specifications": {
    "battery_life": "8 hours",
    "resistance": "1.2 ohm",
    "capacity": "2ml"
  },
  "features": ["leak-proof", "adjustable airflow", "fast charging"],
  "certifications": ["CE", "FCC", "RoHS"]
}' WHERE product_id = 'some-product-id';

-- Query JSON data efficiently
SELECT product_name, metadata->'specifications'->>'battery_life' as battery_life
FROM products 
WHERE metadata->'features' ? 'leak-proof';

-- Create indexes on JSON fields for performance
CREATE INDEX idx_products_features ON products USING GIN ((metadata->'features'));
```

#### **Arrays for Multi-Value Fields**
```sql
-- Product images and tags
ALTER TABLE products ADD COLUMN tags VARCHAR(50)[];

-- Insert products with array data
INSERT INTO products (product_id, product_name, image_urls, tags) VALUES 
('prod-001', 'Premium Starter Kit', 
 ARRAY['https://images.com/prod1-1.jpg', 'https://images.com/prod1-2.jpg'],
 ARRAY['starter', 'premium', 'beginner-friendly']);

-- Query array data
SELECT * FROM products WHERE 'premium' = ANY(tags);
SELECT * FROM products WHERE tags && ARRAY['starter', 'premium']; -- overlaps
```

#### **Full-Text Search for Product Catalog**
```sql
-- Add full-text search column
ALTER TABLE products ADD COLUMN search_vector tsvector;

-- Create trigger to update search vector
CREATE OR REPLACE FUNCTION update_product_search_vector() RETURNS trigger AS $
BEGIN
  NEW.search_vector := to_tsvector('english', 
    COALESCE(NEW.product_name, '') || ' ' ||
    COALESCE(NEW.description, '') || ' ' ||
    COALESCE(NEW.brand, '') || ' ' ||
    COALESCE(array_to_string(NEW.tags, ' '), '')
  );
  RETURN NEW;
END;
$ LANGUAGE plpgsql;

CREATE TRIGGER product_search_vector_update 
  BEFORE INSERT OR UPDATE ON products 
  FOR EACH ROW EXECUTE FUNCTION update_product_search_vector();

-- Create GIN index for fast full-text search
CREATE INDEX idx_products_search ON products USING GIN(search_vector);

-- Search products
SELECT product_id, product_name, 
       ts_rank(search_vector, plainto_tsquery('english', 'premium vape kit')) as rank
FROM products
WHERE search_vector @@ plainto_tsquery('english', 'premium vape kit')
ORDER BY rank DESC;
```

### **Container Orchestration**
```yaml
# Docker Compose for Local Development
version: '3.8'
services:
  customer-service:
    build: ./customer-service
    ports:
      - "8081:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=local
      - DATABASE_URL=jdbc:postgresql://postgres:5432/customerdb
    depends_on:
      - postgres
      - redis

  order-service:
    build: ./order-service
    ports:
      - "8082:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=local
      - DATABASE_URL=jdbc:postgresql://postgres:5432/orderdb
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: wholesale_db
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"
```

### **AWS ECS Configuration**
```json
{
  "family": "wholesale-ordering-system",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "1024",
  "memory": "2048",
  "executionRoleArn": "arn:aws:iam::account:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::account:role/ecsTaskRole",
  "containerDefinitions": [
    {
      "name": "customer-service",
      "image": "wholesale-ordering/customer-service:latest",
      "portMappings": [
        {
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "SPRING_PROFILES_ACTIVE",
          "value": "production"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/aws/ecs/wholesale-ordering",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "customer-service"
        }
      }
    }
  ]
}
```

### **Infrastructure as Code (Terraform)**
```hcl
# VPC and Networking
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "wholesale-ordering-vpc"
  }
}

# ECS Cluster
resource "aws_ecs_cluster" "main" {
  name = "wholesale-ordering-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# RDS PostgreSQL (Single Database)
resource "aws_db_instance" "main" {
  identifier     = "wholesale-ordering-db"
  engine         = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.medium"
  
  allocated_storage     = 100
  max_allocated_storage = 1000
  storage_encrypted     = true
  
  db_name  = "wholesale_db"
  username = "admin"
  password = var.db_password
  
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "Sun:04:00-Sun:05:00"
  
  # Enable performance insights
  performance_insights_enabled = true
  performance_insights_retention_period = 7
  
  # Enable automated backups
  backup_retention_period = 30
  delete_automated_backups = false
  
  skip_final_snapshot = false
  final_snapshot_identifier = "wholesale-ordering-final-snapshot"
  
  tags = {
    Name = "wholesale-ordering-postgres"
    Environment = "production"
  }
}

# ElastiCache Redis
resource "aws_elasticache_subnet_group" "main" {
  name       = "wholesale-ordering-cache-subnet"
  subnet_ids = aws_subnet.private[*].id
}

resource "aws_elasticache_replication_group" "main" {
  replication_group_id         = "wholesale-ordering-redis"
  description                  = "Redis cluster for wholesale ordering system"
  
  node_type                    = "cache.t3.micro"
  port                         = 6379
  parameter_group_name         = "default.redis7"
  
  num_cache_clusters           = 2
  automatic_failover_enabled   = true
  multi_az_enabled            = true
  
  subnet_group_name           = aws_elasticache_subnet_group.main.name
  security_group_ids          = [aws_security_group.elasticache.id]
  
  at_rest_encryption_enabled  = true
  transit_encryption_enabled  = true
}
```

---

## **Security Implementation**

### **Authentication & Authorization**

#### **JWT Token Structure**
```java
@Component
public class JwtTokenProvider {
    
    private final String jwtSecret = "mySecretKey";
    private final int jwtExpirationInMs = 86400000; // 24 hours
    
    public String generateToken(Authentication authentication) {
        UserPrincipal userPrincipal = (UserPrincipal) authentication.getPrincipal();
        Date expiryDate = new Date(System.currentTimeMillis() + jwtExpirationInMs);
        
        return Jwts.builder()
                .setSubject(userPrincipal.getId().toString())
                .claim("roles", userPrincipal.getAuthorities())
                .claim("customerId", userPrincipal.getCustomerId())
                .claim("storeId", userPrincipal.getStoreId())
                .setIssuedAt(new Date())
                .setExpiration(expiryDate)
                .signWith(SignatureAlgorithm.HS512, jwtSecret)
                .compact();
    }
}
```

#### **OAuth2 Resource Server Configuration**
```java
@Configuration
@EnableWebSecurity
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .cors().and()
            .sessionManagement()
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            .and()
            .csrf().disable()
            .formLogin().disable()
            .httpBasic().disable()
            .exceptionHandling()
                .authenticationEntryPoint(new RestAuthenticationEntryPoint())
            .and()
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/api/v1/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/products/**").hasAuthority("SCOPE_product:read")
                .requestMatchers(HttpMethod.POST, "/api/v1/orders/**").hasAuthority("SCOPE_order:create")
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtDecoder(jwtDecoder())
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            );
        
        return http.build();
    }
}
```

### **Data Encryption**

#### **Database Encryption**
```java
@Entity
@Table(name = "customers")
public class Customer {
    
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID customerId;
    
    @Column(name = "business_name")
    private String businessName;
    
    @Column(name = "contact_email")
    @Convert(converter = EmailEncryptionConverter.class)
    private String contactEmail;
    
    @Column(name = "phone_number")
    @Convert(converter = PhoneEncryptionConverter.class)
    private String phoneNumber;
    
    // Other fields...
}

@Converter
public class EmailEncryptionConverter implements AttributeConverter<String, String> {
    
    @Autowired
    private EncryptionService encryptionService;
    
    @Override
    public String convertToDatabaseColumn(String attribute) {
        return encryptionService.encrypt(attribute);
    }
    
    @Override
    public String convertToEntityAttribute(String dbData) {
        return encryptionService.decrypt(dbData);
    }
}
```

---

## **iPad Application Architecture**

### **Native iOS Development (Swift)**

#### **Core Architecture**
```swift
// MVVM Architecture Pattern
import UIKit
import Combine

class ProductCatalogViewModel: ObservableObject {
    @Published var products: [Product] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private let apiService: APIService
    private let cacheService: CacheService
    private var cancellables = Set<AnyCancellable>()
    
    init(apiService: APIService, cacheService: CacheService) {
        self.apiService = apiService
        self.cacheService = cacheService
    }
    
    func loadProducts() {
        isLoading = true
        
        // Try loading from cache first
        if let cachedProducts = cacheService.getCachedProducts() {
            self.products = cachedProducts
            self.isLoading = false
        }
        
        // Fetch fresh data from API
        apiService.fetchProducts()
            .receive(on: DispatchQueue.main)
            .sink(
                receiveCompletion: { completion in
                    self.isLoading = false
                    if case .failure(let error) = completion {
                        self.errorMessage = error.localizedDescription
                    }
                },
                receiveValue: { products in
                    self.products = products
                    self.cacheService.cacheProducts(products)
                }
            )
            .store(in: &cancellables)
    }
}
```

#### **Offline Capability Implementation**
```swift
import CoreData
import Network

class OfflineManager {
    static let shared = OfflineManager()
    
    private let monitor = NWPathMonitor()
    private let queue = DispatchQueue(label: "NetworkMonitor")
    
    @Published var isConnected = false
    
    init() {
        startMonitoring()
    }
    
    private func startMonitoring() {
        monitor.pathUpdateHandler = { [weak self] path in
            DispatchQueue.main.async {
                self?.isConnected = path.status == .satisfied
                if path.status == .satisfied {
                    self?.syncPendingData()
                }
            }
        }
        monitor.start(queue: queue)
    }
    
    func syncPendingData() {
        // Sync pending orders, customer updates, etc.
        SyncService.shared.syncPendingOrders()
        SyncService.shared.syncCustomerUpdates()
    }
}

// Core Data for Offline Storage
class CoreDataManager {
    static let shared = CoreDataManager()
    
    lazy var persistentContainer: NSPersistentContainer = {
        let container = NSPersistentContainer(name: "WholesaleOrdering")
        container.loadPersistentStores { _, error in
            if let error = error {
                fatalError("Core Data error: \(error)")
            }
        }
        return container
    }()
    
    var context: NSManagedObjectContext {
        return persistentContainer.viewContext
    }
    
    func saveContext() {
        if context.hasChanges {
            try? context.save()
        }
    }
}
```

---

## **API Gateway Configuration**

### **AWS API Gateway Setup**
```yaml
# OpenAPI 3.0 Specification
openapi: 3.0.0
info:
  title: Wholesale Ordering System API
  version: 1.0.0
  description: B2B Wholesale Ordering System REST API

servers:
  - url: https://api.wholesale-ordering.com/v1
    description: Production server
  - url: https://staging-api.wholesale-ordering.com/v1
    description: Staging server

security:
  - BearerAuth: []

paths:
  /customers/{customerId}:
    get:
      summary: Get customer details
      parameters:
        - name: customerId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Customer details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Customer'
        '404':
          description: Customer not found
        '401':
          description: Unauthorized

  /orders:
    post:
      summary: Create new order
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OrderRequest'
      responses:
        '201':
          description: Order created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '400':
          description: Invalid request
        '403':
          description: Credit limit exceeded or license expired

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    Customer:
      type: object
      properties:
        customerId:
          type: string
          format: uuid
        businessName:
          type: string
        contactEmail:
          type: string
          format: email
        creditLimit:
          type: number
          format: decimal
        availableCredit:
          type: number
          format: decimal
        licenseStatus:
          type: string
          enum: [VALID, EXPIRED, EXPIRING_SOON]

    OrderRequest:
      type: object
      required:
        - customerId
        - items
      properties:
        customerId:
          type: string
          format: uuid
        items:
          type: array
          items:
            $ref: '#/components/schemas/OrderItem'
        notes:
          type: string

    OrderItem:
      type: object
      required:
        - productId
        - quantity
      properties:
        productId:
          type: string
        quantity:
          type: integer
          minimum: 1
        unitPrice:
          type: number
          format: decimal
```

---

## **Monitoring & Observability**

### **Application Monitoring**
```java
// Custom Metrics with Micrometer
@Component
public class OrderMetrics {
    
    private final MeterRegistry meterRegistry;
    private final Counter orderCounter;
    private final Timer orderProcessingTimer;
    
    public OrderMetrics(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.orderCounter = Counter.builder("orders.created")
                .description("Number of orders created")
                .register(meterRegistry);
        this.orderProcessingTimer = Timer.builder("orders.processing.time")
                .description("Order processing time")
                .register(meterRegistry);
    }
    
    public void incrementOrderCount() {
        orderCounter.increment();
    }
    
    public Timer.Sample startOrderProcessingTimer() {
        return Timer.start(meterRegistry);
    }
}

// Health Check Implementation
@Component
public class DatabaseHealthIndicator implements HealthIndicator {
    
    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    @Override
    public Health health() {
        try {
            jdbcTemplate.execute("SELECT 1");
            return Health.up()
                    .withDetail("database", "Available")
                    .build();
        } catch (Exception e) {
            return Health.down()
                    .withDetail("database", "Unavailable")
                    .withException(e)
                    .build();
        }
    }
}
```

### **Logging Configuration**
```xml
<!-- logback-spring.xml -->
<configuration>
    <springProfile name="production">
        <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
                <providers>
                    <timestamp/>
                    <logLevel/>
                    <loggerName/>
                    <message/>
                    <mdc/>
                    <stackTrace/>
                </providers>
            </encoder>
        </appender>
        
        <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
            <file>logs/wholesale-ordering.log</file>
            <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
                <fileNamePattern>logs/wholesale-ordering.%d{yyyy-MM-dd}.%i.gz</fileNamePattern>
                <maxFileSize>100MB</maxFileSize>
                <maxHistory>30</maxHistory>
                <totalSizeCap>3GB</totalSizeCap>
            </rollingPolicy>
            <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
                <providers>
                    <timestamp/>
                    <logLevel/>
                    <loggerName/>
                    <message/>
                    <mdc/>
                    <stackTrace/>
                </providers>
            </encoder>
        </appender>
        
        <root level="INFO">
            <appender-ref ref="STDOUT"/>
            <appender-ref ref="FILE"/>
        </root>
    </springProfile>
</configuration>
```

### **CloudWatch Integration**
```java
// Custom CloudWatch Metrics
@Service
public class CloudWatchMetricsService {
    
    private final CloudWatchAsyncClient cloudWatchClient;
    
    public CloudWatchMetricsService() {
        this.cloudWatchClient = CloudWatchAsyncClient.builder()
                .region(Region.US_EAST_1)
                .build();
    }
    
    public void publishCustomMetric(String metricName, double value, String unit) {
        MetricDatum metricDatum = MetricDatum.builder()
                .metricName(metricName)
                .value(value)
                .unit(unit)
                .timestamp(Instant.now())
                .dimensions(
                    Dimension.builder()
                        .name("Environment")
                        .value("Production")
                        .build(),
                    Dimension.builder()
                        .name("Service")
                        .value("WholesaleOrdering")
                        .build()
                )
                .build();
        
        PutMetricDataRequest request = PutMetricDataRequest.builder()
                .namespace("WholesaleOrdering/Application")
                .metricData(metricDatum)
                .build();
        
        cloudWatchClient.putMetricData(request);
    }
    
    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {
        publishCustomMetric("OrdersCreated", 1.0, "Count");
        publishCustomMetric("OrderValue", event.getOrderTotal().doubleValue(), "None");
    }
}
```

---

## **Performance Optimization**

### **Database Optimization**

#### **Connection Pooling Configuration**
```yaml
# application-production.yml
spring:
  datasource:
    hikari:
      connection-timeout: 20000
      maximum-pool-size: 20
      minimum-idle: 5
      idle-timeout: 300000
      max-lifetime: 1200000
      leak-detection-threshold: 60000
  
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 25
        order_inserts: true
        order_updates: true
        batch_versioned_data: true
        connection:
          provider_disables_autocommit: true
    show-sql: false
    hibernate:
      ddl-auto: validate
```

#### **Database Indexing Strategy**
```sql
-- Performance Indexes
CREATE INDEX CONCURRENTLY idx_customers_license_expiry 
ON customers(license_expiry_date) 
WHERE license_expiry_date IS NOT NULL;

CREATE INDEX CONCURRENTLY idx_orders_customer_date 
ON orders(customer_id, order_date DESC);

CREATE INDEX CONCURRENTLY idx_order_items_product 
ON order_items(product_id);

CREATE INDEX CONCURRENTLY idx_customers_credit_status 
ON customers(credit_limit, (credit_limit - outstanding_balance)) 
WHERE credit_limit IS NOT NULL;

-- Partial Indexes for Active Records
CREATE INDEX CONCURRENTLY idx_orders_active 
ON orders(order_status, order_date DESC) 
WHERE order_status IN ('PENDING', 'PROCESSING');
```

### **Caching Strategy**

#### **Multi-Level Caching**
```java
@Service
@CacheConfig(cacheNames = "products")
public class ProductService {
    
    @Cacheable(key = "#categoryId")
    public List<Product> getProductsByCategory(String categoryId) {
        return productRepository.findByCategoryId(categoryId);
    }
    
    @Cacheable(key = "#productId")
    public Product getProduct(String productId) {
        return productRepository.findById(productId);
    }
    
    @CacheEvict(allEntries = true)
    public void clearProductCache() {
        // Cache invalidation for product updates
    }
}

// Redis Cache Configuration
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofHours(1))
                .serializeKeysWith(RedisSerializationContext.SerializationPair
                    .fromSerializer(new StringRedisSerializer()))
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                    .fromSerializer(new GenericJackson2JsonRedisSerializer()));
        
        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(config)
                .build();
    }
}
```

### **API Performance Optimization**

#### **Async Processing**
```java
@Service
public class OrderProcessingService {
    
    @Async("orderProcessingExecutor")
    @Retryable(value = {Exception.class}, maxAttempts = 3, backoff = @Backoff(delay = 1000))
    public CompletableFuture<Void> processOrderAsync(Order order) {
        try {
            // Heavy processing operations
            inventoryService.reserveInventory(order);
            posIntegrationService.syncOrder(order);
            billingService.generateInvoice(order);
            notificationService.sendOrderConfirmation(order);
            
            return CompletableFuture.completedFuture(null);
        } catch (Exception e) {
            log.error("Error processing order: {}", order.getId(), e);
            throw e;
        }
    }
    
    @Bean(name = "orderProcessingExecutor")
    public TaskExecutor orderProcessingExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("OrderProcessor-");
        executor.initialize();
        return executor;
    }
}
```

---

## **Testing Strategy**

### **Unit Testing**
```java
@ExtendWith(MockitoExtension.class)
class CreditManagementServiceTest {
    
    @Mock
    private CustomerRepository customerRepository;
    
    @Mock
    private OrderRepository orderRepository;
    
    @InjectMocks
    private CreditManagementService creditManagementService;
    
    @Test
    void shouldAllowOrderWhenWithinCreditLimit() {
        // Given
        Customer customer = createCustomerWithCreditLimit(BigDecimal.valueOf(10000));
        BigDecimal orderAmount = BigDecimal.valueOf(5000);
        
        when(customerRepository.findById(customer.getId())).thenReturn(Optional.of(customer));
        when(orderRepository.findOutstandingBalanceByCustomerId(customer.getId()))
                .thenReturn(BigDecimal.valueOf(2000));
        
        // When
        CreditCheckResult result = creditManagementService.checkCreditLimit(
                customer.getId(), orderAmount);
        
        // Then
        assertThat(result.isApproved()).isTrue();
        assertThat(result.getAvailableCredit()).isEqualTo(BigDecimal.valueOf(3000));
    }
    
    @Test
    void shouldBlockOrderWhenExceedingCreditLimit() {
        // Given
        Customer customer = createCustomerWithCreditLimit(BigDecimal.valueOf(10000));
        BigDecimal orderAmount = BigDecimal.valueOf(9000);
        
        when(customerRepository.findById(customer.getId())).thenReturn(Optional.of(customer));
        when(orderRepository.findOutstandingBalanceByCustomerId(customer.getId()))
                .thenReturn(BigDecimal.valueOf(5000));
        
        // When
        CreditCheckResult result = creditManagementService.checkCreditLimit(
                customer.getId(), orderAmount);
        
        // Then
        assertThat(result.isApproved()).isFalse();
        assertThat(result.getReason()).contains("Credit limit exceeded");
    }
}
```

### **Integration Testing**
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class OrderControllerIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
            .withDatabaseName("test_db")
            .withUsername("test")
            .withPassword("test");
    
    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7")
            .withExposedPorts(6379);
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Autowired
    private CustomerRepository customerRepository;
    
    @Test
    void shouldCreateOrderSuccessfully() {
        // Given
        Customer customer = createTestCustomer();
        customerRepository.save(customer);
        
        OrderRequest orderRequest = OrderRequest.builder()
                .customerId(customer.getId())
                .items(List.of(
                    OrderItemRequest.builder()
                        .productId("PROD-001")
                        .quantity(10)
                        .build()
                ))
                .build();
        
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(generateTestJwtToken(customer));
        HttpEntity<OrderRequest> request = new HttpEntity<>(orderRequest, headers);
        
        // When
        ResponseEntity<OrderResponse> response = restTemplate.exchange(
                "/api/v1/orders",
                HttpMethod.POST,
                request,
                OrderResponse.class
        );
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody().getOrderId()).isNotNull();
        assertThat(response.getBody().getStatus()).isEqualTo("PENDING");
    }
}
```

### **Load Testing**
```yaml
# k6 Load Testing Script
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  vus: 100, // 100 virtual users
  duration: '5m',
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests under 500ms
    http_req_failed: ['rate<0.1'], // Error rate under 10%
  },
};

export default function () {
  // Login and get JWT token
  let loginResponse = http.post('https://api.wholesale-ordering.com/v1/auth/login', {
    username: 'test_user',
    password: 'test_password',
  });
  
  check(loginResponse, {
    'login successful': (r) => r.status === 200,
  });
  
  let token = loginResponse.json().token;
  
  // Create order
  let orderPayload = {
    customerId: 'test-customer-id',
    items: [
      {
        productId: 'PROD-001',
        quantity: 5,
      },
    ],
  };
  
  let orderResponse = http.post(
    'https://api.wholesale-ordering.com/v1/orders',
    JSON.stringify(orderPayload),
    {
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${token}`,
      },
    }
  );
  
  check(orderResponse, {
    'order created': (r) => r.status === 201,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  
  sleep(1);
}
```

---

## **Deployment Pipeline**

### **CI/CD Configuration (GitHub Actions)**
```yaml
# .github/workflows/deploy.yml
name: Deploy Wholesale Ordering System

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test_db
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      
      redis:
        image: redis:7
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'
      
      - name: Cache Maven dependencies
        uses: actions/cache@v3
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-m2
      
      - name: Run unit tests
        run: mvn clean test
      
      - name: Run integration tests
        run: mvn verify -P integration-tests
        env:
          SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/test_db
          SPRING_REDIS_HOST: localhost
          SPRING_REDIS_PORT: 6379
      
      - name: Generate test report
        uses: dorny/test-reporter@v1
        if: success() || failure()
        with:
          name: Maven Tests
          path: target/surefire-reports/*.xml
          reporter: java-junit

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build, tag, and push image to Amazon ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: wholesale-ordering
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
      
      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster wholesale-ordering-cluster \
            --service wholesale-ordering-service \
            --force-new-deployment
```

### **Docker Configuration**
```dockerfile
# Dockerfile
FROM openjdk:17-jdk-slim AS builder

WORKDIR /app
COPY pom.xml .
COPY src ./src

RUN apt-get update && apt-get install -y maven
RUN mvn clean package -DskipTests

FROM openjdk:17-jre-slim

WORKDIR /app

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

# Copy application jar
COPY --from=builder /app/target/wholesale-ordering-*.jar app.jar

# Change ownership
RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "-Djava.security.egd=file:/dev/./urandom", "app.jar"]
```

---

## **Disaster Recovery & Business Continuity**

### **Backup Strategy**
```bash
#!/bin/bash
# Database backup script

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/postgres"
S3_BUCKET="wholesale-ordering-backups"

# Create database dump
pg_dump -h $DB_HOST -U $DB_USER -d wholesale_db > $BACKUP_DIR/wholesale_db_$DATE.sql

# Compress backup
gzip $BACKUP_DIR/wholesale_db_$DATE.sql

# Upload to S3
aws s3 cp $BACKUP_DIR/wholesale_db_$DATE.sql.gz s3://$S3_BUCKET/database/

# Cleanup local backups older than 7 days
find $BACKUP_DIR -name "*.sql.gz" -mtime +7 -delete

# Verify backup integrity
aws s3api head-object --bucket $S3_BUCKET --key database/wholesale_db_$DATE.sql.gz
```

### **Monitoring & Alerting**
```yaml
# CloudWatch Alarms (Terraform)
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "wholesale-ordering-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/ECS"
  period              = "60"
  statistic           = "Average"
  threshold           = "80"
  alarm_description   = "This metric monitors ECS CPU utilization"
  alarm_actions       = [aws_sns_topic.alerts.arn]

  dimensions = {
    ServiceName = "wholesale-ordering-service"
    ClusterName = "wholesale-ordering-cluster"
  }
}

resource "aws_cloudwatch_metric_alarm" "database_connections" {
  alarm_name          = "wholesale-ordering-db-connections"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "DatabaseConnections"
  namespace           = "AWS/RDS"
  period              = "60"
  statistic           = "Average"
  threshold           = "80"
  alarm_description   = "This metric monitors RDS connection count"
  alarm_actions       = [aws_sns_topic.alerts.arn]

  dimensions = {
    DBInstanceIdentifier = "wholesale-ordering-db"
  }
}
```

---

**Next:** [Development Phases](Development-Phases) - Project timeline and implementation roadmap