## 5. Diagramas C4

### 5.1 Nivel 1: Diagrama de Contexto

```mermaid
C4Context
 title Nivel 1 - Diagrama de Contexto: Plataforma de Interoperabilidad Bancaria (Empresa X)

 %% ==================== ACTORES / USUARIOS ====================
 Boundary(actores, "Actores / Usuarios") {
 Person(personaNatural, "Persona Natural", "Consulta saldos en múltiples bancos. Transfiere fondos entre cuentas. Gestiona billetera digital. Paga a terceros.")
 Person(empresaAfiliada, "Empresa Afiliada", "Paga nómina individual y masiva (20K-30K tx). Pagos programados o manuales a empleados activos.")
 Person(admin, "Admin / Auditor", "Administra configuraciones y reportes. Gestiona integraciones. Supervisa listas y reportes de cumplimiento.")
 }

 %% ==================== SISTEMA PRINCIPAL ====================
 Boundary(sistema, "Sistema Principal") {
 System(empresaX, "Plataforma de Interoperabilidad Bancaria - Empresa X", "Centraliza transferencias entre bancos. Provee billetera digital. Pagos masivos a empleados. Pagos a terceros. Multiplataforma: web, móvil y tablet.")
 }

 %% ==================== SISTEMAS EXTERNOS / INTEGRACIONES ====================
 Boundary(integraciones, "Sistemas Externos / Integraciones") {
 System_Ext(bancos, "Bancos Afiliados", "Proveen carga masiva de usuarios y sincronización diaria de datos de clientes.")
 System_Ext(ach, "Sistema ACH", "Verifica y autoriza transferencias a bancos no afiliados y cuentas internacionales.")
 System_Ext(pasarelas, "Pasarelas de Pago", "PSE, DRUO, Apple Pay. Procesan pagos desde billetera digital hacia terceros.")
 System_Ext(terceros, "Terceros / Aliados", "APIs de servicios públicos, facturas, impuestos, transporte. Integración a demanda.")
 System_Ext(apisEmpresas, "APIs de Empresas", "Exponen servicios para consultar empleados activos y confirmar pagos de nómina.")
 System_Ext(superfinanciera, "Superintendencia Financiera", "Ente regulador. Recibe reporte semestral de todos los movimientos del sistema.")
 }

 %% ==================== RELACIONES: ACTORES → SISTEMA ====================
 Rel(personaNatural, empresaX, "Consulta saldos / Transfiere fondos / Paga servicios")
 Rel(empresaAfiliada, empresaX, "Programa y ejecuta pagos de nómina")
 Rel(admin, empresaX, "Configura plataforma / Monitorea / Audita")

 %% ==================== RELACIONES: SISTEMA ↔ INTEGRACIONES ====================
 Rel(empresaX, bancos, "Envía extractos trimestrales / Refleja transacciones entre filiales")
 Rel(bancos, empresaX, "Carga masiva de usuarios / Sincronización diaria de datos")

 Rel(empresaX, ach, "Solicita verificación de transferencias no filiales e internacionales")
 Rel(ach, empresaX, "Responde aprobación o rechazo de transferencia")

 Rel(empresaX, pasarelas, "Solicita procesamiento de pagos a terceros")
 Rel(pasarelas, empresaX, "Confirma resultado del pago")

 Rel(empresaX, terceros, "Envía solicitudes de pago de servicios")
 Rel(terceros, empresaX, "Confirma recepción del pago")

 Rel(empresaX, apisEmpresas, "Solicita información de empleados / Ejecuta pago")
 Rel(apisEmpresas, empresaX, "Retorna empleados activos / Confirma pago")

 Rel(empresaX, superfinanciera, "Envía reporte semestral de movimientos")

 UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### 5.2 Nivel 2: Diagrama de Contenedores

```mermaid
graph TB
 subgraph "Clientes"
 WEB[" Web App<br/>[React/Vue]"]
 MOBILE[" Mobile App<br/>[React Native/Flutter]"]
 end

 subgraph "API Layer"
 APIGW[" API Gateway<br/>[Kong/AWS API GW]"]
 BFF_WEB[" BFF Web<br/>[Node.js]"]
 BFF_MOBILE[" BFF Mobile<br/>[Node.js]"]
 end

 subgraph "Servicios Core"
 AUTH[" Auth Service<br/>[Java/Spring]"]
 ACCOUNT[" Account Service<br/>[Java/Spring]"]
 TX[" Transaction Service<br/>[Java/Spring]"]
 WALLET[" Wallet Service<br/>[Java/Spring]"]
 end

 subgraph "Servicios de Soporte"
 NOTIF[" Notification Service<br/>[Node.js]"]
 AUDIT[" Audit Service<br/>[Java/Spring]"]
 FRAUD[" Fraud Detection<br/>[Python/ML]"]
 end

 subgraph "Microkernel - Plugin Engine"
 PLUGIN_CORE[" Integration Core<br/>[Java/Spring]"]
 PLUGIN_REG[" Plugin Registry<br/>[etcd/Consul]"]
 subgraph "Plugins Internos"
 P_BANK[" Bank Plugin"]
 P_ACH[" ACH Plugin"]
 P_PSE[" PSE Plugin"]
 end
 subgraph "Plugins Externos"
 P_APPLE[" Apple Pay Plugin"]
 P_DRUO[" DRUO Plugin"]
 P_THIRD[" Third Party Plugins"]
 end
 end

 subgraph "Serverless - Batch Processing"
 LAMBDA_BULK[" fn-bulk-load<br/>[AWS Lambda]"]
 LAMBDA_SYNC[" fn-daily-sync<br/>[AWS Lambda]"]
 LAMBDA_PAYROLL[" fn-payroll-batch<br/>[AWS Lambda]"]
 LAMBDA_REPORT[" fn-reports<br/>[AWS Lambda]"]
 STEP_FN[" Step Functions<br/>[Orchestrator]"]
 end

 subgraph "Event Backbone"
 KAFKA[[" Apache Kafka<br/>[Event Streaming]"]]
 SQS[[" SQS<br/>[Queue/DLQ]"]]
 end

 subgraph "Data Stores"
 PGMASTER[(" PostgreSQL<br/>[Transactional]")]
 MONGO[(" MongoDB<br/>[Documents]")]
 REDIS[(" Redis<br/>[Cache]")]
 ES[(" Elasticsearch<br/>[Search/Logs]")]
 S3[(" S3<br/>[Files/Reports]")]
 end

 WEB --> APIGW
 MOBILE --> APIGW
 APIGW --> BFF_WEB
 APIGW --> BFF_MOBILE
 APIGW --> AUTH

 BFF_WEB --> ACCOUNT
 BFF_WEB --> TX
 BFF_WEB --> WALLET
 BFF_MOBILE --> ACCOUNT
 BFF_MOBILE --> TX
 BFF_MOBILE --> WALLET

 ACCOUNT --> PGMASTER
 TX --> PGMASTER
 WALLET --> PGMASTER

 TX --> KAFKA
 WALLET --> KAFKA

 KAFKA --> AUDIT
 KAFKA --> FRAUD
 KAFKA --> NOTIF
 KAFKA --> SQS

 AUDIT --> MONGO
 AUDIT --> ES
 FRAUD --> REDIS

 TX --> PLUGIN_CORE
 WALLET --> PLUGIN_CORE
 PLUGIN_CORE --> PLUGIN_REG
 PLUGIN_CORE --> P_BANK
 PLUGIN_CORE --> P_ACH
 PLUGIN_CORE --> P_PSE
 PLUGIN_CORE --> P_APPLE
 PLUGIN_CORE --> P_DRUO
 PLUGIN_CORE --> P_THIRD

 S3 --> LAMBDA_BULK
 STEP_FN --> LAMBDA_SYNC
 STEP_FN --> LAMBDA_PAYROLL
 STEP_FN --> LAMBDA_REPORT
 SQS --> LAMBDA_PAYROLL
 LAMBDA_BULK --> PGMASTER
 LAMBDA_SYNC --> PGMASTER
 LAMBDA_PAYROLL --> PGMASTER
 LAMBDA_REPORT --> S3

 style KAFKA fill:#e6522c,stroke:#b8421f,color:#fff
 style APIGW fill:#1168bd,stroke:#0b4884,color:#fff
 style PLUGIN_CORE fill:#9b59b6,stroke:#8e44ad,color:#fff
 style LAMBDA_BULK fill:#ff9900,stroke:#cc7a00,color:#fff
 style LAMBDA_SYNC fill:#ff9900,stroke:#cc7a00,color:#fff
 style LAMBDA_PAYROLL fill:#ff9900,stroke:#cc7a00,color:#fff
 style LAMBDA_REPORT fill:#ff9900,stroke:#cc7a00,color:#fff
 style STEP_FN fill:#ff9900,stroke:#cc7a00,color:#fff
```

### 5.3 Nivel 3: Diagrama de Componentes - Transaction Service

```mermaid
graph TB
 subgraph "Transaction Service"
 subgraph "API Layer"
 CTRL[" Transaction Controller<br/>[REST API]"]
 VALID[" Request Validator"]
 end

 subgraph "Application Layer"
 CMD_H[" Command Handlers"]
 QRY_H[" Query Handlers"]
 SAGA[" Saga Orchestrator"]
 end

 subgraph "Domain Layer"
 TX_AGG[" Transaction Aggregate"]
 TX_SVC[" Transaction Domain Service"]
 RULES[" Business Rules Engine"]
 end

 subgraph "Infrastructure Layer"
 REPO[" Transaction Repository"]
 EVT_PUB[" Event Publisher"]
 EVT_STORE[" Event Store"]
 CACHE[" Cache Manager"]
 end

 subgraph "Integration Layer"
 BANK_CL[" Bank Client"]
 ACH_CL[" ACH Client"]
 end
 end

 CTRL --> VALID
 VALID --> CMD_H
 VALID --> QRY_H

 CMD_H --> TX_AGG
 CMD_H --> SAGA
 QRY_H --> REPO
 QRY_H --> CACHE

 TX_AGG --> TX_SVC
 TX_SVC --> RULES
 TX_AGG --> EVT_PUB

 SAGA --> BANK_CL
 SAGA --> ACH_CL

 REPO --> EVT_STORE
 EVT_PUB --> KAFKA[["Kafka"]]
```

### 5.4 Nivel 3: Diagrama de Componentes - Plugin Engine (Microkernel)

```mermaid
graph TB
 subgraph "Plugin Engine Service"
 subgraph "API Layer"
 PLUGIN_API[" Plugin API<br/>[REST/gRPC]"]
 ADMIN_API[" Admin API<br/>[REST]"]
 end

 subgraph "Core Layer"
 ROUTER[" Request Router"]
 EXECUTOR[" Plugin Executor"]
 LIFECYCLE[" Lifecycle Manager"]
 end

 subgraph "Plugin Management"
 REGISTRY[" Plugin Registry"]
 LOADER[" Plugin Loader"]
 VALIDATOR[" Contract Validator"]
 HEALTH[" Health Monitor"]
 end

 subgraph "Isolation Layer"
 SANDBOX[" Sandbox Manager"]
 RESOURCE[" Resource Limiter"]
 TIMEOUT["Timeout Handler"]
 end

 subgraph "Infrastructure"
 CONSUL[" Consul Client"]
 METRICS[" Metrics Publisher"]
 CIRCUIT[" Circuit Breaker"]
 end
 end

 subgraph "External"
 CONSUL_SVC[("Consul Registry")]
 PLUGINS[("Plugin Containers")]
 PROM[("Prometheus")]
 end

 PLUGIN_API --> ROUTER
 ADMIN_API --> LIFECYCLE
 ADMIN_API --> REGISTRY

 ROUTER --> EXECUTOR
 EXECUTOR --> SANDBOX
 SANDBOX --> PLUGINS

 LIFECYCLE --> LOADER
 LOADER --> VALIDATOR
 VALIDATOR --> REGISTRY

 REGISTRY --> CONSUL
 CONSUL --> CONSUL_SVC

 HEALTH --> REGISTRY
 HEALTH --> CIRCUIT

 SANDBOX --> RESOURCE
 SANDBOX --> TIMEOUT

 EXECUTOR --> METRICS
 METRICS --> PROM

 style SANDBOX fill:#9b59b6,stroke:#8e44ad,color:#fff
 style EXECUTOR fill:#9b59b6,stroke:#8e44ad,color:#fff
 style REGISTRY fill:#3498db,stroke:#2980b9,color:#fff
```

#### Componentes del Plugin Engine

| Componente | Responsabilidad |
|------------|-----------------|
| **Request Router** | Enruta requests al plugin correcto basado en tipo de integración |
| **Plugin Executor** | Ejecuta la lógica del plugin dentro del sandbox |
| **Lifecycle Manager** | Gestiona estados: register, activate, deactivate, retire |
| **Plugin Registry** | Mantiene catálogo de plugins, versiones y configuraciones |
| **Plugin Loader** | Carga dinámica de plugins desde repositorio/container |
| **Contract Validator** | Valida que plugins implementen interfaces requeridas |
| **Sandbox Manager** | Aislamiento de ejecución usando containers/gVisor |
| **Resource Limiter** | Límites de CPU, memoria, conexiones por plugin |
| **Health Monitor** | Monitoreo continuo de salud de plugins |
| **Circuit Breaker** | Protección contra plugins fallidos |

### 5.5 Nivel 3: Diagrama de Componentes - Account Domain

```mermaid
graph TB
 subgraph "Account Domain Gateway"
 ACC_GW[" Account Gateway<br/>[REST API]"]
 end

 subgraph "Account Core Service"
 subgraph "API Layer"
 ACC_CTRL[" Account Controller"]
 WALLET_CTRL[" Wallet Controller"]
 end

 subgraph "Application Layer"
 ACC_CMD[" Account Commands"]
 ACC_QRY[" Account Queries"]
 WALLET_CMD[" Wallet Commands"]
 WALLET_QRY[" Wallet Queries"]
 end

 subgraph "Domain Layer"
 ACC_AGG[" Account Aggregate"]
 WALLET_AGG[" Wallet Aggregate"]
 BAL_SVC[" Balance Service"]
 RULES[" Account Rules"]
 end

 subgraph "Infrastructure Layer"
 ACC_REPO[" Account Repository"]
 WALLET_REPO[" Wallet Repository"]
 EVT_PUB[" Event Publisher"]
 CACHE[" Balance Cache"]
 end
 end

 subgraph "Balance Service"
 BAL_API[" Balance API"]
 BAL_CALC[" Balance Calculator"]
 BAL_CACHE[" Redis Cache"]
 end

 subgraph "Data Stores"
 PG[(" PostgreSQL")]
 REDIS[(" Redis")]
 KAFKA[[" Kafka"]]
 end

 ACC_GW --> ACC_CTRL
 ACC_GW --> WALLET_CTRL
 ACC_GW --> BAL_API

 ACC_CTRL --> ACC_CMD
 ACC_CTRL --> ACC_QRY
 WALLET_CTRL --> WALLET_CMD
 WALLET_CTRL --> WALLET_QRY

 ACC_CMD --> ACC_AGG
 WALLET_CMD --> WALLET_AGG
 ACC_AGG --> RULES
 WALLET_AGG --> RULES
 ACC_AGG --> BAL_SVC
 WALLET_AGG --> BAL_SVC

 ACC_AGG --> EVT_PUB
 WALLET_AGG --> EVT_PUB

 ACC_QRY --> ACC_REPO
 ACC_QRY --> CACHE
 WALLET_QRY --> WALLET_REPO

 ACC_REPO --> PG
 WALLET_REPO --> PG
 EVT_PUB --> KAFKA
 CACHE --> REDIS

 BAL_API --> BAL_CALC
 BAL_CALC --> BAL_CACHE
 BAL_CACHE --> REDIS

 style ACC_GW fill:#3498db,stroke:#2980b9,color:#fff
 style ACC_AGG fill:#27ae60,stroke:#1e8449,color:#fff
 style WALLET_AGG fill:#27ae60,stroke:#1e8449,color:#fff
```

#### Componentes del Account Domain

| Componente | Responsabilidad |
|------------|-----------------|
| **Account Gateway** | Punto de entrada único al dominio, expone API pública |
| **Account Aggregate** | Entidad raíz para cuentas bancarias, reglas de negocio |
| **Wallet Aggregate** | Entidad raíz para billeteras digitales de Empresa X |
| **Balance Service** | Cálculo y caché de saldos en tiempo real |
| **Account Rules** | Validaciones de negocio (límites, restricciones, estados) |
| **Balance Cache** | Caché de saldos en Redis para consultas rápidas |
| **Event Publisher** | Publica eventos de dominio (AccountDebited, WalletCredited, etc.) |

#### Operaciones Principales

| Operación | Flujo |
|-----------|-------|
| **Consultar saldo** | Gateway → Balance API → Redis Cache (hit) o PostgreSQL (miss) |
| **Debitar cuenta** | Gateway → Command → Aggregate → Validar → Persistir → Publicar evento |
| **Crear billetera** | Gateway → Command → Wallet Aggregate → Persistir → Publicar evento |
| **Mover fondos wallet→cuenta** | Gateway → Command → Validar ambos aggregates → Transacción atómica |

### 5.6 Flujo de Transacción entre Bancos Filiales

```mermaid
sequenceDiagram
 autonumber
 participant U as Usuario
 participant API as API Gateway
 participant TX as Transaction Service
 participant W as Wallet Service
 participant K as Kafka
 participant B1 as Banco Origen
 participant B2 as Banco Destino
 participant A as Audit Service
 participant N as Notification Service

 U->>API: POST /transfers
 API->>API: Autenticación/Autorización
 API->>TX: Crear transferencia

 TX->>TX: Validar reglas de negocio
 TX->>W: Verificar saldo
 W-->>TX: Saldo OK

 TX->>B1: Débito cuenta origen
 B1-->>TX: Débito confirmado

 TX->>B2: Crédito cuenta destino
 B2-->>TX: Crédito confirmado

 TX->>K: Publish TransactionCompleted
 TX-->>API: 200 OK
 API-->>U: Transferencia exitosa

 K->>A: Consume event
 A->>A: Registrar auditoría

 K->>N: Consume event
 N->>U: Notificación push/email
```

### 5.7 Flujo de Transacción con ACH (Banco No Filial)

```mermaid
sequenceDiagram
 autonumber
 participant U as Usuario
 participant TX as Transaction Service
 participant K as Kafka
 participant ACH as Sistema ACH
 participant A as Audit Service

 U->>TX: Transferencia a banco no filial
 TX->>TX: Validar y crear transacción PENDING
 TX->>K: Publish TransactionCreated
 TX-->>U: Transacción en proceso

 K->>ACH: Request verificación

 alt Transacción Aprobada
 ACH-->>K: TransactionApproved
 K->>TX: Consume approval
 TX->>TX: Actualizar estado COMPLETED
 TX->>K: Publish TransactionCompleted
 else Transacción Rechazada
 ACH-->>K: TransactionRejected
 K->>TX: Consume rejection
 TX->>TX: Actualizar estado REJECTED
 TX->>TX: Compensar (devolver fondos)
 TX->>K: Publish TransactionRejected
 end

 K->>A: Registrar resultado
```

### 5.8 Diagrama de Despliegue (Infraestructura)

```mermaid
graph TB
 subgraph "CDN"
 CF[" CloudFront/Cloudflare"]
 end

 subgraph "AWS Region Principal"
 subgraph "Public Subnet"
 ALB[" Application Load Balancer"]
 WAF[" WAF"]
 end

 subgraph "Private Subnet - EKS Cluster"
 subgraph "Namespace: api"
 APIGW_POD["API Gateway Pods<br/>x3 replicas"]
 BFF_POD["BFF Pods<br/>x3 replicas"]
 end

 subgraph "Namespace: core"
 TX_POD["Transaction Pods<br/>x5 replicas"]
 WALLET_POD["Wallet Pods<br/>x3 replicas"]
 ACCOUNT_POD["Account Pods<br/>x3 replicas"]
 end

 subgraph "Namespace: plugins"
 PLUGIN_ENGINE["Plugin Engine<br/>x3 replicas"]
 PLUGIN_SANDBOX["Plugin Sandbox<br/>gVisor containers"]
 end

 subgraph "Namespace: support"
 AUDIT_POD["Audit Pods<br/>x2 replicas"]
 FRAUD_POD["Fraud Pods<br/>x2 replicas"]
 end
 end

 subgraph "Serverless Subnet"
 LAMBDA[" AWS Lambda<br/>Functions"]
 STEP[" Step Functions<br/>Orchestrator"]
 EVENTBRIDGE[" EventBridge<br/>Scheduler"]
 end

 subgraph "Data Subnet"
 RDS[" RDS PostgreSQL<br/>Multi-AZ"]
 ELASTICACHE[" ElastiCache Redis<br/>Cluster"]
 MSK[" Amazon MSK<br/>Kafka Cluster"]
 SQS[" SQS Queues<br/>+ DLQ"]
 OPENSEARCH[" OpenSearch<br/>Cluster"]
 S3[" S3 Buckets<br/>Files & Reports"]
 CONSUL[" Consul<br/>Plugin Registry"]
 end
 end

 subgraph "AWS Region DR"
 RDS_DR[" RDS Read Replica"]
 S3_DR[" S3 Backup"]
 end

 CF --> WAF
 WAF --> ALB
 ALB --> APIGW_POD
 APIGW_POD --> BFF_POD
 BFF_POD --> TX_POD
 BFF_POD --> WALLET_POD

 TX_POD --> RDS
 TX_POD --> MSK
 TX_POD --> ELASTICACHE
 TX_POD --> PLUGIN_ENGINE
 WALLET_POD --> PLUGIN_ENGINE

 PLUGIN_ENGINE --> CONSUL
 PLUGIN_ENGINE --> PLUGIN_SANDBOX

 MSK --> SQS
 MSK --> AUDIT_POD
 MSK --> FRAUD_POD

 EVENTBRIDGE --> STEP
 STEP --> LAMBDA
 SQS --> LAMBDA
 S3 --> LAMBDA
 LAMBDA --> RDS
 LAMBDA --> S3

 AUDIT_POD --> OPENSEARCH

 RDS -.->|"Replicación"| RDS_DR
 S3 -.->|"Replicación"| S3_DR

 style LAMBDA fill:#ff9900,stroke:#cc7a00,color:#fff
 style STEP fill:#ff9900,stroke:#cc7a00,color:#fff
 style PLUGIN_ENGINE fill:#9b59b6,stroke:#8e44ad,color:#fff
```

---
