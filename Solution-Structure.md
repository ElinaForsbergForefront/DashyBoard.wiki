# Solution Structure

Målet är att följa samma struktur som i `Clean Architecture-ish` för tydlig separering mellan API, Application, Domain, Infrastructure och tester.

---

## Projects

### `<Project>.Api`
**Ansvar:** HTTP-endpoints, controllers, request/response, auth, swagger.  
**Referenser:** `Application`

**Innehåll (exempel):**
- `Endpoints/`
  - `AuthEndpoints.cs`
  - `DashboardEndpoints.cs`
  - `FriendsEndpoints.cs`
  - `WidgetsEndpoints.cs`

- `Program.cs`
- `appsettings*.json`

---

### `<Project>.Application`
**Ansvar:** Use cases / business-flöden (login, spara dashboard, lägga till vän, hämta väder, hämta trafik, skicka puff).
**Referenser:** `Domain` (men inte `Infrastructure`)
- **Query** → läser data (GET)
- **Command** → ändrar data (POST / PUT / DELETE)


**Innehåll (exempel):**
- `Commands/`
  - `Auth/`
    - `RegisterUser/`
- `Queries/`
  - `Auth/`
    - `GetMe/`
- `Interfaces/`
- `Validation/`


---

### `<Project>.Domain`
**Ansvar:** Kärnlogik och modeller (stabilt, utan beroenden).  
**Referenser:** inga andra projekt

**Innehåll (exempel):**
- `Users/` 
  - `User.cs`
  - `Email.cs`
- `Dashboards/`
  - `Dashboard.cs`
  - `DashboardConfig.cs`
  - `WidgetConfig.cs`
- `Social/`
  - `Friendship.cs`
  - `Ping.cs`

- `Exceptions/` eller `Errors/`

---

### `<Project>.Infrastructure`
**Ansvar:** Implementationer av externa beroenden (HTTP-klienter, API:er, Databas/persistence).  
**Referenser:** `Application`, `Domain`

**Innehåll (exempel):**
- `Migrations/` 
- `Repositories/`
- `DbContext`

---

### `<Project>.Tests`
**Ansvar:** Unit tests för `Domain` + `Application` (snabba tester).  
**Referenser:** `Application`, `Domain`

---

### `<Project>.Api.Tests`
**Ansvar:** Integrationstester mot API (controllers, pipeline, auth, DI).  
**Referenser:** `Api` 

---

### `<Project>.Web`
**Ansvar:** UI (React/Vite/ASP.NET).  
**Referenser:** API via HTTP, inte direkt referens till backend-projekt.

---

## Dependency Rules (viktigt)

Tillåtna beroenden:

- `Api` → `Application`
- `Application` → `Domain`
- `Infrastructure` → `Application` + `Domain`
- `Tests` → `Application` + `Domain`
- `Api.Tests` → `Api`

Otillåtna beroenden:

- `Domain` → (allt)
- `Application` → `Infrastructure`
- `Api` → `Infrastructure` (helst inte direkt; gå via DI i `Api`)

---