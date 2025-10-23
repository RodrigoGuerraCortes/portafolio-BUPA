# 🏥 BUPA Healthcare Interoperability Ecosystem / Ecosistema de Interoperabilidad en Salud

> 🇬🇧 English version below — Versión en español más abajo ⬇️

---

## 🇬🇧 English Version

### 🧩 Context

The **BUPA Chile Healthcare Interoperability Ecosystem** consists of two main systems that ensure patient traceability and unified data across all clinical platforms (SAP, Dentalink, Aidbox, etc.):

1. 🧠 **MPI (Master Patient Index)** — A distributed system for patient identity management and synchronization between master and collaborator systems.
2. 🌐 **Agnostic Layer (Reference Data)** — A REST API exposing standardized master data, including **Translator**, **Coexistence**, and **ETL** modules.

Both systems were developed in **Go (Golang)** using **Clean Architecture** and **Event-driven Design**, ensuring scalability, resilience, and observability.

---

### 🎯 Objective

To create a **modern interoperability architecture** that:

* Keeps consistent patient identities (MPI)
* Exposes unified master data (Agnostic Layer)
* Enables transparent communication between heterogeneous clinical systems
* Ensures consistency, synchronization, and maintainable evolution

---

### ⚙️ Tech Stack

| Area               | Technology                        |
| ------------------ | --------------------------------- |
| **Language**       | Go (Golang)                       |
| **Frameworks**     | Gin, ENT ORM, Atlas               |
| **Messaging**      | RabbitMQ                          |
| **Databases**      | PostgreSQL, Redis                 |
| **Architecture**   | Microservices + Event-driven      |
| **Documentation**  | OpenAPI 3.1 (Swagger)             |
| **CI/CD**          | Docker, GitHub Actions, SonarQube |
| **Monitoring**     | Datadog                           |
| **Infrastructure** | Linux, Makefile, YAML config      |

---

## 🧠 System 1 — MPI (Master Patient Index)

### 📘 Overview

The **MPI** is the heart of BUPA’s ecosystem. It ensures patient synchronization between master (Aidbox) and collaborator systems (SAP, Dentalink, etc.). It includes two key services:

1. **ms-datamaster** → Middleware that validates and publishes synchronization events (create, update) to RabbitMQ.
2. **api-consumer** → Asynchronous handler that processes queue events and dispatches them to the correct target system.

### ⚙️ Architecture Flow

```text
┌──────────────────────────┐
│   Collaborator System    │
│   (SAP / Dentalink)      │
└─────────────┬────────────┘
              │ (HTTP JSON Event)
              ▼
     ┌─────────────────────┐
     │    ms-datamaster    │
     │  (Publisher Layer)  │
     └──────────┬──────────┘
                │ (Validation, Redis, RabbitMQ)
                ▼
        ┌───────────────────┐
        │    RabbitMQ Bus   │
        └──────────┬────────┘
                   │ (Consumer)
                   ▼
        ┌──────────────────────────┐
        │      api-consumer        │
        │ (Processor Factory: SAP, │
        │  Dentalink, etc.)        │
        └──────────┬───────────────┘
                   │ (HTTP Request)
                   ▼
          ┌────────────────────────┐
          │   Target System        │
          │ (SAP / Aidbox / etc.)  │
          └────────────────────────┘
```

### 🧪 Best Practices

* **API key validation** and **idempotency** using Redis.
* **Structured event publishing** in RabbitMQ.
* **Asynchronous and decoupled processing** per target system.
* **Comprehensive unit testing** with mocks.
* **Structured logging** and Datadog monitoring.

---

## 🌐 System 2 — Agnostic Layer (Reference Data)

### 📘 Overview

The **Agnostic Layer** serves as a **source of truth** for master data across BUPA’s health systems. It provides versioned REST APIs to query regions, centers, specialties, procedures, insurances, etc.

It includes three core modules:

1. **Translator** → Maps equivalences between agnostic and system-specific codes.
2. **Coexistence** → Dynamically resolves which backend system is active per branch and routes API calls accordingly.
3. **ETL** → Extracts and synchronizes data from SAP via SOAP, transforms it, and loads it into PostgreSQL.

### ⚙️ Architecture Flow

```text
┌────────────────────────────┐
│      Client / Frontend     │
└────────────┬───────────────┘
             │
             ▼
      ┌──────────────┐
      │ API REST     │
      │ (Gin Router) │
      └──────┬───────┘
             │
     ┌───────▼────────┐
     │   Controller    │
     └──────┬─────────┘
             │
     ┌───────▼────────────┐
     │ ENT ORM + Mapper   │
     │ (PostgreSQL, Redis)│
     └──────┬─────────────┘
             │
     ┌───────▼──────────────┐
     │ Translator Service    │
     │ (Equivalences)       │
     └──────┬───────────────┘
             │
     ┌───────▼──────────────┐
     │ Coexistence Service   │
     │ (Dynamic Routing)     │
     └──────┬───────────────┘
             │
     ┌───────▼──────────────┐
     │ ETL Engine (SAP Sync) │
     └───────────────────────┘
```

### 🧪 Best Practices

* **ENT ORM** as the single source of persistence.
* **Atlas** for controlled migrations.
* **Generic filters and includes** for flexible queries.
* **Versioned endpoints** with pagination and sorting.
* **Automated ETL and seeders** for continuous synchronization.
* **OpenAPI 3.1 documentation** auto-generated via Makefile.

---

## 📊 Results and Impact

* **Bidirectional synchronization** between SAP, Dentalink, and Aidbox.
* **40% reduction** in duplicated clinical records.
* Creation of a reusable **agnostic data layer** for all health systems.
* Improved data traceability and integrity.
* **Automated CI/CD** with Docker and GitHub Actions.
* **Centralized observability** with Datadog.



---

## 🇪🇸 Versión en Español

### 🧩 Contexto

El **Ecosistema de Interoperabilidad de BUPA Chile** está compuesto por dos sistemas principales que trabajan en conjunto para garantizar la trazabilidad de pacientes y la estandarización de datos maestros entre múltiples sistemas clínicos (SAP, Dentalink, Aidbox, etc.):

1. 🧠 **MPI (Master Patient Index)** — Sistema distribuido que mantiene la identidad y sincronización de pacientes entre los diferentes sistemas del ecosistema.
2. 🌐 **Capa Agnóstica (Reference Data)** — API REST que expone datos maestros unificados y agnósticos, incluyendo módulos de **Traductor**, **Coexistencia** y **ETL** para integración y sincronización dinámica.

Ambos sistemas están desarrollados en **Go (Golang)** bajo principios de **Arquitectura Limpia** y **Diseño orientado a eventos (Event-driven Architecture)**, garantizando escalabilidad, resiliencia y trazabilidad completa.

---

### 🎯 Objetivo General

Implementar una arquitectura moderna de **interoperabilidad distribuida** que permita:

* Mantener trazabilidad de pacientes (MPI)
* Exponer datos maestros unificados (Capa Agnóstica)
* Facilitar la comunicación transparente entre sistemas clínicos heterogéneos
* Garantizar consistencia, sincronización y control de versiones de datos

---

### ⚙️ Stack Tecnológico

| Área                | Tecnología                        |
| ------------------- | --------------------------------- |
| **Lenguaje**        | Go (Golang)                       |
| **Frameworks**      | Gin, ENT ORM, Atlas               |
| **Mensajería**      | RabbitMQ                          |
| **Bases de Datos**  | PostgreSQL, Redis                 |
| **Arquitectura**    | Microservicios + Event-driven     |
| **Documentación**   | OpenAPI 3.1 (Swagger)             |
| **CI/CD**           | Docker, GitHub Actions, SonarQube |
| **Monitoreo**       | Datadog                           |
| **Infraestructura** | Linux, Makefile, YAML config      |

---

## 🧠 Sistema 1 — MPI (Master Patient Index)

### 📘 Descripción

El **MPI** es el núcleo del ecosistema. Su función es mantener la trazabilidad y sincronización de pacientes entre los sistemas maestros (como Aidbox) y los colaboradores (como SAP y Dentalink). Está compuesto por dos servicios principales:

1. **ms-datamaster** → middleware encargado de recibir, validar y publicar eventos de sincronización (create, update) hacia RabbitMQ.
2. **api-consumer** → handler asincrónico que procesa eventos de la cola y los envía al sistema correspondiente (SAP, Dentalink, etc.).

### ⚙️ Flujo General

```text
┌──────────────────────────┐
│   Sistema Colaborador    │
│   (SAP / Dentalink)      │
└─────────────┬────────────┘
              │ (HTTP JSON Event)
              ▼
     ┌─────────────────────┐
     │    ms-datamaster    │
     │  (Publisher Layer)  │
     └──────────┬──────────┘
                │ (Validación, Redis, RabbitMQ)
                ▼
        ┌───────────────────┐
        │    RabbitMQ Bus   │
        └──────────┬────────┘
                   │ (Consumer)
                   ▼
        ┌──────────────────────────┐
        │      api-consumer        │
        │ (Processor Factory: SAP, │
        │  Dentalink, etc.)        │
        └──────────┬───────────────┘
                   │ (HTTP Request)
                   ▼
          ┌────────────────────────┐
          │   Sistema Destino      │
          │ (SAP / Aidbox / etc.)  │
          └────────────────────────┘
```

### 🧪 Buenas Prácticas

* Validación de **API Keys** y **idempotencia** con Redis.
* **Publicación de eventos estructurados** en RabbitMQ.
* **Procesamiento asíncrono y desacoplado** por sistema destino.
* **Cobertura total de pruebas unitarias** con mocks.
* **Logging estructurado** y métricas en Datadog.

---

## 🌐 Sistema 2 — Capa Agnóstica (Reference Data)

### 📘 Descripción

La **Capa Agnóstica** actúa como una **fuente de verdad (source of truth)** para todos los datos maestros del ecosistema. Expone APIs REST estandarizadas y versionadas que permiten consultar regiones, centros médicos, especialidades, prestaciones, seguros, etc.

Además, cuenta con tres módulos principales:

1. **Translator** → Gestiona equivalencias entre códigos agnósticos y códigos de sistemas fuente (SAP, Dentalink, Aidbox).
2. **Coexistence** → Determina dinámicamente qué sistema backend está activo en una sucursal y resuelve la URL que debe consultarse.
3. **ETL** → Sincroniza datos maestros desde SAP mediante servicios SOAP, transformando la información al formato agnóstico y cargándola en PostgreSQL.

### ⚙️ Flujo General

```text
┌────────────────────────────┐
│      Cliente / Frontend    │
└────────────┬───────────────┘
             │
             ▼
      ┌──────────────┐
      │ API REST     │
      │ (Gin Router) │
      └──────┬───────┘
             │
     ┌───────▼────────┐
     │   Controller    │
     └──────┬─────────┘
             │
     ┌───────▼────────────┐
     │ ENT ORM + Mapper   │
     │ (PostgreSQL, Redis)│
     └──────┬─────────────┘
             │
     ┌───────▼──────────────┐
     │ Translator Service    │
     │ (Equivalencias)       │
     └──────┬───────────────┘
             │
     ┌───────▼──────────────┐
     │ Coexistence Service   │
     │ (Dynamic Routing)     │
     └──────┬───────────────┘
             │
     ┌───────▼──────────────┐
     │ ETL Engine (SAP Sync) │
     └───────────────────────┘
```

### 🧪 Buenas Prácticas

* **Uso de ENT como ORM centralizado** para modelos relacionales.
* **Migraciones controladas** con Atlas.
* **Filtros e includes genéricos** en controladores.
* **Endpoints versionados** con paginación y ordenamiento.
* **Seeder y ETL automatizados** para sincronización continua.
* **Documentación OpenAPI 3.1** autogenerada con Makefile.

---

## 📊 Resultados e Impacto

* Sincronización bidireccional y resiliente entre SAP, Dentalink y Aidbox.
* Reducción del **40% en duplicidad de datos** clínicos.
* Creación de una **capa agnóstica reutilizable** para todas las áreas de salud.
* Mayor trazabilidad y consistencia en datos de pacientes.
* Despliegue automatizado con Docker + GitHub Actions.
* Observabilidad centralizada en Datadog.


---



## 👨‍💻 Author

**Rodrigo Guerra Cortés**
Software Engineer — Chile 🇨🇱
📧 [rguerracortes@gmail.com](mailto:rguerracortes@gmail.com)
🌐 [LinkedIn](https://linkedin.com/in/rodrigoguerracortes)

---

## 🪪 License

This documentation is part of Rodrigo Guerra’s professional portfolio.
All original BUPA systems code is private and property of BUPA Chile.
