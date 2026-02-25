## 6. Stack tecnológico

### 6.1 Frontend

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Web App** | React + TypeScript | Ecosistema maduro, gran comunidad, tipado fuerte |
| **Mobile App** | React Native | Código compartido con web, desarrollo híbrido eficiente |
| **State Management** | Redux Toolkit + RTK Query | Manejo predecible de estado, caché de API integrado |
| **UI Components** | Material UI / Ant Design | Componentes accesibles, diseño consistente |
| **Testing** | Jest + React Testing Library + Cypress | Cobertura completa: unit, integration, e2e |

### 6.2 Backend - servicios

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Core Services** | Java 21 + Spring Boot 3 | Rendimiento, ecosistema financiero maduro, soporte empresarial |
| **BFF / Lightweight Services** | Node.js + NestJS | Alto throughput I/O, desarrollo rápido |
| **Fraud Detection** | Python + scikit-learn/TensorFlow | Ecosistema ML, prototipado rápido |
| **API Gateway** | Kong / AWS API Gateway | Rate limiting, autenticación, observabilidad |

### 6.3 Mensajería y eventos

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Event Streaming** | Apache Kafka (Amazon MSK) | Alto throughput, durabilidad, particionamiento |
| **Event Store** | EventStoreDB / PostgreSQL | Event sourcing nativo, consistencia |
| **Message Queue** | Amazon SQS | Dead letter queues, retry automático |

### 6.4 Bases de datos

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Transactional** | PostgreSQL (Amazon RDS) | ACID, JSON support, extensiones |
| **Cache** | Redis (ElastiCache) | Sub-millisecond latency, estructuras de datos |
| **Document Store** | MongoDB (DocumentDB) | Flexibilidad esquema, auditoría |
| **Search/Analytics** | Elasticsearch (OpenSearch) | Full-text search, logs, analytics |
| **Time Series** | TimescaleDB | Métricas, datos temporales |

### 6.5 Infraestructura y orquestación

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Container Orchestration** | Kubernetes (Amazon EKS) | Escalabilidad, self-healing, ecosistema |
| **Service Mesh** | Istio / AWS App Mesh | mTLS, observabilidad, traffic management |
| **Infrastructure as Code** | Terraform + Terragrunt | Multi-cloud, estado declarativo |
| **CI/CD** | GitHub Actions + ArgoCD | GitOps, despliegue declarativo |
| **Container Registry** | Amazon ECR | Integración nativa, scanning de seguridad |

### 6.6 Serverless y Batch Processing

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Functions** | AWS Lambda | Escala a cero, pago por uso, integración nativa AWS |
| **Orchestration** | AWS Step Functions | Workflows visuales, manejo de errores, retry automático |
| **Triggers** | CloudWatch Events / EventBridge | Scheduling, event routing, integración con servicios AWS |
| **Queue** | Amazon SQS | DLQ nativo, retry configurable, integración con Lambda |
| **Storage** | Amazon S3 | Archivos de carga, reportes generados, trigger de eventos |
| **Runtime** | Node.js 20 / Python 3.12 | Cold start rápido, ecosistema de librerías |

### 6.7 Microkernel - Plugin System

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Plugin Core** | Java 21 + Spring Boot | Type-safety, inyección de dependencias, ClassLoader dinámico |
| **Plugin Registry** | HashiCorp Consul / etcd | Service discovery, health checks, key-value config |
| **Plugin SDK** | Java SDK + OpenAPI Generator | Contratos tipados, generación de clientes |
| **Plugin Sandbox** | Docker containers / gVisor | Aislamiento de recursos, seguridad |
| **Contract Testing** | Pact / Spring Cloud Contract | Consumer-driven contracts, validación automática |
| **Plugin Distribution** | Maven Repository / OCI Registry | Versionamiento semántico, distribución segura |

### 6.8 Seguridad

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Identity Provider** | Keycloak / Auth0 | OAuth 2.0, OIDC, MFA |
| **Secrets Management** | HashiCorp Vault / AWS Secrets Manager | Rotación automática, auditoría |
| **WAF** | AWS WAF + CloudFlare | Protección OWASP, DDoS |
| **Certificate Management** | AWS ACM + Let's Encrypt | TLS automático |
| **SAST/DAST** | SonarQube + OWASP ZAP | Análisis estático y dinámico |

### 6.9 Observabilidad

| Componente | Tecnología | Justificación |
|------------|------------|---------------|
| **Metrics** | Prometheus + Grafana | Estándar de facto, alertas |
| **Logging** | ELK Stack (OpenSearch) | Agregación, búsqueda, dashboards |
| **Tracing** | Jaeger / AWS X-Ray | Distributed tracing |
| **APM** | Datadog / New Relic | Visibilidad end-to-end |
| **Alerting** | PagerDuty + Grafana Alerting | Escalamiento, on-call |

### 6.10 Mapa de Tecnologías por Componente

```mermaid
graph TB
    subgraph "Presentación"
        A[React + TS]
        B[React Native]
    end

    subgraph "API"
        C[Kong API GW]
        D[NestJS BFF]
    end

    subgraph "Core Services"
        E[Spring Boot]
        F[PostgreSQL]
        G[Kafka]
    end

    subgraph "Microkernel"
        MK[Plugin Core]
        MKR[Consul Registry]
        MKP[Plugins SDK]
    end

    subgraph "Serverless"
        SL[AWS Lambda]
        SF[Step Functions]
        SQ[SQS]
        S3[S3]
    end

    subgraph "Soporte"
        H[Python ML]
        I[OpenSearch]
        J[Redis]
    end

    subgraph "Infra"
        K[EKS]
        L[Terraform]
        M[ArgoCD]
    end

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> MK
    MK --> MKR
    MK --> MKP
    G --> SQ
    SQ --> SL
    SF --> SL
    S3 --> SL
    SL --> F
    G --> H
    H --> I
    E --> J
    E --> K
    K --> L
    L --> M

    style MK fill:#9b59b6,stroke:#8e44ad,color:#fff
    style SL fill:#ff9900,stroke:#cc7a00,color:#fff
    style SF fill:#ff9900,stroke:#cc7a00,color:#fff
```

---
