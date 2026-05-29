# Projektbeslut – Sammanfattning

Detta dokument sammanfattar våra gemensamma beslut kring verktyg, teknikval och arbetssätt för DashyBoard-projektet.

---

## Verktyg

- **Backend:** Visual Studio 2026  
- **Frontend:** Visual Studio Code (eller valfri IDE)  
- **Design:** Figma  
- **Miljö:** Docker (köra frontend + backend lokalt på samma sätt som i CI)  
- **Diagram & modeller:** Diagrams.io, mermaid  
- **Scrum/Kanban:** Github projects  

---

## Backend – Teknikval

- **Entity Framework**  
  ORM för persistence och migrations (placeras i Infrastructure-lagret).
- **Supabase (PostgreSQL)**  
  Relationsdatabas för användardata, påminnelser och sociala funktioner.
- **MongoDB**  
  Dokumentdatabas för dashboard-konfigurationer och widgetdata.
- **MediatR**  
  För CQRS/handlers och tydlig separering av use cases.
- **SignalR**  
  Realtidsfunktionalitet (t.ex. puffar/hälsningar, live-uppdateringar).
- **CQRS**  
  Commands/Queries i Application-lagret.
- **Auth0**  
  Autentisering/authorization (konfigureras i API-lagret).
- **GitHub Actions**  
  CI/CD för byggnation, tester och deployment.

---

## Frontend – Teknikval
- **React + TypeScript**  
  Frontendutveckling med typkontroll för ökad kodkvalitet
- **Vite**  
  Modern dev-server/build för React.
- **RTK Query**  
  Effektiv datahämtning, cachehantering och API-integration.
- **SignalR**  
  Realtidsfunktionalitet (t.ex. puffar/hälsningar, live-uppdateringar).
- **Tailwind CSS**  
  UI-komponentbibliotek för snabb och konsekvent design.
- **ESLint + Prettier**  
  Enhetlig kodstil och automatiska formatteringsregler.
- **Auth0**  
  Säker inloggning och autentisering.

---

## Arbetssätt

- **Test-first som standard**  
  Vi skriver tester innan implementation (Domain/Application i första hand).
- **Arbete utgår från user stories (korta)**  
  Varje user story/kort ska innehålla:
  - **Kravställning** (vad ska lösas och varför)
  - **Lösningsförslag** (hur vi tänker bygga det)
  - **Tidsestimat** (grovt, för planering)
- **Veckovis diskussion/refinement vid behov**  
  Vi tar upp oklarheter och bryter ner stories.
- **Sprint review efter varje demo**  
  Kort avstämning + vad som blir nästa steg.