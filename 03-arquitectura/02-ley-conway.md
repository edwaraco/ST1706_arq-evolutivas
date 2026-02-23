### 3.5 Ley de Conway y Estructura Organizacional

> *"Las organizaciones que diseñan sistemas están constreñidas a producir diseños que son copias de las estructuras de comunicación de estas organizaciones."* — Melvin Conway, 1967

La arquitectura de Empresa X refleja intencionalmente la estructura organizacional, aplicando la **Ley de Conway de forma inversa** (Inverse Conway Maneuver): diseñamos la organización de equipos para producir la arquitectura deseada.

#### Estructura de Capas Organizacionales

```mermaid
graph TB
    subgraph CAPA0["CAPA 0: PRESENTACION"]
        direction LR
        WEB["Web<br/>(React)"]
        MOBILE["Mobile<br/>(Flutter)"]
        BFF["BFF<br/>(GraphQL)"]
        APIGW["API Gateway<br/>(Kong)"]
    end

    subgraph CAPA1["CAPA 1: CORE BUSINESS"]
        direction TB
        subgraph DOMINIOS["Dominios Principales"]
            direction LR
            PAY["PAYMENTS<br/>Transferencias, Pagos"]
            ACC["ACCOUNTS<br/>Cuentas, Billeteras"]
            DISP["DISPERSION<br/>Nomina Masiva"]
        end
        subgraph TRANSVERSAL["Dominios Transversales - Event Consumers"]
            direction LR
            FRAUD["ANTIFRAUDE<br/>Consume eventos"]
            LEGAL["JURIDICO<br/>Compliance"]
        end
    end

    subgraph CAPA2["CAPA 2: SUPPORTING BUSINESS"]
        MKT["MARKETPLACE<br/>Terceros, Servicios Publicos, Aliados"]
    end

    subgraph CAPA3["CAPA 3: PLATFORM"]
        direction LR
        SEC["Seguridad<br/>AuthN/AuthZ"]
        OBS["Observabilidad<br/>Metrics, Tracing"]
        CFG["Config<br/>Feature Flags"]
        MSG["Mensajeria<br/>Kafka"]
    end

    %% Conexiones verticales entre capas
    WEB --> APIGW
    MOBILE --> APIGW
    BFF --> APIGW

    APIGW --> PAY
    APIGW --> ACC
    APIGW --> DISP

    PAY -.->|eventos| FRAUD
    ACC -.->|eventos| FRAUD
    DISP -.->|eventos| FRAUD
    PAY -.->|eventos| LEGAL
    ACC -.->|eventos| LEGAL
    DISP -.->|eventos| LEGAL

    PAY --> MKT
    ACC --> MKT
    DISP --> MKT

    MKT --> SEC
    MKT --> OBS
    PAY --> MSG
    ACC --> MSG
    DISP --> MSG

    %% Estilos por capa
    style CAPA0 fill:#3498db,stroke:#2980b9,color:#fff
    style CAPA1 fill:#e74c3c,stroke:#c0392b,color:#fff
    style CAPA2 fill:#f39c12,stroke:#d68910,color:#fff
    style CAPA3 fill:#9b59b6,stroke:#8e44ad,color:#fff

    style PAY fill:#c0392b,stroke:#922b21,color:#fff
    style ACC fill:#c0392b,stroke:#922b21,color:#fff
    style DISP fill:#c0392b,stroke:#922b21,color:#fff
    style FRAUD fill:#8e44ad,stroke:#6c3483,color:#fff
    style LEGAL fill:#8e44ad,stroke:#6c3483,color:#fff
    style MKT fill:#d68910,stroke:#b9770e,color:#fff
```

#### Mapeo Organización ↔ Arquitectura

```mermaid
graph TB
    subgraph "CAPA 0: Presentación"
        direction LR
        WEB[Web App]
        MOBILE[Mobile App]
        BFF[BFF GraphQL]
        APIGW[API Gateway]
    end

    subgraph "CAPA 1: Core Business"
        direction LR
        subgraph "Payments Domain"
            PAY[Payments]
        end
        subgraph "Accounts Domain"
            ACC[Accounts]
        end
        subgraph "Dispersión Domain"
            DISP[Dispersión]
        end
        subgraph "Transversal - Event Consumers"
            FRAUD[Antifraude]
            LEGAL[Jurídico]
        end
    end

    subgraph "CAPA 2: Supporting Business"
        MKT[Marketplace]
    end

    subgraph "CAPA 3: Platform"
        direction LR
        SEC[Seguridad]
        OBS[Observabilidad]
        CFG[Config]
        MSG[Mensajería]
    end

    WEB --> APIGW
    MOBILE --> APIGW
    BFF --> APIGW

    APIGW --> PAY
    APIGW --> ACC
    APIGW --> DISP
    APIGW --> MKT

    PAY -.->|eventos| FRAUD
    ACC -.->|eventos| FRAUD
    DISP -.->|eventos| FRAUD
    PAY -.->|eventos| LEGAL
    ACC -.->|eventos| LEGAL

    PAY --> MKT
    DISP --> MKT

    PAY --> SEC
    ACC --> SEC
    DISP --> SEC
    MKT --> SEC

    PAY --> OBS
    ACC --> OBS
    DISP --> OBS

    style PAY fill:#e74c3c,stroke:#c0392b,color:#fff
    style ACC fill:#e74c3c,stroke:#c0392b,color:#fff
    style DISP fill:#e74c3c,stroke:#c0392b,color:#fff
    style FRAUD fill:#9b59b6,stroke:#8e44ad,color:#fff
    style LEGAL fill:#9b59b6,stroke:#8e44ad,color:#fff
    style MKT fill:#f39c12,stroke:#d68910,color:#fff
    style SEC fill:#3498db,stroke:#2980b9,color:#fff
    style OBS fill:#3498db,stroke:#2980b9,color:#fff
    style CFG fill:#3498db,stroke:#2980b9,color:#fff
    style MSG fill:#3498db,stroke:#2980b9,color:#fff
```

#### Dominios Transversales (Event Consumers)

Los dominios **Antifraude** y **Jurídico/Compliance** son especiales: no exponen APIs REST, sino que **consumen eventos** de todos los dominios de negocio para análisis transversal.

```mermaid
graph LR
    subgraph "Productores de Eventos"
        PAY[Payments]
        ACC[Accounts]
        DISP[Dispersión]
        MKT[Marketplace]
    end

    KAFKA[Apache Kafka]

    subgraph "Consumidores Transversales"
        FRAUD[Antifraude<br/>ML + Rules Engine]
        LEGAL[Jurídico<br/>Compliance Reports]
    end

    PAY -->|PaymentCompleted| KAFKA
    ACC -->|AccountDebited| KAFKA
    DISP -->|PayrollProcessed| KAFKA
    MKT -->|ThirdPartyPayment| KAFKA

    KAFKA -->|consume all| FRAUD
    KAFKA -->|consume all| LEGAL

    FRAUD -->|FraudAlert| KAFKA
    LEGAL -->|ComplianceViolation| KAFKA

    style FRAUD fill:#9b59b6,stroke:#8e44ad,color:#fff
    style LEGAL fill:#9b59b6,stroke:#8e44ad,color:#fff
```
