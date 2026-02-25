## 7. Estrategias de evolución

### 7.1 Principios de arquitectura evolutiva

```mermaid
graph TD
    subgraph "Principios Fundamentales"
        P1[Cambio Incremental]
        P2[Fitness Functions]
        P3[Despliegue Continuo]
    end

    subgraph "Prácticas Habilitadoras"
        PR1[Feature Flags]
        PR2[Contratos de API]
        PR3[Testing Automatizado]
        PR4[Observabilidad]
    end

    subgraph "Resultados"
        R1[Evolución Controlada]
        R2[Riesgo Reducido]
        R3[Feedback Rápido]
    end

    P1 --> PR1
    P1 --> PR2
    P2 --> PR3
    P2 --> PR4
    P3 --> PR1
    P3 --> PR3

    PR1 --> R1
    PR2 --> R1
    PR3 --> R2
    PR4 --> R3
```

### 7.2 Estrategia 1: feature flags y canary deployments

**Objetivo:** Permitir la evolución gradual de funcionalidades sin riesgo de regresiones masivas.

```mermaid
graph LR
    subgraph "Despliegue Canary"
        OLD[v1.0<br/>90% tráfico]
        NEW[v1.1<br/>10% tráfico]
    end

    LB[Load Balancer] --> OLD
    LB --> NEW

    subgraph "Monitoreo"
        M[Métricas]
        A[Alertas]
    end

    OLD --> M
    NEW --> M
    M --> A

    A -->|"Sin problemas"| PROMOTE[Promover v1.1]
    A -->|"Errores detectados"| ROLLBACK[Rollback]
```

**Implementación:**
- **LaunchDarkly / Unleash** para feature flags
- **Istio** para traffic splitting gradual
- **Automated rollback** basado en métricas de error rate

### 7.3 Estrategia 2: versionamiento de API y contratos dirigidos por el consumidor

**Objetivo:** Evolucionar APIs sin romper consumidores existentes.

```mermaid
graph TB
    subgraph "Versionamiento de API"
        V1["/api/v1/transactions"]
        V2["/api/v2/transactions"]
        V3["/api/v3/transactions<br/>(desarrollo)"]
    end

    subgraph "Consumidores"
        C1[Mobile App v1]
        C2[Mobile App v2]
        C3[Web App]
        C4[Terceros]
    end

    C1 --> V1
    C2 --> V2
    C3 --> V2
    C4 --> V1

    subgraph "Contract Testing"
        PACT[Pact Broker]
    end

    V1 --> PACT
    V2 --> PACT
    PACT -->|"Validar compatibilidad"| CI[CI Pipeline]
```

**Implementación:**
- **Versionamiento semántico** en URLs (`/v1`, `/v2`)
- **Pact** para consumer-driven contract testing
- **Deprecation headers** con fechas de sunset
- **Período de soporte** mínimo de 6 meses para versiones antiguas

### 7.4 Estrategia 3: patrón strangler fig para migraciones

**Objetivo:** Reemplazar componentes legacy de forma incremental.

```mermaid
graph TB
    subgraph "Fase 1: Coexistencia"
        PROXY1[API Proxy]
        LEGACY1[Sistema Legacy]
        NEW1[Nuevo Servicio<br/>20% funcionalidad]

        PROXY1 -->|"80%"| LEGACY1
        PROXY1 -->|"20%"| NEW1
    end

    subgraph "Fase 2: Migración"
        PROXY2[API Proxy]
        LEGACY2[Sistema Legacy]
        NEW2[Nuevo Servicio<br/>70% funcionalidad]

        PROXY2 -->|"30%"| LEGACY2
        PROXY2 -->|"70%"| NEW2
    end

    subgraph "Fase 3: Completado"
        NEW3[Nuevo Servicio<br/>100% funcionalidad]
    end
```

**Aplicación específica:**
- Migración de integraciones bancarias legacy
- Reemplazo gradual de lógica de ACH
- Evolución de pasarelas de pago

### 7.5 Estrategia 4: extensibilidad basada en eventos

**Objetivo:** Agregar nuevas funcionalidades (terceros, integraciones) sin modificar el core.

```mermaid
graph LR
    subgraph "Core System"
        TX[Transaction Service]
        K[Kafka]
    end

    TX -->|"Events"| K

    subgraph "Extensiones Pluggables"
        E1[Adapter Banco A]
        E2[Adapter Banco B]
        E3[Adapter PSE]
        E4[Adapter Apple Pay]
        E5[Nuevo Tercero<br/>sin cambios en core]
    end

    K --> E1
    K --> E2
    K --> E3
    K --> E4
    K --> E5
```

**Implementación:**
- **Plugin Architecture** para adaptadores
- **Event Schema Registry** con Avro/Protobuf
- **Self-service onboarding** para terceros via SDK

### 7.6 Estrategia 5: evolución de base de datos con expand-contract

**Objetivo:** Evolucionar esquemas de base de datos sin downtime.

```mermaid
graph TB
    subgraph "Fase 1: Expand"
        DB1["Tabla: transactions<br/>- id<br/>- amount<br/>- currency (NEW)<br/>- currency_code (OLD)"]
        APP1[App v1.1]
        APP1 -->|"Escribe ambos"| DB1
    end

    subgraph "Fase 2: Migrate"
        DB2["Migrar datos<br/>currency_code → currency"]
    end

    subgraph "Fase 3: Contract"
        DB3["Tabla: transactions<br/>- id<br/>- amount<br/>- currency"]
        APP3[App v1.2]
        APP3 --> DB3
    end

    DB1 --> DB2
    DB2 --> DB3
```

**Herramientas:**
- **Flyway / Liquibase** para migraciones versionadas
- **Blue-green database** para cambios mayores
- **Shadow tables** para validación

### 7.7 Estrategia 6: ingeniería del caos

**Objetivo:** Validar resiliencia y descubrir debilidades antes de producción.

```mermaid
graph TB
    subgraph "Experimentos de Caos"
        C1[Kill Pod aleatorio]
        C2[Latencia de red]
        C3[Fallo de DB]
        C4[Fallo de Kafka]
    end

    subgraph "Observación"
        O1[Métricas de impacto]
        O2[Alertas generadas]
        O3[Recuperación automática]
    end

    subgraph "Mejoras"
        M1[Hardening]
        M2[Nuevos circuit breakers]
        M3[Mejores fallbacks]
    end

    C1 --> O1
    C2 --> O1
    C3 --> O2
    C4 --> O3

    O1 --> M1
    O2 --> M2
    O3 --> M3
```

**Herramientas:**
- **Chaos Monkey / Litmus** para inyección de fallos
- **Gremlin** para experimentos controlados
- **Game Days** mensuales para validación

### 7.8 Estrategia 7: registros de decisiones arquitectónicas (ADR)

**Objetivo:** Documentar decisiones arquitectónicas para facilitar evolución informada.

```markdown
# ADR-001: Selección de Event Streaming

## Estado
Aceptado

## Contexto
Necesitamos un sistema de mensajería para comunicación asíncrona entre microservicios...

## Decisión
Utilizaremos Apache Kafka (Amazon MSK) porque...

## Consecuencias
- Positivas: Alta throughput, durabilidad...
- Negativas: Complejidad operacional...

## Alternativas Consideradas
- RabbitMQ: Descartado por...
- Amazon SQS: Descartado por...
```

**Práctica:**
- ADRs versionados en repositorio Git
- Review obligatorio de ADRs en cambios arquitectónicos
- Template estandarizado

### 7.9 Consideraciones de viabilidad: del ideal al mundo real

La arquitectura presentada en este documento representa el **estado objetivo** de un sistema maduro. Sin embargo, construir todo desde el día uno sería:

- **Costoso:** Requeriría un equipo grande y presupuesto significativo
- **Riesgoso:** Validar el mercado antes de invertir en complejidad
- **Innecesario:** YAGNI (You Aren't Gonna Need It) - la complejidad debe justificarse con demanda real

**Principio arquitectónico:** Una arquitectura evolutiva permite partir simple y crecer según validación de mercado.

#### 7.9.1 Fases de implementación recomendadas

```mermaid
graph TB
    subgraph "Fase 1: MVP (Meses 0-6)"
        F1[3 microservicios<br/>Event-Driven básico<br/>6-8 RNF críticos]
    end

    subgraph "Fase 2: Expansión (Meses 7-12)"
        F2[+ Dispersión<br/>+ Saga Pattern<br/>+ ACH]
    end

    subgraph "Fase 3: Extensibilidad (Año 2)"
        F3[+ Microkernel<br/>+ CQRS<br/>+ Marketplace]
    end

    subgraph "Fase 4: Compliance Total (Año 2+)"
        F4[+ Event Sourcing<br/>+ Dominio Jurídico<br/>+ Auditoría completa]
    end

    F1 --> F2 --> F3 --> F4
```

#### 7.9.2 Detalle por fase

| Fase | Alcance Funcional | Patrones | RNF Priorizados | Fitness Functions |
|------|-------------------|----------|-----------------|-------------------|
| **MVP** | Transferencias filiales, Billetera básica | Event-Driven, Hexagonal | Seguridad, Rendimiento, Disponibilidad, Escalabilidad | ~15-20 |
| **Expansión** | ACH, Dispersión de nómina | + Saga Pattern | + Resiliencia, Tolerancia a Fallos | ~25-30 |
| **Extensibilidad** | Marketplace, Terceros | + Microkernel, CQRS | + Adaptabilidad, Integrabilidad | ~40 |
| **Compliance** | Reportes regulatorios, Auditoría | + Event Sourcing | + Auditabilidad, Trazabilidad completa | ~56 (total) |

#### 7.9.3 Qué NO construir en el MVP

| Componente | Razón para diferir | Alternativa MVP |
|------------|-------------------|-----------------|
| **Microkernel/Plugins** | Solo 3-4 bancos iniciales, no hay terceros | Integraciones directas (hardcoded) |
| **CQRS** | Volumen de lectura no justifica complejidad | PostgreSQL con read replicas |
| **Event Sourcing** | Auditoría básica suficiente inicialmente | Logs + tabla de auditoría |
| **Dominio Jurídico** | Reportes manuales aceptables al inicio | Excel + proceso manual |
| **20 FF Arquitectónicas** | Equipo pequeño, priorizar valor | 5-8 FF críticas (DOMA, Hexagonal básico) |

#### 7.9.4 Criterios para avanzar de fase

| De → A | Trigger para avanzar |
|--------|---------------------|
| MVP → Expansión | >10K usuarios activos, necesidad de ACH validada |
| Expansión → Extensibilidad | Demanda de terceros, >3 integraciones pendientes |
| Extensibilidad → Compliance | Requerimiento regulatorio formal, >50K transacciones/día |

#### 7.9.5 Justificación arquitectónica

> *"La Fase 1 cubre el 80% del valor de negocio con el 30% de la complejidad arquitectónica. Las fases posteriores se activan cuando la demanda real lo justifica, no por especulación."*

Este enfoque es consistente con el principio de **Arquitectura Evolutiva**: el sistema crece orgánicamente según las necesidades validadas, no según un diseño especulativo.

---

### 7.10 Roadmap de evolución

```mermaid
gantt
    title Roadmap de Evolución Arquitectónica
    dateFormat  YYYY-MM
    section Fase 1: Foundation
    Core Services           :2026-03, 3M
    Event Backbone          :2026-03, 2M
    Observabilidad Base     :2026-04, 2M

    section Fase 2: Integrations
    Bancos Filiales         :2026-06, 2M
    Sistema ACH             :2026-07, 2M
    Pasarelas de Pago       :2026-08, 2M

    section Fase 3: Scale
    Optimización Performance :2026-09, 2M
    Multi-region DR         :2026-10, 2M
    Chaos Engineering       :2026-11, 1M

    section Fase 4: Evolution
    Plugin System           :2026-12, 2M
    Self-service Terceros   :2027-01, 2M
    ML Fraud Enhancement    :2027-02, 3M
```

---

## Anexos

### A. Matriz de Trazabilidad: RNF → Fitness Functions → Componentes

| RNF | Fitness Functions | Componentes Relacionados |
|-----|-------------------|-------------------------|
| Disponibilidad | FF-DISP-01, FF-DISP-02 | Load Balancer, K8s, Health Checks |
| Rendimiento | FF-PERF-01, FF-PERF-02 | Cache, CDN, Database Indexes |
| Escalabilidad | FF-ESCL-01, FF-ESCL-02 | HPA, Kafka Partitions, Sharding |
| Seguridad | FF-SEC-01, FF-SEC-02 | WAF, Keycloak, Vault, SAST/DAST |
| Resiliencia | FF-RES-01, FF-RES-02 | Circuit Breakers, Retry, Bulkhead |
| Tolerancia a Fallos | FF-TOL-01, FF-TOL-02 | Sagas, DLQ, Idempotencia |
| Auditabilidad | FF-AUD-01, FF-AUD-02 | Event Store, Audit Service |
| Usabilidad | FF-USA-01, FF-USA-02 | Design System, UX Monitoring |
| Integrabilidad | FF-INT-01, FF-INT-02 | API Gateway, OpenAPI, SDK |
| Observabilidad | FF-OBS-01, FF-OBS-02 | Prometheus, ELK, Jaeger |
| Consistencia | FF-CON-01, FF-CON-02 | Event Sourcing, Reconciliation |

### B. Checklist de Compliance

- [ ] OWASP Top 10 cubierto
- [ ] Cifrado en tránsito (TLS 1.3)
- [ ] Cifrado en reposo (AES-256)
- [ ] MFA implementado
- [ ] Logs de auditoría inmutables
- [ ] Reportes a Superintendencia automatizados
- [ ] Extractos trimestrales a bancos
- [ ] Detección de fraude activa

---

## Referencias

- Brown, S. (2018). *The C4 Model for Visualising Software Architecture*. https://c4model.com/
- Cockburn, A. (2005). *Hexagonal Architecture*. https://alistair.cockburn.us/hexagonal-architecture/
- Conway, M. E. (1968). How Do Committees Invent? *Datamation*, 14(5), 28-31.
- Dehghani, Z. (2022). *Data Mesh: Delivering Data-Driven Value at Scale*. O'Reilly Media.
- Fowler, M. (2014). *Microservices*. https://martinfowler.com/articles/microservices.html
- Ford, N., Parsons, R., & Kua, P. (2017). *Building Evolutionary Architectures: Support Constant Change*. O'Reilly Media.
- Hohpe, G., & Woolf, B. (2003). *Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions*. Addison-Wesley Professional.
- Newman, S. (2021). *Building Microservices: Designing Fine-Grained Systems* (2nd ed.). O'Reilly Media.
- Richardson, C. (2018). *Microservices Patterns: With Examples in Java*. Manning Publications.
- Richards, M., & Ford, N. (2020). *Fundamentals of Software Architecture: An Engineering Approach*. O'Reilly Media.
- Vernon, V. (2013). *Implementing Domain-Driven Design*. Addison-Wesley Professional.

---

*Documento generado para el curso de Arquitecturas Evolutivas - EAFIT 2026-1*
