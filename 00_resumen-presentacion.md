# Estrategias de Evolución Arquitectónica
## Sistema de Transacciones Interbancarias - Empresa X

Universidad EAFIT | Arquitecturas Evolutivas | 2026-1

---

## 1. Fundamentos de Arquitectura Evolutiva

### Principio Rector

> **"Start simple, evolve when pain points appear"**
>
> No agregues complejidad arquitectónica hasta que el volumen, la escala o los requisitos del negocio lo justifiquen con datos reales.

### Los tres pilares

| Pilar | Descripción | Habilitador |
|-------|-------------|-------------|
| **Cambio incremental** | Modificaciones pequeñas, verificables y reversibles | Feature flags |
| **Validación continua** | Mecanismos automáticos que alertan cuando un cambio compromete características valoradas | Funciones fitness |
| **Despliegue seguro** | Capacidad de llevar cambios a producción con confianza y rollback rápido | Versionamiento APIs + Estrategias de despliegue |

```mermaid
graph LR
    subgraph "Cómo evoluciona el sistema"
        A[Cambio incremental]
        B[Validación continua]
        C[Despliegue seguro]
    end

    subgraph "Qué lo habilita"
        D[Feature flags]
        E[Versionamiento de APIs]
        F[Funciones fitness]
    end

    A --> D
    B --> F
    C --> D
    C --> E

    style A fill:#2c3e50,stroke:#1a252f,color:#ecf0f1
    style B fill:#2c3e50,stroke:#1a252f,color:#ecf0f1
    style C fill:#2c3e50,stroke:#1a252f,color:#ecf0f1
    style D fill:#e74c3c,stroke:#c0392b,color:#fff
    style E fill:#e74c3c,stroke:#c0392b,color:#fff
    style F fill:#e74c3c,stroke:#c0392b,color:#fff
```

---

## 2. Contexto de Negocio

### Estrategia dual: Bre-B + Integraciones directas

| Canal | Funcionalidad | Cobertura MVP | Justificación |
|-------|---------------|---------------|---------------|
| **Bre-B** | Transferencias P2P nacionales | 100% bancos | Sistema de pagos en tiempo real, sin integración directa |
| **Bre-B** | Dispersión de nómina | 100% bancos | Solo transfiere dinero, no consulta |
| **ACH** | Transferencias internacionales | Internacional | Verificación asíncrona |
| **Integración directa** | Consulta saldos/movimientos | 4 bancos (85% mercado) | Requiere APIs específicas |

### Diferenciador de Empresa X

```mermaid
graph TB
    subgraph "Situación actual"
        EMP1[Empresa]
        EMP1 -->|"Proceso 1<br/>Comisión A"| BANCOL1[Bancolombia]
        EMP1 -->|"Proceso 2<br/>Comisión B"| DAVI1[Davivienda]
        EMP1 -->|"Proceso 3<br/>Comisión C"| BBVA1[BBVA]
    end

    subgraph "Con Empresa X"
        EMP2[Empresa]
        EMP2 -->|"Un solo proceso<br/>Una comisión"| EMPX[Empresa X]
        EMPX --> BANCOL2[Bancolombia]
        EMPX --> DAVI2[Davivienda]
        EMPX --> BBVA2[BBVA]
    end

    style EMPX fill:#e74c3c,stroke:#c0392b,color:#fff
```

### Alcance MVP

| Producto | Personas naturales | Empresas |
|----------|-------------------|----------|
| **Transferencias** | P2P nacional (Bre-B) + Internacional (ACH) | Dispersión nómina (Bre-B) |
| **Consultas** | Saldos + Movimientos (4 bancos) | Conciliación automática |
| **Billetera** | Cuenta Empresa X + PSE | - |
| **Batch** | - | Carga masiva + Sync diaria |

### Metas de captación por fase

| Fase | Usuarios Personas | Empresas | Empleados |
|------|-------------------|----------|-----------|
| MVP (Año 1) | 10K - 50K | 15 - 30 | 35K - 70K |
| Fase 2 (Año 2) | 100K - 200K | 100 - 200 | 150K - 300K |
| Fase 3 (Año 3) | 500K - 1M | 500 - 800 | 500K - 1M |
| Fase 4 (Año 4+) | 2M - 5M | 1,500+ | 2M+ |

*Benchmark: Nequi ~17M usuarios (7 años), Daviplata ~15M (10+ años)*

---

## 3. Feature Flags

### Tipos y aplicación

| Tipo | Propósito | Duración | Ejemplo Empresa X |
|------|-----------|----------|-------------------|
| **Release** | Lanzamiento gradual | Días-semanas | Integración Davivienda: interno → 5% → 50% → 100% |
| **Experiment** | Pruebas A/B | Semanas-meses | PIN vs Biométrica para confirmar transferencias |
| **Ops** | Control operacional | Indefinida | Modo degradado: ML fraude → reglas básicas |
| **Permission** | Acceso por segmento | Largo plazo | Solo 4 bancos filiales pueden consultar saldos |

```mermaid
graph TB
    subgraph "Tipos de Feature Flags"
        R[Release Toggles<br/>Lanzamiento gradual]
        E[Experiment Toggles<br/>Pruebas A/B]
        O[Ops Toggles<br/>Control operacional]
        P[Permission Toggles<br/>Acceso por segmento]
    end

    subgraph "Duración típica"
        RD[Días a semanas]
        ED[Semanas a meses]
        OD[Indefinida]
        PD[Larga, mientras existan segmentos]
    end

    R --> RD
    E --> ED
    O --> OD
    P --> PD

    style R fill:#3498db,stroke:#2980b9,color:#fff
    style E fill:#9b59b6,stroke:#8e44ad,color:#fff
    style O fill:#e67e22,stroke:#d35400,color:#fff
    style P fill:#1abc9c,stroke:#16a085,color:#fff
```

### Gobernanza

| Tipo | Duración máxima | Acción si expira |
|------|-----------------|------------------|
| Release | 30 días | Decisión: 100% o eliminar |
| Experiment | 90 días | Tomar decisión y eliminar |
| Ops | Sin límite | Revisión trimestral |
| Permission | Sin límite | Asociado a reglas de negocio |

---

## 4. Versionamiento de APIs

### Estrategia: Versionamiento por URL

```
/api/v1/transferencias  →  Versión original
/api/v2/transferencias  →  Versión con más detalle
```

### Ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> Activa: Nueva versión lanzada
    Activa --> Activa: Recibe mejoras y correcciones
    Activa --> Deprecada: Nueva versión disponible
    Deprecada --> Deprecada: Solo correcciones críticas
    Deprecada --> Retirada: Período de gracia terminado
    Retirada --> [*]: API eliminada
```

| Estado | Descripción | Soporte |
|--------|-------------|---------|
| **Activa** | Versión actual recomendada | Mejoras + correcciones |
| **Deprecada** | Sigue funcionando, no recomendada | Solo seguridad crítica |
| **Retirada** | Eliminada | N/A |

**Compromiso:** 6 meses mínimo antes de retirar una versión deprecada.

### Evolución de base de datos: Expand-Contract

| Paso | Acción | Estado BD |
|------|--------|-----------|
| 1. Expand | Agregar columna nueva | Ambas columnas existen, escribe en ambas |
| 2. Migrate | Código lee de nueva | Ambas columnas, lee de nueva |
| 3. Contract | Eliminar columna antigua | Solo columna nueva |

---

## 5. Estrategias de Despliegue

### Comparación

| Estrategia | Cuándo usar | Rollback | Costo |
|------------|-------------|----------|-------|
| **Blue/Green** | Infraestructura crítica, actualizaciones seguridad | Instantáneo (switch LB) | Alto (doble infra) |
| **Canary** | Nuevas funcionalidades, integraciones bancos | Gradual (reducir %) | Medio |
| **Rolling** | Bug fixes, mejoras menores | Automático (readiness probe) | Bajo |

### Combinación Feature Flags + Despliegue

| Escenario | Despliegue | Feature Flag |
|-----------|------------|--------------|
| Nuevo banco (BBVA) | Canary 5%→25%→100% | Release Toggle |
| Seguridad crítica | Blue/Green | Ops Toggle (fallback) |
| Bug fix | Rolling Update | No requiere |
| Nuevo flujo UX | Canary 50% | Experiment Toggle |

```mermaid
graph TB
    subgraph "Feature Flags (Qué se activa)"
        FF[Feature Flags]
        FF_REL[Release Toggles]
        FF_EXP[Experiment Toggles]
        FF_OPS[Ops Toggles]
    end

    subgraph "Estrategias de Despliegue (Cómo se despliega)"
        BG[Blue/Green]
        CANARY[Canary Release]
        ROLLING[Rolling Update]
    end

    subgraph "Resultado"
        SAFE[Despliegues Seguros<br/>con Rollback Rápido]
    end

    FF --> BG
    FF --> CANARY
    FF --> ROLLING

    BG --> SAFE
    CANARY --> SAFE
    ROLLING --> SAFE

    style FF fill:#3498db,stroke:#2980b9,color:#fff
    style BG fill:#27ae60,stroke:#1e8449,color:#fff
    style CANARY fill:#f39c12,stroke:#e67e22,color:#fff
    style ROLLING fill:#9b59b6,stroke:#8e44ad,color:#fff
    style SAFE fill:#e74c3c,stroke:#c0392b,color:#fff
```

---

## 6. Arquitectura Evolutiva por Fases

### Principio: Complejidad Justificada

La arquitectura evoluciona según las necesidades reales, no según predicciones. Cada patrón se agrega cuando el dolor lo justifica.

### Comparación: Enfoque Tradicional vs Evolutivo

| Aspecto | Enfoque "Big Bang" | Enfoque Evolutivo |
|---------|-------------------|-------------------|
| **MVP** | 10+ microservicios + Kafka + CQRS + Event Sourcing | 1 monolito modular + PostgreSQL |
| **Equipo** | 8-10 personas | 4-5 personas |
| **Time-to-market** | 9-12 meses | 4-6 meses |
| **Costo/mes** | $10K+ | $2-3K |
| **Riesgo** | MUY ALTO (complejidad antes de validar) | BAJO (simple, probado) |

### Evolución de Patrones por Fase

| Patrón | MVP | Fase 2 | Fase 3 | Fase 4 |
|--------|-----|--------|--------|--------|
| **Monolito Modular** | ✅ Base | Extracción selectiva | - | - |
| **Microservicios** | ❌ | ✅ Payments + Payroll | ✅ Todos | ✅ Optimizado |
| **Event-Driven (Kafka)** | ❌ | ✅ Entre servicios | ✅ | ✅ |
| **CQRS** | ❌ | ✅ Básico en Payments | ✅ | ✅ Avanzado |
| **Event Sourcing** | ❌ Audit log simple | ❌ | ❌ | ✅ Completo |
| **Hexagonal** | ✅ Adaptadores simples | ✅ | ✅ | ✅ |
| **Microkernel** | ❌ Hard-coded | ❌ | ✅ Plugins | ✅ SDK público |
| **Serverless** | ✅ Batch básico | ✅ | ✅ | ✅ Optimizado |

### Justificación de Postergación

| Patrón Postergado | Por qué NO en MVP | Cuándo agregarlo | Trigger |
|-------------------|-------------------|------------------|---------|
| **Microservicios** | 50K usuarios caben en una instancia | Fase 2 | Tráfico > 500 TPS |
| **Kafka** | PostgreSQL ACID es suficiente | Fase 2 | Necesidad de desacoplamiento |
| **Event Sourcing** | Audit log tradicional cumple regulación | Fase 4 | Escala nacional, ML histórico |
| **Microkernel** | 4 bancos conocidos = hard-coded más rápido | Fase 3 | 10+ bancos, terceros externos |

```mermaid
graph TB
    subgraph "Evolución Arquitectónica"
        subgraph "MVP: Monolito Modular"
            MVP_MONO[Monolito Spring Boot<br/>Módulos separados]
            MVP_DB[(PostgreSQL única<br/>+ Audit Log)]
            MVP_CACHE[Redis Cache]
        end

        subgraph "Fase 2: Extracción Selectiva"
            F2_PAY[Payments Service]
            F2_PAYROLL[Payroll Service]
            F2_KAFKA[Kafka]
            F2_MONO[Monolito residual]
        end

        subgraph "Fase 3: Microkernel"
            F3_PLUGIN[Plugin Engine]
            F3_SDK[SDK Público]
        end

        subgraph "Fase 4: Event Sourcing"
            F4_ES[Event Store completo]
            F4_MULTI[Multi-región]
        end
    end

    MVP_MONO -->|"Tráfico > 500 TPS"| F2_PAY
    MVP_MONO -->|"Tráfico > 500 TPS"| F2_PAYROLL
    F2_PAY --> F2_KAFKA
    F2_PAYROLL --> F2_KAFKA

    F2_MONO -->|"10+ bancos"| F3_PLUGIN
    F3_PLUGIN --> F3_SDK

    F2_KAFKA -->|"Escala nacional"| F4_ES
    F4_ES --> F4_MULTI

    style MVP_MONO fill:#27ae60,stroke:#1e8449,color:#fff
    style MVP_DB fill:#3498db,stroke:#2980b9,color:#fff
    style F2_KAFKA fill:#e74c3c,stroke:#c0392b,color:#fff
    style F3_PLUGIN fill:#f39c12,stroke:#e67e22,color:#fff
    style F4_ES fill:#9b59b6,stroke:#8e44ad,color:#fff
```

### Arquitectura MVP: Monolito Modular

El MVP usa un **monolito modular** con módulos separados por dominio, preparado para extracción futura.

```mermaid
graph TB
    subgraph "Cliente"
        WEB[Web App<br/>React SPA]
        MOBILE[Mobile App<br/>Flutter]
        EMPRESA[Portal Empresas]
    end

    subgraph "API Layer"
        ALB[API Gateway<br/>AWS ALB + Kong]
        BFF[BFF único<br/>Node.js]
    end

    subgraph "Monolito Modular - Spring Boot"
        subgraph "Módulos (packages separados)"
            PAYMENTS[PaymentsModule]
            ACCOUNTS[AccountsModule]
            PAYROLL[PayrollModule]
            FRAUD[FraudModule<br/>Reglas básicas]
            AUDIT[AuditModule<br/>Append-only log]
        end

        DB[(PostgreSQL única<br/>ACID + Audit Log)]
        CACHE[Redis Cache]
    end

    subgraph "Integraciones Externas"
        BREB[Bre-B<br/>100% bancos]
        ACH[ACH<br/>Internacional]
        BANKS[APIs 4 Bancos<br/>Adaptadores directos]
    end

    WEB --> ALB
    MOBILE --> ALB
    EMPRESA --> ALB
    ALB --> BFF
    BFF --> PAYMENTS
    BFF --> ACCOUNTS
    BFF --> PAYROLL

    PAYMENTS --> DB
    ACCOUNTS --> DB
    PAYROLL --> DB
    AUDIT --> DB

    PAYMENTS --> CACHE
    ACCOUNTS --> CACHE

    PAYMENTS --> BREB
    PAYMENTS --> ACH
    PAYROLL --> BREB
    ACCOUNTS --> BANKS

    style ALB fill:#3498db,stroke:#2980b9,color:#fff
    style BFF fill:#2ecc71,stroke:#27ae60,color:#fff
    style DB fill:#e74c3c,stroke:#c0392b,color:#fff
    style BREB fill:#27ae60,stroke:#1e8449,color:#fff
```

### Estructura del Monolito Modular

```
empresa-x-backend/
├── payments-module/
│   ├── domain/           # Lógica de negocio
│   ├── adapters/         # Bre-B, ACH
│   └── api/              # REST controllers
├── accounts-module/
│   ├── domain/
│   ├── adapters/         # 4 adaptadores bancarios (hard-coded)
│   └── api/
├── payroll-module/
│   ├── domain/
│   ├── adapters/         # Bre-B, APIs empresas
│   └── api/
├── fraud-module/
│   └── rules/            # Reglas estáticas (sin ML)
├── audit-module/
│   └── repository/       # Tabla append-only (REVOKE UPDATE/DELETE)
└── shared/
    ├── security/
    ├── database/
    └── cache/
```

**Clave:** Módulos con dependencias explícitas, preparados para extraer a microservicios cuando sea necesario.

### Auditabilidad sin Event Sourcing

El MVP cumple requisitos regulatorios con una tabla `audit_log` simple:

```sql
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    entity_type VARCHAR(50) NOT NULL,
    entity_id VARCHAR(100) NOT NULL,
    action VARCHAR(20) NOT NULL,  -- CREATE, UPDATE, DELETE
    user_id VARCHAR(100) NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    old_value JSONB,
    new_value JSONB NOT NULL
);

-- Inmutabilidad: NO se puede modificar ni eliminar
REVOKE DELETE, UPDATE ON audit_log FROM app_user;
```

| Requisito Regulatorio | Audit Log Simple | Event Sourcing |
|-----------------------|------------------|----------------|
| Inmutabilidad | ✅ REVOKE UPDATE/DELETE | ✅ Nativo |
| Trazabilidad (quién, qué, cuándo) | ✅ | ✅ |
| Retención 7 años | ✅ Particiones | ✅ |
| Complejidad | BAJA | ALTA |
| Cuándo usarlo | MVP - Fase 3 | Fase 4+ |

### Comunicación Inter-módulo (MVP)

En el MVP, la comunicación es **síncrona dentro del mismo proceso**:

| Tipo | MVP (Monolito) | Fase 2+ (Microservicios) |
|------|----------------|--------------------------|
| **Comando** | Llamada directa entre módulos | Asíncrona (Kafka) |
| **Query** | Llamada directa | Síncrona (HTTP/gRPC) + Cache |
| **Transacciones** | ACID nativo (PostgreSQL) | Sagas |

### BFF (Backend for Frontend)

| Aspecto | BFF Web | BFF Mobile |
|---------|---------|------------|
| Payload | Más datos (pantallas grandes) | Optimizado (pantallas pequeñas) |
| Conexión | Estable (WiFi) | Variable (4G/5G) |
| Agregación | Múltiples servicios | Minimiza llamadas |

---

## 7. Funciones de Ajuste (Fitness Functions)

### Definición

Las funciones de ajuste son **mecanismos de validación automatizados** que verifican que la arquitectura cumple con los atributos de calidad definidos. Permiten detectar degradaciones antes de que lleguen a producción.

### Funciones de Ajuste - Seguridad (Must Have)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| SEC-01 | Escaneo OWASP | Vulnerabilidades críticas/altas en código y dependencias | 0 vulnerabilidades | Global | Cada commit | Snyk + SonarQube en CI/CD |
| SEC-02 | Cobertura MFA | % de usuarios con autenticación multifactor activa | 100% | Usuarios | Continua | Keycloak metrics + Prometheus |
| SEC-03 | Cifrado tránsito | Conexiones que no usan TLS 1.3 | 0 conexiones | Servicios | Continua | Istio mTLS + alertas |
| SEC-04 | Cifrado reposo | Tablas/buckets sin cifrado AES-256 | 0 recursos | Datos | Diaria | AWS Config rules |
| SEC-05 | Detección fraude | % transacciones fraudulentas detectadas y bloqueadas | > 99.9% | Transacciones | Continua | Motor reglas + ML (Fase 2) |
| SEC-06 | Rate limiting | Requests rechazados por exceder límites | Alerta si > 1% | API Gateway | Continua | Kong rate-limit plugin |
| SEC-07 | Rotación secretos | Secretos sin rotar en últimos 30 días | 0 secretos | Vault | Diaria | HashiCorp Vault audit |

### Funciones de Ajuste - Auditabilidad (Must Have)

| ID | Función Fitness | MVP (Audit Log) | Fase 4+ (Event Sourcing) | Umbral | Automatización |
|----|-----------------|-----------------|--------------------------|--------|----------------|
| AUD-01 | Trazabilidad | Transacciones sin correlation ID | Ídem | 0 transacciones | OpenTelemetry + alertas |
| AUD-02 | Integridad logs | Hash de integridad en audit_log | Verificación Event Store | 0 logs inválidos | Script validación diaria |
| AUD-03 | Retención regulatoria | Particiones PostgreSQL 7 años | Particiones S3 7 años | 0 registros eliminados | AWS lifecycle policies |
| AUD-04 | Completitud registros | Triggers capturan todos los cambios | Eventos persistidos en ES | 0 gaps | Verificación batch diaria |

**Nota MVP:** Audit log con tabla append-only (`REVOKE UPDATE/DELETE`) cumple requisitos regulatorios sin Event Sourcing.

### Funciones de Ajuste - Usabilidad (Must Have)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| USA-01 | Tasa completación | % usuarios que completan primera transferencia sin ayuda | > 95% | UX | Semanal | Analytics (Mixpanel/Amplitude) |
| USA-02 | Pasos por flujo | Número de pasos para completar transferencia | ≤ 3 pasos | UX | Cada release | Test E2E + revisión manual |
| USA-03 | Errores usuario | Errores de validación promedio por sesión | < 2 errores | Frontend | Continua | Sentry + agregación |
| USA-04 | Accesibilidad | Cumplimiento WCAG 2.1 nivel AA | 100% | Frontend | Cada release | axe-core en CI/CD |

### Funciones de Ajuste - Rendimiento (Must Have)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| PERF-01 | Latencia P95 | Percentil 95 de tiempo de respuesta | < 2s | APIs | Continua | Prometheus + Grafana |
| PERF-02 | Latencia P99 | Percentil 99 de tiempo de respuesta | < 5s | APIs | Continua | Prometheus + Grafana |
| PERF-03 | Throughput | Transacciones por segundo sostenidas | > 100 TPS (MVP) | Sistema | Continua | k6 load tests + APM |
| PERF-04 | Cache hit ratio | % requests servidos desde caché | > 80% | Redis | Continua | Redis metrics |
| PERF-05 | DB query time | % queries con latencia > 100ms | < 5% | PostgreSQL | Continua | pg_stat_statements |

### Funciones de Ajuste - Disponibilidad (Must Have)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| DISP-01 | Uptime | Disponibilidad del sistema 24/7 | > 99.5% (MVP) | Sistema | Continua | Synthetic monitoring |
| DISP-02 | MTTR | Tiempo medio de recuperación ante incidentes | < 15 min | Sistema | Por incidente | PagerDuty + runbooks |
| DISP-03 | Health checks | Servicios con health check fallando | 0 servicios | Kubernetes | Cada 30s | K8s liveness/readiness |
| DISP-04 | Circuit breakers | Circuitos en estado abierto | Alerta si > 0 | Servicios | Continua | Resilience4j metrics |

### Funciones de Ajuste - Escalabilidad (Should Have)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| ESC-01 | Auto-scaling | Tiempo para escalar ante incremento de carga | < 2 min | Kubernetes | Bajo carga | HPA + métricas |
| ESC-02 | Utilización recursos | CPU/Memory promedio de pods | 40-70% | Kubernetes | Continua | Prometheus + alertas |
| ESC-03 | Queue depth | Mensajes pendientes en colas Kafka | < 10K msgs | Kafka | Continua | Kafka consumer lag |

### Funciones de Ajuste - Resiliencia (Should Have)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| RES-01 | Retry success | % de reintentos que terminan exitosamente | > 95% | Servicios | Continua | Resilience4j metrics |
| RES-02 | Degradación graceful | Servicios operando en modo degradado | Alerta si > 0 | Sistema | Continua | Feature flags + alertas |
| RES-03 | Chaos engineering | Servicios que sobreviven inyección de fallos | 100% | Sistema | Mensual | Chaos Monkey / Litmus |

### Funciones de Ajuste - Observabilidad (Should Have)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| OBS-01 | Cobertura logs | Servicios sin logs estructurados JSON | 0 servicios | Servicios | Cada release | Linter + CI check |
| OBS-02 | Cobertura métricas | Servicios sin métricas expuestas | 0 servicios | Servicios | Cada release | Script validación |
| OBS-03 | Cobertura alertas | RNFs sin alertas configuradas | 0 RNFs | Observabilidad | Cada release | Terraform validate |
| OBS-04 | Dashboards actualizados | Dashboards desactualizados vs servicios | 0 dashboards | Grafana | Semanal | Script comparación |

### Funciones de Ajuste - Arquitectónicas (Evolutivas por Fase)

| ID | Función Fitness | MVP | Fase 2+ | Umbral | Automatización |
|----|-----------------|-----|---------|--------|----------------|
| ARQ-01 | Acoplamiento módulos | Dependencias entre módulos del monolito | Llamadas síncronas entre microservicios | Dependencias explícitas | ArchUnit / dependency-check |
| ARQ-02 | Dependencias cíclicas | Ciclos entre packages del monolito | Ciclos entre servicios | 0 ciclos | madge / deptree |
| ARQ-03 | Tamaño módulos | Líneas de código por módulo | Líneas por microservicio | < 10K LOC | cloc + threshold check |
| ARQ-04 | Cobertura tests | % código cubierto | % código cubierto | > 80% | Jest/JUnit + SonarQube |
| ARQ-05 | Contract testing | BFF ↔ Monolito | Microservicio ↔ Microservicio | 0 contratos rotos | Pact / Spring Cloud Contract |
| ARQ-06 | Backward compatibility | Breaking changes API REST | Breaking changes API REST | 0 breaking changes | OpenAPI diff + CI gate |
| ARQ-07 | Schema evolution | N/A (no Kafka) | Eventos Kafka incompatibles | 0 incompatibilidades | Schema Registry + CI |
| ARQ-08 | Plugin isolation | N/A (hard-coded) | Plugins fuera de sandbox | 0 violaciones | Security scanning |
| ARQ-09 | Database per service | N/A (BD única) | BDs compartidas | 0 BDs compartidas | Architecture review |
| ARQ-10 | Hexagonal compliance | Imports infra en dominio | Imports infra en dominio | 0 imports | ArchUnit / custom linter |

**Nota:** Las funciones ARQ-07, ARQ-08, ARQ-09 no aplican en MVP (monolito modular). Se activan cuando se extraen microservicios.

### Evolución de Umbrales por Fase

| ID | Función | MVP | Fase 2 | Fase 3 | Fase 4 |
|----|---------|-----|--------|--------|--------|
| DISP-01 | Uptime | 99.5% | 99.9% | 99.9% | 99.99% |
| PERF-03 | Throughput | 100 TPS | 500 TPS | 2K TPS | 10K TPS |
| DISP-02 | MTTR | 15 min | 10 min | 5 min | 2 min |
| ESC-02 | Resource utilization | 40-70% | 30-60% | 20-50% | 20-50% |
| SEC-05 | Detección fraude | Reglas básicas | + ML patterns | + Real-time ML | + Predictive |

### Implementación en Pipeline CI/CD

```yaml
# Ejemplo: GitLab CI con fitness functions
stages:
  - build
  - test
  - fitness-check
  - deploy

fitness-check:
  stage: fitness-check
  parallel:
    matrix:
      - CHECK: [architecture, security, performance]
  script:
    # Arquitectónicas (ARQ-*)
    - |
      if [ "$CHECK" == "architecture" ]; then
        ./scripts/check-cyclic-deps.sh          # ARQ-02
        ./scripts/check-service-size.sh         # ARQ-03
        npx pact-verify                         # ARQ-05
        ./scripts/check-hexagonal-compliance.sh # ARQ-10
      fi
    # Seguridad (SEC-*)
    - |
      if [ "$CHECK" == "security" ]; then
        snyk test --severity-threshold=high     # SEC-01
        ./scripts/check-encryption-config.sh    # SEC-03, SEC-04
      fi
    # Rendimiento (PERF-*)
    - |
      if [ "$CHECK" == "performance" ]; then
        k6 run --out json=results.json load-tests/baseline.js
        ./scripts/validate-perf-thresholds.sh results.json  # PERF-01, PERF-02
      fi
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

---

## 8. Procesos Batch (Serverless)

**Nota:** Serverless (Lambda + Step Functions) es uno de los pocos patrones que SÍ se justifica desde MVP. Escala a cero cuando no hay batch, evitando pagar por infraestructura ociosa 22 horas/día.

| Proceso | Frecuencia | Volumen MVP | Tecnología |
|---------|------------|-------------|------------|
| Sync usuarios | Diaria 02:00 AM | ~50K registros | Lambda + Step Functions |
| Extractos bancos | Trimestral | ~500K transacciones | Lambda + S3 |
| Reporte Superintendencia | Semestral | ~1M transacciones | Athena + Glue |

```mermaid
graph TB
    subgraph "Batch Regulatorio - Serverless"
        TRIGGER[CloudWatch Events<br/>Scheduler]

        subgraph "Sync Diaria"
            LAMBDA_SYNC[Lambda Sync]
            SF_SYNC[Step Functions]
        end

        subgraph "Extractos Trimestrales"
            LAMBDA_EXTRACT[Lambda Extract]
            S3_EXTRACT[S3 Extractos]
        end

        subgraph "Reporte Semestral SF"
            ATHENA[Athena Query]
            GLUE[Glue ETL]
            SF_PORTAL[Portal Superintendencia]
        end

        TRIGGER -->|Diaria| SF_SYNC
        TRIGGER -->|Trimestral| LAMBDA_EXTRACT
        TRIGGER -->|Semestral| ATHENA

        LAMBDA_SYNC --> SF_SYNC
        LAMBDA_EXTRACT --> S3_EXTRACT
        ATHENA --> GLUE --> SF_PORTAL
    end

    style TRIGGER fill:#f39c12,stroke:#e67e22,color:#fff
    style SF_PORTAL fill:#e74c3c,stroke:#c0392b,color:#fff
```

---

## 9. Hoja de Ruta Evolutiva

### Evolución del Sistema y Arquitectura

```mermaid
gantt
    title Evolución de Empresa X - Arquitectura Pragmática
    dateFormat  YYYY-MM

    section Fase 1: MVP (Monolito)
    Monolito modular + PostgreSQL       :done, 2026-03, 3M
    Adaptadores 4 bancos (hard-coded)   :done, 2026-05, 3M
    Dispersión + Batch regulatorio      :active, 2026-07, 2M
    Lanzamiento MVP                     :milestone, 2026-09, 0d

    section Fase 2: Extracción
    Extraer Payments Service            :2026-10, 3M
    Extraer Payroll Service + Kafka     :2027-01, 3M
    CQRS básico + ML Antifraude         :2027-04, 3M
    +5-10 bancos consultas              :2027-06, 3M

    section Fase 3: Microkernel
    Plugin Engine + SDK público         :2027-10, 4M
    10+ servicios terceros              :2028-02, 4M

    section Fase 4: Event Sourcing
    Event Sourcing completo             :2028-06, 4M
    Multi-región + DR automático        :2028-10, 4M
```

### Fases: Negocio + Arquitectura

| Fase | Objetivo Negocio | Arquitectura | Patrones Nuevos | Meta usuarios |
|------|------------------|--------------|-----------------|---------------|
| **MVP** | Validar producto | Monolito modular + PostgreSQL | Hexagonal básico, Serverless batch | 10K-50K |
| **Fase 2** | Expansión | Microservicios selectivos + Kafka | CQRS, Event-Driven, Sagas | 100K-200K |
| **Fase 3** | Marketplace | Microkernel + Plugins | SDK público, Sandbox terceros | 500K-1M |
| **Fase 4** | Escala nacional | Event Sourcing + Multi-región | ES completo, DR automático | 2M-5M |

### Criterios de avance MVP → Fase 2

| Criterio | Umbral | Función Fitness relacionada |
|----------|--------|----------------------------|
| Usuarios activos mensuales | > 5,000 | Analytics |
| Empresas usando dispersión | > 10 | Analytics |
| NPS | > 70 | USA-01 |
| Disponibilidad 24/7 | > 99.5% | DISP-01 |
| Incidentes seguridad críticos | 0 | SEC-01, SEC-05 |

### Triggers de Evolución Arquitectónica

| Trigger | Métrica | Acción | Patrón a Agregar |
|---------|---------|--------|------------------|
| **Tráfico > 500 TPS** | PERF-03 | Extraer Payments/Payroll | Microservicios + Kafka |
| **Latencia > 2s frecuente** | PERF-01 | Agregar CQRS | Read models separados |
| **10+ bancos regionales** | Negocio | Implementar Plugin Engine | Microkernel |
| **Terceros quieren integrar** | Negocio | Publicar SDK | Microkernel + Sandbox |
| **Escala nacional (1M+ usuarios)** | Negocio | Migrar a Event Sourcing | ES + Multi-región |
| **Fallos frecuentes en banco X** | RES-01 | Agregar Circuit Breaker avanzado | Resilience patterns |

**Importante:** No agregar patrones hasta que el trigger se cumpla con datos reales.

### Estrategia de migración: Strangler Fig

```mermaid
graph TB
    subgraph "Fase 1 → Fase 2"
        OLD1[Sistema MVP]
        NEW1[Nuevas capacidades]
        PROXY1[Proxy de enrutamiento]

        PROXY1 -->|"Funcionalidad existente"| OLD1
        PROXY1 -->|"ACH, Billeteras"| NEW1
    end

    subgraph "Consolidación"
        UNIFIED[Sistema unificado<br/>Fase 2 completa]
    end

    OLD1 -.->|"Migración gradual"| UNIFIED
    NEW1 -.->|"Integración"| UNIFIED
```

---

## 10. Resumen Ejecutivo

### Principio Rector

> **"Start simple, evolve when pain points appear"**

### Diferenciadores de Empresa X

| Aspecto | Competencia | Empresa X |
|---------|-------------|-----------|
| Transferencias | Por banco | Universal (Bre-B) |
| Dispersión nómina | Múltiples procesos/comisiones | Un proceso, una comisión |
| Consultas | Por app bancaria | Consolidadas (4 bancos) |
| Evolución | Releases grandes | Incremental (feature flags) |
| Arquitectura | Big-bang desde día 1 | Evolutiva según dolor real |

### Arquitectura Evolutiva en una frase

> MVP con **monolito modular** que evoluciona hacia microservicios, event-driven y microkernel **cuando los datos justifican la complejidad**, habilitando transferencias universales vía Bre-B y evolución controlada mediante feature flags y funciones de ajuste.

### Beneficios del Enfoque Evolutivo

| Métrica | Enfoque Big-Bang | Enfoque Evolutivo | Mejora |
|---------|------------------|-------------------|--------|
| Time-to-market | 9-12 meses | 4-6 meses | **50% más rápido** |
| Costo mensual | $10K+ | $2-3K | **70% menos** |
| Tamaño equipo | 8-10 personas | 4-5 personas | **50% menos** |
| Riesgo técnico | MUY ALTO | BAJO | **Significativo** |
| Validación mercado | Después de invertir | Antes de complejizar | **Crítico** |

### Resumen de Funciones de Ajuste (Evolutivas)

| Categoría | MVP | Fase 2+ | Prioridad | Automatización |
|-----------|-----|---------|-----------|----------------|
| Seguridad | 7 | 7 | Must Have | 100% CI/CD + Runtime |
| Auditabilidad | 4 (audit log) | 4 (event sourcing) | Must Have | 100% CI/CD + Batch |
| Usabilidad | 4 | 4 | Must Have | 75% CI/CD + Analytics |
| Rendimiento | 5 | 5 | Must Have | 100% CI/CD + Runtime |
| Disponibilidad | 4 | 4 | Must Have | 100% Runtime |
| Escalabilidad | 1 (básica) | 3 | Should Have | 100% Runtime |
| Resiliencia | 1 (básica) | 3 | Should Have | 100% Runtime + Mensual |
| Observabilidad | 2 (básica) | 4 | Should Have | 100% CI/CD |
| Arquitectónicas | 6 (aplican) | 10 | Must Have | 100% CI/CD |
| **Total MVP** | **34** | **44** | - | **~95% automatizadas** |

**Nota:** Las funciones ARQ-07 (Kafka), ARQ-08 (Plugins), ARQ-09 (DB per service) no aplican en MVP.

---

## Referencias

| Ref | Autor | Título | Aplicación |
|-----|-------|--------|------------|
| [1] | Ford, Parsons, Kua | Building Evolutionary Architectures | Pilares, fitness functions |
| [2] | Richards, Ford | Fundamentals of Software Architecture | Arquitectura híbrida, Microkernel |
| [3] | Newman | Building Microservices | Microservicios, Strangler Fig |
| [4] | Richardson | Microservices Patterns | Event-Driven, CQRS, Resiliencia |
| [5] | Vernon | Implementing DDD | DOMA, dominios |
| [6] | Fowler | Feature Toggles | Feature flags |
| [7] | Hodgson | Feature Toggles | Gobernanza flags |
| [8] | Brown | C4 Model | Visualización arquitectura |
| [9] | Cockburn | Hexagonal Architecture | Ports & Adapters |

---

**Universidad EAFIT | Especialización en Desarrollo de Software | 2026-1**

