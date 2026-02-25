# Arquitectura evolutiva para un sistema de transacciones interbancarias

Este repositorio contiene la propuesta de diseño arquitectónico para una plataforma de interoperabilidad bancaria en Colombia, desarrollada como trabajo final del curso de arquitecturas evolutivas en la Universidad EAFIT (2026-1).

---

## Contexto del problema

En Colombia, las transferencias entre diferentes entidades financieras pueden tomar entre uno y cinco días hábiles, lo que genera fricciones importantes para usuarios y empresas. Este proyecto plantea el diseño de una plataforma centralizada que permita realizar transferencias inmediatas entre bancos afiliados, gestionar billeteras digitales y procesar pagos de nómina empresarial a gran escala.

El sistema está pensado para atender aproximadamente 25 millones de usuarios activos, integrando inicialmente cuatro bancos y quince empresas aliadas. El volumen esperado alcanza las 30,000 transacciones diarias en períodos pico, con un requisito de disponibilidad continua y tiempos de respuesta inferiores a dos segundos.

## Enfoque arquitectónico

La propuesta adopta una arquitectura híbrida que combina múltiples patrones según las necesidades de cada componente del sistema. Esta decisión responde a la naturaleza heterogénea de los requisitos: el núcleo transaccional demanda latencia predecible y trazabilidad completa, mientras que el procesamiento de nómina se beneficia de la elasticidad del cómputo serverless, y las integraciones con terceros requieren la flexibilidad de una arquitectura de plugins.

El diseño sigue los principios de DOMA (Domain-Oriented Microservice Architecture), organizando el sistema en dominios autónomos que reflejan la estructura organizacional. Cada dominio encapsula su propio gateway, servicios de negocio, persistencia y publicación de eventos, lo que permite que equipos independientes evolucionen sus componentes sin afectar al resto del sistema.

## Estructura del repositorio

El documento está organizado en secciones que pueden leerse de manera secuencial o consultarse de forma independiente según el interés del lector.

### Fundamentos

| Documento | Contenido |
|-----------|-----------|
| [Resumen ejecutivo](01-resumen-ejecutivo.md) | Visión general del problema, escala del sistema y objetivos principales |
| [Requisitos no funcionales](02-requisitos-no-funcionales.md) | Especificación detallada usando escenarios de atributos de calidad (QAS) |

### Decisiones de arquitectura

La sección de arquitectura se divide en documentos especializados que explican cada patrón y su justificación dentro del contexto del sistema.

| Documento | Contenido |
|-----------|-----------|
| [Introducción](03-arquitectura/00-introduccion.md) | Estilo arquitectónico seleccionado y justificación general |
| [Alternativas descartadas](03-arquitectura/01-alternativas-descartadas.md) | Análisis de trade-offs frente a monolito, SOA, serverless puro y otras opciones |
| [Ley de Conway](03-arquitectura/02-ley-conway.md) | Estructura organizacional y su reflejo en la arquitectura |
| [DOMA](03-arquitectura/03-doma.md) | Dominios autónomos, diagramas por capa y patrones aplicados en cada uno |
| [Event-Driven](03-arquitectura/04-event-driven.md) | Arquitectura orientada a eventos y su rol en el desacoplamiento |
| [CQRS y Event Sourcing](03-arquitectura/05-cqrs-event-sourcing.md) | Separación de lecturas y escrituras, persistencia de eventos |
| [Microkernel](03-arquitectura/06-microkernel.md) | Arquitectura de plugins para integraciones con terceros |
| [Serverless](03-arquitectura/07-serverless.md) | Procesamiento batch y funciones bajo demanda |
| [Hexagonal](03-arquitectura/08-hexagonal.md) | Puertos y adaptadores para aislar la lógica de negocio |

### Validación y operación

| Documento | Contenido |
|-----------|-----------|
| [Funciones fitness](04-funciones-fitness.md) | Métricas automatizadas para validar cada requisito no funcional |
| [Diagramas C4](05-diagramas-c4.md) | Vistas de contexto, contenedores, componentes y despliegue |
| [Stack tecnológico](06-stack-tecnologico.md) | Tecnologías seleccionadas y justificación de cada elección |
| [Estrategias de evolución](07-estrategias-evolucion.md) | Feature flags, versionamiento de APIs, migraciones y roadmap |

## Cómo navegar este documento

Si buscas una visión general rápida, te recomendamos comenzar por el [resumen ejecutivo](01-resumen-ejecutivo.md) y luego revisar los [diagramas C4](05-diagramas-c4.md) para visualizar la estructura del sistema.

Si quieres entender las decisiones arquitectónicas, la sección de [alternativas descartadas](03-arquitectura/01-alternativas-descartadas.md) explica por qué elegimos esta arquitectura sobre otras opciones comunes. Luego puedes profundizar en cada patrón según tu interés particular.

Si necesitas evaluar cómo se validan los requisitos, las [funciones fitness](04-funciones-fitness.md) muestran las métricas concretas que el sistema debe cumplir y cómo se automatizan estas verificaciones.

## Contexto académico

Este trabajo fue desarrollado como ejercicio de diseño arquitectónico, aplicando los conceptos del libro *Building Evolutionary Architectures* de Ford, Parsons y Kua. El enfoque principal es demostrar cómo diseñar sistemas que puedan evolucionar de manera controlada, manteniendo sus características de calidad a lo largo del tiempo.

Los diagramas utilizan la notación C4 y Mermaid para facilitar su visualización directamente en GitHub. Las decisiones de diseño están documentadas considerando trade-offs reales, aunque el sistema descrito es un caso de estudio académico.

---

**Universidad EAFIT** | Especialización en desarrollo de software | Arquitecturas evolutivas | 2026-1

