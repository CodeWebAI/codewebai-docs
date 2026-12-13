# Documentación Técnica: Módulo "Tareas" (Portal Estudiante)

**Sistema:** EduCheck AI  
**Módulo:** Portal Estudiante &rarr; Tareas  
**Ruta en la aplicación:** `/student/tasks`  
**Rol con acceso:** Estudiante (`estudiante`)  
**Stack principal:** React 19 + Tailwind CSS 4 + Redux Toolkit (RTK Query), Node.js + Express, PostgreSQL (`pg`)  

## 1. ¿Qué es este módulo y para qué sirve?

El módulo **"Mis Tareas"** permite al estudiante consultar todas las tareas activas asignadas en las materias donde mantiene una inscripción vigente (`activa`). Ofrece búsqueda por texto, filtrado por materia y por urgencia/estado temporal (*Todas*, *Urgentes*, *A tiempo*, *Vencidas*), alternancia entre vista de lista y tarjetas, consulta de detalle en un modal y un acceso directo (**"Entregar"**) que redirige a **Mis Entregas** con la tarea preseleccionada.

![Tareas](../../../../assets/img/alumno/Tareas.png){: width="860px"}

### Elementos principales de la pantalla:
1. **Buscador y Filtro por Materia:**
   - Campo de búsqueda local por título de tarea o nombre de materia.
   - Desplegable `select` poblado con las materias inscritas (`GET /api/student/materias`); al elegir una materia distinta de `'all'`, dispara la consulta filtrada en backend (`/materias/:materia_id/tareas`).
2. **Pestañas de Urgencia Temporal:**
   - Calculadas en el cliente a partir de `fecha_entrega` respecto a la fecha actual:
     - **Vencidas** (`overdue`): `diffDays < 0`
     - **Urgentes** (`upcoming` o `today`): `0 <= diffDays <= 3`
     - **A tiempo** (`pending`): `diffDays > 3`
3. **Listado / Tarjetas y Modal de Detalle:**
   - Al hacer clic en una tarea se abre `TaskDetailModal` y se ejecuta `useGetStudentTaskByIdQuery(selectedTask.tarea_id)` para obtener descripción completa, profesor y detalles actualizados.
   - Soporta `?tarea=<id>` en la URL (usado por notificaciones) para abrir automáticamente el modal de esa tarea.
   - El botón **Entregar** navega a `/student/surrender?tarea=${detail.tarea_id}`.

---

## 2. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno abre /student/tasks"] --> B["2. RTK Query llama /tareas y /materias"]
    B --> C["3. Si elige materia -> llama /materias/:id/tareas"]
    C --> D["4. Express valida protect + student"]
    D --> E["5. studentTaskController verifica student_id e inscripción activa"]
    E --> F["6. Devuelve tareas activas (is_active = 1) ordenadas por due_date ASC"]
    F --> G["7. Clic en tarea -> /tareas/:tarea_id y modal con botón Entregar"]
```

### Paso a paso:
1. **Suscripción RTK Query:** `StudentTasks.jsx` dispara `useGetStudentTasksQuery()` (`GET /api/student/tareas`) y `useGetStudentSubjectsForTasksQuery()` (`GET /api/student/materias`), además de forzar `refetchAll()` y `refetchSubjects()` al montar.
2. **Filtrado por materia:** Si `filterSubject !== 'all'`, se activa `useGetStudentTasksBySubjectQuery(filterSubject)` (`GET /api/student/materias/:materia_id/tareas`).
3. **Validación en servidor:** `studentTaskController` resuelve `student_id` desde `students` usando `req.user.user_id`. En `getTasksBySubject`, verifica explícitamente en `enrollments` que el alumno tenga `status = 'activa'` antes de devolver las tareas (si no, responde `403`).
4. **Apertura de detalle:** Al seleccionar una tarea (o llegar con `?tarea=<id>`), `useGetStudentTaskByIdQuery` consulta `GET /api/student/tareas/:tarea_id` validando inscripción activa en `enrollments`.

## 3. Estructura del Backend (Lado del Servidor)

### 3.1 Endpoints del módulo

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/student/tareas` | `protect`, `student` | Lista todas las tareas activas (`is_active = 1`) de las materias con inscripción `activa` del alumno, ordenadas por `due_date ASC`. |
| `GET` | `/api/student/tareas/:tarea_id` | `protect`, `student` | Devuelve el detalle de una tarea verificando inscripción `activa` del estudiante en su materia (`404` si no existe o no tiene acceso). |
| `GET` | `/api/student/materias/:materia_id/tareas` | `protect`, `student` | Verifica inscripción `activa` en la materia (`403` si no está inscrito) y devuelve sus tareas activas. |
| `GET` | `/api/student/materias` | `protect`, `student` | Usado para poblar el selector de materias del filtro. |

### 3.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Controlador:** `backend/controllers/student/studentTaskController.js` (consultas SQL directas con `pool.query`, sin modelo separado).
- **Tablas de PostgreSQL involucradas:**
  - `assignments` (`assignment_id`, `subject_id`, `title`, `description`, `assigned_at`, `due_date`, `max_points`, `is_active`, `created_at`, `updated_at`)
  - `subjects` (`subject_id`, `teacher_id`, `name`, `subject_code`, `description`)
  - `enrollments` (`enrollment_id`, `student_id`, `subject_id`, `status`)
  - `students` (`student_id`, `user_id`)
  - `teachers` (`teacher_id`, `user_id`) y `users` (`user_id`, `first_name`, `last_name`, `second_last_name`)
- **Mapeo de columnas (`db.js`):** Las columnas de `assignments` se restauran automáticamente a `tarea_id`, `materia_id`, `titulo`, `descripcion`, `fecha_asignacion`, `fecha_entrega`, `puntos_maximos`, `estado`, `fecha_creacion` y `ultima_actualizacion`.
- **Nota de orden de rutas en Express:** En `backend/routes/students/student.Routes.js`, `GET /materias/:materia_id/tareas` está registrada explícitamente antes de `GET /materias/:id` para evitar colisión de parámetros.
- **Permisos requeridos:**
  - `protect` + `student` (`req.user.rol === 'estudiante'`).
  - Todas las consultas restringen el alcance al `student_id` resuelto desde el JWT y requieren `enrollments.status = 'activa'`.

## 4. Estructura del Frontend (Lado del Cliente)

### 4.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js`.
- **Ruta declarada:** `/student/tasks` en `studentTasksRoutes` (carga diferida de `StudentTasks.jsx`).
  - *Nota técnica del router:* En `router/index.js` existe también `studentComingSoonRoutes` con el mismo path `/student/tasks` apuntando a `StudentComingSoon.jsx`, pero como `...studentTasksRoutes` se combina antes (línea 826 vs 833), React Router resuelve siempre `StudentTasks.jsx`.
- **Protección (`ProtectedRoute.jsx`):** Exige usuario autenticado con `user.rol === 'estudiante'` y `/student/tasks` en `allowedRoutes`.
- **Menú de navegación:** Enlazado en `menuItems.js` (`studentMenuItems`) como *"Tareas"* con `ClipboardDocumentListIcon`.

### 4.2 Servicio de API y Estado en Redux
- **RTK Query (`studentTaskService.js`):** Registrado en `core/store/index.js` con `reducerPath: 'studentTaskApi'` y su middleware correspondiente.
  - Base URL: `${API_BASE_URL}/student` con cabecera `Authorization: Bearer <token>`.
  - `tagTypes`: `['StudentTasks', 'StudentSubjects']`.
  - Endpoints y hooks exportados:
    - `useGetStudentTasksQuery` (`GET /tareas`)
    - `useGetStudentTaskByIdQuery` (`GET /tareas/:tareaId`)
    - `useGetStudentTasksBySubjectQuery` (`GET /materias/:materiaId/tareas`)
    - `useGetStudentSubjectsForTasksQuery` (`GET /materias`)

### 4.3 Componentes de Vista
- `StudentTasks.jsx`: Contiene la vista principal, barra de búsqueda, selector de materias, tabs de estado, `TaskCard`, `TaskListRow`, `TaskSkeleton` y el modal interno `TaskDetailModal`.

## 5. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas** | `backend/routes/students/student.Routes.js` | Declara `GET /tareas`, `GET /tareas/:tarea_id` y `GET /materias/:materia_id/tareas`. |
| **Backend: Controlador** | `backend/controllers/student/studentTaskController.js` | Consultas de tareas filtradas por inscripción activa del alumno. |
| **Frontend: Página** | `frontend/src/domains/students/pages/ViewStudent/StudentTasks.jsx` | Pantalla de tareas, filtros por materia/estado y modal de detalle. |
| **Frontend: RTK Query** | `frontend/src/domains/students/services/studentTaskService.js` | API slice `studentTaskApi` y hooks de consulta/caché. |
| **Frontend: Store** | `frontend/src/core/store/index.js` | Registro del reducer y middleware de `studentTaskApi`. |
| **Frontend: Enrutamiento** | `frontend/src/core/router/index.js`, `ProtectedRoute.jsx`, `menuItems.js` | Ruta `/student/tasks`, protección por rol y enlace en sidebar. |