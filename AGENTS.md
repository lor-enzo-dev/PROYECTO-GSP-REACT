# AGENTS.md - Gestor de Tareas y Organizador de Eventos

## 0. Guía de Arranque e Inicialización del Entorno
Si el directorio del proyecto aún no está inicializado, OpenCode debe ejecutar exactamente esta secuencia de preparación:
1. **Crear proyecto base con Vite + React + TypeScript:**
   ```bash
   npm create vite@latest . -- --template react-ts
   ```
   *(Si el directorio ya contiene `AGENTS.md` o `.opencode/`, asegurar que no se sobrescriban ni se eliminen).*
2. **Instalar dependencias principales:**
   ```bash
   npm install bootstrap react-bootstrap bootstrap-icons react-router-dom zod date-fns firebase
   ```
3. **Configurar variables de entorno para Firebase:**
   - Crear un archivo `.env.example` (versionado en Git) y `.env.local` (ignorado en `.gitignore`) con las siguientes variables:
     - `VITE_FIREBASE_API_KEY`
     - `VITE_FIREBASE_AUTH_DOMAIN`
     - `VITE_FIREBASE_PROJECT_ID`
     - `VITE_FIREBASE_STORAGE_BUCKET`
     - `VITE_FIREBASE_MESSAGING_SENDER_ID`
     - `VITE_FIREBASE_APP_ID`
4. **Limpieza y configuración inicial de Bootstrap en `src/main.tsx`:**
   - Importar `'bootstrap/dist/css/bootstrap.min.css'` y `'bootstrap-icons/font/bootstrap-icons.css'` antes de `App.tsx`.
   - Eliminar los archivos CSS por defecto de Vite (`src/App.css` y `src/index.css`) y quitar sus importaciones para evitar conflictos de estilos con Bootstrap 5.
5. **Crear estructura base de carpetas dentro de `src/`:**
   `config/`, `types/`, `schemas/`, `services/`, `context/`, `pages/`, `components/layout/`, `components/tasks/`, `components/events/`.
6. **Verificación inicial del entorno:**
   Ejecutar `npx tsc --noEmit` y `npm run build` para confirmar que la instalación inicial compila sin errores.

---

## 1. Propósito del Proyecto
Aplicación web SPA (Single Page Application) para la gestión integral de tareas y organización de eventos importantes. Permite al usuario planificar su día a día, visualizar su calendario, recibir recordatorios y mantener un control total sobre todas sus citas de forma intuitiva, segura y sincronizada en la nube.

## 2. Stack Tecnológico
- **Lenguaje:** TypeScript (`strict: true` obligatorio en `tsconfig.json`).
- **Framework Frontend:** React 18/19 + Vite.
- **Enrutamiento:** React Router DOM (`react-router-dom`) con rutas protegidas para usuarios autenticados.
- **Estilos y UI:** Bootstrap 5 (`bootstrap`) + `react-bootstrap` + `bootstrap-icons`. (Prohibido usar Tailwind CSS).
- **Backend y Base de Datos (BaaS):** Firebase (**Cloud Firestore** como base de datos NoSQL en tiempo real y **Firebase Authentication** para gestión de usuarios).
- **Validación:** Zod (esquemas de validación de formularios y documentos Firestore).
- **Gestión de fechas:** `date-fns` (con localización `es` para formatear fechas en español).

## 3. Comandos Esenciales
- **Servidor de desarrollo:** `npm run dev`
- **Comprobación de tipos (CRÍTICO):** `npx tsc --noEmit`
- **Linter:** `npm run lint`
- **Compilación de producción:** `npm run build`

## 4. Arquitectura y Estructura de Carpetas (`src/`)
- **`src/main.tsx`**: Punto de entrada de la app. Importa `bootstrap/dist/css/bootstrap.min.css` y `bootstrap-icons/font/bootstrap-icons.css`.
- **`src/config/firebase.ts`**: Inicialización de `initializeApp`, `getAuth` y `getFirestore` leyendo variables `import.meta.env.VITE_FIREBASE_*`.
- **`src/types/`**: Interfaces y tipos centrales (`task.ts`, `event.ts`, `user.ts`).
- **`src/schemas/`**: Esquemas de validación con **Zod** (`task.schema.ts`, `event.schema.ts`).
- **`src/services/`**: Lógica de acceso a Firebase Auth y Cloud Firestore (`authService.ts`, `taskService.ts`, `eventService.ts`). Los componentes nunca importan funciones de `firebase/firestore` ni `firebase/auth` directamente; siempre pasan por estos servicios.
- **`src/context/`**: Estado global de la aplicación (`AuthContext.tsx` para la sesión del usuario y `AppContext.tsx` para tareas, eventos y notificaciones).
- **`src/pages/`**: Vistas principales conectadas al router (`LoginPage.tsx`, `RegisterPage.tsx`, `DashboardPage.tsx`, `TasksPage.tsx`, `CalendarPage.tsx`, `EventsPage.tsx`).
- **`src/components/`**: Componentes reutilizables divididos en:
  - `layout/`: `AppNavbar.tsx`, `Sidebar.tsx`, `MainLayout.tsx`, `ProtectedRoute.tsx`.
  - `tasks/`: `TaskList.tsx`, `TaskCard.tsx`, `TaskModal.tsx`, `TaskFilters.tsx`.
  - `events/`: `EventCalendar.tsx`, `EventList.tsx`, `EventModal.tsx`, `UpcomingReminders.tsx`.

## 5. Convenciones de Código y Reglas del Dominio
- **Reglas estrictas de Bootstrap en React:**
  - Usa siempre los componentes de `react-bootstrap` (`Container`, `Row`, `Col`, `Card`, `Button`, `Modal`, `Form`, `Badge`, `Alert`, `Spinner`) en lugar de depender del JavaScript nativo de Bootstrap (`data-bs-*`).
  - Utiliza las clases utilitarias de Bootstrap 5 (`d-flex`, `gap-2`, `mb-3`, `shadow-sm`, `text-muted`) para espaciados y alineaciones antes de crear archivos CSS propios.
- **Cero `any`:** Prohibido usar el tipo `any`. Tipa todas las props, estados y respuestas de servicios.
- **Idioma:**
  - Código (variables, funciones, componentes, archivos, colecciones, commits): **Inglés**.
  - Interfaz de usuario (títulos, botones, etiquetas, mensajes de error, fechas): **Español**.
- **Reglas de Firebase (Firestore y Auth):**
  - **Aislamiento por usuario (`userId`):** Todos los documentos en las colecciones `tasks` y `events` de Firestore deben incluir obligatoriamente el campo `userId` correspondiente al `uid` de Firebase Auth, y todas las consultas deben filtrar con `where("userId", "==", userId)`.
  - **Conversión de fechas:** Convierte siempre los `Timestamp` de Firestore a formato estándar **ISO 8601** (`string`) dentro de `src/services/` antes de pasarlos a los componentes, y formatea en pantalla con `date-fns`.
  - **Validación de citas:** Valida siempre con Zod que en los `Event`, la fecha/hora de fin (`endsAt`) sea posterior o igual a la de inicio (`startsAt`).
- **Modelos de datos (Colecciones Firestore):**
  - `tasks`: `id`, `userId`, `title`, `description`, `priority` (`'low' | 'medium' | 'high'`), `status` (`'pending' | 'in_progress' | 'completed'`), `dueDate` (opcional), `createdAt`.
  - `events`: `id`, `userId`, `title`, `description`, `location`, `startsAt`, `endsAt`, `color`, `reminderMinutes` (opcional), `createdAt`.

## 6. Reglas de Comportamiento para OpenCode
- **Planifica antes de ejecutar:** Antes de crear múltiples archivos o cambiar la estructura de carpetas, presenta un breve plan de acción y espera confirmación.
- **Verificación obligatoria:** Tras cualquier modificación de código, ejecuta `npx tsc --noEmit` y `npm run lint` para confirmar que no hay errores de tipos ni advertencias.
- **Seguridad:** Nunca escribas claves API ni credenciales reales en el código; usa variables de entorno con prefijo `VITE_` (`.env.local`) y verifica que `.env.local` esté en `.gitignore`.
- **Iteración paso a paso:** Construye por bloques funcionales (1. Inicialización y Firebase -> 2. Tipos, esquemas y servicios -> 3. Autenticación y Layout -> 4. Gestión de Tareas -> 5. Gestión de Eventos y Calendario).
