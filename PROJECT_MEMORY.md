# PROJECT_MEMORY.md — Gestor de Tareas y Organizador de Eventos

## Resumen del proyecto

Aplicación web SPA para la gestión integral de tareas y la organización de eventos importantes. Permite planificar el día a día, visualizar un calendario, recibir recordatorios y mantener las citas sincronizadas en la nube, con autenticación y datos aislados por usuario.

## Stack cerrado

- **Lenguaje:** TypeScript con `strict: true` (cero `any`).
- **Framework:** React 18/19 + Vite.
- **Enrutamiento:** `react-router-dom` con rutas protegidas.
- **UI:** Bootstrap 5 + `react-bootstrap` + `bootstrap-icons` (prohibido Tailwind CSS y `data-bs-*`).
- **Backend/BaaS:** Firebase Authentication + Cloud Firestore.
- **Validación:** Zod.
- **Fechas:** `date-fns` con locale `es`.
- **Idioma:** código en inglés; interfaz de usuario en español.

## Estado actual

- Proyecto **sin inicializar**: solo existe `AGENTS.md` y la configuración del equipo de agentes en `.opencode/agents/`.
- No hay `package.json`, dependencias instaladas ni código en `src/`.
- Equipo de subagentes configurado: `architect`, `domain-logic`, `frontend-ui`, `qa-reviewer`, `git-manager`, `memory-keeper`.

## Tareas pendientes

- [ ] **Paso 0 — Inicialización del proyecto Vite** (según `AGENTS.md`):
  - [ ] Crear proyecto base: `npm create vite@latest . -- --template react-ts` sin sobrescribir `AGENTS.md` ni `.opencode/`.
  - [ ] Instalar dependencias: `bootstrap react-bootstrap bootstrap-icons react-router-dom zod date-fns firebase`.
  - [ ] Crear `.env.example` y `.env.local` con las variables `VITE_FIREBASE_*`; verificar que `.env.local` esté en `.gitignore`.
  - [ ] Configurar Bootstrap en `src/main.tsx` y eliminar `src/App.css` y `src/index.css`.
  - [ ] Crear la estructura de carpetas de `src/`: `config/`, `types/`, `schemas/`, `services/`, `context/`, `pages/`, `components/layout/`, `components/tasks/`, `components/events/`.
  - [ ] Verificar con `npx tsc --noEmit` y `npm run build`.
- [ ] **Bloque 1 — Firebase:** configuración de `src/config/firebase.ts`.
- [ ] **Bloque 2 — Tipos, esquemas y servicios:** `src/types/`, `src/schemas/`, `src/services/`.
- [ ] **Bloque 3 — Autenticación y layout:** `AuthContext`, login, registro, rutas protegidas.
- [ ] **Bloque 4 — Gestión de tareas:** CRUD, filtros y estados.
- [ ] **Bloque 5 — Gestión de eventos y calendario:** CRUD, recordatorios y vista de calendario.

## Registro de decisiones y prompts

### 2026-12-04 — Configuración del equipo de desarrollo

- **Prompt del usuario:** leer `AGENTS.md` y, antes de inicializar la aplicación, crear `.opencode/agents/` con 6 subagentes (`architect`, `domain-logic`, `frontend-ui`, `qa-reviewer`, `git-manager`, `memory-keeper`) y `PROJECT_MEMORY.md`.
- **Decisión:** los subagentes se definen en formato Markdown de OpenCode V2 con `mode: subagent`.
- **Decisión:** las restricciones de solo lectura se implementan con reglas `permissions` de V2: `edit` denegado cubre escritura/edición y `shell` denegado cubre bash.
- **Decisión:** `memory-keeper` solo puede escribir en `PROJECT_MEMORY.md`; el resto de archivos queda denegado.
- **Decisión:** `git-manager` puede ejecutar comandos `git *`; los comandos destructivos (`--force`, `reset --hard`) requieren aprobación explícita.

## Archivos modificados

- `.opencode/agents/architect.md` — creado; arquitecto de solo lectura.
- `.opencode/agents/domain-logic.md` — creado; tipos, Zod, servicios y contextos.
- `.opencode/agents/frontend-ui.md` — creado; páginas y componentes con `react-bootstrap`.
- `.opencode/agents/qa-reviewer.md` — creado; auditoría de tipos y reglas.
- `.opencode/agents/git-manager.md` — creado; ramas, commits y sincronización.
- `.opencode/agents/memory-keeper.md` — creado; mantenimiento de esta memoria.
- `PROJECT_MEMORY.md` — creado; contexto inicial del proyecto.

## Siguiente paso

Ejecutar el **paso 0 de `AGENTS.md`**: inicializar el proyecto con Vite + React + TypeScript e instalar las dependencias del stack, preservando `AGENTS.md` y `.opencode/`.