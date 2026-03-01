## 6. Estrategias para la evolución de la arquitectura

La evolución arquitectónica del sistema de Empresa X se fundamenta en el principio rector *"Start simple, evolve when pain points appear"* (Ford et al., 2017)[6], el cual establece que no debe agregarse complejidad arquitectónica hasta que el volumen, la escala o los requisitos del negocio lo justifiquen con datos reales. Este enfoque pragmático se sustenta en tres pilares interrelacionados: el cambio incremental mediante modificaciones pequeñas, verificables y reversibles; la validación continua a través de mecanismos automáticos que alertan cuando un cambio compromete los atributos de calidad; y el despliegue seguro con capacidad de llevar cambios a producción con confianza y rollback rápido.

La Figura 6.1 ilustra la relación entre los pilares de evolución y sus habilitadores técnicos: los feature flags soportan el cambio incremental y el despliegue seguro, las funciones de ajuste habilitan la validación continua, y el versionamiento de APIs complementa la capacidad de despliegue seguro.

**Figura 6.1.** Relación entre pilares de evolución y habilitadores técnicos

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
graph RL
    subgraph "Pilares de evolución"
        A[Cambio incremental]
        B[Validación continua]
        C[Despliegue seguro]
    end

    subgraph "Habilitadores técnicos"
        D[Feature flags]
        E[Versionamiento de APIs]
        F[Funciones de ajuste]
    end

    D --> A
    D --> C
    E --> C
    F --> B

    style A fill:#2c3e50,stroke:#1a252f,color:#ecf0f1
    style B fill:#2c3e50,stroke:#1a252f,color:#ecf0f1
    style C fill:#2c3e50,stroke:#1a252f,color:#ecf0f1
    style D fill:#e74c3c,stroke:#c0392b,color:#fff
    style E fill:#e74c3c,stroke:#c0392b,color:#fff
    style F fill:#e74c3c,stroke:#c0392b,color:#fff
```

### 6.1 Diferenciador de Empresa X

En el ecosistema financiero colombiano actual, el sistema Bre-B permite realizar transferencias inmediatas entre cualquier par de cuentas bancarias del país. Sin embargo, esta capacidad de transferencia no resuelve dos fricciones significativas que enfrentan usuarios y empresas: la fragmentación de la información financiera personal y la complejidad operativa de la dispersión de nóminas.

#### 6.1.1 Hub centralizador para personas naturales

Para las personas naturales, el diferenciador de Empresa X radica en funcionar como un hub centralizador de cuentas bancarias. Mediante integraciones directas con los cuatro bancos principales del país (Bancolombia, Davivienda, BBVA y Banco de Bogotá), que concentran aproximadamente el 85% de los activos del sistema bancario colombiano (Superintendencia Financiera de Colombia, 2023)[16], los usuarios pueden consultar saldos y movimientos de todas sus cuentas desde una única aplicación (Newman, 2021)[10]. Esta consolidación elimina la necesidad de alternar entre múltiples aplicaciones bancarias para obtener una visión completa de su situación financiera.

En términos de alcance funcional, las personas naturales acceden a transferencias P2P nacionales mediante Bre-B con cobertura del 100% de bancos, transferencias internacionales vía ACH, consulta consolidada de saldos y movimientos de los cuatro bancos filiales, y billetera digital propia con recarga vía PSE.

#### 6.1.2 Centralizador de dispersión de nómina para empresas

Mientras las personas naturales se benefician de la consolidación de información financiera, las empresas enfrentan un problema diferente: la dispersión de nóminas. En la situación actual, una empresa que paga a empleados con cuentas en diferentes bancos debe gestionar múltiples procesos de dispersión, cada uno con su propia integración técnica, comisión y procedimiento operativo. Como se observa en la Tabla 6.1, Empresa X transforma este escenario fragmentado en un proceso unificado.

**Tabla 6.1.** Comparación del proceso de dispersión de nómina

| Aspecto | Situación actual | Con Empresa X |
|---------|------------------|---------------|
| Procesos requeridos | Uno por cada banco destino | Un único proceso |
| Comisiones | Múltiples (una por banco) | Una única comisión |
| Integraciones técnicas | Una API por banco | Una sola API |
| Conciliación | Manual, por cada banco | Automática y consolidada |
| Archivos de carga | Formato diferente por banco | Un solo formato |

La dispersión de nómina se ejecuta a través de Bre-B, lo que asegura cobertura del 100% de los bancos del sistema financiero colombiano. El sistema ofrece además carga masiva de archivos, sincronización diaria y conciliación automática de pagos.

La Figura 6.2 contrasta el modelo tradicional de dispersión, donde la empresa debe establecer y mantener integraciones independientes con cada entidad bancaria, frente al modelo propuesto donde Empresa X actúa como punto único de integración. Esta centralización reduce la complejidad operativa de N integraciones a una sola, delegando a Empresa X la distribución hacia los bancos destino mediante Bre-B.

**Figura 6.2.** Comparación del modelo de dispersión de nómina tradicional versus centralizado

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
graph TB
    subgraph "Situación actual"
        EMP1[Empresa]
        EMP1 -->|"Proceso 1<br/>Comisión A"| BANCOL1[Bancolombia]
        EMP1 -->|"Proceso 2<br/>Comisión B"| DAVI1[Davivienda]
        EMP1 -->|"Proceso 3<br/>Comisión C"| BBVA1[BBVA]
        EMP1 -->|"Proceso 4<br/>Comisión D"| BOGOTA1[Bco. Bogotá]
    end

    subgraph "Con Empresa X"
        EMP2[Empresa]
        EMP2 -->|"Un proceso<br/>Una comisión"| EMPX[Empresa X]
        EMPX -->|"Bre-B"| BANCOL2[Bancolombia]
        EMPX -->|"Bre-B"| DAVI2[Davivienda]
        EMPX -->|"Bre-B"| BBVA2[BBVA]
        EMPX -->|"Bre-B"| BOGOTA2[Bco. Bogotá]
    end

    style EMPX fill:#e74c3c,stroke:#c0392b,color:#fff
```

#### 6.1.3 Estrategia de canales de integración

Tanto la consolidación de cuentas para personas como la dispersión de nómina para empresas dependen de integraciones con el sistema financiero. Estas integraciones no son homogéneas: algunas funcionalidades pueden aprovechar la infraestructura nacional Bre-B, mientras que otras requieren convenios directos con cada entidad.

La arquitectura contempla una estrategia dual que combina la infraestructura nacional Bre-B con integraciones directas para funcionalidades que requieren acceso a información de cuentas (Richards y Ford, 2020)[11]. En la Tabla 6.2 se detallan los canales de integración y su cobertura.

**Tabla 6.2.** Canales de integración y cobertura funcional

| Canal | Funcionalidad | Cobertura | Justificación |
|-------|---------------|-----------|---------------|
| Bre-B | Transferencias P2P nacionales | 100% bancos | Sistema de pagos en tiempo real, disponible para todos |
| Bre-B | Dispersión de nómina | 100% bancos | Solo transfiere dinero, no requiere consulta previa |
| ACH | Transferencias internacionales | Internacional | Verificación asíncrona para operaciones cross-border |
| Integración directa | Consulta de saldos y movimientos | 4 bancos (85% activos)[16] | Requiere convenio y APIs específicas de cada entidad |

Estas integraciones directas con los cuatro bancos principales constituyen además una barrera de entrada competitiva: establecer los convenios requiere negociación comercial, cumplimiento de requisitos de seguridad y desarrollo técnico específico para cada entidad.

#### 6.1.4 Metas de captación por fase

Con el diferenciador técnico y comercial definido, corresponde establecer las metas de captación que guiarán la evolución del sistema.

Las metas de captación se definieron de manera conservadora, tomando como referencia la escala alcanzada por competidores consolidados: Nequi reportó más de 20 millones de usuarios registrados con 15 millones activos (Nequi, 2024)[14], mientras que Daviplata alcanzó 18.5 millones de clientes (Davivienda, 2024)[15]. La Tabla 6.3 detalla las metas por fase.

**Tabla 6.3.** Metas de captación de usuarios por fase

| Fase | Usuarios personas | Empresas | Empleados cubiertos |
|------|-------------------|----------|---------------------|
| MVP (Año 1) | 10,000 - 50,000 | 15 - 30 | 35,000 - 70,000 |
| Fase 2 (Año 2) | 100,000 - 200,000 | 100 - 200 | 150,000 - 300,000 |
| Fase 3 (Año 3) | 500,000 - 1,000,000 | 500 - 800 | 500,000 - 1,000,000 |
| Fase 4 (Año 4+) | 2,000,000 - 5,000,000 | 1,500+ | 2,000,000+ |

Estas metas justifican el enfoque evolutivo de la arquitectura: el MVP debe soportar hasta 50,000 usuarios, volumen que puede manejarse con un monolito modular bien diseñado. La migración hacia microservicios se activa cuando el crecimiento real demuestra la necesidad de escalabilidad independiente por dominio.

### 6.2 Feature flags y estrategias de despliegue

Una vez definido el diferenciador de negocio y las metas de crecimiento, resulta necesario establecer los mecanismos técnicos que permitirán evolucionar el sistema de manera controlada. El primero de estos mecanismos son los feature flags, que constituyen el habilitador principal para el cambio incremental en la arquitectura de Empresa X (Fowler, 2016)[8].

El análisis de las necesidades de despliegue identificó cuatro tipos de toggles, cada uno con propósitos y ciclos de vida diferenciados. La Tabla 6.4 resume estas categorías y su aplicación concreta en el contexto del sistema.

**Tabla 6.4.** Tipos de feature flags y su aplicación en Empresa X

| Tipo | Propósito | Duración | Ejemplo en Empresa X |
|------|-----------|----------|----------------------|
| **Release** | Lanzamiento gradual | Días a semanas (máx. 30 días) | Integración Davivienda: interno → 5% → 50% → 100% |
| **Experiment** | Pruebas A/B | Semanas a meses (máx. 90 días) | PIN vs biométrica para confirmar transferencias |
| **Ops** | Control operacional | Indefinida (revisión trimestral) | Modo degradado: ML fraude → reglas básicas |
| **Permission** | Acceso por segmento | Largo plazo | Solo 4 bancos filiales pueden consultar saldos |

Cada tipo de toggle cumple una función específica en la estrategia de evolución. Los Release Toggles se aplicarían para la integración progresiva de nuevos bancos, siguiendo una secuencia de activación controlada que minimiza el riesgo de afectar a usuarios existentes. Los Experiment Toggles facilitarían pruebas A/B, como la comparación entre métodos de autenticación, donde la decisión final depende de datos reales de uso. Por su parte, los Ops Toggles permitirían activar modos degradados ante contingencias operativas, mientras que los Permission Toggles gestionarían restricciones de acceso por segmento de usuarios. La Figura 6.3 representa la relación entre cada categoría y su ciclo de vida esperado.

**Figura 6.3.** Tipos de feature flags y su duración típica

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
graph TB
    subgraph "Tipos de feature flags"
        R[Release toggles<br/>Lanzamiento gradual]
        E[Experiment toggles<br/>Pruebas A/B]
        O[Ops toggles<br/>Control operacional]
        P[Permission toggles<br/>Acceso por segmento]
    end

    subgraph "Duración típica"
        RD[Días a semanas]
        ED[Semanas a meses]
        OD[Indefinida]
        PD[Largo plazo]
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

#### 6.2.1 Estrategias de despliegue

Los feature flags por sí solos no garantizan despliegues seguros; requieren combinarse con estrategias de despliegue que controlen cómo se distribuye el código hacia producción (Newman, 2021)[10]. La selección de la estrategia depende de dos factores: la velocidad requerida para revertir cambios problemáticos y el costo de infraestructura que la organización puede asumir. La Tabla 6.5 caracteriza las tres estrategias contempladas para Empresa X.

**Tabla 6.5.** Estrategias de despliegue y sus características

| Estrategia | Cuándo usar | Rollback | Costo |
|------------|-------------|----------|-------|
| **Blue/Green** | Infraestructura crítica, actualizaciones de seguridad | Instantáneo (switch en balanceador) | Alto (duplicación de infraestructura) |
| **Canary** | Nuevas funcionalidades, integración de bancos | Gradual (reducción de porcentaje) | Medio |
| **Rolling Update** | Correcciones menores, parches de rutina | Automático (readiness probes) | Bajo |

El despliegue Blue/Green mantiene dos entornos paralelos que permiten rollback instantáneo mediante conmutación del balanceador de carga. El despliegue Canary dirige tráfico gradualmente hacia la nueva versión, permitiendo validación progresiva. El Rolling Update reemplaza instancias gradualmente con rollback automático basado en health checks (Richardson, 2018)[12].

Estas estrategias pueden combinarse para minimizar el downtime. La combinación de Blue/Green con Rolling Update permite actualizar las instancias del entorno Green de forma gradual antes de conmutar el tráfico, reduciendo el riesgo de un switch abrupto del 100%. De igual manera, Blue/Green con Canary posibilita validar la nueva versión con un porcentaje reducido de usuarios antes de completar la migración total, combinando la seguridad del rollback instantáneo con la validación progresiva en producción.

La selección de la combinación apropiada depende del tipo de cambio y el nivel de riesgo asociado. La Tabla 6.6 relaciona escenarios típicos de Empresa X con la estrategia de despliegue y el tipo de feature flag correspondiente.

**Tabla 6.6.** Combinación de estrategias de despliegue y feature flags por escenario

| Escenario | Estrategia de despliegue | Feature flag |
|-----------|--------------------------|--------------|
| Integración de nuevo banco (ej. BBVA) | Canary 5% → 25% → 100% | Release toggle |
| Actualización de seguridad crítica | Blue/Green | Ops toggle |
| Corrección de errores | Rolling Update | No requiere |
| Nuevo flujo de experiencia de usuario | Canary 50% | Experiment toggle |


### 6.3 Versionamiento de APIs y contratos dirigidos por el consumidor

Complementario a los feature flags, el versionamiento de APIs constituye el segundo habilitador técnico que posibilita modificar el sistema sin afectar a los consumidores existentes. Mientras los feature flags controlan qué funcionalidades están activas, el versionamiento de APIs gestiona cómo se exponen esas funcionalidades hacia el exterior.

La estrategia adoptada para Empresa X emplea versionamiento por URL, siguiendo el patrón `/api/v1/transferencias` para la versión original y `/api/v2/transferencias` para versiones con cambios en el contrato (Newman, 2021)[10]. Esta aproximación facilita la coexistencia de múltiples versiones y ofrece claridad en el ruteo de solicitudes, dado que la versión es visible directamente en la ruta del recurso.

#### 6.3.1 Ciclo de vida de las versiones

Cada versión de API transita por tres estados durante su existencia, desde el momento en que se publica hasta su eventual retiro. La Tabla 6.7 caracteriza estos estados y los compromisos asociados a cada uno, mientras que la Figura 6.4 representa visualmente las transiciones.

**Tabla 6.7.** Estados del ciclo de vida de versiones de API

| Estado | Descripción | Soporte | Compromiso |
|--------|-------------|---------|------------|
| **Activa** | Versión recomendada para nuevas integraciones | Mejoras y correcciones continuas | Disponibilidad asegurada |
| **Deprecada** | Funcional pero no recomendada | Solo correcciones de seguridad crítica | Mínimo 6 meses antes de retiro |
| **Retirada** | Eliminada del sistema | Sin soporte | Notificación previa a consumidores |

El compromiso de seis meses de aviso antes de retirar una versión deprecada proporciona tiempo suficiente para que los consumidores migren sus integraciones de manera planificada.

**Figura 6.4.** Ciclo de vida de versiones de API

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
stateDiagram-v2
    [*] --> Activa: Nueva versión
    Activa --> Deprecada: Nueva versión disponible
    Deprecada --> Retirada: 6+ meses
    Retirada --> [*]

    Activa: Recomendada
    Activa: Mejoras continuas
    Deprecada: Funcional
    Deprecada: Solo fixes críticos
    Retirada: Eliminada
```

#### 6.3.2 Validación automática de compatibilidad

El versionamiento manual de APIs no resulta suficiente para evitar breaking changes accidentales. Para complementarlo, las funciones de ajuste arquitectónicas validan automáticamente la compatibilidad hacia atrás en cada commit del pipeline de CI/CD (Richards y Ford, 2020)[11]. La Tabla 6.8 describe las dos funciones específicas que protegen los contratos de API.

**Tabla 6.8.** Funciones de ajuste para validación de contratos de API

| Función | Verificación | Herramienta | Acción ante fallo |
|---------|--------------|-------------|-------------------|
| ARQ-05 | Contratos entre BFF y monolito | Pact / Spring Cloud Contract | Bloquea merge |
| ARQ-06 | Breaking changes en API REST | Comparación OpenAPI | Bloquea pipeline CI/CD |

La función ARQ-05 asegura cero contratos rotos mediante pruebas de contrato que verifican que el consumidor (BFF) y el proveedor (monolito) mantienen expectativas compatibles. La función ARQ-06 detecta cambios incompatibles comparando la especificación OpenAPI actual contra la versión anterior, identificando modificaciones como eliminación de campos, cambios de tipo o restricciones adicionales en parámetros requeridos.

### 6.4 Patrón Strangler Fig para migraciones incrementales

Los mecanismos descritos hasta ahora —feature flags, estrategias de despliegue y versionamiento de APIs— habilitan cambios controlados dentro de una arquitectura existente. Sin embargo, la evolución de Empresa X contempla una transformación más profunda: la migración gradual del monolito modular hacia microservicios. Para esta transición estructural se adopta el patrón Strangler Fig (Fowler, 2004)[7].

Este patrón, cuyo nombre alude a las higueras que crecen alrededor de árboles existentes hasta eventualmente reemplazarlos, posibilita que el sistema antiguo y el nuevo coexistan durante la transición. Un proxy de enrutamiento dirige el tráfico hacia el componente correspondiente según la funcionalidad solicitada, lo que elimina la necesidad de migraciones "big bang" que históricamente han demostrado ser riesgosas en sistemas financieros.

#### 6.4.1 Mecánica del patrón

Durante la transición de la Fase 1 (MVP) hacia la Fase 2, el proxy de enrutamiento actúa como fachada única, direccionando las solicitudes hacia el sistema correspondiente según la funcionalidad requerida. La Figura 6.5 ilustra esta mecánica.

**Figura 6.5.** Aplicación del patrón Strangler Fig en la transición MVP a Fase 2

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%

graph LR
    subgraph "Clientes"
        APP[Aplicación móvil]
        WEB[Portal web]
    end

    subgraph "Capa de enrutamiento"
        PROXY[Proxy de enrutamiento]
    end

    subgraph "Fase 1 - MVP"
        MONO[Monolito modular]
    end

    subgraph "Fase 2 - Servicios extraídos"
        PAY[Servicio Payments]
        PAYROLL[Servicio Payroll]
        ACH[Servicio ACH]
    end

    APP --> PROXY
    WEB --> PROXY
    PROXY -->|"Funcionalidad existente"| MONO
    PROXY -->|"Transferencias"| PAY
    PROXY -->|"Dispersión nómina"| PAYROLL
    PROXY -->|"Transferencias intl."| ACH

    style PROXY fill:#3498db,stroke:#2980b9,color:#fff
    style MONO fill:#95a5a6,stroke:#7f8c8d,color:#fff
    style PAY fill:#e74c3c,stroke:#c0392b,color:#fff
    style PAYROLL fill:#e74c3c,stroke:#c0392b,color:#fff
    style ACH fill:#e74c3c,stroke:#c0392b,color:#fff
```

Durante la transición, el proxy direcciona la funcionalidad existente al sistema MVP mientras deriva las nuevas capacidades hacia los servicios extraídos. La consolidación ocurre mediante migración gradual hasta que el monolito se reduce progresivamente y los servicios extraídos asumen la totalidad de las responsabilidades.

#### 6.4.2 Disparadores de extracción

El patrón Strangler Fig no prescribe cuándo extraer cada componente; esa decisión debe basarse en métricas operativas concretas. La aplicación del patrón en Empresa X se rige por disparadores cuantificables que determinan el momento óptimo para cada extracción (Ford et al., 2017)[6]. La Tabla 6.9 establece los tres disparadores principales y las acciones que desencadenan.

**Tabla 6.9.** Disparadores para extracción de servicios del monolito

| Disparador | Umbral | Acción | Justificación |
|------------|--------|--------|---------------|
| Tráfico transaccional | > 500 TPS | Extraer servicios Payments y Payroll | Escalabilidad independiente por dominio |
| Integraciones bancarias | > 10 bancos | Implementar Plugin Engine (Microkernel) | Gestión dinámica de adaptadores |
| Base de usuarios | > 1 millón | Migrar a Event Sourcing completo | Requisitos de ML histórico y escala nacional |

Estos disparadores permiten postergar la complejidad arquitectónica hasta que las métricas operativas demuestren una necesidad real, evitando la sobre-ingeniería prematura.

#### 6.4.3 Funciones de ajuste para migración

Las funciones de ajuste verifican que la migración incremental no comprometa la integridad del sistema. La Tabla 6.10 describe las validaciones específicas para el proceso de extracción.

**Tabla 6.10.** Funciones de ajuste para migración Strangler Fig

| Función | Verificación | Umbral | Cadencia |
|---------|--------------|--------|----------|
| MIG-01 | Paridad funcional entre monolito y servicio extraído | 100% tests pasan en ambos | Por deployment |
| MIG-02 | Latencia del proxy de enrutamiento | < 5ms overhead | Continua |
| MIG-03 | Tráfico migrado sin errores | < 0.1% error rate | Por incremento de % |

### 6.5 Extensibilidad basada en eventos

El patrón Strangler Fig resuelve la mecánica de extracción de servicios, pero no aborda cómo estos servicios se comunicarán entre sí una vez separados. En el monolito modular, los módulos se invocan mediante llamadas síncronas dentro del mismo proceso; esta aproximación deja de ser viable cuando los módulos se convierten en servicios independientes con ciclos de vida autónomos.

La arquitectura dirigida por eventos (EDA) responde a esta necesidad, estableciendo un modelo de comunicación asíncrona que desacopla temporalmente a productores y consumidores (Hohpe y Woolf, 2003)[9]. Este desacoplamiento resulta particularmente valioso en el dominio financiero, donde operaciones como la detección de fraude o el envío de notificaciones no deben bloquear el flujo principal de una transferencia.

#### 6.5.1 Evolución de la comunicación inter-módulo

El modelo de comunicación entre componentes no permanece estático; evoluciona conforme aumentan las necesidades de escala y desacoplamiento. La Tabla 6.11 contrasta los enfoques de comunicación entre el MVP y las fases posteriores, evidenciando la transición de llamadas síncronas a mensajería asíncrona.

**Tabla 6.11.** Evolución del modelo de comunicación por fase

| Aspecto | MVP (Fase 1) | Fase 2+ |
|---------|--------------|---------|
| Comunicación | Síncrona (in-process) | Asíncrona (eventos) |
| Transacciones | ACID nativas PostgreSQL | Sagas con compensación |
| Infraestructura | Base de datos única | Apache Kafka como bus de eventos |
| Comandos | Llamadas directas entre módulos | Eventos asíncronos |
| Queries | Acceso directo a repositorios | HTTP/gRPC con caché |

A partir de la Fase 2, Apache Kafka actúa como bus central de comunicación entre los servicios, según se representa en la Figura 6.6.

**Figura 6.6.** Arquitectura dirigida por eventos con Apache Kafka

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
graph TB
    subgraph "Productores"
        PAY[Servicio Payments]
        PAYROLL[Servicio Payroll]
        USER[Servicio Users]
    end

    subgraph "Bus de eventos"
        KAFKA[Apache Kafka]
        DLQ[Dead Letter Queue]
    end

    subgraph "Consumidores"
        NOTIF[Notificaciones]
        AUDIT[Auditoría]
        FRAUD[Detección fraude]
    end

    PAY -->|"TransferCompleted"| KAFKA
    PAYROLL -->|"PayrollProcessed"| KAFKA
    USER -->|"UserCreated"| KAFKA

    KAFKA --> NOTIF
    KAFKA --> AUDIT
    KAFKA --> FRAUD
    KAFKA -.->|"Mensajes fallidos"| DLQ

    style KAFKA fill:#e74c3c,stroke:#c0392b,color:#fff
    style DLQ fill:#95a5a6,stroke:#7f8c8d,color:#fff
```

#### 6.5.2 Beneficios de la arquitectura dirigida por eventos

Más allá del desacoplamiento temporal, la adopción de EDA aporta beneficios adicionales para la extensibilidad y resiliencia del sistema. La Tabla 6.12 enumera estos beneficios y ejemplifica cómo se materializan en el contexto de Empresa X.

**Tabla 6.12.** Beneficios de la arquitectura dirigida por eventos

| Beneficio | Descripción | Aplicación en Empresa X |
|-----------|-------------|-------------------------|
| Desacoplamiento temporal | Productores y consumidores no requieren disponibilidad simultánea | Notificaciones pueden procesarse en diferido sin afectar transferencias |
| Resiliencia ante fallos | Colas de mensajes muertos (DLQ) con alertas | Mensajes fallidos se preservan para reprocesamiento |
| Procesamiento asíncrono | Operaciones no bloquean el flujo principal | Detección de fraude analiza transacciones sin impactar latencia |
| Auditoría natural | Cada evento constituye un registro inmutable | Trazabilidad completa de operaciones financieras |

#### 6.5.3 Patrón Microkernel para extensibilidad

Los beneficios de EDA aplican a la comunicación interna entre servicios propios. Sin embargo, la extensibilidad también debe contemplar la integración con terceros: bancos adicionales, fintechs aliadas y eventualmente desarrolladores externos que quieran construir sobre la plataforma.

El patrón Microkernel, incorporado en la Fase 3, responde a esta necesidad mediante un sistema de plugins que permite agregar integraciones sin modificar el core del sistema (Richards y Ford, 2020)[11]. La Figura 6.7 presenta la arquitectura del Plugin Engine.

**Figura 6.7.** Arquitectura del patrón Microkernel con Plugin Engine

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
graph TB
    subgraph "Core del sistema"
        ENGINE[Plugin Engine Core]
        REGISTRY[Registro Consul]
    end

    subgraph "Plugins - Sandbox aislado"
        P1[Plugin Banco A]
        P2[Plugin Banco B]
        P3[Plugin Fintech X]
    end

    subgraph "Controles"
        CB[Circuit Breakers]
        RL[Resource Limits]
    end

    ENGINE --> REGISTRY
    REGISTRY --> P1
    REGISTRY --> P2
    REGISTRY --> P3

    P1 --> CB
    P2 --> CB
    P3 --> CB
    CB --> RL

    style ENGINE fill:#3498db,stroke:#2980b9,color:#fff
    style REGISTRY fill:#3498db,stroke:#2980b9,color:#fff
    style P1 fill:#e74c3c,stroke:#c0392b,color:#fff
    style P2 fill:#e74c3c,stroke:#c0392b,color:#fff
    style P3 fill:#e74c3c,stroke:#c0392b,color:#fff
```

El Plugin Engine Core gestiona el ciclo de vida de los plugins, mientras que Consul permite el descubrimiento dinámico. Cada plugin se ejecuta en un sandbox aislado mediante Docker/gVisor, con límites de recursos y circuit breakers independientes que previenen la propagación de fallos hacia el core del sistema.

#### 6.5.4 Funciones de ajuste para eventos y plugins

La introducción de mensajería asíncrona y plugins de terceros requiere funciones de ajuste específicas que verifiquen tanto la integridad de la comunicación como el aislamiento de código externo. La Tabla 6.13 especifica las cinco validaciones que protegen estos componentes.

**Tabla 6.13.** Funciones de ajuste para arquitectura de eventos y plugins

| Función | Verificación | Umbral | Cadencia |
|---------|--------------|--------|----------|
| EDA-01 | Mensajes en DLQ sin procesar | < 100 mensajes | Continua |
| EDA-02 | Latencia de consumo de eventos | < 500ms p99 | Continua |
| EDA-03 | Compatibilidad de esquemas Kafka | 0 incompatibilidades | Por deployment |
| PLG-01 | Aislamiento de plugins (security scan) | 0 vulnerabilidades críticas | Semanal |
| PLG-02 | Consumo de recursos por plugin | < límites definidos | Continua |

### 6.6 Evolución de bases de datos

Las secciones anteriores abordaron la evolución del código y la comunicación entre servicios. No obstante, existe un componente que frecuentemente se convierte en el cuello de botella de las migraciones: la base de datos. Modificar esquemas en producción sin causar downtime ni romper versiones anteriores del código representa uno de los desafíos técnicos más complejos en sistemas que operan 24/7, como es el caso de una plataforma financiera.

Para abordar este desafío, la evolución del esquema de base de datos sigue el patrón Expand-Contract, que estructura las modificaciones en fases que permiten la coexistencia de múltiples versiones del código (Newman, 2021)[10].

#### 6.6.1 Patrón Expand-Contract

El patrón Expand-Contract se ejecuta en tres fases secuenciales que posibilitan migraciones sin downtime. La Tabla 6.14 describe las fases y su impacto en el estado de la base de datos.

**Tabla 6.14.** Fases del patrón Expand-Contract para evolución de esquemas

| Fase | Acción | Estado de la base de datos | Código |
|------|--------|---------------------------|--------|
| 1. Expand | Agregar columna nueva | Ambas columnas coexisten | Escribe en ambas columnas |
| 2. Migrate | Transición de lectura | Ambas columnas activas | Lee de nueva, escribe en ambas |
| 3. Contract | Eliminar columna antigua | Solo columna nueva | Opera exclusivamente con nueva |

La secuencia temporal del patrón, visualizada en la Figura 6.8, muestra cómo cada fase permite deployments independientes sin afectar la disponibilidad del servicio.

**Figura 6.8.** Secuencia del patrón Expand-Contract para migraciones sin downtime

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
graph TB
    subgraph "Fase 1: Expand"
        E1[Deploy: Agregar columna]
        E2[V1 escribe en ambas]
    end

    subgraph "Fase 2: Migrate"
        M1[Deploy: Leer de nueva]
        M2[Migrar datos históricos]
    end

    subgraph "Fase 3: Contract"
        C1[Verificar consumidores]
        C2[Deploy: Eliminar antigua]
    end

    E1 --> E2
    E2 --> M1
    M1 --> M2
    M2 --> C1
    C1 --> C2

    style E1 fill:#3498db,stroke:#2980b9,color:#fff
    style E2 fill:#3498db,stroke:#2980b9,color:#fff
    style M1 fill:#e67e22,stroke:#d35400,color:#fff
    style M2 fill:#e67e22,stroke:#d35400,color:#fff
    style C1 fill:#27ae60,stroke:#1e8449,color:#fff
    style C2 fill:#27ae60,stroke:#1e8449,color:#fff
```

Este patrón permite que múltiples versiones del código coexistan durante la migración, eliminando la necesidad de ventanas de mantenimiento y reduciendo el riesgo de rollback.

#### 6.6.2 Auditabilidad en el MVP

Mientras el patrón Expand-Contract aborda los cambios estructurales del esquema, la auditabilidad requiere consideraciones adicionales en el contexto regulatorio colombiano. La Superintendencia Financiera exige trazabilidad completa de todas las operaciones durante un período mínimo de siete años.

Para el MVP, la auditabilidad se implementa mediante una tabla `audit_log` simple con permisos `REVOKE UPDATE/DELETE`, cumpliendo estos requisitos regulatorios sin requerir Event Sourcing completo (Vernon, 2013)[13]. La Tabla 6.15 detalla las características de esta implementación.

**Tabla 6.15.** Características de la tabla audit_log para el MVP

| Característica | Implementación | Beneficio |
|----------------|----------------|-----------|
| Inmutabilidad | `REVOKE UPDATE, DELETE ON audit_log` | Protege la integridad de registros |
| Trazabilidad | Campos: who, what, when, correlation_id | Cumple requisitos de auditoría |
| Retención | Particiones mensuales en PostgreSQL | Retención de 7 años según regulación |
| Almacenamiento | Archivado a S3 Glacier para particiones antiguas | Optimización de costos |

Esta tabla append-only asegura inmutabilidad, trazabilidad completa del quién, qué y cuándo, y retención de siete años mediante particiones de PostgreSQL. El Event Sourcing completo se posterga hasta la Fase 4, cuando la escala nacional y los requisitos de ML histórico lo justifiquen.

#### 6.6.3 Funciones de ajuste para bases de datos y auditoría

La integridad del esquema y la auditabilidad del sistema requieren validación continua. La Tabla 6.16 detalla las seis funciones de ajuste que protegen estos aspectos, incluyendo verificaciones de migraciones reversibles, tiempos de ejecución y completitud de registros de auditoría.

**Tabla 6.16.** Funciones de ajuste para evolución de bases de datos y auditoría

| Función | Verificación | Umbral | Cadencia |
|---------|--------------|--------|----------|
| DB-01 | Migraciones reversibles (rollback scripts) | 100% migraciones con rollback | Por deployment |
| DB-02 | Tiempo de migración en producción | < 30 segundos por migración | Por deployment |
| AUD-01 | Transacciones con correlation_id | 100% transacciones trazables | Continua |
| AUD-02 | Integridad de hashes en audit_log | 0 inconsistencias | Diaria |
| AUD-03 | Retención mínima de registros | ≥ 7 años según regulación | Semanal |
| AUD-04 | Cobertura de triggers de auditoría | 0 gaps en captura de cambios | Diaria |


### 6.7 Del ideal al mundo real: fases de evolución

Las secciones anteriores presentaron los habilitadores técnicos que posibilitan la evolución controlada del sistema: los feature flags para cambio incremental, el versionamiento de APIs para compatibilidad con consumidores, el patrón Strangler Fig para migración estructural, la arquitectura dirigida por eventos para comunicación desacoplada, y el patrón Expand-Contract para evolución de esquemas. Cada uno de estos mecanismos aborda un aspecto específico de la evolución; la presente sección los integra en un plan cohesivo que demuestra cómo Empresa X transitará del mundo ideal al mundo real de manera progresiva.

El "mundo ideal" representa la arquitectura completa descrita en secciones anteriores del documento: microservicios, Event Sourcing, Kafka, Microkernel y todas las capacidades avanzadas. El "mundo real" reconoce que implementar todo esto desde el día uno sería costoso, riesgoso y probablemente innecesario para el volumen inicial de usuarios. La transición entre ambos mundos se estructura en cuatro fases con disparadores cuantificables que determinan cuándo agregar complejidad arquitectónica (Ford et al., 2017)[6].

#### 6.7.1 Comparación de enfoques

El enfoque denominado "Big-Bang" consiste en implementar desde el día uno la arquitectura del "mundo ideal" descrita anteriormente: los diez o más microservicios, Kafka como bus de eventos, CQRS, Event Sourcing completo, Microkernel con plugins dinámicos y todas las capacidades avanzadas previstas para el estado de madurez del sistema (Newman, 2021)[10]. En contraste, el enfoque evolutivo posterga esta complejidad hasta que métricas operativas concretas la justifiquen, comenzando con una arquitectura deliberadamente simple.

La Tabla 6.17 contrasta las implicaciones de adoptar cada enfoque en el contexto de Empresa X.

**Tabla 6.17.** Comparación entre enfoque Big-Bang y enfoque evolutivo

| Aspecto | Enfoque Big-Bang | Enfoque evolutivo |
|---------|------------------|-------------------|
| Arquitectura MVP | 10+ microservicios + Kafka + CQRS + Event Sourcing | 1 monolito modular + PostgreSQL |
| Tamaño del equipo | 8-10 personas | 4-5 personas |
| Time-to-market | 9-12 meses | 4-6 meses |
| Costo mensual infraestructura | > $10,000 USD | $2,000 - $3,000 USD |
| Nivel de riesgo técnico | Muy alto (complejidad antes de validar) | Bajo (simple, probado) |
| Disponibilidad sistema | 99.7% (3 servicios × 99.9%) | 99.9% (monolito único) |
| Validación de mercado | Después de invertir | Antes de complejizar |

El enfoque evolutivo permite validar el producto con usuarios reales antes de comprometer recursos significativos en complejidad arquitectónica, reduciendo el riesgo de construir capacidades que el mercado no demanda.

#### 6.7.2 Evolución de patrones por fase

La arquitectura de Empresa X no implementa todos los patrones desde el inicio; los incorpora progresivamente según la fase de madurez del sistema. Esta incorporación gradual se detalla en la Tabla 6.18, donde una marca ✅ indica que el patrón está activo y una marca ❌ que no se ha incorporado aún.

**Tabla 6.18.** Matriz de patrones arquitectónicos por fase

| Patrón | MVP | Fase 2 | Fase 3 | Fase 4 |
|--------|-----|--------|--------|--------|
| Monolito modular | ✅ Base | Extracción selectiva | - | - |
| Microservicios | ❌ | ✅ Payments + Payroll | ✅ Todos | ✅ Optimizado |
| Event-Driven (Kafka) | ❌ | ✅ Entre servicios | ✅ | ✅ |
| CQRS | ❌ | ✅ Básico en Payments | ✅ | ✅ Avanzado |
| Event Sourcing | ❌ Audit log simple | ❌ | ❌ | ✅ Completo |
| Hexagonal | ✅ Adaptadores simples | ✅ | ✅ | ✅ |
| Microkernel | ❌ Hard-coded | ❌ | ✅ Plugins | ✅ SDK público |
| Serverless | ✅ Batch básico | ✅ | ✅ | ✅ Optimizado |

Postergar patrones complejos no es una decisión arbitraria; se fundamenta en datos concretos sobre el volumen esperado y las capacidades del equipo. Cada postergación tiene un disparador específico que motivaría su incorporación, según se justifica en la Tabla 6.19.

**Tabla 6.19.** Justificación de postergación de patrones arquitectónicos

| Patrón postergado | Razón para no incluir en MVP | Disparador para incorporarlo |
|-------------------|------------------------------|------------------------------|
| Microservicios | 50,000 usuarios caben en una instancia | Tráfico > 500 TPS |
| Kafka | PostgreSQL ACID es suficiente para el volumen inicial | Necesidad de desacoplamiento entre servicios |
| Event Sourcing | Audit log tradicional cumple la regulación | Escala nacional, requisitos de ML histórico |
| Microkernel | 4 bancos conocidos se integran más rápido hard-coded | 10+ bancos externos, terceros quieren integrar |

Esta postergación deliberada refleja el principio de la Ley de Conway (Conway, 1968)[5]: la estructura del sistema debe alinearse con la capacidad real del equipo y las necesidades validadas del negocio. La Figura 6.9 visualiza esta evolución arquitectónica completa, mostrando cómo los componentes del MVP se transforman progresivamente y los disparadores que motivan cada transición.

**Figura 6.9.** Evolución arquitectónica por fases y disparadores de transición

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
graph TB
    subgraph "Evolución arquitectónica"
        subgraph "MVP: Monolito modular"
            MVP_MONO[Monolito Spring Boot<br/>Módulos separados]
            MVP_DB[(PostgreSQL única<br/>+ Audit Log)]
            MVP_CACHE[Redis Cache]
        end

        subgraph "Fase 2: Extracción selectiva"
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

#### 6.7.3 Arquitectura del MVP

La visualización anterior presenta el panorama completo de la evolución; corresponde ahora detallar el punto de partida: la arquitectura del MVP. Este utiliza un monolito modular con módulos separados por dominio, diseñado desde el inicio para facilitar la extracción futura de servicios. La Figura 6.10 presenta la arquitectura completa del MVP, incluyendo las capas de cliente, API, negocio e integraciones externas.

**Figura 6.10.** Arquitectura del monolito modular para el MVP

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#3498db', 'primaryTextColor': '#fff', 'primaryBorderColor': '#2980b9', 'lineColor': '#7f8c8d', 'secondaryColor': '#27ae60', 'tertiaryColor': '#f4ecf7', 'background': '#ffffff'}}}%%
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
        subgraph "Módulos"
            PAYMENTS[PaymentsModule]
            ACCOUNTS[AccountsModule]
            PAYROLL[PayrollModule]
            FRAUD[FraudModule<br/>Reglas básicas]
            AUDIT[AuditModule<br/>Append-only log]
        end

        DB[(PostgreSQL única<br/>ACID + Audit Log)]
        CACHE[Redis Cache]
    end

    subgraph "Integraciones externas"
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

La estructura de directorios del monolito modular, representada en el Listado 6.1, sigue una organización por dominios con arquitectura hexagonal. Cada módulo contiene tres capas: `domain/` para la lógica de negocio, `adapters/` para las integraciones externas, y `api/` para los controladores REST. Esta separación facilita la extracción futura, dado que cada módulo puede convertirse en un microservicio independiente conservando su estructura interna. Los módulos mantienen dependencias explícitas entre sí mediante interfaces bien definidas, lo que simplifica identificar los puntos de corte cuando llegue el momento de extraer servicios.

**Listado 6.1.** Estructura de directorios del monolito modular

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

#### 6.7.4 Comunicación inter-módulo

Dentro del monolito modular, los módulos se comunican mediante llamadas síncronas en el mismo proceso Java. Esta simplicidad representa una de las ventajas del enfoque monolítico inicial: no hay latencia de red ni complejidad de serialización entre módulos. La Tabla 6.20 contrasta este modelo con el que se adoptará en fases posteriores.

**Tabla 6.20.** Evolución del modelo de comunicación entre módulos

| Tipo | MVP (Monolito) | Fase 2+ (Microservicios) |
|------|----------------|--------------------------|
| Comandos | Llamada directa entre módulos | Asíncrona (Kafka) |
| Queries | Llamada directa | Síncrona (HTTP/gRPC) + Cache |
| Transacciones | ACID nativo (PostgreSQL) | Sagas con compensación |

El patrón Backend for Frontend (BFF) adapta las respuestas del monolito según el canal de consumo. Un cliente web con pantalla grande puede mostrar más información en una sola vista, mientras que un cliente móvil con conexión variable necesita payloads optimizados y menor número de llamadas. La Tabla 6.21 detalla estas diferencias.

**Tabla 6.21.** Características del BFF por canal

| Aspecto | BFF Web | BFF Mobile |
|---------|---------|------------|
| Payload | Más datos (pantallas grandes) | Optimizado (pantallas pequeñas) |
| Conexión | Estable (WiFi) | Variable (4G/5G) |
| Agregación | Múltiples servicios | Minimiza llamadas |

#### 6.7.5 Criterios de avance entre fases

La arquitectura del MVP y su modelo de comunicación descritos anteriormente representan el punto de partida. La pregunta que surge naturalmente es: ¿cuándo evolucionar hacia la siguiente fase?

La transición del MVP a la Fase 2 no ocurre por calendario sino por métricas. El equipo debe resistir la tentación de migrar prematuramente hacia microservicios y esperar hasta que los indicadores operativos justifiquen la complejidad adicional. La Tabla 6.22 establece los umbrales mínimos que deben cumplirse antes de iniciar la extracción de servicios.

**Tabla 6.22.** Criterios de avance MVP → Fase 2

| Criterio | Umbral | Función de ajuste relacionada |
|----------|--------|-------------------------------|
| Usuarios activos mensuales | > 5,000 | Analytics |
| Empresas usando dispersión | > 10 | Analytics |
| NPS | > 70 | USA-01 |
| Disponibilidad 24/7 | > 99.5% | DISP-01 |
| Incidentes de seguridad críticos | 0 | SEC-01, SEC-05 |

Una vez cumplidos los criterios de avance, los disparadores de evolución arquitectónica determinan qué acciones específicas tomar. Cada disparador vincula una métrica operativa con un patrón arquitectónico concreto a incorporar. La Tabla 6.23 establece estos disparadores.

**Tabla 6.23.** Disparadores de evolución arquitectónica

| Disparador | Métrica | Acción | Patrón a agregar |
|------------|---------|--------|------------------|
| Tráfico > 500 TPS | PERF-03 | Extraer Payments/Payroll | Microservicios + Kafka |
| Latencia > 2s frecuente | PERF-01 | Agregar CQRS | Read models separados |
| 10+ bancos regionales | Negocio | Implementar Plugin Engine | Microkernel |
| Terceros quieren integrar | Negocio | Publicar SDK | Microkernel + Sandbox |
| Escala nacional (1M+ usuarios) | Negocio | Migrar a Event Sourcing | ES + Multi-región |
| Fallos frecuentes en banco X | RES-01 | Agregar Circuit Breaker avanzado | Resilience patterns |

#### 6.7.6 Funciones de ajuste

Los criterios de avance y disparadores descritos anteriormente requieren mecanismos automatizados que los verifiquen continuamente. Las funciones de ajuste (fitness functions) cumplen este rol: son pruebas automatizadas que validan que la arquitectura mantiene los atributos de calidad definidos (Ford et al., 2017)[6]. A diferencia de las pruebas unitarias que verifican comportamiento funcional, las funciones de ajuste verifican características arquitectónicas como seguridad, rendimiento, disponibilidad y mantenibilidad.

El catálogo de funciones de ajuste para Empresa X se organiza en categorías según el atributo de calidad que protegen. Cada categoría tiene una prioridad asignada: las funciones "Must Have" bloquean despliegues si fallan, mientras que las "Should Have" generan alertas pero no impiden el avance del pipeline.

##### Funciones de ajuste de seguridad (Must Have)

En un sistema financiero, las funciones de seguridad no admiten excepciones. La Tabla 6.24 detalla las siete verificaciones de seguridad que se ejecutan desde el MVP, todas con capacidad de bloquear despliegues ante cualquier violación.

**Tabla 6.24.** Funciones de ajuste de seguridad

| ID | Verificación | Umbral | Alcance | Cadencia | Automatización |
|----|--------------|--------|---------|----------|----------------|
| SEC-01 | Vulnerabilidades críticas/altas en código y dependencias | 0 vulnerabilidades | Global | Cada commit | Snyk + SonarQube en CI/CD |
| SEC-02 | Usuarios con MFA activa | 100% | Usuarios | Continua | Keycloak metrics + Prometheus |
| SEC-03 | Conexiones que no usan TLS 1.3 | 0 conexiones | Servicios | Continua | Istio mTLS + alertas |
| SEC-04 | Tablas/buckets sin cifrado AES-256 | 0 recursos | Datos | Diaria | AWS Config rules |
| SEC-05 | Transacciones fraudulentas detectadas | > 99.9% | Transacciones | Continua | Motor reglas + ML (Fase 2) |
| SEC-06 | Requests rechazados por rate limiting | Alerta si > 1% | API Gateway | Continua | Kong rate-limit plugin |
| SEC-07 | Secretos sin rotar en últimos 30 días | 0 secretos | Vault | Diaria | HashiCorp Vault audit |

##### Funciones de ajuste de auditabilidad (Must Have)

La regulación financiera colombiana exige trazabilidad completa de todas las operaciones. Las funciones de auditabilidad verifican que el sistema captura, preserva y protege los registros de auditoría durante el período regulatorio de siete años. La Tabla 6.25 muestra cómo estas funciones evolucionan según la fase: en el MVP utilizan la tabla audit_log tradicional, mientras que en Fase 4 migran a Event Sourcing.

**Tabla 6.25.** Funciones de ajuste de auditabilidad

| ID | Verificación | MVP (Audit Log) | Fase 4+ (Event Sourcing) | Umbral | Automatización |
|----|--------------|-----------------|--------------------------|--------|----------------|
| AUD-01 | Trazabilidad | Transacciones sin correlation ID | Ídem | 0 transacciones | OpenTelemetry + alertas |
| AUD-02 | Integridad logs | Hash de integridad en audit_log | Verificación Event Store | 0 logs inválidos | Script validación diaria |
| AUD-03 | Retención regulatoria | Particiones PostgreSQL 7 años | Particiones S3 7 años | 0 registros eliminados | AWS lifecycle policies |
| AUD-04 | Completitud registros | Triggers capturan todos los cambios | Eventos persistidos en ES | 0 gaps | Verificación batch diaria |

##### Funciones de ajuste de usabilidad (Must Have)

Un sistema técnicamente impecable que los usuarios no logran utilizar carece de valor. Las funciones de usabilidad miden la experiencia real del usuario, desde la tasa de completación de tareas hasta el cumplimiento de estándares de accesibilidad. La Tabla 6.26 define las cuatro verificaciones que protegen la experiencia de usuario.

**Tabla 6.26.** Funciones de ajuste de usabilidad

| ID | Verificación | Umbral | Alcance | Cadencia | Automatización |
|----|--------------|--------|---------|----------|----------------|
| USA-01 | Usuarios que completan primera transferencia sin ayuda | > 95% | UX | Semanal | Analytics (Mixpanel/Amplitude) |
| USA-02 | Pasos para completar transferencia | ≤ 3 pasos | UX | Cada release | Test E2E + revisión manual |
| USA-03 | Errores de validación promedio por sesión | < 2 errores | Frontend | Continua | Sentry + agregación |
| USA-04 | Cumplimiento WCAG 2.1 nivel AA | 100% | Frontend | Cada release | axe-core en CI/CD |

##### Funciones de ajuste de rendimiento (Must Have)

En el contexto de pagos digitales, la latencia percibida influye directamente en la confianza del usuario. Una transferencia que tarda más de dos segundos genera incertidumbre sobre si la operación se completó correctamente. Las funciones de rendimiento establecen umbrales que contribuyen a una experiencia fluida y predecible.

El uso de caché en Redis requiere una estrategia diferenciada según la volatilidad de los datos. La Tabla 6.27 define las categorías de datos cacheados, sus TTL y estrategias de invalidación correspondientes.

**Tabla 6.27.** Estrategia de caché por categoría de datos

| Categoría | Datos | TTL | Invalidación | Hit ratio esperado |
|-----------|-------|-----|--------------|-------------------|
| Estáticos | Catálogo de bancos, configuración sistema | 1 hora | Manual/deploy | > 95% |
| Sesión | Tokens, sesiones activas | 30 min sliding | Time-based | > 90% |
| Semi-volátiles | Perfil usuario, límites transacción, feature flags | 5-15 min | Evento (UserUpdated) | > 85% |
| Volátiles | Saldo consolidado por cuenta | 30-60 seg | Evento (TransactionCompleted) | 50-70% |

Esta diferenciación evita que un hit ratio global enmascare problemas: los datos estáticos deben mantenerse cercanos al 95%, mientras que los saldos, por su naturaleza transaccional, toleran ratios menores dado que la frescura del dato prevalece sobre la eficiencia del caché. La Tabla 6.28 especifica las funciones de ajuste de rendimiento, con métricas de caché separadas por categoría.

**Tabla 6.28.** Funciones de ajuste de rendimiento

| ID | Verificación | Umbral | Alcance | Cadencia | Automatización |
|----|--------------|--------|---------|----------|----------------|
| PERF-01 | Latencia P95 | < 2s | APIs | Continua | Prometheus + Grafana |
| PERF-02 | Latencia P99 | < 5s | APIs | Continua | Prometheus + Grafana |
| PERF-03 | Throughput sostenido | > 100 TPS (MVP) | Sistema | Continua | k6 load tests + APM |
| PERF-04a | Cache hit ratio (datos estáticos) | > 95% | Redis | Continua | Redis metrics por key pattern |
| PERF-04b | Cache hit ratio (sesiones) | > 90% | Redis | Continua | Redis metrics por key pattern |
| PERF-04c | Cache hit ratio (datos semi-volátiles) | > 85% | Redis | Continua | Redis metrics por key pattern |
| PERF-04d | Cache hit ratio (datos volátiles) | > 50% | Redis | Continua | Redis metrics por key pattern |
| PERF-05 | Queries con latencia > 100ms | < 5% | PostgreSQL | Continua | pg_stat_statements |

##### Funciones de ajuste de disponibilidad (Must Have)

Una plataforma de pagos que no está disponible cuando el usuario la necesita pierde credibilidad rápidamente. Las funciones de disponibilidad miden tanto el uptime global del sistema como la capacidad de recuperación ante incidentes.

Para definir umbrales de MTTR realistas, es necesario primero clasificar los tipos de incidentes según su severidad y complejidad de resolución. La Tabla 6.29a establece esta clasificación.

**Tabla 6.29a.** Clasificación de incidentes por tipo y severidad

| Tipo de incidente | Descripción | MTTR objetivo | Ejemplo |
|-------------------|-------------|---------------|---------|
| Falla de pod | Pod individual no responde | < 5 min | OOMKilled, crash de JVM |
| Degradación | Servicio lento o parcialmente disponible | < 15 min | Saturación de conexiones BD |
| Falla generalizada | Múltiples componentes afectados | < 30 min | Bug en código, rollback necesario |

La Tabla 6.29 establece los umbrales de disponibilidad, que se vuelven más exigentes conforme el sistema madura. El MTTR se desglosa según el tipo de incidente para reflejar la complejidad diferenciada de cada escenario.

**Tabla 6.29.** Funciones de ajuste de disponibilidad

| ID | Verificación | Umbral | Alcance | Cadencia | Automatización |
|----|--------------|--------|---------|----------|----------------|
| DISP-01 | Uptime del sistema 24/7 | > 99.5% (MVP) | Sistema | Continua | Synthetic monitoring |
| DISP-02a | MTTR falla de pod | < 5 min | Kubernetes | Por incidente | K8s auto-restart + PagerDuty |
| DISP-02b | MTTR degradación | < 15 min | Sistema | Por incidente | Runbooks + escalación |
| DISP-02c | MTTR falla generalizada | < 30 min | Sistema | Por incidente | War room + rollback |
| DISP-03 | Servicios con health check fallando | 0 servicios | Kubernetes | Cada 30s | K8s liveness/readiness |
| DISP-04 | Circuitos en estado abierto | Alerta si > 0 | Servicios | Continua | Resilience4j metrics |

Los umbrales de MTTR diferenciados guardan coherencia con el objetivo de uptime del 99.5%. Este porcentaje permite un máximo de 2,628 minutos de downtime anual. Asumiendo frecuencias conservadoras de incidentes —24 fallas de pod, 12 degradaciones y 4 fallas generalizadas por año—, el downtime esperado alcanza aproximadamente 420 minutos anuales, lo que deja un margen de seguridad superior a 2,200 minutos para absorber incidentes excepcionales sin comprometer el SLA.

##### Funciones de ajuste de escalabilidad (Should Have)

A diferencia de las categorías anteriores, las funciones de escalabilidad tienen prioridad "Should Have" porque el MVP opera con volúmenes modestos que no requieren escalamiento automático agresivo. Sin embargo, monitorear estas métricas desde el inicio permite anticipar cuándo se activarán los disparadores de evolución hacia Fase 2. La Tabla 6.30 enumera las tres verificaciones de escalabilidad.

**Tabla 6.30.** Funciones de ajuste de escalabilidad

| ID | Verificación | Umbral | Alcance | Cadencia | Automatización |
|----|--------------|--------|---------|----------|----------------|
| ESC-01 | Tiempo para escalar ante incremento de carga | < 2 min | Kubernetes | Bajo carga | HPA + métricas |
| ESC-02 | CPU/Memory promedio de pods | 40-70% | Kubernetes | Continua | Prometheus + alertas |
| ESC-03 | Mensajes pendientes en colas Kafka | < 10K msgs | Kafka | Continua | Kafka consumer lag |

##### Funciones de ajuste de resiliencia (Should Have)

La resiliencia mide la capacidad del sistema de continuar operando ante fallos parciales. En el contexto de Empresa X, esto incluye la degradación elegante cuando un banco externo no responde y la recuperación automática cuando los servicios vuelven a estar disponibles. La Tabla 6.31 describe las tres verificaciones de resiliencia, incluyendo pruebas de inyección de fallos (chaos engineering) que se ejecutan mensualmente.

**Tabla 6.31.** Funciones de ajuste de resiliencia

| ID | Verificación | Umbral | Alcance | Cadencia | Automatización |
|----|--------------|--------|---------|----------|----------------|
| RES-01 | Reintentos que terminan exitosamente | > 95% | Servicios | Continua | Resilience4j metrics |
| RES-02 | Servicios operando en modo degradado | Alerta si > 0 | Sistema | Continua | Feature flags + alertas |
| RES-03 | Servicios que sobreviven inyección de fallos | 100% | Sistema | Mensual | Chaos Monkey / Litmus |

##### Funciones de ajuste de observabilidad (Should Have)

La observabilidad no es un atributo de calidad en sí mismo, sino un habilitador que permite detectar y diagnosticar problemas en todas las demás categorías. Las funciones de observabilidad verifican que cada servicio emite logs estructurados, expone métricas y tiene alertas configuradas. La Tabla 6.32 especifica las cuatro verificaciones que mantienen la infraestructura de observabilidad sincronizada con el sistema.

**Tabla 6.32.** Funciones de ajuste de observabilidad

| ID | Verificación | Umbral | Alcance | Cadencia | Automatización |
|----|--------------|--------|---------|----------|----------------|
| OBS-01 | Servicios sin logs estructurados JSON | 0 servicios | Servicios | Cada release | Linter + CI check |
| OBS-02 | Servicios sin métricas expuestas | 0 servicios | Servicios | Cada release | Script validación |
| OBS-03 | RNFs sin alertas configuradas | 0 RNFs | Observabilidad | Cada release | Terraform validate |
| OBS-04 | Dashboards desactualizados vs servicios | 0 dashboards | Grafana | Semanal | Script comparación |

##### Funciones de ajuste arquitectónicas (evolutivas por fase)

Las funciones arquitectónicas protegen la estructura interna del sistema: el acoplamiento entre módulos, la ausencia de dependencias cíclicas, el tamaño de los componentes y el cumplimiento de patrones como la arquitectura hexagonal. Estas funciones evolucionan significativamente entre fases, dado que la estructura del MVP (monolito modular) difiere de la estructura de Fase 2+ (microservicios). La Tabla 6.33 muestra las diez verificaciones arquitectónicas y su aplicabilidad por fase.

**Tabla 6.33.** Funciones de ajuste arquitectónicas

| ID | Verificación | MVP | Fase 2+ | Umbral | Automatización |
|----|--------------|-----|---------|--------|----------------|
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

Las funciones ARQ-07, ARQ-08 y ARQ-09 no son aplicables en el MVP debido a que el monolito modular no utiliza Kafka, plugins dinámicos ni bases de datos distribuidas. Estas funciones se activan automáticamente cuando la arquitectura incorpora los componentes correspondientes.

##### Evolución de umbrales por fase

Los umbrales definidos en las tablas anteriores no son estáticos; evolucionan conforme el sistema madura y las expectativas de los usuarios aumentan. Un uptime de 99.5% resulta aceptable para un MVP con 50,000 usuarios, pero una plataforma con dos millones de usuarios activos requiere 99.99% de disponibilidad. La Tabla 6.34 ilustra cómo cinco métricas clave incrementan su exigencia a través de las fases.

**Tabla 6.34.** Evolución de umbrales de funciones de ajuste por fase

| ID | Función | MVP | Fase 2 | Fase 3 | Fase 4 |
|----|---------|-----|--------|--------|--------|
| DISP-01 | Uptime | 99.5% | 99.9% | 99.9% | 99.99% |
| PERF-03 | Throughput | 100 TPS | 500 TPS | 2K TPS | 10K TPS |
| DISP-02a | MTTR falla de pod | 5 min | 3 min | 2 min | 1 min |
| DISP-02b | MTTR degradación | 15 min | 10 min | 5 min | 3 min |
| DISP-02c | MTTR falla generalizada | 30 min | 20 min | 10 min | 5 min |
| ESC-02 | Utilización recursos | 40-70% | 30-60% | 20-50% | 20-50% |
| SEC-05 | Detección fraude | Reglas básicas | + ML patterns | + Real-time ML | + Predictive |

La granularidad en los umbrales de MTTR responde a una necesidad operativa concreta: la complejidad de resolución varía significativamente según el tipo de incidente. Un pod que falla por límite de memoria se recupera automáticamente en segundos mediante el restart de Kubernetes, mientras que una degradación de rendimiento puede requerir análisis de trazas distribuidas y ajustes de configuración. Promediar estos escenarios en una única métrica de MTTR enmascararía problemas reales: un MTTR promedio de 10 minutos podría ocultar que las fallas de pod se resuelven en 1 minuto pero las degradaciones toman 25 minutos. Esta diferenciación también facilita el análisis post-mortem, permitiendo identificar qué categorías de incidentes requieren mejoras en runbooks o automatización.

##### Impacto de microservicios en disponibilidad del sistema

Un aspecto frecuentemente subestimado al diseñar arquitecturas distribuidas es el efecto multiplicativo en la disponibilidad del sistema. Cuando los servicios se encadenan en una ruta crítica —es decir, cuando el usuario requiere que todos funcionen para completar una operación—, la disponibilidad resultante es el producto de las disponibilidades individuales (Bass et al., 2012)[2].

Considérese una transferencia P2P que requiere validación de usuario, verificación de fraude y ejecución del pago. Si cada servicio tiene 99.9% de disponibilidad individual:

```
Disponibilidad_sistema = 0.999 × 0.999 × 0.999 = 0.997 = 99.7%
```

Esta degradación aparentemente menor —de 99.9% a 99.7%— representa en la práctica triplicar el tiempo de indisponibilidad anual: de 8.76 horas a 26.28 horas. En un sistema financiero que procesa miles de transacciones diarias, 17.5 horas adicionales de downtime anual pueden traducirse en miles de operaciones fallidas y deterioro de la confianza del usuario.

La Tabla 6.34a cuantifica esta degradación por fase y establece las estrategias de mitigación necesarias para mantener los SLAs comprometidos.

**Tabla 6.34a.** Degradación de disponibilidad por fase y estrategias de mitigación

| Fase | Servicios en ruta crítica | Disponibilidad individual | Disponibilidad sistema (teórica) | Estrategia de mitigación |
|------|---------------------------|---------------------------|----------------------------------|--------------------------|
| MVP | 1 (monolito) | 99.5% | 99.5% | Health checks + auto-restart |
| Fase 2 | 3 microservicios | 99.9% | 99.7% | Circuit breakers + fallbacks |
| Fase 3 | 5 microservicios | 99.95% | 99.75% | Cached responses + degraded mode |
| Fase 4 | 8 microservicios | 99.99% | 99.92% | Multi-región + redundancia |

Las implicaciones arquitectónicas de esta matemática de disponibilidad son significativas:

1. **Disponibilidad individual superior al SLA del sistema**: Para alcanzar un SLA de 99.9% con tres servicios en la ruta crítica, cada servicio debe mantener individualmente al menos 99.97% de disponibilidad.

2. **Patrones de resiliencia obligatorios en Fase 2+**: Los circuit breakers (RES-01), fallbacks y modos degradados (RES-02) dejan de ser opcionales cuando múltiples servicios se encadenan. Un servicio que falla debe poder degradarse sin tumbar toda la cadena.

3. **Modos degradados para servicios no críticos**: Servicios como notificaciones o auditoría pueden operar en modo asíncrono, desacoplándose de la ruta crítica mediante colas de mensajes. Si el servicio de notificaciones falla, la transferencia se completa igualmente y la notificación se envía cuando el servicio se recupere.

4. **Synthetic monitoring de flujos end-to-end**: Las funciones de ajuste DISP-01 a DISP-04 deben complementarse con pruebas sintéticas que ejecuten flujos completos —como una transferencia de extremo a extremo— cada minuto, detectando degradaciones en la cadena antes de que afecten a usuarios reales.

Esta matemática de disponibilidad constituye una de las justificaciones técnicas para iniciar con un monolito modular en el MVP. Con un único componente robusto, alcanzar un SLA de 99.5% resulta significativamente más simple que coordinar tres o más servicios independientes para lograr el mismo objetivo. La complejidad de los microservicios se justifica cuando los beneficios de escalabilidad independiente y despliegue autónomo superan el costo de gestionar la disponibilidad compuesta, condición que típicamente se presenta con volúmenes superiores a 500 TPS según los disparadores definidos en la Tabla 6.23.

#### 6.7.7 Resumen de funciones de ajuste

El catálogo completo de funciones de ajuste proporciona una red de seguridad automatizada que protege los atributos de calidad del sistema. La Tabla 6.35 consolida las funciones por categoría, mostrando cuántas aplican en cada fase y su nivel de automatización.

**Tabla 6.35.** Resumen de funciones de ajuste por categoría

| Categoría | MVP | Fase 2+ | Prioridad | Automatización |
|-----------|-----|---------|-----------|----------------|
| Seguridad | 7 | 7 | Must Have | 100% CI/CD + Runtime |
| Auditabilidad | 4 (audit log) | 4 (event sourcing) | Must Have | 100% CI/CD + Batch |
| Usabilidad | 4 | 4 | Must Have | 75% CI/CD + Analytics |
| Rendimiento | 8 | 8 | Must Have | 100% CI/CD + Runtime |
| Disponibilidad | 6 | 6 | Must Have | 100% Runtime |
| Escalabilidad | 1 (básica) | 3 | Should Have | 100% Runtime |
| Resiliencia | 1 (básica) | 3 | Should Have | 100% Runtime + Mensual |
| Observabilidad | 2 (básica) | 4 | Should Have | 100% CI/CD |
| Arquitectónicas | 6 (aplican) | 10 | Must Have | 100% CI/CD |
| **Total** | **39** | **49** | - | **~95% automatizadas** |

El incremento de 39 a 49 funciones entre MVP y Fase 2+ refleja la complejidad adicional introducida por los microservicios, Kafka y el Plugin Engine. No obstante, el nivel de automatización se mantiene cercano al 95%, lo que significa que la mayoría de las verificaciones se ejecutan sin intervención humana. Este alto grado de automatización resulta posible porque las funciones de ajuste se diseñaron desde el inicio como parte integral del pipeline CI/CD, no como auditorías manuales posteriores.

La inversión en funciones de ajuste automatizadas tiene un retorno claro: cada violación detectada en el pipeline evita un incidente potencial en producción. En el contexto de un sistema financiero regulado, donde un incidente de seguridad o disponibilidad puede resultar en sanciones de la Superintendencia Financiera, esta red de seguridad automatizada constituye un diferenciador operativo significativo.

---

**Referencias**

[1] Basiri, A., Behnam, N., De Rooij, R., Hochstein, L., Kosewski, L., Reynolds, J., y Rosenthal, C. (2016). Chaos engineering. *IEEE Software, 33*(3), 35–41.

[2] Bass, L., Clements, P., y Kazman, R. (2012). *Software Architecture in Practice* (3rd ed.). Addison-Wesley.

[3] Brown, S. (2018). *The C4 model for visualising software architecture*. Leanpub. https://c4model.com/

[4] Cockburn, A. (2005). Hexagonal architecture. https://alistair.cockburn.us/hexagonal-architecture/

[5] Conway, M. E. (1968). How do committees invent? *Datamation, 14*(5), 28–31.

[6] Ford, N., Parsons, R., y Kua, P. (2017). *Building evolutionary architectures*. O'Reilly Media.

[7] Fowler, M. (2004). Strangler fig application. https://martinfowler.com/bliki/StranglerFigApplication.html

[8] Fowler, M. (2016). Feature toggles (aka feature flags). martinfowler.com.

[9] Hohpe, G., y Woolf, B. (2003). *Enterprise integration patterns*. Addison-Wesley.

[10] Newman, S. (2021). *Building microservices* (2nd ed.). O'Reilly Media.

[11] Richards, M., y Ford, N. (2020). *Fundamentals of software architecture*. O'Reilly Media.

[12] Richardson, C. (2018). *Microservices patterns*. Manning Publications.

[13] Vernon, V. (2013). *Implementing domain-driven design*. Addison-Wesley.

[14] Nequi. (2024, 27 de agosto). Nequi cuenta a sus usuarios cómo va su año financiero. *Sala de prensa Nequi*. https://www.nequi.com.co/personas/conocenos/sala-de-prensa/comunicado/nequi-cuenta-a-sus-usuarios-como-va-su-ano-financiero

[15] La República. (2024). Davivienda 2024: DaviPlata alcanzó 18,5 millones de clientes. *La República*. https://www.larepublica.co/finanzas/davivienda-2024-4091612

[16] Superintendencia Financiera de Colombia. (2023). *Informe de actualidad del sistema financiero colombiano*. https://www.superfinanciera.gov.co/

