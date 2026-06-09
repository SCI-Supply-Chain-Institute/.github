<h1 align="center">SCI · Supply Chain Institute</h1>
<p align="center"><b>Homologación tecnológica y entrega de software estándar.</b></p>

<p align="center">
  <img alt="Homologado SCI" src="https://img.shields.io/badge/Homologado-SCI-4F46E5">
  <img alt="Stack" src="https://img.shields.io/badge/.NET%2010%20%2B%20Angular%2020-PWA-4F46E5">
  <img alt="Spec-Driven" src="https://img.shields.io/badge/M%C3%A9todo-Spec--Driven-4F46E5">
  <img alt="Uso interno" src="https://img.shields.io/badge/Licencia-Uso%20interno%20SCI-5b6472">
</p>

---

## Cómo construimos en SCI

Todas nuestras aplicaciones siguen un mismo estándar para que cualquiera entienda
cualquier proyecto y podamos apoyarnos rápido entre todos:

| Capa | Estándar |
|------|----------|
| Frontend | **Angular** (PWA) · tema claro/oscuro · multilenguaje (es/en) · PrimeNG |
| Backend | **ASP.NET Core (.NET)** con **Clean Architecture + CQRS** |
| Conexión | Aisladas por **contrato OpenAPI** (cliente generado, sin llamadas a mano) |
| Datos | **PostgreSQL** (el backend es el único dueño de los datos) |
| Identidad | JWT + **SSO** (Google/Microsoft) parametrizable |
| Empaque y deploy | **Docker** → **GHCR** → **Coolify** (infra propia) |
| Pruebas | Jest + Playwright (front) · xUnit (back) |

## Cómo trabajamos

- **Spec-Driven**: cada requerimiento, bug o ajuste se documenta en
  `docs/SPECS/<feature>/` (`spec.md` → `plan.md` → `tasks.md`), con tareas
  **etiquetadas por área** (`backend`, `frontend`, `mobile`, `db`, `infra`, `api`,
  `qa`) y marcadas si pueden ir **en paralelo**.
- **Ramas y ambientes**: `develop` (QA) → `demo` → `main` (producción, por tag).
- **CI/CD**: GitHub Actions construye y publica imágenes; el despliegue es
  transparente. Revisiones y aprobaciones a cargo de **@erickgonzalezs**.

## Nuestras herramientas (plugin **sci-stack**)

Trabajamos asistidos por Claude con el plugin **sci-stack**. Se instala desde
nuestro marketplace y, una vez instalado, basta escribir **`menú`** para ver todo
lo que puede hacer (crear proyectos, evaluar, migrar, documentar, desplegar…).

- **Marketplace:** `SCI-Supply-Chain-Institute/cowork-marketplace`
- **Plantilla base de proyectos:** `SCI-Supply-Chain-Institute/sci-app-template`

## Convención de repositorios

`sci-<app>` (monorepo): `backend/` (.NET) · `frontend/` (Angular) · `.github/`
(CI/CD) · `docs/` (specs, técnico, diagrama). Todo proyecto nace con `CLAUDE.md`
para contexto completo de Claude.

## ¿Necesitas apoyo?

Abre un issue de **apoyo** en el repo correspondiente (se asigna a @erickgonzalezs)
o, desde Claude, escribe *"necesito apoyo del líder"*.

---

<p align="center"><sub>Software y plantillas de uso exclusivo e interno de SCI Supply Chain Institute.</sub></p>
