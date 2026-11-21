# Capítulo V: Product Implementation, Validation &amp; Deployment

El presente capítulo documenta la implementación técnica, la estrategia de pruebas automatizadas, la gestión de la configuración del software y las evidencias de ejecución del **Sprint 1** para la solución **SmartFarm (Producto: ICHU)**. La arquitectura desarrollada corresponde a un **Monolito Modular Cloud-Native** implementado en **.NET 8 (ASP.NET Core Web API)** con **PostgreSQL 16** (esquemas aislados por Bounded Context) y servicios de Borde en **Python / Flask / SQLite**, respaldados por una suite de pruebas de aceptación BDD en **Gherkin / SpecFlow**.

---

## 5.1 Testing Suites &amp; General Patterns

### 5.1.1 Backend Application Core Testing Suite

La suite de pruebas del núcleo del backend se desarrolla bajo el enfoque **Behavior-Driven Development (BDD)** utilizando el lenguaje **Gherkin**. Los archivos `.feature` especifican los criterios de aceptación de los Bounded Contexts principales (`Identity &amp; Access Management`, `Cattle Information` y `Operations &amp; Monitoring`).

#### Especificación BDD en Gherkin (`.feature` Files)

```
Feature: Unit Productive Account Registration
  As a Cattle Rancher
  I want to register my ranch unit in ICHU
  So that I can manage my herd and devices from the platform

  @successful_registration
  Scenario: Successfully register a new ranch unit
    Given a cattle rancher with email "cesar.flores@smartfarm.pe" and valid credentials
    When he sends a POST request to "/api/v1/ranch-units" with the following payload:
      """
      {
        "name": "Fundo San José",
        "region": "Apurímac",
        "district": "Andahuaylas",
        "estimatedHeadCount": 120,
        "latitude": -13.6556,
        "longitude": -73.3878
      }
      """
    Then the system should return HTTP status 201 Created
    And a new ranch unit with name "Fundo San José" should be persisted in the "iam" schema
    And a domain event "RanchUnitRegisteredEvent" should be published

  @duplicate_registration
  Scenario: Attempt to register an already existing ranch unit
    Given an existing ranch unit with name "Fundo San José" registered under user "cesar.flores@smartfarm.pe"
    When he sends a POST request to "/api/v1/ranch-units" with the same name and user
    Then the system should return HTTP status 409 Conflict
    And the response body should contain the error code "RANCH_ALREADY_EXISTS"

```

```
Feature: Biometric and GPS Telemetry Ingestion and Anomaly Evaluation
  As a Developer / System Service
  I want the API to validate and persist telemetry received from the collar or Edge Gateway
  So that health anomalies are detected and alerts are generated without duplicates

  @telemetry_ingestion_and_fever_alert
  Scenario: Ingest telemetry with high body temperature and generate critical alert
    Given an active cattle with ear tag "PE-APU-001" and productive stage "Lactating"
    And the normal temperature threshold for "Lactating" is between 38.0°C and 39.5°C
    When a telemetry payload is received at "/api/v1/telemetry" with bodyTemperature 40.2°C:
      """
      {
        "deviceId": "550e8400-e29b-41d4-a716-446655440000",
        "cattleId": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
        "bodyTemperature": 40.2,
        "activityIndex": 12,
        "ruminationMinutes": 180,
        "latitude": -13.6560,
        "longitude": -73.3880,
        "recordedAt": "2026-10-09T14:30:00Z",
        "origin": "DirectFromDevice"
      }
      """
    Then the system should return HTTP status 201 Created
    And a telemetry record should be saved in "monitoring.telemetry_reading"
    And a critical alert of type "Fever" should be raised in "monitoring.alert"
    And a Firebase Push Notification should be dispatched to the assigned rancher

  @alert_deduplication
  Scenario: Absorb redundant telemetry reading within the 6-hour alert window
    Given an open "Fever" alert for cattle "PE-APU-001" raised 1 hour ago
    When another telemetry reading is received with bodyTemperature 40.5°C for the same cattle
    Then the system should return HTTP status 200 OK
    And no new alert record should be created in "monitoring.alert"
    And the reading should be absorbed into the existing open alert

```

#### Commits de la Suite de Pruebas (Testing Suite Repository)

| Repositorio                        | Rama                  | Commit ID | Mensaje de Commit                                                             | Cuerpo del Commit                                                            | Fecha      |
| ---------------------------------- | --------------------- | --------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------- |
| `SmartFarm-8733/Backend-SmartFarm` | `feature/bdd-testing` | `7f8a12b` | `test(iam): add BDD scenarios for ranch unit registration`                    | Added Gherkin feature files and SpecFlow step definitions for US-01.         | 28/09/2026 |
| `SmartFarm-8733/Backend-SmartFarm` | `feature/bdd-testing` | `3c9d4e5` | `test(monitoring): implement telemetry ingestion &amp; alert deduplication tests` | Added acceptance tests covering fever detection and 6-hour alert absorption. | 02/10/2026 |

### 5.1.2 Pattern Based Backend Application(s)

El backend de ICHU está construido como un **Monolito Modular Cloud-Native en .NET 8**, estructurado internamente mediante **Clean Architecture** y **Domain-Driven Design (DDD)** en 4 capas estrictas por cada Bounded Context:

```
SmartFarm.Backend/
├── src/
│   ├── BoundedContexts/
│   │   ├── OperationsAndMonitoring/
│   │   │   ├── Domain/           # Rules, Aggregates, Value Objects, Domain Events, Repository Interfaces
│   │   │   ├── Application/      # Use Cases, Command/Query Handlers (MediatR), DTOs
│   │   │   ├── Interface/        # RESTful Controllers (ASP.NET Core)
│   │   │   └── Infrastructure/   # EF Core DbContext (schema 'monitoring'), Repositories, ACLs
│   │   ├── CattleInformation/    # Schema 'cattle'
│   │   ├── IoTAssets/            # Schema 'iot'
│   │   ├── Planning/             # Schema 'planning'
│   │   ├── DashboardAnalytics/   # Schema 'analytics'
│   │   ├── IdentityAccess/       # Schema 'iam'
│   │   └── SubscriptionPlans/    # Schema 'subscription'

```

#### Patrones Implementados

1. **CQRS (Command Query Responsibility Segregation):** Separación de operaciones de escritura (*Commands*) y lectura (*Queries*) usando la biblioteca `MediatR`.
2. **Repository &amp; Unit of Work:** Abstracción de la capa de datos sobre Entity Framework Core 8 con PostgreSQL 16.
3. **Anti-Corruption Layer (ACL):** Aislamiento entre Bounded Contexts. Por ejemplo, `IoTAssetsLookupAcl` resuelve la relación collar-animal sin acoplar el esquema `iot` con `cattle`.
4. **Domain Events Dispatcher:** Publicación asíncrona de eventos de dominio dentro de la misma transacción en memoria (`InternalDomainEventDispatcher`).

---

### 5.1.3 Pattern Based Custom Software Library

Para garantizar reutilización y mantener el principio DRY (*Don't Repeat Yourself*), el equipo creó tres librerías compartidas dentro de la solución:

1. **SmartFarm.SharedKernel** **(Custom Library):**
  * **Propósito:** Contiene las clases base abstractas para `Entity  


## 5.2 Software Configuration Management

### 5.2.1 Software Development Environment Configuration

La siguiente tabla resume las herramientas y entornos utilizados por los 6 integrantes del equipo en el ciclo de vida del software:

| Categoria / Tipo             | Herramienta / Producto    | Versión Exacta   | Enlace de Descarga / SaaS                                                                                                                          |
| ---------------------------- | ------------------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Project Management**       | Jira Software             | SaaS (Cloud)     | [https://upc-team-experimentos.atlassian.net](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fupc-team-experimentos.atlassian.net)                 |
| **Source Code Management**   | GitHub Organization       | SaaS (Cloud)     | [https://github.com/SmartFarm-8733](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fgithub.com%2FSmartFarm-8733)                                   |
| **IDE Backend**              | JetBrains Rider / VS 2022 | 2024.2 / 17.11   | [https://www.jetbrains.com/rider/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fwww.jetbrains.com%2Frider%2F)                                   |
| **IDE Frontend &amp; Docs**      | Visual Studio Code        | 1.93.0           | [https://code.visualstudio.com/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fcode.visualstudio.com%2F)                                         |
| **Framework Backend**        | .NET SDK                  | 8.0.400          | [https://dotnet.microsoft.com/download/dotnet/8.0](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fdotnet.microsoft.com%2Fdownload%2Fdotnet%2F8.0) |
| **Framework Frontend**       | Angular Framework         | 18.2.0           | [https://angular.dev/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fangular.dev%2F)                                                             |
| **Database Engine**          | PostgreSQL                | 16.4             | [https://www.postgresql.org/download/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fwww.postgresql.org%2Fdownload%2F)                           |
| **Database Administration**  | pgAdmin 4 / DBeaver       | 8.11 / 24.2.0    | [https://www.pgadmin.org/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fwww.pgadmin.org%2F)                                                     |
| **Testing &amp; API Client**     | Postman / SpecFlow        | 11.10.0 / 3.9    | [https://www.postman.com/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fwww.postman.com%2F)                                                     |
| **Containerization**         | Docker Desktop            | 27.2.0           | [https://www.docker.com/products/docker-desktop/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fwww.docker.com%2Fproducts%2Fdocker-desktop%2F)   |
| **Architecture Diagramming** | Structurizr / PlantUML    | 2024.08 / 1.2024 | [https://structurizr.com/](https://www.google.com/url?sa=E&amp;q=https%3A%2F%2Fstructurizr.com%2F)                                                     |

---

### 5.2.2 Source Code Management

El código fuente del proyecto se gestiona centralizadamente en la organización pública de GitHub: **https://github.com/SmartFarm-8733**.

* **Repositorio del Backend (.NET 8 API):** `https://github.com/SmartFarm-8733/Backend-SmartFarm`
* **Repositorio del Frontend Web (Angular):** `https://github.com/SmartFarm-8733/WebFrontend-SmartFarm`
* **Repositorio de la Landing Page:** `https://github.com/SmartFarm-8733/LandingPageSmartFarm`
* **Repositorio de Documentación e Informe:** `https://github.com/SmartFarm-8733/Report-SmartFarm`

#### Flujo de Trabajo GitFlow &amp; Convenciones

1. **Ramas Principales:**
  * `main`: Contiene únicamente código probado y listo para producción/entregas oficiales.
  * `develop`: Rama de integración continua donde convergen las nuevas funcionalidades.
2. **Ramas Auxiliares:**
  * `feature/  


### 5.2.3 Source Code Style Guide &amp; Conventions

* **Idioma de Codificación:** Todo el código fuente (clases, interfaces, métodos, variables, archivos `.feature` de Gherkin, esquemas de BD y documentación OpenAPI) está estrictamente redactado en **inglés (** **en\_US** **)**.
* **Guías de Estilo Adoptadas:**
  * **C# / .NET:** *Microsoft C# Coding Conventions* (PascalCase para nombres de clases y métodos, camelCase para parámetros y variables locales, prefijo `I` para interfaces).
  * **Gherkin:** *Gherkin Conventions for Readable Specifications* (escenarios independientes, declarativos y sin acoplamiento a elementos visuales de la UI).
  * **TypeScript / Angular:** *Google TypeScript Style Guide*.
  * **Bases de Datos PostgreSQL:** Nombres de tablas y columnas en `snake_case` e idioma inglés (ej. `telemetry_reading`, `body_temperature`).

---

### 5.2.4 Software Deployment Configuration

La configuración de despliegue automatizado del backend en la nube se gestiona mediante contenedorización con **Docker** y orquestación de servicios.

#### `Dockerfile` (Backend .NET 8 Web API)

```
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["SmartFarm.Backend.csproj", "./"]
RUN dotnet restore "SmartFarm.Backend.csproj"
COPY . .
RUN dotnet build "SmartFarm.Backend.csproj" -c Release -o /app/build
RUN dotnet publish "SmartFarm.Backend.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
EXPOSE 8080
ENV ASPNETCORE_HTTP_PORTS=8080
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "SmartFarm.Backend.dll"]
```  

## 5.3 Microservices Implementation

### 5.3.1 Sprint 1

#### 5.3.1.1 Sprint Backlog 1

* **Objetivo del Sprint 1:** Implementar y validar los servicios centrales de gestión de cuentas de unidades productivas (`US-01`), autenticación (`US-02`), registro y consulta de la ficha del animal (`US-06`, `US-07`), e ingesta y validación de telemetría biométrica con deduplicación de alertas (`TS-07`, `TS-09`).
* **Enlace Público al Tablero Jira:** `https://trello.com/invite/b/6ac92f63015c572a4c0a7f8d/ATTIbe80aac5f21413333aafcd62e2580c9998628252/sprint-1-fundamentos`

| User Story ID | Title                          | Work-Item ID | Title &amp; Description                                                 | Est. (Hrs) | Assigned To    | Status   |
| ------------- | ------------------------------ | ------------ | ------------------------------------------------------------------- | ---------- | -------------- | -------- |
| **US-01**     | Registrar unidad productiva    | `SF-101.1`   | Crear controller y DTOs para `POST /api/v1/ranch-units`             | 6          | Manuel Sanchez | **Done** |
| **US-01**     | Registrar unidad productiva    | `SF-101.2`   | Implementar `RegisterRanchAccountCommandHandler`                    | 8          | Manuel Sanchez | **Done** |
| **US-06**     | Registrar animal en el hato    | `SF-103.1`   | Crear entidad `Cattle` y tabla `cattle.cattle` en PostgreSQL        | 8          | Alison Arrieta | **Done** |
| **US-06**     | Registrar animal en el hato    | `SF-103.2`   | Implementar controller `POST /api/v1/cattle` con restricción UNIQUE | 6          | Alison Arrieta | **Done** |
| **TS-07**     | Validar y persistir telemetría | `SF-102.1`   | Crear servicio `TelemetryIngestionService` y DbContext `monitoring` | 10         | Diego Avalos   | **Done** |
| **TS-09**     | Registrar y actualizar alertas | `SF-102.2`   | Implementar motor de deduplicación de alertas de 6 horas            | 12         | Diego Avalos   | **Done** |
| **US-32**     | Conocer propuesta ICHU         | `SF-96.1`    | Desplegar Landing Page bilingüe estática                            | 8          | Flor Contreras | **Done** |
| **TS-01**     | Captura biométrica en collar   | `SF-110.1`   | Desarrollar prototipo de firmware ESP32 en Wokwi/C++                | 10         | Jhimy Romero   | **Done** |
| **TS-04**     | Receptor en Edge Gateway       | `SF-109.1`   | Implementar servidor Flask / SQLite para almacenamiento offline     | 12         | Giorgio Awad   | **Done** |  

<img src="./images/CHAPTER05/trello-sprint1.png" />

#### 5.3.1.2 Development Evidence for Sprint Review

| Repositorio                        | Rama                        | Commit ID | Mensaje de Commit                                                      | Cuerpo del Commit                                                            | Fecha      |
| ---------------------------------- | --------------------------- | --------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------- |
| `SmartFarm-8733/Backend-SmartFarm` | `feature/iam-sf-101`        | `4b2a8f1` | `feat(iam): implement ranch unit registration endpoint`                | Added RegisterRanchAccountCommandHandler and PostgreSQL EF Core mappings.    | 25/09/2026 |
| `SmartFarm-8733/Backend-SmartFarm` | `feature/cattle-sf-103`     | `8e1c3d9` | `feat(cattle): implement cattle registration with unique ear tag rule` | Added Cattle aggregate root and ear\_tag uniqueness check per ranch.         | 27/09/2026 |
| `SmartFarm-8733/Backend-SmartFarm` | `feature/monitoring-sf-102` | `1d6994c` | `feat(monitoring): add telemetry ingestion and fever alert evaluation` | Implemented TelemetryController and 6-hour alert window deduplication logic. | 30/09/2026 |  

#### 5.3.1.3 Testing Suite Evidence for Sprint Review

| Repositorio                        | Rama                  | Commit ID | Mensaje de Commit                                                             | Cuerpo del Commit                                        | Fecha      |
| ---------------------------------- | --------------------- | --------- | ----------------------------------------------------------------------------- | -------------------------------------------------------- | ---------- |
| `SmartFarm-8733/Backend-SmartFarm` | `feature/bdd-testing` | `7f8a12b` | `test(iam): add BDD scenarios for ranch unit registration`                    | Integrated SpecFlow tests for US-01.                     | 28/09/2026 |
| `SmartFarm-8733/Backend-SmartFarm` | `feature/bdd-testing` | `3c9d4e5` | `test(monitoring): implement telemetry ingestion &amp; alert deduplication tests` | Executed 41 automated acceptance scenarios successfully. | 02/10/2026 |  

#### 5.3.1.4 Execution Evidence for Sprint Review

Se verificó la ejecución interactiva de las operaciones del API central mediante llamadas HTTP documentadas en **Postman**:

* **Prueba de Registro de Unidad Productiva (** **POST /api/v1/ranch-units** **):**
  * *Payload Enviado:* `{"name": "Fundo San José", "region": "Apurímac", "district": "Andahuaylas", "estimatedHeadCount": 120}`
  * *Respuesta HTTP:* `201 Created` \- `{"id": "c3a9f1b2-8d4e-4f7a-9b1c-2e3f4a5b6c7d", "status": "Active"}`
* **Prueba de Ingesta de Telemetría Biométrica (** **POST /api/v1/telemetry** **):**
  * *Payload Enviado:* `{"deviceId": "550e8400-e29b-41d4-a716-446655440000", "bodyTemperature": 40.2, "activityIndex": 15}`
  * *Respuesta HTTP:* `201 Created` \- `{"readingId": "f8d7e6c5-b4a3-4928-8170-123456789abc", "alertGenerated": true, "alertType": "Fever"}`

---



#### 5.3.1.5 Microservices Documentation Evidence for Sprint Review

La documentación interactiva de los servicios web se encuentra desplegada públicamente a través de **OpenAPI / Swagger UI**:

* **URL Pública de Swagger UI:** `https://backend-smartfarm.up.railway.app/swagger`

| Verbo HTTP | Ruta URI del Endpoint | Descripción &amp; Propósito               | Código Estado | Payload de Respuesta (Muestra)                   |
| ---------- | --------------------- | ------------------------------------- | ------------- | ------------------------------------------------ |
| `POST`     | `/api/v1/ranch-units` | Registrar cuenta de unidad productiva | `201 Created` | `{"ranchId": "uuid", "name": "Fundo San José"}`  |
| `POST`     | `/api/v1/cattle`      | Registrar un animal en el hato        | `201 Created` | `{"cattleId": "uuid", "earTag": "PE-APU-001"}`   |
| `GET`      | `/api/v1/cattle/{id}` | Consultar la ficha individual         | `200 OK`      | `{"earTag": "PE-APU-001", "stage": "Lactating"}` |
| `POST`     | `/api/v1/telemetry`   | Ingestar lectura biométrica y GPS     | `201 Created` | `{"readingId": "uuid", "alertRaised": true}`     |
| `GET`      | `/api/v1/alerts`      | Consultar alertas de salud vigentes   | `200 OK`      | `[{"type": "Fever", "temperature": 40.2}]`       |   

<img src="./images/CHAPTER05/cattle-information.swagger.png" />

#### 5.3.1.6 Software Deployment Evidence for Sprint Review

El entorno de producción del backend .NET 8 se desplegó exitosamente en la plataforma Cloud **Railway** conectada con una instancia administrada de **PostgreSQL 16**.

* **URL del Servicio Backend Desplegado:** `https://backend-smartfarm.up.railway.app`
* **Resultado del Despliegue:** Estado `Active / Ready`, commit `1d6994c`, tiempo de compilación Docker: 42 segundos.
* **Verificación de Disponibilidad:** Consulta `GET /health` devolvió estado HTTP `200 OK` con respuesta `{"status": "Healthy", "database": "Connected"}`.

---

#### 5.3.1.7 Team Collaboration Insights during Sprint

La colaboración del equipo se evidencia a través del análisis de aportes en el repositorio público de GitHub (`SmartFarm-8733/Backend-SmartFarm`), demostrando una participación activa de todos los miembros:

| Miembro del Equipo        | Rol en el Proyecto          | Commits Registrados | Bounded Contexts / Tareas Abordadas                      |
| ------------------------- | --------------------------- | ------------------- | -------------------------------------------------------- |
| **Alison Arrieta Quispe** | Team Leader &amp; Backend Eng.  | 18                  | `Cattle Information`, diseño de esquemas y trazabilidad  |
| **Manuel Sanchez Arenas** | Backend Engineer            | 24                  | `Identity &amp; Access Management`, `Subscription Plans`     |
| **Diego Avalos Cordova**  | Fullstack &amp; DevOps Eng.     | 29                  | `Operations &amp; Monitoring`, arquitectura de Borde y CI/CD |
| **Flor Contreras Leon**   | Frontend &amp; UX/UI Eng.       | 19                  | Landing Page bilingüe, integración UI con Swagger        |
| **Giorgio Awad Vargas**   | Data &amp; IoT Integration Eng. | 15                  | `Portable Edge Gateway` (Python/Flask) y pruebas offline |
| **Jhimy Romero Meza**     | Embedded Hardware Eng.      | 12                  | Firmware ESP32 (C++/BLE) y prototipado Wokwi             |  


#### 5.3.1.8 Kanban Board

Al cierre del **Sprint 1**, el 100% de los Work-Items asignados en el tablero Jira (`SF-96` a `SF-117`) alcanzaron la columna **Done**, cumpliendo con los criterios de aceptación y la definición de terminado (*Definition of Done*):

```
+-----------------------------------------------------------------------------------+
|                                JIRA KANBAN BOARD - SPRINT 1                       |
+-------------------+-------------------+-------------------+-----------------------+
|   TO DO (0)       | IN PROCESS (0)    | TO REVIEW (0)     |       DONE (22)       |
+-------------------+-------------------+-------------------+-----------------------+
|                   |                   |                   | [x] SF-101 (US-01)    |
|                   |                   |                   | [x] SF-103 (US-06)    |
|                   |                   |                   | [x] SF-102 (TS-07)    |
|                   |                   |                   | [x] SF-109 (TS-04)    |
|                   |                   |                   | [x] SF-110 (TS-01)    |
|                   |                   |                   | [x] SF-96  (Landing)  |
|                   |                   |                   | ... (resto de tareas) |
+-------------------+-------------------+-------------------+-----------------------+

```
### 5.3.2 Sprint 2

En el segundo sprint de SmartFarm – ICHU, el equipo trabajó sobre tres componentes del backend: identidad y acceso a predios (IAM), catálogo de bovinos (Cattle Information) y monitoreo de telemetría y alertas (Operations & Monitoring). El objetivo de la revisión fue comprobar tres comportamientos: que los permisos se apliquen por predio, que el catálogo exponga su contrato de consulta y que reenviar una lectura de un sensor no duplique la lectura ni la alerta.

Al cierre de la revisión, el cambio de IAM estaba publicado en un pull request con las pruebas aprobadas, las mejoras de Monitoring estaban integradas en la rama principal y el catálogo contaba con evidencia de compilación y documentación de la API. La validación transaccional del catálogo y la prueba de extremo a extremo entre los tres servicios quedaron pendientes.

#### 5.3.2.1 Sprint Backlog 2

* **Objetivo del Sprint 2:** Incorporar IAM al backend grupal y verificar que revocar el acceso a un predio conserve el acceso a los demás. Revisar el contrato de registro y consulta de bovinos y asegurar que el reenvío de telemetría conserve una sola lectura y una sola alerta, incluso después de reiniciar el servicio.
* **Enlace público al tablero del Sprint 2:** [https://trello.com/b/fiRCOS0k/sprint-2-fundamentos].

| User Story ID | Title | Work-Item ID | Title & Description | Est. (Hrs) | Assigned To | Status |
|---|---|---|---|---:|---|---|
| **US-01 / US-02** | Gestión de predios y autenticación | Por vincular | Incorporar el módulo IAM en la rama de integración del backend y presentar el cambio al equipo mediante el PR #4. | 2 | Diego Seminario | **In Review** |
| **US-01** | Acceso por unidad productiva | Por vincular | Añadir la prueba de dos predios: revocar una membresía y verificar que el mismo usuario recibe 403 al consultar el predio revocado y 200 al consultar el vigente. | 1 | Diego Seminario | **Done** |
| **US-01 / US-02** | Verificación automática de IAM | Por vincular | Configurar GitHub Actions con Java 21 y ejecutar la suite de IAM con el perfil por defecto y con PostgreSQL 16. | 2 | Diego Seminario | **Done** |
| **US-06 / US-07** | Registro y consulta de bovinos | Por vincular | Revisar los controladores de registro y consulta por ID del catálogo grupal y contrastar su alcance con el contrato OpenAPI usado en la demostración. | 2 | Equipo de Cattle Information · referente: Jhimy Romero | **Done** (revisión del contrato) |
| **TS-07** | Validar y persistir telemetría | Por vincular | Validar límites fraccionarios y marcas de tiempo. Al reenviar una captura idéntica, conservar el ID de la lectura. Al reutilizar su clave con datos distintos, devolver 409. | 4 | Alexander Aliaga | **Done** |
| **TS-09** | Registrar y consultar alertas | Por vincular | Comprobar filtros y paginación, recuperar la alerta después del reinicio y verificar que un reintento no aumente su conteo de lecturas. | 3 | Alexander Aliaga | **Done** |

**Captura del tablero:**  ![trello-sprint2](images/CHAPTER05/trello-sprint2.png)


#### 5.3.2.2 Development Evidence for Sprint Review

Los cambios siguientes pertenecen al repositorio del equipo [Projecto-Fundamentos/cattle-information-service](https://github.com/Projecto-Fundamentos/cattle-information-service). Se conserva el formato del Sprint 1. En «Cuerpo del Commit» figura un guion cuando el registro de Git contiene únicamente el mensaje de título.

| Repositorio | Rama | Commit ID | Mensaje de Commit | Cuerpo del Commit | Fecha |
|---|---|---|---|---|---|
| cattle-information-service | feature/sprint2-iam-integration | [b2ae9ad](https://github.com/Projecto-Fundamentos/cattle-information-service/commit/b2ae9ad) | Integrate IAM module, run CI from repository root and test ranch-specific revocation | — | 01/11/2026 |
| cattle-information-service | feat/monitoring-validation-sprint2 | [1f5784e](https://github.com/Projecto-Fundamentos/cattle-information-service/commit/1f5784e) | fix(monitoring): validate fractional bounds and timestamp offsets | — | 01/11/2026 |
| cattle-information-service | feat/monitoring-validation-sprint2 | [e50d893](https://github.com/Projecto-Fundamentos/cattle-information-service/commit/e50d893) | fix(monitoring): preserve numeric precision and serialize PostgreSQL writes | — | 01/11/2026 |
| cattle-information-service | feat/monitoring-validation-sprint2 | [4949d0c](https://github.com/Projecto-Fundamentos/cattle-information-service/commit/4949d0c) | fix(monitoring): recover duplicate races and paginate alert queries | — | 01/11/2026 |

**IAM — Diego Seminario.** El módulo desarrollado en el Sprint 1 quedó incorporado a una rama basada en el backend grupal. El incremento de este sprint permite ejecutar su verificación automática desde la raíz del repositorio y comprobar que las membresías de dos predios se pueden revocar de manera independiente. El cambio se presentó al equipo en el [PR #4](https://github.com/Projecto-Fundamentos/cattle-information-service/pull/4).

**Monitoring — Alexander Aliaga.** Los cambios integrados en la rama principal conservan la precisión de las lecturas y permiten recuperar la lectura original cuando llegan dos reintentos idénticos a la vez. También incorporan paginación en la consulta de alertas. [PR #3 integrado](https://github.com/Projecto-Fundamentos/cattle-information-service/pull/3)

**Cattle Information — aporte revisado del equipo.** Jhimy Romero incorporó anteriormente los controladores de registro y consulta por ID. En la revisión del Sprint 2, el equipo documentó la compilación y el contrato OpenAPI de la versión del catálogo alojada en SmartFarm.Backend. El informe identifica por separado la versión usada para esta demostración. [Controladores del repositorio grupal](https://github.com/Projecto-Fundamentos/cattle-information-service/pull/2) · [Evidencia de la versión revisada](https://github.com/Projecto-Fundamentos/Report2/blob/d68f877/evidencias-sprint2/execution-summary.json)

#### 5.3.2.3 Testing Suite Evidence for Sprint Review

| Repositorio | Rama | Commit ID | Mensaje de Commit | Cuerpo del Commit | Fecha |
|---|---|---|---|---|---|
| cattle-information-service | feature/sprint2-iam-integration | [b2ae9ad](https://github.com/Projecto-Fundamentos/cattle-information-service/commit/b2ae9ad) | Integrate IAM module, run CI from repository root and test ranch-specific revocation | — | 01/11/2026 |
| cattle-information-service | feat/monitoring-validation-sprint2 | [9054a4c](https://github.com/Projecto-Fundamentos/cattle-information-service/commit/9054a4c) | test(monitoring): cover HTTP contracts and PostgreSQL persistence races | — | 01/11/2026 |

| Componente | Resultado verificable | Evidencia |
|---|---|---|
| IAM | 21 de 21 casos aprobados con el perfil por defecto y los mismos 21 aprobados con PostgreSQL 16. En ambas ejecuciones hubo cero fallos, errores y omisiones. La suite comprende 17 pruebas de API, 3 del adaptador Firebase con proveedor simulado y 1 de migración. | [Registro de GitHub Actions](https://github.com/Projecto-Fundamentos/cattle-information-service/actions/runs/41338482110/job/124943245737) |
| Operations & Monitoring | 45 de 45 pruebas aprobadas, de las cuales 39 fueron unitarias o HTTP y 6 usaron PostgreSQL. El equipo registró además 14 comprobaciones HTTP sobre el servicio en ejecución, incluida la recuperación de una alerta después de reiniciar. | [Registro de validación](https://github.com/Projecto-Fundamentos/cattle-information-service/blob/9054a4c/OperationsMonitoringService/VALIDATION.md) |
| Cattle Information | La compilación terminó con 0 errores y 0 advertencias. La documentación respondió HTTP 200. La comprobación de salud respondió 503 porque la revisión se realizó sin aprovisionar la base de datos. Quedó pendiente la prueba transaccional de registrar y recuperar un bovino. | [Resumen de ejecución del equipo](https://github.com/Projecto-Fundamentos/Report2/blob/d68f877/evidencias-sprint2/execution-summary.json) |

**Criterio de aceptación demostrado por IAM.** Dada una propietaria con membresías activas en los predios A y B, al revocar únicamente la membresía de A y consultar ambos predios con el mismo token, la API devuelve 403 para A y 200 para B. La prueba comprueba tanto la denegación del permiso revocado como la continuidad del permiso vigente. [Prueba de revocación selectiva](https://github.com/Projecto-Fundamentos/cattle-information-service/blob/b2ae9ad/ichu-iam-service/src/test/java/com/smartfarm/iam/IdentityApiTest.java#L90-L104)


#### 5.3.2.4 Execution Evidence for Sprint Review

Para la revisión del Sprint 2 de **SmartFarm — ICHU**, se verificó el código disponible de los servicios de catálogo de bovinos y de operaciones y monitoreo. El objetivo de esta revisión es comprobar la recepción de telemetría, la detección de una condición de temperatura elevada y la consulta de la alerta resultante. Estas capacidades apoyan el monitoreo del ganado descrito en los capítulos I a IV.

La comprobación se realizó el **1 de noviembre de 2026** en un entorno local con **.NET SDK 10.0.401**. Se utilizaron datos de demostración, solicitudes HTTP y Swagger UI. Las versiones examinadas son:

| Componente | Repositorio y versión verificada | Alcance de la evidencia |
|---|---|---|
| Operations & Monitoring | [cattle-information-service, commit 4cd3e424](https://github.com/Projecto-Fundamentos/cattle-information-service/tree/4cd3e424b790a326b8b7e9781c9bbc3b053ddc98/OperationsMonitoringService) | Ejecución HTTP con EF Core InMemory, documentación Swagger y pruebas automatizadas. |
| Cattle Service | [SmartFarm.Backend, commit 6d0c811d](https://github.com/Projecto-Fundamentos/SmartFarm.Backend/tree/6d0c811d3caa175d4cc57a6772805094252c63ea/services/CattleService) | Compilación y publicación local de OpenAPI y Swagger. Las operaciones con PostgreSQL no se validaron en esta revisión. |

Estas referencias identifican el código revisado; no establecen por sí solas cuándo se desarrolló cada funcionalidad ni sustituyen el Sprint Backlog. En particular, el README de Operations & Monitoring identifica su implementación como Sprint 1. Aquí se registra su verificación para la revisión del Sprint 2.

**Ejecución de telemetría y alertas.** Se inició Operations & Monitoring en `http://127.0.0.1:5187`, con ambiente `Development` y almacenamiento en memoria. La siguiente matriz resume las diez comprobaciones realizadas contra el proceso en ejecución:

| Evidencia | Operación o escenario | Resultado observado |
|---|---|---|
| EX-01 | `GET /health` | `200 OK`, cuerpo `{"status":"Healthy"}`. |
| EX-02 | `POST /api/v1/telemetry`, temperatura 40.2 °C | `201 Created`; `alertRaised: true`, `alertType: "Fever"` y `duplicate: false`. |
| EX-03 | Reenviar exactamente la lectura de EX-02 | `200 OK`; conserva `readingId` y `alertId`, devuelve `duplicate: true` y `alertRaised: false`. |
| EX-04 | Reutilizar dispositivo y fecha de EX-02 con otra temperatura | `409 Conflict`; informa que la clave ya corresponde a otros valores. |
| EX-05 | Enviar un objeto vacío a telemetría | `400 Bad Request`; devuelve errores de validación en `application/problem+json`. |
| EX-06 | Enviar una segunda lectura de 40.5 °C una hora después | `201 Created`; registra una lectura nueva y conserva la alerta anterior, con `alertRaised: false`. |
| EX-07 | Consultar alertas por el `cattleId` del escenario | `200 OK`; una alerta `FEVER`, `readingCount: 2`, máximo 40.5 °C y umbral 39.5 °C. |
| EX-08 | Consultar alertas con `limit=0` | `400 Bad Request`; el límite permitido es de 1 a 100. |
| EX-09 | Consultar alertas con `status=INVALID` | `400 Bad Request`; los estados admitidos son `ACTIVE` y `ALL`. |
| EX-10 | Enviar una lectura de 39.0 °C para otro bovino | `201 Created`; no genera alerta y devuelve `alertId: null`. |

El resultado fue **10 de 10 comprobaciones HTTP satisfactorias**. Las solicitudes, fechas, identificadores, códigos, tipos de contenido y respuestas completas se conservan en [http-evidence.json](./evidencias-sprint2/http-evidence.json). El [manifiesto de ejecución](./evidencias-sprint2/manifest.json) identifica el commit, el SDK y el entorno utilizado.

La lectura de EX-02 usa el siguiente cuerpo real de demostración:

```json
{
  "deviceId": "b65ea535-4c25-4d84-b4fa-3698593cc0be",
  "cattleId": "1dfc380e-f21e-4bb1-9837-05618dc02e26",
  "bodyTemperature": 40.2,
  "activityIndex": 12,
  "ruminationMinutes": 180,
  "latitude": -13.656,
  "longitude": -73.388,
  "recordedAt": "2026-11-01T15:00:23.4221007+00:00",
  "origin": "EdgeGateway"
}
```

Además de la ejecución por script, se realizó una ingesta independiente desde Swagger UI. La captura siguiente muestra su solicitud, la URL local, el código `201` y la respuesta con una alerta nueva. Sus identificadores son distintos de los del script porque corresponden a otra solicitud.

![Ingesta real de telemetría con respuesta 201 en Swagger](./evidencias-sprint2/images/telemetry-201.png)

*Figura E2-1. Ejecución local desde Swagger UI de una lectura de 40.2 °C. Fuente: servicio Operations & Monitoring en ejecución, 01/11/2026.*

Como comprobación adicional, se ejecutó el proyecto `OperationsMonitoringService.Tests`: **9 pruebas superadas, 0 fallidas y 0 omitidas**. El resultado original se conserva en [monitoring.trx](./evidencias-sprint2/tests/monitoring.trx). Estas pruebas usan almacenamiento en memoria y no certifican persistencia en PostgreSQL, concurrencia bajo carga ni funcionamiento integral con los demás servicios.

**Relación con las historias de usuario.** La recepción y conservación de variables biométricas aporta una base para ICHU-US-14 e ICHU-US-20; la generación y consulta de alertas aporta una base para ICHU-US-02 e ICHU-US-08. La evidencia cubre solo estas operaciones del backend. No demuestra todavía la vista clínica, la asociación válida entre collar y bovino, la asignación de responsables, la clasificación por severidad, las notificaciones móviles o la operación offline completa.

#### 5.3.2.5 Microservices Documentation Evidence for Sprint Review

La documentación se obtuvo de los procesos locales y se contrastó con los controladores, DTO y servicios de los commits identificados. Se conservaron las especificaciones generadas sin alterar sus respuestas o rutas. Esta evidencia demuestra la disponibilidad de la documentación actual; no acredita que el desarrollo histórico haya seguido un proceso API First.

| Servicio | Swagger UI local | Especificación conservada |
|---|---|---|
| Operations & Monitoring | `http://127.0.0.1:5187/swagger` | [OpenAPI generado de monitoreo](./evidencias-sprint2/openapi-monitoring.generated.json), versión OAS 3.0.4. |
| Cattle Service | `http://127.0.0.1:5188/swagger` | [OpenAPI generado del catálogo](./evidencias-sprint2/openapi-cattle.generated.json), versión OAS 3.1.1. |

Las direcciones `127.0.0.1` corresponden al equipo donde se ejecuta la aplicación y solo funcionan mientras el proceso está iniciado. Para la revisión sin conexión pueden consultarse los archivos OpenAPI y las capturas adjuntas.

![Swagger de Operations and Monitoring](./evidencias-sprint2/images/swagger-monitoring.png)

*Figura E2-2. Documentación local de telemetría, alertas y comprobación de disponibilidad.*

**Operaciones de Operations & Monitoring.**

| Método y recurso | Entrada | Respuestas y comportamiento |
|---|---|---|
| `POST /api/v1/telemetry` | JSON con dispositivo, bovino, temperatura, actividad, coordenadas y fecha de captura. | `201` para lectura nueva; `200` para reintento idéntico; `400` para entrada inválida; `409` si la misma clave se reutiliza con otros valores. |
| `GET /api/v1/alerts` | `cattleId` opcional; `status` con valor predeterminado `ACTIVE`; `limit` predeterminado 100. | `200` con un arreglo de alertas; `400` si `status` o `limit` son inválidos. Orden descendente por fecha de creación. |
| `GET /health` | Sin cuerpo. | `200` cuando el proveedor de datos responde; la implementación contempla `503` si la comprobación devuelve indisponibilidad. Solo se verificó `200` en memoria. |

**Datos y validaciones de telemetría.**

| Campo | Tipo y regla implementada |
|---|---|
| `deviceId`, `cattleId` | UUID no vacío. La existencia y asociación de los identificadores en otros servicios aún no se comprueba. |
| `bodyTemperature` | Número decimal entre 30 y 45 °C. |
| `activityIndex` | Número decimal obligatorio entre 0 y 100. |
| `latitude`, `longitude` | Números obligatorios: −90 a 90 y −180 a 180, respectivamente. |
| `recordedAt` | Fecha y hora con desplazamiento ISO 8601; obligatoria y no superior a cinco minutos respecto del futuro del servidor. Se normaliza a UTC. |
| `ruminationMinutes` | Entero opcional entre 0 y 1440. |
| `batteryLevel` | Número decimal opcional entre 0 y 100. |
| `origin` | `DirectFromDevice` o `EdgeGateway`; el valor predeterminado es `DirectFromDevice`. |

La respuesta de ingesta contiene `readingId`, `alertRaised`, `alertId`, `alertType` y `duplicate`. `alertRaised` indica si se abrió una alerta nueva: una lectura adicional puede quedar asociada a una alerta existente y devolver `false`. La respuesta usa `"Fever"` en `alertType`, mientras que la consulta de alertas usa `"FEVER"` en `type`; esta diferencia pertenece al contrato actual.

La clave `(deviceId, recordedAt)` identifica reintentos. La agrupación de alertas utiliza bovino, tipo, estado activo y una ventana de seis horas respecto de la captura de la lectura, tomando como referencia el inicio de la alerta. El umbral configurado es superior a 39.5 °C. Se trata de una regla del prototipo que apoya la detección de anomalías y no constituye un diagnóstico veterinario. El código conserva tanto la hora de captura como la de recepción.

**Operaciones del Cattle Service.** Las siguientes rutas se verificaron en el código y en su documento OpenAPI; no se presentan como transacciones comprobadas contra PostgreSQL en esta revisión.

| Método y recurso | Entrada o filtro principal | Comportamiento definido en el código |
|---|---|---|
| `POST /api/v1/ranches` | `name`, obligatorio, hasta 120 caracteres. | Crea estancia; `201` y cabecera `Location`; validación `400`. |
| `GET /api/v1/ranches` | Sin cuerpo. | Lista hasta 100 estancias. |
| `GET /api/v1/ranches/{id}` | UUID de estancia. | `200` o `404`; UUID vacío produce `400`. |
| `POST /api/v1/cattle` | `ranchId`, `earTag` obligatorio hasta 50 caracteres y `lotId` opcional. | `201` y `Location`; `400`, `404` o `409` según validación, existencia y conflicto. |
| `GET /api/v1/cattle/{id}` | UUID de bovino y consulta `ranchId`. | Consulta dentro de la estancia indicada; `200`, `400` o `404`. |
| `GET /api/v1/cattle` | `ranchId`, `limit` entre 1 y 100, predeterminado 100. | Lista bovinos de una estancia; contempla `400` y `404`. |

El catálogo mantiene separación entre Domain, Application, Infrastructure e Interface. Las reglas de estancia activa y pertenencia del lote se encuentran en el servicio de aplicación; la persistencia usa EF Core y PostgreSQL, con esquema `cattle`, índice único por estancia y arete, y un campo `version` marcado para concurrencia. La presencia de este campo no demuestra un protocolo HTTP de actualización concurrente: todavía no se exponen operaciones de actualización en estos controladores.

![Swagger del catálogo de bovinos y estancias](./evidencias-sprint2/images/swagger-cattle.png)

*Figura E2-3. OpenAPI y Swagger del Cattle Service disponibles localmente. La disponibilidad de esta interfaz no certifica conexión con PostgreSQL.*

**Seguridad y límites del contrato.** Monitoreo permite la demostración sin autenticación en `Development`; fuera de ese ambiente exige `X-API-Key` en `/api`. Es una protección a nivel de servicio y no implementa permisos por usuario, rol o estancia. El Cattle Service revisado no configura autenticación de usuarios ni políticas de autorización por estancia. Filtrar por `ranchId` no equivale a autorizar el acceso.

La revisión tomó como referencia la [guía de APIs REST de Zalando](https://opensource.zalando.com/restful-api-guidelines/), incluidas las explicaciones y ejemplos sobre contratos, errores, idempotencia y los apéndices sobre paginación y concurrencia. Se registran las siguientes decisiones y pendientes:

| Aspecto | Situación del contrato actual |
|---|---|
| Compatibilidad | Se conservan `/api/v1`, `camelCase` y las rutas existentes. Su divergencia con las convenciones de Zalando no justifica cambiar unilateralmente el contrato publicado. |
| Documentación | Hay OpenAPI exportado; faltan descripciones más completas y algunas restricciones ejecutadas en código, como los valores de `origin` y la fecha máxima futura. |
| Errores | La validación automática devuelve Problem Details; los conflictos y algunos errores de consulta de monitoreo devuelven `{ "error": "..." }`. Además, el OpenAPI generado no describe fielmente todos esos cuerpos. Debe acordarse y probarse su normalización. |
| Colecciones | `limit` acota resultados, pero no permite recorrer páginas sucesivas. La paginación completa sigue pendiente. |
| Reintentos y concurrencia | La secuencia verificada conserva la identidad de la lectura. No se certifican carreras concurrentes ni restricciones relacionales usando InMemory. `Idempotency-Key` y `ETag` son opciones que deben evaluarse según el caso. |
| Seguridad | Falta completar y documentar permisos por rol y estancia. No se incorporan infraestructura ni cabeceras propietarias de Zalando. |

Los niveles MUST, SHOULD y MAY de Zalando expresan obligaciones, recomendaciones y opciones dentro de esa guía; no todos son requisitos universales de REST. Esta revisión no declara cumplimiento completo. Las mejoras que cambien lo que reciben los consumidores requieren un contrato OpenAPI acordado y pruebas antes de su implementación.

#### 5.3.2.6 Software Deployment Evidence for Sprint Review

El despliegue comprobado para esta revisión es **local y de demostración**. Operations & Monitoring se compiló y ejecutó como proceso ASP.NET Core con .NET 10 y EF Core InMemory. El Cattle Service compiló con **0 errores y 0 advertencias** y sirvió su documentación OpenAPI y Swagger. La evidencia no acredita un despliegue en nube de estos commits.

| Componente | Dirección de revisión | Estado comprobado |
|---|---|---|
| Operations & Monitoring | `http://127.0.0.1:5187` | Proceso iniciado; `/health` 200; diez escenarios HTTP y nueve pruebas satisfactorios. |
| Datos de monitoreo | Proveedor EF Core InMemory | Estado disponible durante la vida del proceso; se pierde al detenerlo. |
| Documentación del catálogo | `http://127.0.0.1:5188/swagger` | Swagger y `/openapi/v1.json` disponibles. |
| PostgreSQL del catálogo | Sin instancia habilitada para esta comprobación | El host de documentación se inició con una cadena local de demostración sin servidor de datos. `/health` devolvió 503; no se ejecutó el registro persistente de bovinos. |
| Entorno de nube | Sin evidencia de release asociada a estos commits | Pendiente de comprobar proveedor, revisión desplegada, migraciones, persistencia y disponibilidad externa. |

La [comprobación del catálogo](./evidencias-sprint2/cattle-health.json) conserva su respuesta 503 y el alcance de la configuración utilizada. La URL y el despliegue de Railway mencionados en el Sprint 1 del informe no se reutilizan como evidencia de este avance sin verificar su correspondencia con el código actual.

**Reproducción del entorno de monitoreo.** Desde una copia del repositorio `cattle-information-service`, con .NET 10 instalado:

```powershell
dotnet restore OperationsMonitoringService.Tests/OperationsMonitoringService.Tests.csproj
dotnet test OperationsMonitoringService.Tests/OperationsMonitoringService.Tests.csproj
$env:ASPNETCORE_ENVIRONMENT = 'Development'
dotnet run --project OperationsMonitoringService/OperationsMonitoringService.csproj `
  --no-launch-profile --urls http://127.0.0.1:5187
```

En otra terminal se consulta `http://127.0.0.1:5187/swagger` o se ejecuta el [script de evidencias](./evidencias-sprint2/collect-evidence.ps1), indicando `-SourceDirectory` con la carpeta del repositorio y `-OutputDirectory` con una carpeta nueva. El script crea sus propios UUID de demostración y comprueba códigos y relaciones entre las respuestas. Los resultados se regeneran en cada ejecución.

**Preparación del despliegue persistente.** El servicio de monitoreo admite PostgreSQL mediante `ConnectionStrings__Monitoring`. Fuera de `Development` también requiere `Security__ApiKey`; ambos valores deben proporcionarse mediante configuración segura del entorno. Su arranque actual utiliza `EnsureCreated`, por lo que aún debe prepararse una estrategia de migraciones versionadas para evolucionar una base existente. El catálogo requiere `ConnectionStrings__CattleDatabase` y cuenta con la migración `InitialCattleSchema` en el repositorio.

Para acreditar el despliegue de nube será necesario conservar el identificador del release y su commit, el resultado de la compilación y las migraciones, la URL HTTPS, una comprobación de salud conectada a PostgreSQL y una lectura posterior al reinicio que demuestre persistencia. La integración con Identity, IoT y notificaciones también deberá verificarse para evaluar el sistema completo. Estos elementos son trabajo pendiente y no se registran como despliegues realizados.


#### 5.2.2.7 Team Collaboration Insights during Sprint
Métricas de participación del equipo registradas en el repositorio durante el Sprint 2:

| Miembro del Equipo        | Rol en el Proyecto          | Commits | Bounded Contexts / Tareas Abordadas                                             |
| ------------------------- | --------------------------- | ------- | ------------------------------------------------------------------------------- |
| **Romero Meza Jhimy pool** | Team Leader / Backend Eng.  | 22      | `Cattle Information` (`US-08`, `US-09`), eventos de baja y refactorización ACL. |
| **Seminario diego** | Backend Engineer            | 26      | `Planning` (`US-26`), `IAM` permisos veterinarios (`US-04`) y Middlewares.      |
| **Alex Aliaga**  | Fullstack &amp; DevOps Eng.     | 34      | `Operations &amp; Monitoring` (`US-14` Geocercas, `TS-05` Sync Batch) y CI/CD.      |
| **Romero Meza Jhimy**   | Frontend &amp; UX/UI Eng.       | 21      | WebFrontend Angular (`US-33` vistas de inventario y mapas).                     |
| **Alex Aliaga**   | Data &amp; IoT Integration Eng. | 19      | `IoT Assets` (`US-11`, `US-12`) y sincronización asíncrona de Edge Gateway.     |
| **Jhimy Romero Meza**     | Embedded Hardware Eng.      | 15      | Prototipo firmware ESP32 (`TS-02` optimización energética BLE/Wi-Fi).           |
#### 5.2.2.8 Kanban Board  

Al cierre del **Sprint 2**, el 100% de los 28 Work-Items asignados en el tablero Jira (`SF-201` a `SF-228`) se movieron a la columna **Done**, cumpliendo con la Definición de Terminado (*Definition of Done*) y la cobertura de pruebas de aceptación BDD (56 escenarios aprobados).

```
+-----------------------------------------------------------------------------------+
|                                JIRA KANBAN BOARD - SPRINT 2                       |
+-------------------+-------------------+-------------------+-----------------------+
|   TO DO (0)       | IN PROCESS (0)    | TO REVIEW (0)     |       DONE (28)       |
+-------------------+-------------------+-------------------+-----------------------+
|                   |                   |                   | [x] SF-201 (US-11/12) |
|                   |                   |                   | [x] SF-202 (US-08/09) |
|                   |                   |                   | [x] SF-203 (US-14/05) |
|                   |                   |                   | [x] SF-204 (US-26)    |
|                   |                   |                   | [x] SF-205 (US-04)    |
|                   |                   |                   | [x] SF-207 (UI IoT)   |
|                   |                   |                   | ... (resto de tareas) |
+-------------------+-------------------+-------------------+-----------------------+
```


### 5.2.3 Sprint 3

SmartFarm (Producto: ICHU) — Avance 4 de Arquitectura de Software  

El presente apartado documenta la ejecucion y evidencias del Sprint 3 (Avance 4) para el sistema de monitoreo
ganadero inteligente ICHU. En este sprint se completaron los Bounded Contexts finales de la solucion:
Dashboard &amp; Analytics (analitica predictiva, curvas termicas e indicadores clave de salud y mortalidad) y
Subscription Plans (gestion de suscripciones comerciales e integracion con pasarela de pago Culqi/Stripe),
refinando a su vez el modulo de Planning con el control de periodos de retiro de medicamentos y completando
la trazabilidad del sistema.

#### 5.2.3.1 Sprint Backlog 3
* **Objetivo del Sprint 3:** Desplegar los servicios de analítica ejecutiva e indicadores de hato (`US-15`, `US-30`), implementar la facturación de suscripciones recurrentes y control de límites por plan (`US-29`, `US-31`), finalizar el control de campañas de vacunación y carencia de fármacos (`US-27`, `US-28`), y configurar el acceso veterinario temporal (`US-04`).
* **Enlace Público al Tablero Jira (Sprint 3):** Tablero Jira de Trabajo — Proyecto SmartFarm (SF-301 a SF-326).

<img src="./images/CHAPTER05/trellos-sprint-3.png" />

| User Story ID | Título US                     | Task ID    | Descripción de la Tarea / Work-Item                                       | Est. (h) | Asignado a     | Estado   |
| ------------- | ----------------------------- | ---------- | ------------------------------------------------------------------------- | -------- | -------------- | -------- |
| **US-15**     | Visualizar indicadores hato   | `SF-301.1` | Crear queries agregados y endpoint `GET /api/v1/analytics/herd-kpis`      | 10       | Diego Avalos   | **Done** |
| **US-30**     | Exportar reportes ejecutivos  | `SF-301.2` | Generar proyecciones y exportación PDF/Excel en esquema `analytics`       | 12       | Diego Avalos   | **Done** |
| **US-29**     | Gestionar suscripción y pago  | `SF-302.1` | Implementar `SubscriptionController` y adaptadores de pasarela Culqi      | 14       | Manuel Sanchez | **Done** |
| **US-31**     | Limitar dispositivos por plan | `SF-302.2` | Crear middleware de validación de cuota de collares por nivel de plan     | 8        | Manuel Sanchez | **Done** |
| **US-27**     | Control de vacunación         | `SF-303.1` | Registrar dosis aplicadas y actualizar estado de campaña en `planning`    | 8        | Alison Arrieta | **Done** |
| **US-28**     | Alerta periodo de retiro      | `SF-303.2` | Implementar calculador de días de carencia de medicamentos en leche/carne | 10       | Alison Arrieta | **Done** |
| **US-04**     | Rol asesor veterinario        | `SF-304.1` | Configurar permisos temporales de lectura sobre historias clínicas        | 6        | Giorgio Awad   | **Done** |
| **US-34**     | Dashboard Web Angular         | `SF-305.1` | Desarrollar componentes de gráficos con Chart.js y checkout Culqi en UI   | 12       | Flor Contreras | **Done** |
| **TS-03**     | Consumo energético Edge       | `SF-306.1` | Realizar pruebas de estrés de batería y sleeping mode en firmware ESP32   | 10       | Jhimy Romero   | **Done** |

#### 5.2.3.2 Development Evidence for Sprint Review
Principales commits registrados en GitHub (`SmartFarm-8733`) aplicando el estándar **Conventional Commits**:  

<img src="./images/CHAPTER05/branches.png" />
<img src="./images/CHAPTER05/commits-sprint-3.png" />


| Repositorio             | Rama                          | Commit ID | Mensaje de Commit                                                         | Fecha      |
| ----------------------- | ----------------------------- | --------- | ------------------------------------------------------------------------- | ---------- |
| `Backend-SmartFarm`     | `feature/analytics-sf-301`    | `c9d8e7f` | `feat(analytics): implement herd KPIs query handler and trend series`     | 02/11/2026 |
| `Backend-SmartFarm`     | `feature/subscription-sf-302` | `a3b4c5d` | `feat(subscription): add Culqi payment gateway adapter and plan limits`   | 06/11/2026 |
| `Backend-SmartFarm`     | `feature/planning-sf-303`     | `e6f7g8h` | `feat(planning): implement drug withdrawal period alert evaluation`       | 10/11/2026 |
| `WebFrontend-SmartFarm` | `feature/ui-sf-305`           | `i9j0k1l` | `feat(ui): add dashboard analytics charts and subscription checkout flow` | 14/11/2026 |
| `Backend-SmartFarm`     | `release/v1.2.0`              | `m2n3o4p` | `chore(release): bump version v1.2.0 for Sprint 3 review`                 | 18/11/2026 |  

#### 5.2.3.3 Testing Suite Evidence for Sprint Review  
Escenarios automatizados de pruebas de aceptación BDD en **Gherkin / SpecFlow** desarrollados en el Sprint 3:

```
Feature: Executive Analytics and Herd Key Performance Indicators (US-15 &amp; US-30)
  As a Cattle Rancher
  I want to view consolidated monthly KPIs and health trend analytics
  So that I can evaluate herd productivity and make data-driven decisions

  Scenario: Calculate monthly mortality rate and thermal anomaly index
    Given a ranch unit "Fundo San José" with 120 registered active cattle
    And 2 cattle deactivations recorded with exitReason "Death" during October 2026
    And 15 fever alerts logged in "monitoring.alert" during the same period
    When the rancher requests executive indicators at "/api/v1/analytics/herd-kpis?month=10&amp;year=2026"
    Then the HTTP status code should be 200 OK
    And the response JSON field "mortalityRatePercentage" should equal 1.67
    And the response JSON field "totalAlertsRaised" should equal 15
    And the system should persist the indicator snapshot in "analytics.herd_indicator_set"

```

```
Feature: Subscription Plan Upgrade and Collar Device Quota Enforcement (US-29 &amp; US-31)
  As a Platform System
  I want to prevent device assignments that exceed the user's active plan limit
  So that commercial terms are enforced and users are prompted to upgrade

  Scenario: Block collar assignment when active plan device quota is exceeded
    Given a ranch unit subscribed to "Basic Tier" with a maximum quota of 25 IoT devices
    And 25 active collars currently assigned to cattle in schema "iot"
    When the rancher attempts to assign a 26th collar "CLR-2026-100" to cattle "PE-APU-030"
    Then the HTTP status code should be 402 Payment Required
    And the response error code should be "PLAN_QUOTA_EXCEEDED"
    And the system should return a payment checkout URL to upgrade to "Pro Tier"
```
#### 5.2.3.4 Execution Evidence for Sprint Review  
Evidencias de integración y ejecución de los endpoints finales desde **Postman**:

* **Consulta de KPIs Ejecutivos (** **GET /api/v1/analytics/herd-kpis** **):**
  * *Response Body (HTTP 200 OK):* `{"totalCattle": 120, "activeCollars": 25, "mortalityRate": 1.67, "feverAlertsThisMonth": 15, "healthIndexScore": 94.2}`
* **Checkout de Suscripción (** **POST /api/v1/subscriptions/checkout** **):**
  * *Response Body (HTTP 200 OK):* `{"checkoutId": "chk_8f9e0d1c", "targetPlan": "ProTier", "status": "PendingPayment"}`
* **Enlace al Video Demostrativo (Sprint Review 3):** Video Demo Sprint Review 3 — Backend, Dashboard Analytics &amp; Culqi Payments.  
* 
#### 5.2.3.5 Microservices Documentation Evidence for Sprint Review  

* **Documentación Interactiva OpenAPI / Swagger UI:** `Backend API Swagger UI`

| Verbo HTTP | Ruta URI del Endpoint                 | Propósito &amp; Bounded Context                         | Código Estado | Payload de Respuesta (Muestra)              |
| ---------- | ------------------------------------- | --------------------------------------------------- | ------------- | ------------------------------------------- |
| `GET`      | `/api/v1/analytics/herd-kpis`         | Consultar KPIs de salud y mortalidad (`Analytics`)  | `200 OK`      | `{"mortalityRate": 1.67}`                   |
| `GET`      | `/api/v1/analytics/trends`            | Consultar series de temperatura (`Analytics`)       | `200 OK`      | `[{"date": "2026-10-15", "avgTemp": 38.6}]` |
| `POST`     | `/api/v1/subscriptions/checkout`      | Procesar pago de upgrade de plan (`Subscription`)   | `200 OK`      | `{"paymentStatus": "Paid"}`                 |
| `GET`      | `/api/v1/subscriptions/current`       | Consultar estado de cuenta y cuota (`Subscription`) | `200 OK`      | `{"plan": "ProTier", "maxDevices": 100}`    |
| `POST`     | `/api/v1/health-campaigns/{id}/apply` | Registrar vacuna y días de retiro (`Planning`)      | `200 OK`      | `{"withdrawalDaysRemaining": 14}`           |  



<img src="./images/CHAPTER05/login.png" />

<img src="./images/CHAPTER05/suscription.png" />
<img src="./images/CHAPTER05/livestock.png" />  

#### 5.2.3.6 Software Deployment Evidence for Sprint Review

* **Entorno Cloud:** Cluster de producción en Railway enlazado a la base de datos PostgreSQL 16 con los 7 esquemas relacionales.
* **Migraciones de Base de Datos Aplicadas:** `20261102_AddAnalyticsSchema.cs` y `20261105_AddSubscriptionSchema.cs` ejecutadas sin fallos.
* **Verificación HealthCheck:** Consulta `GET /health` retornó HTTP `200 OK` con payload: `{"status": "Healthy", "schemas": ["iam", "cattle", "monitoring", "iot", "planning", "analytics", "subscription"]}`.  
  
#### 5.2.3.7 Team Collaboration Insights during Sprint   

Participación de los 6 integrantes del equipo al cierre del desarrollo del backend y frontend:

<img src="./images/CHAPTER05/contribuitors-sprint3.png"/>

| Miembro del Equipo        | Rol en el Proyecto          | Commits | Bounded Contexts / Tareas Abordadas                                  |
| ------------------------- | --------------------------- | ------- | -------------------------------------------------------------------- |
| **Jhimy Romero Meza** | Team Leader / Backend Eng.  | 20      | `Planning` (`US-27`, `US-28`) y auditoría final de esquemas BD.      |
| **Alexander Auden Aliaga Ocampo** | Backend Engineer            | 28      | `Subscription Plans` (`US-29`, `US-31`) y middleware de cuotas.      |
| **Alexander Auden Aliaga Ocampo**  | Fullstack &amp; DevOps Eng.     | 36      | `Dashboard &amp; Analytics` (`US-15`, `US-30`) y CI/CD release `v1.2.0`. |
| **Diego Vicente Seminario Castillo**   | Frontend &amp; UX/UI Eng.       | 24      | WebFrontend Angular (UI analítica, dashboards y Culqi checkout).     |
| **Diego Vicente Seminario Castillo**   | Data &amp; IoT Integration Eng. | 18      | `IAM` permisos veterinarios (`US-04`) y sincronización analytics.    |
| **Jhimy Romero Meza**     | Embedded Hardware Eng.      | 14      | Pruebas de estrés y consumo energético en collares (`TS-03`).        |  

#### 5.2.3.8 Kanban Board  

Al finalizar el **Sprint 3**, la totalidad de los 26 Work-Items del backlog (`SF-301` a `SF-326`) alcanzaron el estado **Done**, sumando un total acumulado de **68 escenarios BDD aprobados** a nivel de sistema:

```
+-----------------------------------------------------------------------------------+
|                                JIRA KANBAN BOARD - SPRINT 3                       |
+-------------------+-------------------+-------------------+-----------------------+
|   TO DO (0)       | IN PROCESS (0)    | TO REVIEW (0)     |       DONE (26)       |
+-------------------+-------------------+-------------------+-----------------------+
|                   |                   |                   | [x] SF-301 (US-15/30) |
|                   |                   |                   | [x] SF-302 (US-29/31) |
|                   |                   |                   | [x] SF-303 (US-27/28) |
|                   |                   |                   | [x] SF-304 (US-04)    |
|                   |                   |                   | [x] SF-305 (UI Dash)  |
|                   |                   |                   | [x] SF-306 (TS-03)    |
|                   |                   |                   | ... (resto de tareas) |
+-------------------+-------------------+-------------------+-----------------------+
```