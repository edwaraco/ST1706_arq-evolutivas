# Arquitectura Evolutiva para un Sistema de Transacciones Interbancarias

Este repositorio contiene la propuesta de diseño arquitectónico para una plataforma de interoperabilidad bancaria en Colombia, desarrollada como trabajo final del curso **Arquitecturas Evolutivas** en la Universidad EAFIT (2026-1).

---

## Contexto del Proyecto

En Colombia, las transferencias entre diferentes entidades financieras pueden tomar entre uno y cinco días hábiles, lo que genera fricciones significativas para usuarios y empresas. Este proyecto plantea el diseño de una plataforma centralizada que permita realizar transferencias inmediatas entre bancos afiliados, gestionar billeteras digitales y procesar pagos de nómina empresarial a gran escala.

El sistema está pensado para atender aproximadamente 25 millones de usuarios activos, integrando inicialmente cuatro bancos y quince empresas aliadas. El volumen esperado alcanza las 30,000 transacciones diarias en períodos pico, con un requisito de disponibilidad continua y tiempos de respuesta inferiores a dos segundos.

## Enfoque Arquitectónico

La propuesta adopta una arquitectura híbrida que combina múltiples patrones según las necesidades de cada componente del sistema. Esta decisión responde a la naturaleza heterogénea de los requisitos: el núcleo transaccional demanda latencia predecible y trazabilidad completa, mientras que el procesamiento de nómina se beneficia de la elasticidad del cómputo serverless, y las integraciones con terceros requieren la flexibilidad de una arquitectura de plugins.

El diseño sigue los principios de DOMA (Domain-Oriented Microservice Architecture), organizando el sistema en dominios autónomos que reflejan la estructura organizacional. Cada dominio encapsula su propio gateway, servicios de negocio, persistencia y publicación de eventos, lo que permite que equipos independientes evolucionen sus componentes sin afectar al resto del sistema.

## Estructura del Repositorio

El documento está organizado en secciones que pueden leerse de manera secuencial o consultarse de forma independiente según el interés del lector.

### Fundamentos

| Documento | Contenido |
|-----------|-----------|
| [Resumen Ejecutivo](01-resumen-ejecutivo.md) | Visión general del problema, escala del sistema y objetivos principales |
| [Requisitos No Funcionales](02-requisitos-no-funcionales.md) | Especificación detallada usando escenarios de atributos de calidad (QAS) |

### Decisiones de Arquitectura

La sección de arquitectura se divide en documentos especializados que explican cada patrón y su justificación dentro del contexto del sistema.

| Documento | Contenido |
|-----------|-----------|
| [Introducción](03-arquitectura/00-introduccion.md) | Estilo arquitectónico seleccionado y justificación general |
| [Alternativas Descartadas](03-arquitectura/01-alternativas-descartadas.md) | Análisis de trade-offs frente a monolito, SOA, serverless puro y otras opciones |
| [Ley de Conway](03-arquitectura/02-ley-conway.md) | Estructura organizacional y su reflejo en la arquitectura |
| [DOMA](03-arquitectura/03-doma.md) | Dominios autónomos, diagramas por capa y patrones aplicados en cada uno |
| [Event-Driven](03-arquitectura/04-event-driven.md) | Arquitectura orientada a eventos y su rol en el desacoplamiento |
| [CQRS y Event Sourcing](03-arquitectura/05-cqrs-event-sourcing.md) | Separación de lecturas y escrituras, persistencia de eventos |
| [Microkernel](03-arquitectura/06-microkernel.md) | Arquitectura de plugins para integraciones con terceros |
| [Serverless](03-arquitectura/07-serverless.md) | Procesamiento batch y funciones bajo demanda |
| [Hexagonal](03-arquitectura/08-hexagonal.md) | Puertos y adaptadores para aislar la lógica de negocio |

### Validación y Operación

| Documento | Contenido |
|-----------|-----------|
| [Funciones Fitness](04-funciones-fitness.md) | Métricas automatizadas para validar cada requisito no funcional |
| [Diagramas C4](05-diagramas-c4.md) | Vistas de contexto, contenedores, componentes y despliegue |
| [Stack Tecnológico](06-stack-tecnologico.md) | Tecnologías seleccionadas y justificación de cada elección |
| [Estrategias de Evolución](07-estrategias-evolucion.md) | Feature flags, versionamiento de APIs, migraciones y roadmap |

## Cómo Navegar este Documento

Si se busca una visión general rápida, se recomienda comenzar por el [Resumen Ejecutivo](01-resumen-ejecutivo.md) y luego revisar los [Diagramas C4](05-diagramas-c4.md) para visualizar la estructura del sistema.

Si se desea entender las decisiones arquitectónicas, la sección de [Alternativas Descartadas](03-arquitectura/01-alternativas-descartadas.md) explica por qué se eligió esta arquitectura sobre otras opciones comunes. Luego se puede profundizar en cada patrón según el interés particular.

Si se requiere evaluar cómo se validan los requisitos, las [Funciones Fitness](04-funciones-fitness.md) muestran las métricas concretas que el sistema debe cumplir y cómo se automatizan estas verificaciones.

## Contexto Académico

Este trabajo fue desarrollado como ejercicio de diseño arquitectónico, aplicando los conceptos del libro *Building Evolutionary Architectures* de Ford, Parsons y Kua. El enfoque principal es demostrar cómo diseñar sistemas que puedan evolucionar de manera controlada, manteniendo sus características de calidad a lo largo del tiempo.

Los diagramas utilizan la notación C4 y Mermaid para facilitar su visualización directamente en GitHub. Las decisiones de diseño están documentadas considerando trade-offs reales, aunque el sistema descrito es un caso de estudio académico.

---

**Universidad EAFIT** | Especialización en Desarrollo de Software | Arquitecturas Evolutivas | 2026-1

