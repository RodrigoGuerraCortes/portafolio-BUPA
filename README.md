# 🏥 BUPA Chile — Healthcare Interoperability Case Study

> Professional portfolio case study. Source code and proprietary implementation details are intentionally not included.

## 🇬🇧 English

### Context

At **BUPA Chile** I work as a **Software Engineer** on backend services and integrations for the healthcare domain.

The main challenge is interoperability: different clinical and administrative systems need to exchange patient and reference data reliably while preserving consistency, traceability and maintainability.

### My role

My work has included:

- designing and developing backend services in **Go**;
- creating and consuming **REST and SOAP APIs**;
- integrating heterogeneous healthcare systems;
- implementing asynchronous workflows with **RabbitMQ**;
- using **Redis** for coordination, idempotency and integration concerns;
- working with **PostgreSQL**, **Ent ORM** and **Atlas** migrations;
- building ETL and reference-data synchronization processes;
- creating technical and API documentation with **OpenAPI**;
- supporting observability, testing and maintainable evolution of services.

### Selected technical problems

#### Patient identity synchronization

One area of work involves distributed patient identity workflows where changes from one system must be validated, published and processed asynchronously before reaching another system.

```text
[ Source healthcare system ]
            │
            ▼
[ Validation / integration service ]
            │
            ▼
       [ RabbitMQ ]
            │
            ▼
[ Asynchronous processor ]
            │
            ▼
[ Destination healthcare system ]
```

Important engineering concerns include:

- idempotent processing;
- retries and failure handling;
- traceability across services;
- consistent identifiers;
- decoupling between source and destination systems.

#### Reference and master data integration

Another area involves exposing standardized healthcare reference data through versioned APIs while integrating information from external systems and ETL processes.

Typical concerns include:

- code translation between systems;
- versioned REST APIs;
- filtering, pagination and includes;
- controlled database migrations;
- scheduled ETL processes;
- synchronization of master data.

### Technology stack

| Area | Technologies |
| --- | --- |
| Backend | Go, Gin |
| APIs | REST, SOAP, OpenAPI |
| Persistence | PostgreSQL, Ent ORM, Atlas |
| Messaging / coordination | RabbitMQ, Redis |
| Architecture | Microservices, event-driven workflows |
| Delivery | Docker, GitHub Actions |
| Quality / observability | Automated tests, SonarQube, Datadog |

### What this experience demonstrates

- Ability to work with **business-critical backend integrations**.
- Experience dealing with **distributed and asynchronous workflows**.
- Strong understanding of **healthcare interoperability and data consistency**.
- Ability to evolve systems without unnecessary rewrites.
- Experience documenting and maintaining APIs used by other teams and systems.

---

## 🇪🇸 Español

### Contexto

En **BUPA Chile** trabajo como **Ingeniero de Software** desarrollando servicios backend e integraciones para el sector salud.

El principal desafío es la interoperabilidad: distintos sistemas clínicos y administrativos deben intercambiar información de pacientes y datos de referencia de forma confiable, manteniendo consistencia, trazabilidad y capacidad de evolución.

### Mi participación

Mi trabajo ha incluido:

- diseño y desarrollo de servicios backend en **Go**;
- creación y consumo de **APIs REST y servicios SOAP**;
- integración entre sistemas de salud heterogéneos;
- procesamiento asíncrono mediante **RabbitMQ**;
- uso de **Redis** para coordinación e idempotencia;
- persistencia con **PostgreSQL**, **Ent ORM** y migraciones con **Atlas**;
- procesos ETL y sincronización de datos maestros;
- documentación técnica y de APIs con **OpenAPI**;
- pruebas, observabilidad y evolución mantenible de los servicios.

### Problemas técnicos representativos

#### Sincronización de identidad de pacientes

Parte del trabajo corresponde a flujos distribuidos donde cambios originados en un sistema deben validarse, publicarse y procesarse de forma asíncrona antes de llegar a otro sistema.

```text
[ Sistema de origen ]
        │
        ▼
[ Servicio de integración ]
        │
        ▼
    [ RabbitMQ ]
        │
        ▼
[ Procesador asíncrono ]
        │
        ▼
[ Sistema de destino ]
```

Los principales desafíos de ingeniería incluyen idempotencia, reintentos, manejo de fallos, trazabilidad e identificadores consistentes.

#### Integración de datos maestros y de referencia

También he trabajado en APIs versionadas para exponer datos estandarizados e integrar información proveniente de otros sistemas y procesos ETL.

Esto implica traducción de códigos, filtros, paginación, migraciones controladas y sincronización periódica de información.

### Stack tecnológico

| Área | Tecnologías |
| --- | --- |
| Backend | Go, Gin |
| APIs | REST, SOAP, OpenAPI |
| Persistencia | PostgreSQL, Ent ORM, Atlas |
| Mensajería / coordinación | RabbitMQ, Redis |
| Arquitectura | Microservicios, procesamiento orientado a eventos |
| Entrega | Docker, GitHub Actions |
| Calidad / observabilidad | Tests automatizados, SonarQube, Datadog |

### Qué demuestra esta experiencia

- Experiencia en **integraciones backend críticas para el negocio**.
- Trabajo con **flujos distribuidos y asíncronos**.
- Conocimiento del dominio de **interoperabilidad sanitaria**.
- Capacidad para evolucionar sistemas existentes sin reescrituras innecesarias.
- Experiencia creando APIs y documentación consumidas por otros equipos y sistemas.

---

## Contact

**Rodrigo Guerra Cortés**  
Backend & Integration Engineer — Chile 🇨🇱  
[GitHub Profile](https://github.com/RodrigoGuerraCortes) · [LinkedIn](https://www.linkedin.com/in/rodrigo-guerra-cortes) · [Email](mailto:rguerracortes@gmail.com)

> This repository documents professional experience only. Original source code, credentials, internal endpoints and proprietary implementation details remain private and are property of the corresponding organization.
