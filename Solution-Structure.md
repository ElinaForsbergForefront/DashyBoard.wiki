# Solution Structure

Målet är att följa samma struktur som i `Clean Architecture-ish` för tydlig separering mellan API, Application, Domain, Infrastructure och tester.

---

## Projects

### `<Project>.Api`
**Ansvar:** HTTP-endpoints, controllers, request/response, auth, swagger.  
**Referenser:** `Application`

**Innehåll (exempel):**
- `Controllers/`
- `Program.cs`
- `appsettings*.json`

---

### `<Project>.Application`
**Ansvar:** Use cases, business-flöden, services, handlers, validation.  
**Referenser:** `Domain` (men inte `Infrastructure`)

**Innehåll (exempel):**
- `Features/` (t.ex. `Metar/Decode/`, `Metar/Fetch/`)
- `Interfaces/` (t.ex. `IMetarProvider`, `IClock`)
- `DTOs/`
- `Validation/`

---

### `<Project>.Domain`
**Ansvar:** Kärnlogik och modeller (stabilt, utan beroenden).  
**Referenser:** inga andra projekt

**Innehåll (exempel):**
- `Entities/` (t.ex. `MetarReport`)
- `ValueObjects/` (t.ex. `IcaoCode`, `Wind`, `Visibility`)
- `Enums/`
- `Exceptions/` eller `Errors/`

---

### `<Project>.Infrastructure`
**Ansvar:** Implementationer av externa beroenden (HTTP-klienter, API:er, persistence).  
**Referenser:** `Application`, `Domain`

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