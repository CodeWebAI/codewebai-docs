# ¿Qué es este módulo y para qué sirve?

El módulo **"Dashboard"** es la pantalla de aterrizaje principal del estudiante al iniciar sesión en EduCheck AI. Concentra en una sola vista el estado académico inmediato del alumno: saludo personalizado con fecha actual, tarjetas resumen de materias activas, tareas pendientes, tareas completadas y promedio general, además de cuatro paneles operativos: **Horario de Hoy** (clase en curso y próxima clase calculadas en tiempo real), **Entregas y Actividades** (tareas pendientes/vencidas y entregas recientes), **Progreso Académico** (avance porcentual de tareas, materias aprobadas y porcentaje de asistencias) y un **Calendario** mensual interactivo con marcas de vencimiento de tareas.

![Dashboard](../../../../assets/img/alumno/Dashboard.png){: width="860px"}

### Elementos principales de la pantalla:
1. **Banner de Bienvenida:**
   - Muestra la inicial del alumno (`user?.nombre?.[0] || 'E'`), saludo dinámico según la hora local (`Buenos días`, `Buenas tardes`, `Buenas noches`), nombre completo, fecha en formato `es-MX` y la insignia `Estudiante Activo`.
2. **Tarjetas de Estadísticas (`StatCard.jsx`):**
   - **Materias Activas** (`stats.enrolledSubjects`), enlace a `/student/subjects`.
   - **Tareas Pendientes** (`stats.pendingTasks`), enlace a `/student/tasks`.
   - **Tareas Completadas** (`stats.completedTasks`), enlace a `/student/surrender`.
   - **Promedio General** (`stats.averageGrade` o `'—'` si es `null`), enlace a `/student/surrender`.
3. **Horario de Hoy (`StudentTodaySchedule.jsx`):**
   - Actualiza la hora cada 60 segundos (`setInterval`) y compara `now.minutes` contra los bloques del día actual (`DAYS_ORDER[d.getDay()]`), destacando la **Clase actual** y la **Próxima clase**, con acceso directo a `/student/schedule`.
4. **Entregas y Actividades (`StudentActivityFeed.jsx`):**
   - Combina tareas obtenidas por RTK Query (`useGetStudentTasksQuery`) y entregas (`studentDeliveriesService.getDeliveries()`), ordenando primero las pendientes/vencidas por fecha límite y luego las entregas recientes (máximo `MAX_ITEMS = 4`).
5. **Progreso Académico:**
   - Calcula en el cliente el porcentaje de avance (`completed / (completed + pending)`), muestra materias aprobadas (`stats.passedSubjects / stats.enrolledSubjects`), promedio, porcentaje de asistencia (`stats.attendance`) y un mensaje orientativo según el promedio y pendientes.
6. **Calendario (`StudentCalendar.jsx`):**
   - Calendario navegable por mes (semana iniciando en lunes) que marca con puntos de color las fechas límite de tareas (rojo = vencida, ámbar = pendiente, verde = entregada) y lista hasta 4 próximas entregas.

## 1. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno accede a /student/dashboard"] --> B["2. StudentDashboard despacha fetchStudentDashboardStats"]
    B --> C["3. Widgets hijos piden horario, tareas y entregas en paralelo"]
    C --> D["4. Express valida JWT (protect) y rol (student)"]
    D --> E["5. studentDashboardController consulta PostgreSQL"]
    E --> F["6. db.js traduce ? a $n y restaura claves"]
    F --> G["7. Redux y hooks locales hidratan tarjetas y widgets"]
```

### Paso a paso:
1. **Despacho inicial en `StudentDashboard.jsx`:** Al montar, ejecuta `dispatch(fetchStudentDashboardStats())`, que llama a `GET /api/student/dashboard/stats`.
2. **Carga paralela de widgets:**
   - `StudentTodaySchedule` despacha `fetchStudentSchedule()` (`GET /api/student/schedule`).
   - `StudentActivityFeed` y `StudentCalendar` consumen `useGetStudentTasksQuery()` (`GET /api/student/tareas`) y `studentDeliveriesService.getDeliveries()` (`GET /api/student/entregas`). RTK Query deduplica la petición de tareas entre ambos componentes.
3. **Resolución del estudiante en backend:** `studentDashboardController.getDashboardStats` obtiene `req.user.user_id` del token JWT y consulta `students` para resolver `student_id` (restaurado por `db.js` como `estudiante_id`).
4. **Cálculo de métricas en PostgreSQL:** Ejecuta 5 consultas (materias distintas activas, tareas pendientes vigentes, entregas realizadas, promedio general / materias aprobadas y porcentaje de asistencias).
5. **Renderizado reactivo:** `studentDashboardSlice` almacena el JSON en `state.studentDashboard.stats` y actualiza las tarjetas y barras de progreso.


## 2. Estructura del Backend (Lado del Servidor)

### 2.1 Endpoints del módulo

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/student/dashboard/stats` | `protect`, `student` | Devuelve los KPIs del alumno autenticado (`enrolledSubjects`, `pendingTasks`, `completedTasks`, `averageGrade`, `passedSubjects`, `attendance`, `upcomingExams`). |
| `GET` | `/api/student/schedule` | `protect`, `student` | Consumido por `StudentTodaySchedule` para mostrar clase actual y próxima clase de hoy. |
| `GET` | `/api/student/tareas` | `protect`, `student` | Consumido por `StudentActivityFeed` y `StudentCalendar` para listar tareas activas de materias inscritas. |
| `GET` | `/api/student/entregas` | `protect`, `student` | Consumido por `StudentActivityFeed` y `StudentCalendar` para cruzar entregas realizadas y calificaciones. |

### 2.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Archivo principal:** `backend/controllers/student/studentDashboardController.js` (no delega a un archivo en `models/`; consulta directamente `pool.query` de `backend/config/Postgres/db.js`).
- **Permisos requeridos:**
  - `protect` (`authMiddleware.js`): verifica el header `Authorization: Bearer <token>`, valida el JWT con `JWT_SECRET`, consulta `users` y exige `is_active = 1` (alias `estatus === 1`).
  - `student` (`authMiddleware.js`): exige `req.user.rol === 'estudiante'` (columna `users.role`).
  - Si no existe fila en `students` para `req.user.user_id`, responde `404 { message: 'Estudiante no encontrado' }`.
- **Tablas de PostgreSQL involucradas:**
  - `students` (`student_id`, `user_id`)
  - `enrollments` (`enrollment_id`, `student_id`, `subject_id`, `status`, `final_grade`)
  - `assignments` (`assignment_id`, `subject_id`, `due_date`, `max_points`, `is_active`)
  - `submissions` (`submission_id`, `assignment_id`, `student_id`, `grade`)
  - `attendances` (`attendance_id`, `enrollment_id`, `status`)
  - Además de las tablas consultadas por los widgets hijos (`subjects`, `schedules`, `teachers`, `users`).
- **Reglas de cálculo observadas en el SQL:**
  1. `enrolledSubjects`: `COUNT(DISTINCT subject_id)` en `enrollments` con `status = 'activa'` (evita inflar el conteo cuando hay múltiples inscripciones por bloque de horario).
  2. `pendingTasks`: tareas en `assignments` con `is_active = 1`, `due_date >= CURRENT_DATE`, de materias con inscripción `activa`, que no estén en `submissions` del estudiante.
  3. `completedTasks`: total de filas en `submissions` para `student_id`.
  4. `averageGrade` y `passedSubjects`: usa el promedio de `final_grade` por materia distinta en `enrollments` si existe; en su defecto, calcula `AVG(en.grade * 10.0 / NULLIF(t.max_points, 0))` sobre entregas calificadas (`en.grade IS NOT NULL`). Si no hay calificaciones, devuelve `null`. `passedSubjects` cuenta materias con `final_grade >= 6`.
  5. `attendance`: porcentaje entero `ROUND((attended / total) * 100)` donde `attended` cuenta `status IN ('presente', 'retardo')` en `attendances`.
  6. `upcomingExams`: constante `0` explícita en código porque la tabla de exámenes no existe en el esquema actual.

> **Nota sobre discrepancia menor en UI:** El backend devuelve `attendance` como porcentaje entero (0–100) y en `StudentDashboard.jsx` línea 325 se muestra bajo el texto `"Asistencias registradas: {attendance}"` sin símbolo `%`.

## 3. Estructura del Frontend (Lado del Cliente)

### 3.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js` (`dashboardRoutes`)
- **Ruta declarada:** `/student/dashboard` (carga diferida de `domains/dashboard/pages/StudentDashboard.jsx`).
- **Protección (`ProtectedRoute.jsx`):** Exige `isAuthenticated === true`, `user` cargado y `user.rol === 'estudiante'` con `/student/dashboard` incluido en `allowedRoutes`.

### 3.2 Servicio de API y Estado en Redux
- **Servicio (`studentDashboardService.js`):** `getStudentDashboardStats()` realiza `GET ${API_BASE_URL}/student/dashboard/stats` con `fetchWithTimeout` (timeout 5000 ms) y cabeceras `getHeaders()` (`Authorization: Bearer <token>`).
- **Slice de Redux (`studentDashboardSlice.js`):** Registrado en `core/store/index.js` bajo la clave `studentDashboard`.
  - Estado: `stats` (`enrolledSubjects`, `pendingTasks`, `completedTasks`, `averageGrade`, `attendance`, `upcomingExams`), `isLoading`, `error`.
  - Thunk: `fetchStudentDashboardStats` (`studentDashboard/fetchStats`).
  - Reducers síncronos: `clearError`, `resetDashboard`.
- **Estado auxiliar de widgets:**
  - `state.studentSchedule` (`fetchStudentSchedule`) para `StudentTodaySchedule`.
  - `studentTaskApi` (RTK Query, `useGetStudentTasksQuery`) para `StudentActivityFeed` y `StudentCalendar`.
  - `state.auth.user` para nombre e iniciales del alumno.

### 3.3 Componentes de Vista
- `StudentLayout.jsx`: Envuelve la vista con `Layout.jsx`, `studentMenuItems` y `studentConfig` (`colorTheme: 'blue'`, `showSearch: false`, `showAIAssistant: false`).
- `StudentDashboard.jsx`: Orquesta el banner, 4 `StatCard`, la grilla de horario/actividades y la grilla de progreso/calendario.
- `StatCard.jsx`: Tarjeta reutilizable de KPI con soporte de carga, error y enlace `Link`.
- `StudentTodaySchedule.jsx`: Widget en vivo del horario del día.
- `StudentActivityFeed.jsx`: Resumen de hasta 4 tareas pendientes/vencidas o entregas recientes.
- `StudentCalendar.jsx`: Calendario mensual interactivo con marcas por estado de entrega.

---

## 4. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas** | `backend/routes/students/student.Routes.js` | Declara `GET /dashboard/stats` con `protect` y `student` bajo `/api/student`. |
| **Backend: Controlador** | `backend/controllers/student/studentDashboardController.js` | Ejecuta las consultas SQL de KPIs en PostgreSQL y arma la respuesta JSON. |
| **Backend: Seguridad** | `backend/middleware/authMiddleware.js` | Valida JWT (`protect`) y rol `estudiante` (`student`). |
| **Frontend: Página** | `frontend/src/domains/dashboard/pages/StudentDashboard.jsx` | Vista principal del dashboard estudiantil y cálculo de progreso. |
| **Frontend: Widgets** | `frontend/src/domains/dashboard/components/StudentTodaySchedule.jsx`, `StudentActivityFeed.jsx`, `StudentCalendar.jsx`, `StatCard.jsx` | Bloques de horario de hoy, feed de entregas/actividades, calendario y tarjetas KPI. |
| **Frontend: Servicio** | `frontend/src/domains/dashboard/services/studentDashboardService.js` | Petición HTTP `GET /student/dashboard/stats`. |
| **Frontend: Redux** | `frontend/src/domains/dashboard/store/studentDashboardSlice.js` | Thunk `fetchStudentDashboardStats` y slice `studentDashboard`. |
| **Frontend: Enrutamiento** | `frontend/src/core/router/index.js` y `ProtectedRoute.jsx` | Registro y autorización de `/student/dashboard`. |
