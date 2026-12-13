# Documentación Técnica: Módulo "Configuración" (Portal Estudiante)

**Sistema:** EduCheck AI  
**Módulo:** Portal Estudiante &rarr; Configuración  
**Ruta en la aplicación:** `/student/settings`  
**Rol con acceso:** Estudiante (`estudiante`)  
**Stack principal:** React 19 + Tailwind CSS 4 + Zustand (tema local) + Redux Toolkit (solo lectura de `auth.user`) + React Hook Form  

## 1. ¿Qué es este módulo y para qué sirve?

El módulo **"Configuración"** ofrece al estudiante una interfaz de ajustes del sistema organizada en tres categorías: **Apariencia e Idioma**, **Seguridad y Acceso** y **Notificaciones**.


- La única preferencia **funcional y persistente** actualmente es la gestión del **Tema visual** (*Modo Claro*, *Modo Oscuro* o *Sistema*), almacenada localmente en `localStorage` por correo de usuario mediante Zustand (`themeStore.js`, también accesible desde el pie del `Sidebar.jsx`).
- Las secciones de **Idioma**, **Privacidad y Seguridad** y **Notificaciones** están marcadas explícitamente en la UI con el badge `ComingSoonChip` y sus controles permanecen deshabilitados (`disabled`).
- La sección **Cambiar Contraseña** (`PasswordSection.jsx`) valida el formulario en el cliente, pero su `onSubmit` actualmente ejecuta un `setTimeout` simulado sin invocar a `authService.changePassword` (`POST /api/users/change-password`), y el botón superior **"Guardar Cambios"** (`saveSettings`) muestra un banner de confirmación local sin realizar petición HTTP al servidor.

![Config](../../../../assets/img/alumno/Configuracion1.png){: width="860px"}
![Config2](../../../../assets/img/alumno/Configuracion2.png){: width="860px"}
![Config3](../../../../assets/img/alumno/Configuracion3.png){: width="860px"}
![Config4](../../../../assets/img/alumno/Configuración4.png){: width="860px"}

### Elementos principales de la pantalla:
1. **Columna Izquierda (Navegación Sticky y Ficha de Usuario):**
   - Muestra iniciales, nombre completo y correo tomados de `state.auth.user`, la insignia dinámica (`Panel estudiante`) y los tres botones de pestaña: `general`, `security` y `notifications`.
2. **Pestaña `general` (*Apariencia e Idioma*):**
   - `ThemeSection.jsx`: Selector funcional entre `'light'`, `'dark'` y `'system'` conectado a `useThemeStore`.
   - `LanguageSection.jsx`: Muestra Español seleccionado y English/Français deshabilitados con `ComingSoonChip`.
3. **Pestaña `security` (*Seguridad y Acceso*):**
   - `PasswordSection.jsx`: Formulario con `react-hook-form` (contraseña actual, nueva contraseña con medidor de fuerza y confirmación).
   - `PrivacySection.jsx`: Tarjetas informativas y toggles deshabilitados (2FA, privacidad de datos, alertas) con `ComingSoonChip`.
4. **Pestaña `notifications` (*Notificaciones*):**
   - `NotificationsSection.jsx`: Cuatro `NotificationToggle` deshabilitados (`email`, `push`, `activity`, `news`) con `ComingSoonChip`.

## 2. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno abre /student/settings"] --> B["2. SharedSettings lee user de state.auth"]
    B --> C["3. Inicializa themeStore con user.email"]
    C --> D["4. Cambio de tema -> setThemeMode(mode)"]
    D --> E["5. Actualiza localStorage y clase dark en html/body"]
    B --> F["6. Guardar Cambios / PasswordSection -> estado y feedback local en UI"]
```

### Paso a paso:
1. **Inicialización del tema:** En `useEffect`, `SharedSettings.jsx` obtiene `user?.email || localStorage.getItem('userEmail')` y llama `setUserEmail(userEmail)`. `themeStore.js` busca `themeMode_v2_${email}` (o claves heredadas como `darkMode_student_${email}`) y aplica `dark` / `data-theme` en `document.documentElement` y `document.body`.
2. **Cambio de apariencia:** Al seleccionar Claro, Oscuro o Sistema en `ThemeSection`, `setThemeMode` actualiza el store de Zustand, persiste en `localStorage` y, si es `'system'`, escucha cambios de `window.matchMedia('(prefers-color-scheme: dark)')`.
3. **Cambio de contraseña y guardado en UI:**
   - En `PasswordSection.jsx`, `onSubmit` valida longitud mínima (8 caracteres) y coincidencia de confirmación, ejecuta `console.log` y un `setTimeout(..., 1200)` antes de invocar `onSuccess()` (muestra el banner de éxito). No realiza llamadas HTTP en la implementación actual.
   - En `SharedSettings.jsx`, `saveSettings()` activa `saveSuccess` por 3 segundos sin llamar al backend. *(Aunque existen `POST /api/users/change-password` y `PUT /api/users/preferences` en `userController.js` y `authService.js`, no están conectados a esta vista.)*

## 3. Estructura del Backend (Lado del Servidor)

### 3.1 Endpoints del módulo

`SharedSettings.jsx` **no realiza llamadas HTTP al backend** en su implementación actual. Sin embargo, en el backend existen endpoints relacionados en `backend/routes/admin/index.routes.js` que permanecen disponibles (no conectados desde esta página):

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/users/change-password` | `protect` | *(No invocado por `PasswordSection.jsx`)* Valida contraseña actual con `bcrypt`, actualiza `users.password`, limpia token de recuperación y registra `user.password_changed`. |
| `PUT` | `/api/users/preferences` | `protect` | *(Stub no invocado por `SharedSettings.jsx`)* Devuelve `{ message, preferences }` sin persistir en ninguna tabla de PostgreSQL. |

### 3.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Persistencia real del módulo:** 100% en el navegador (`localStorage`) mediante Zustand (`themeStore.js`), sin consultas ni tablas de PostgreSQL modificadas desde la UI de `/student/settings`.
- **Tablas de PostgreSQL vinculadas al cambio de contraseña en backend (no conectado en UI):** `users` (`password`, `password_reset_token_hash`, `password_reset_expires_at`, `updated_at`) y `activity_events` (`user.password_changed`).
- **Permisos requeridos:** Acceso en frontend restringido por `ProtectedRoute.jsx` a usuarios autenticados con `user.rol === 'estudiante'`.

## 4. Estructura del Frontend (Lado del Cliente)

### 4.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js` (`settingsRoutes`).
- **Ruta declarada:** `/student/settings` (carga diferida de `domains/settings/pages/SharedSettings.jsx`).
- **Protección (`ProtectedRoute.jsx`):** Exige autenticación, `user.rol === 'estudiante'` y `/student/settings` en `allowedRoutes`.
- **Acceso en UI:** Desde el pie de `Sidebar.jsx` y el menú desplegable de `Navbar.jsx` (`studentConfig.settingsPath = '/student/settings'`).

### 4.2 Servicio de API y Estado en Redux / Zustand
- **Redux:** Lee únicamente `state.auth.user` para mostrar nombre, correo, iniciales y rol.
- **Zustand (`themeStore.js` y re-export `studentThemeStore.js`):**
  - Estado: `email`, `themeMode` (`'light' | 'dark' | 'system'`), `darkMode` (booleano resuelto).
  - Acciones: `setUserEmail`, `setThemeMode`, `cycleThemeMode`, `toggleDarkMode`, `setDarkMode`.
- **Servicios no conectados desde esta vista:** `authService.changePassword` y `authService.updatePreferences` existen en `domains/auth/services/authService.js`, pero no se importan en `SharedSettings.jsx` ni en `PasswordSection.jsx`.

### 4.3 Componentes de Vista
- `SharedSettings.jsx`: Orquestador de dos columnas con tabs (`general`, `security`, `notifications`).
- `ThemeSection.jsx`, `LanguageSection.jsx`, `PasswordSection.jsx`, `PrivacySection.jsx`, `NotificationsSection.jsx`: Secciones internas del panel.
- `ConfigSection.jsx`, `ComingSoonChip.jsx`, `NotificationToggle.jsx`: Componentes comunes de presentación.

## 6. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas (Disponibles)** | `backend/routes/admin/index.routes.js` | Expone `POST /users/change-password` y `PUT /users/preferences` (sin uso desde `SharedSettings.jsx`). |
| **Backend: Controlador** | `backend/controllers/userController.js` | Implementa `changePassword` (real) y `updatePreferences` (stub). |
| **Frontend: Página** | `frontend/src/domains/settings/pages/SharedSettings.jsx` | Vista de configuración compartida entre roles. |
| **Frontend: Secciones** | `frontend/src/domains/settings/components/sections/*` | Componentes `ThemeSection`, `LanguageSection`, `PasswordSection`, `PrivacySection` y `NotificationsSection`. |
| **Frontend: Estado Tema** | `frontend/src/domains/settings/store/themeStore.js` y `studentThemeStore.js` | Store Zustand que persiste el modo de tema en `localStorage`. |
| **Frontend: Enrutamiento** | `frontend/src/core/router/index.js`, `ProtectedRoute.jsx`, `layoutConfigs.js` | Ruta `/student/settings` y enlaces desde `Sidebar` y `Navbar`. |