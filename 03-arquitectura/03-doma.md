### 3.6 DOMA: Dominios Autónomos con Gateway Interno

Se adopta **DOMA** (Domain-Oriented Microservice Architecture) con una diferencia clave: **el Gateway NO es una capa separada, sino parte integral de cada dominio**. Cada dominio es una unidad autónoma que incluye su propio gateway, servicios, base de datos y publicador de eventos.

#### Anatomía de un Dominio Autónomo

```mermaid
graph TB
    subgraph PAYMENTS["DOMINIO: PAYMENTS"]
        subgraph GW["Payments Gateway /api/v1/payments/*"]
            GW_FEAT["Rate Limiting / Auth Validation<br/>Request Routing / Circuit Breaker"]
        end

        subgraph SERVICES["Servicios Internos"]
            TRANSFER["Transfer Service<br/>P2P, Bank transfers, Refunds"]
            RULES["Payment Rules<br/>Limits, Validations"]
        end

        subgraph EVENTS["Event Publisher"]
            PUBLISHER["Event Publisher"]
        end

        subgraph STORAGE["Persistencia"]
            DB[("PostgreSQL<br/>payments schema")]
            CACHE[("Redis Cluster<br/>cache, rate limits")]
        end

        GW --> TRANSFER
        GW --> RULES
        TRANSFER --> PUBLISHER
        TRANSFER --> DB
        TRANSFER --> CACHE
    end

    KAFKA[["Apache Kafka"]]
    PUBLISHER -->|"PaymentCreated<br/>PaymentCompleted<br/>PaymentFailed"| KAFKA

    style PAYMENTS fill:#fef9e7,stroke:#e74c3c,stroke-width:3px
    style GW fill:#3498db,stroke:#2980b9,color:#fff
    style TRANSFER fill:#27ae60,stroke:#1e8449,color:#fff
    style RULES fill:#27ae60,stroke:#1e8449,color:#fff
    style PUBLISHER fill:#9b59b6,stroke:#8e44ad,color:#fff
    style DB fill:#e67e22,stroke:#d35400,color:#fff
    style CACHE fill:#e74c3c,stroke:#c0392b,color:#fff
    style KAFKA fill:#2c3e50,stroke:#1a252f,color:#fff
```

**Componentes del Dominio:**

| Componente | Responsabilidad |
|------------|-----------------|
| **Payments Gateway** | Único punto de entrada; rate limiting, auth, routing, circuit breaker |
| **Transfer Service** | Lógica de negocio: transferencias P2P, bancarias, reembolsos |
| **Payment Rules** | Motor de reglas: límites, validaciones, reglas de negocio |
| **Event Publisher** | Publica eventos de dominio a Kafka |
| **PostgreSQL** | Persistencia principal: transacciones, métodos de pago, reglas |
| **Redis** | Cache: estado de pagos, rate limits, idempotency keys |

#### Arquitectura de Alto Nivel - Vista Completa

```mermaid
graph TB
    subgraph PRESENTACION["Capa 0: Presentacion"]
        direction LR
        WEB["Web App"]
        MOBILE["Mobile App"]
        BFF["BFF GraphQL"]
        APIGW["API Gateway Kong"]
    end

    subgraph CORE["Capa 1: Core Business"]
        direction LR
        PAYMENTS["Payments Domain"]
        ACCOUNTS["Accounts Domain"]
        DISPERSION["Dispersion Domain"]
        ANTIFRAUDE["Antifraude"]
        JURIDICO["Juridico"]
    end

    subgraph SUPPORTING["Capa 2: Supporting Business"]
        MARKETPLACE["Marketplace + Microkernel"]
    end

    subgraph PLATFORM["Capa 3: Platform"]
        direction LR
        KAFKA["Apache Kafka"]
        SECURITY["Seguridad"]
        OBSERVABILITY["Observabilidad"]
        S3["S3 Buckets"]
    end

    subgraph EXTERNAL["Sistemas Externos"]
        direction LR
        BANCOS["Bancos Filiales"]
        ACH["ACH Colombia"]
        PSP["PSE DRUO ApplePay"]
        SUPERFINANCIERA["Superintendencia"]
    end

    WEB --> APIGW
    MOBILE --> APIGW
    BFF --> APIGW

    APIGW --> PAYMENTS
    APIGW --> ACCOUNTS
    APIGW --> DISPERSION
    APIGW --> MARKETPLACE

    PAYMENTS --> KAFKA
    ACCOUNTS --> KAFKA
    DISPERSION --> KAFKA

    KAFKA --> ANTIFRAUDE
    KAFKA --> JURIDICO

    JURIDICO --> S3

    MARKETPLACE --> BANCOS
    MARKETPLACE --> ACH
    MARKETPLACE --> PSP

    JURIDICO --> SUPERFINANCIERA

    style PRESENTACION fill:#3498db,stroke:#2980b9,color:#fff
    style CORE fill:#e74c3c,stroke:#c0392b,color:#fff
    style SUPPORTING fill:#f39c12,stroke:#d68910,color:#fff
    style PLATFORM fill:#9b59b6,stroke:#8e44ad,color:#fff
    style EXTERNAL fill:#95a5a6,stroke:#7f8c8d,color:#fff
```

#### Detalle por Capa con Patrones Arquitectónicos

---

#### CAPA 1: Core Business - Dominios con sus Patrones

##### Dominio: PAYMENTS (CQRS + Event Sourcing + Hexagonal)

```mermaid
graph TB
    subgraph PAYMENTS["PAYMENTS DOMAIN - /api/v1/payments"]
        PAY_GW["Payments Gateway"]
        TRANSFER["Transfer Service"]
        RULES["Payment Rules"]
        EVENTSOURCE[("Event Store")]
        PROJECTIONS["Read Projections"]
        PAY_DB[("PostgreSQL")]
        PAY_CACHE[("Redis Cache")]
        PAY_EVENTS["Event Publisher"]

        subgraph HEXAGONAL["Ports and Adapters"]
            PORT_BANK["Port: BankGateway"]
            PORT_PSP["Port: PSPGateway"]
        end

        PAY_GW --> TRANSFER
        PAY_GW --> RULES
        TRANSFER --> EVENTSOURCE
        EVENTSOURCE --> PROJECTIONS
        PROJECTIONS --> PAY_DB
        TRANSFER --> PAY_CACHE
        TRANSFER --> PAY_EVENTS
        TRANSFER --> PORT_BANK
        TRANSFER --> PORT_PSP
    end

    style PAYMENTS fill:#fef9e7,stroke:#e74c3c,stroke-width:2px
    style HEXAGONAL fill:#ecf0f1,stroke:#bdc3c7
```

| Componente | Patrón | Función |
|------------|--------|---------|
| **Payments Gateway** | DOMA | Único punto de entrada al dominio |
| **Transfer Service** | Hexagonal | Lógica de negocio aislada del infra |
| **Event Store** | Event Sourcing | Persistencia inmutable de eventos |
| **Read Projections** | CQRS | Modelos optimizados para lectura |
| **Port: BankGateway** | Hexagonal | Contrato para adaptadores de bancos |

##### Dominio: ACCOUNTS (Microservicios + Event-Driven)

```mermaid
graph TB
    subgraph ACCOUNTS["ACCOUNTS DOMAIN - /api/v1/accounts"]
        ACC_GW["Accounts Gateway"]
        ACC_CORE["Account Core"]
        WALLET["Wallet Service"]
        BALANCE["Balance Service"]
        ACC_DB[("PostgreSQL accounts")]
        ACC_CACHE[("Redis Balance Cache")]
        ACC_EVENTS["Event Publisher"]

        ACC_GW --> ACC_CORE
        ACC_GW --> WALLET
        ACC_GW --> BALANCE
        ACC_CORE --> ACC_DB
        BALANCE --> ACC_CACHE
        ACC_CORE --> ACC_EVENTS
        WALLET --> ACC_EVENTS
    end

    style ACCOUNTS fill:#fef9e7,stroke:#27ae60,stroke-width:2px
```

##### Dominio: DISPERSIÓN (Serverless + Event-Driven)

```mermaid
graph TB
    subgraph DISPERSION["DISPERSION DOMAIN - /api/v1/payroll"]
        DISP_GW["Dispersion Gateway"]
        SCHEDULE["Schedule Service"]
        DISP_DB[("PostgreSQL payroll")]
        SQS["SQS Queue"]
        S3_PAYROLL[("S3 Payroll Files")]
        DISP_EVENTS["Event Publisher"]

        subgraph SERVERLESS["AWS Lambda - Serverless"]
            LAMBDA_BATCH["Batch Processor Lambda"]
            LAMBDA_VALIDATE["Validate Employees Lambda"]
            LAMBDA_NOTIFY["Notification Lambda"]
        end

        DISP_GW --> SCHEDULE
        SCHEDULE --> DISP_DB
        SCHEDULE --> SQS
        SQS --> LAMBDA_BATCH
        LAMBDA_BATCH --> LAMBDA_VALIDATE
        LAMBDA_BATCH --> S3_PAYROLL
        LAMBDA_BATCH --> DISP_EVENTS
        LAMBDA_VALIDATE --> LAMBDA_NOTIFY
    end

    style DISPERSION fill:#fef9e7,stroke:#3498db,stroke-width:2px
    style SERVERLESS fill:#ffeaa7,stroke:#fdcb6e
```

| Componente | Patrón | Función |
|------------|--------|---------|
| **Schedule Service** | Microservicio | Programa pagos de nómina |
| **SQS Queue** | Event-Driven | Desacopla trigger de procesamiento |
| **Batch Processor Lambda** | Serverless | Procesa 30K pagos, escala automático |
| **S3 Payroll Files** | Storage | Archivos CSV/Excel de nómina |
| **Validate Employees Lambda** | Serverless | Valida empleados activos |

##### Dominio: ANTIFRAUDE (Event Consumer + ML)

```mermaid
graph TB
    subgraph ANTIFRAUDE["ANTIFRAUDE DOMAIN - Event Consumer"]
        KAFKA_CONSUMER["Kafka Consumer"]
        FRAUD_ENGINE["Fraud Detection Engine"]
        ML_MODEL["ML Model SageMaker"]
        RULES_ENGINE["Rules Engine"]
        FRAUD_DB[("PostgreSQL fraud")]
        FRAUD_ALERTS["Alert Publisher"]

        KAFKA_CONSUMER --> FRAUD_ENGINE
        FRAUD_ENGINE --> ML_MODEL
        FRAUD_ENGINE --> RULES_ENGINE
        FRAUD_ENGINE --> FRAUD_DB
        FRAUD_ENGINE --> FRAUD_ALERTS
    end

    style ANTIFRAUDE fill:#fef9e7,stroke:#9b59b6,stroke-width:2px
```

##### Dominio: JURÍDICO/COMPLIANCE (Event Consumer + Reportes + S3)

```mermaid
graph TB
    subgraph JURIDICO["JURIDICO DOMAIN - Event Consumer"]
        KAFKA_CONSUMER_LEGAL["Kafka Consumer"]
        COMPLIANCE_ENGINE["Compliance Engine"]
        REPORT_GENERATOR["Report Generator"]
        LEGAL_DB[("PostgreSQL compliance")]

        subgraph STORAGE["Almacenamiento de Reportes"]
            S3_REPORTS[("S3 Reports Bucket")]
            S3_QUARTERLY[("S3 Extractos Trimestrales")]
            S3_SUPERFINANCIERA[("S3 Reportes Semestrales")]
        end

        subgraph DELIVERY["Entrega de Reportes"]
            SFTP["SFTP Superfinanciera"]
            EMAIL["Email Bancos"]
        end

        KAFKA_CONSUMER_LEGAL --> COMPLIANCE_ENGINE
        COMPLIANCE_ENGINE --> LEGAL_DB
        COMPLIANCE_ENGINE --> REPORT_GENERATOR
        REPORT_GENERATOR --> S3_REPORTS
        REPORT_GENERATOR --> S3_QUARTERLY
        REPORT_GENERATOR --> S3_SUPERFINANCIERA
        S3_SUPERFINANCIERA --> SFTP
        S3_QUARTERLY --> EMAIL
    end

    style JURIDICO fill:#fef9e7,stroke:#8e44ad,stroke-width:2px
    style STORAGE fill:#dfe6e9,stroke:#b2bec3
    style DELIVERY fill:#dfe6e9,stroke:#b2bec3
```

| Componente | Función | Formato Salida |
|------------|---------|----------------|
| **S3 Reports Bucket** | Reportes internos de auditoría | JSON, Parquet |
| **S3 Extractos Trimestrales** | Extractos para bancos filiales | PDF, CSV |
| **S3 Reportes Semestrales** | Reportes para Superintendencia Financiera | XML (formato regulatorio) |
| **SFTP** | Entrega a Superfinanciera | Transmisión segura |

---

#### CAPA 2: Supporting Business - Marketplace con Microkernel

```mermaid
graph TB
    subgraph MARKETPLACE["MARKETPLACE DOMAIN - /api/v1/marketplace"]
        MKT_GW["Marketplace Gateway"]
        CATALOG["Service Catalog"]
        BILLING["Billing Service"]
        MKT_DB[("PostgreSQL marketplace")]

        subgraph MICROKERNEL["MICROKERNEL - Plugin Architecture"]
            PLUGIN_CORE["Plugin Core Engine"]
            PLUGIN_REGISTRY[("Plugin Registry")]
            PLUGIN_LOADER["Hot Plugin Loader"]
            PLUGIN_SANDBOX["Plugin Sandbox"]
        end

        subgraph PLUGINS["Plugins Registrados"]
            PLUGIN_BANCOLOMBIA["Adapter Bancolombia"]
            PLUGIN_DAVIVIENDA["Adapter Davivienda"]
            PLUGIN_ACH["Adapter ACH"]
            PLUGIN_PSE["Adapter PSE"]
            PLUGIN_DRUO["Adapter DRUO"]
            PLUGIN_EPM["Plugin EPM Tercero"]
            PLUGIN_MOVISTAR["Plugin Movistar Tercero"]
        end

        MKT_GW --> CATALOG
        MKT_GW --> BILLING
        CATALOG --> PLUGIN_CORE
        PLUGIN_CORE --> PLUGIN_REGISTRY
        PLUGIN_CORE --> PLUGIN_LOADER
        PLUGIN_LOADER --> PLUGIN_SANDBOX

        PLUGIN_SANDBOX --> PLUGIN_BANCOLOMBIA
        PLUGIN_SANDBOX --> PLUGIN_DAVIVIENDA
        PLUGIN_SANDBOX --> PLUGIN_ACH
        PLUGIN_SANDBOX --> PLUGIN_PSE
        PLUGIN_SANDBOX --> PLUGIN_DRUO
        PLUGIN_SANDBOX --> PLUGIN_EPM
        PLUGIN_SANDBOX --> PLUGIN_MOVISTAR

        BILLING --> MKT_DB
    end

    style MARKETPLACE fill:#fef9e7,stroke:#f39c12,stroke-width:2px
    style MICROKERNEL fill:#ffeaa7,stroke:#fdcb6e
    style PLUGINS fill:#dfe6e9,stroke:#b2bec3
```

| Componente Microkernel | Función |
|------------------------|---------|
| **Plugin Core Engine** | Orquesta ejecución de plugins, gestiona lifecycle |
| **Plugin Registry** | Catálogo de plugins disponibles y sus versiones |
| **Hot Plugin Loader** | Carga/descarga plugins sin downtime |
| **Plugin Sandbox** | Aislamiento de recursos por plugin (CPU, memoria, timeouts) |
| **Adapters (Bancolombia, etc.)** | Plugins desarrollados por Empresa X |
| **Plugins Terceros (EPM, etc.)** | Plugins desarrollados por terceros con SDK |

---

#### CAPA 3: Platform - Servicios Transversales

```mermaid
graph TB
    subgraph PLATFORM["PLATFORM LAYER - Servicios Transversales"]
        subgraph MESSAGING["Mensajeria"]
            KAFKA_PLAT["Apache Kafka"]
            SCHEMA_REGISTRY["Schema Registry"]
            KAFKA_CONNECT["Kafka Connect"]
        end

        subgraph SECURITY_PLAT["Seguridad"]
            KEYCLOAK["Keycloak IdP"]
            VAULT["HashiCorp Vault"]
            WAF["AWS WAF"]
        end

        subgraph OBSERVABILITY_PLAT["Observabilidad"]
            PROMETHEUS["Prometheus"]
            GRAFANA["Grafana"]
            JAEGER["Jaeger Tracing"]
            ELK["ELK Stack"]
        end

        subgraph CONFIG["Configuracion"]
            CONSUL["Consul Config"]
            FEATURE_FLAGS["LaunchDarkly"]
        end

        subgraph STORAGE_PLAT["Storage Compartido"]
            S3_SHARED[("S3 Shared Buckets")]
            RDS[("RDS PostgreSQL")]
            ELASTICACHE[("ElastiCache Redis")]
        end
    end

    style PLATFORM fill:#9b59b6,stroke:#8e44ad,color:#fff
    style MESSAGING fill:#dfe6e9,stroke:#b2bec3
    style SECURITY_PLAT fill:#dfe6e9,stroke:#b2bec3
    style OBSERVABILITY_PLAT fill:#dfe6e9,stroke:#b2bec3
    style CONFIG fill:#dfe6e9,stroke:#b2bec3
    style STORAGE_PLAT fill:#dfe6e9,stroke:#b2bec3
```

---

#### Resumen: Patrones por Capa y Dominio

| Capa | Dominio | Patrones Aplicados | Infraestructura Clave |
|------|---------|-------------------|----------------------|
| **Core** | Payments | CQRS, Event Sourcing, Hexagonal | Event Store, PostgreSQL, Redis |
| **Core** | Accounts | Microservicios, Event-Driven | PostgreSQL, Redis, Kafka |
| **Core** | Dispersión | **Serverless**, Event-Driven | Lambda, SQS, **S3** |
| **Core** | Antifraude | Event Consumer, ML | SageMaker, Kafka, PostgreSQL |
| **Core** | Jurídico | Event Consumer, Batch | **S3 Buckets**, SFTP |
| **Support** | Marketplace | **Microkernel**, Hexagonal | Plugin Engine, Registry, Sandbox |
| **Platform** | - | Shared Services | Kafka, Keycloak, Vault, S3 |

#### Flujo de Reporte a Superintendencia (Serverless + S3)

```mermaid
sequenceDiagram
    participant SCHEDULER as EventBridge Scheduler
    participant LAMBDA as Report Generator Lambda
    participant KAFKA as Kafka (eventos históricos)
    participant S3 as S3 Bucket
    participant SFTP as SFTP Superfinanciera

    Note over SCHEDULER: Trigger semestral (Jun 30, Dic 31)
    SCHEDULER->>LAMBDA: Trigger reporte semestral

    LAMBDA->>KAFKA: Replay eventos del período
    KAFKA-->>LAMBDA: Stream de transacciones

    LAMBDA->>LAMBDA: Consolidar y formatear XML
    LAMBDA->>S3: PUT reporte_2024_S1.xml

    S3->>SFTP: Sync automático
    SFTP-->>S3: Confirmación entrega

    LAMBDA->>KAFKA: Publish ReportDelivered event
```
