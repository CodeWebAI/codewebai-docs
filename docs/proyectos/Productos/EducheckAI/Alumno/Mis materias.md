# Documentación Técnica: Módulo "Mis Materias" (Portal Estudiante)

**Sistema:** EduCheck AI  
**Módulo:** Portal Estudiante &rarr; Mis Materias  
**Ruta en la aplicación:** `/student/subjects`, `/student/subjects/:id` (y ruta secundaria `/student/my-subjects` bloqueada por `ProtectedRoute`)  
**Rol con acceso:** Estudiante (`estudiante`)  
**Stack principal:** React 19 + Tailwind CSS 4 + Redux Toolkit, Node.js + Express, PostgreSQL (`pg`)  


## 1. ¿Qué es este módulo y para qué sirve?

El módulo **"Mis Materias"** permite al estudiante consultar todas las materias en las que tiene una inscripción registrada dentro de la institución, así como inspeccionar el detalle completo de cada inscripción (descripción de la materia, código, créditos, escuela, docente asignado, estatus de la inscripción, fecha de inscripción y calificación final).

En el código conviven **dos implementaciones** en paralelo:
1. **Flujo activo en navegación (`/student/subjects` y `/student/subjects/:id`):** Enlazado desde el menú lateral (*"Mis Materias"*), el dashboard y las notificaciones; utiliza el dominio `subjects/StudentPages` y el slice `studentSubjects`.
2. **Flujo secundario/heredado (`/student/my-subjects`):** Declarado en `router/index.js` hacia `MySubjectsPage.jsx` y `GET /api/student/enrollments/my-subjects`, pero **no incluido** en `allowedRoutes` de `ProtectedRoute.jsx`, por lo que al navegar directamente redirige a `/student/dashboard`.

![Materia1](../../../../assets/img/alumno/Materia1.png){: width="860px"}

![Materia2](../../../../assets/img/alumno/Materia2.png){: width="860px"}


### Elementos principales de la pantalla:
1. **Cabecera y Selector de Vista (`ViewModeToggle.jsx`):**
   - Permite alternar entre modo **Lista** (predeterminado, filas compactas ordenadas alfabéticamente) y modo **Tarjeta** (grilla de hasta 4 columnas con `CARDS_PER_PAGE = 16` y paginación en cliente mediante `Paginator.jsx`).
2. **Tarjetas y Filas de Inscripción:**
   - Muestran avatar con inicial de la materia, `StatusIndicator` (`active` si `materia_estado === 1`), nombre del docente asignado, escuela, créditos y estatus de inscripción (`activa`, `finalizada`, `inactiva`, `suspendida`).
3. **Vista de Detalle (`StudentSubjectDetail.jsx`):**
   - Muestra breadcrumb dinámico con el nombre de la materia, botón de regreso a `/student/subjects`, datos generales de la materia (`codigo_materia`, `nombre_escuela`, `profesor_nombre`) y datos de la inscripción (`estatus`, `fecha_inscripcion`, `calificacion_final`).

---

## 2. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno abre /student/subjects"] --> B["2. StudentSubjectList despacha fetchStudentEnrollments"]
    B --> C["3. GET /api/student/materias con Bearer JWT"]
    C --> D["4. Express valida protect + student"]
    D --> E["5. studentSubjectController une enrollments + subjects + schools + teachers"]
    E --> F["6. db.js restaura claves legacy en español"]
    F --> G["7. Cliente ordena A-Z y muestra Lista o Tarjetas"]
    G --> H["8. Clic en materia -> /student/subjects/:id -> GET /api/student/materias/:id"]
```

### Paso a paso:
1. **Carga de lista:** Al montar `StudentSubjectList.jsx`, se despacha `fetchStudentEnrollments()` y al desmontar se limpia `error` con `clearError()`.
2. **Consulta en servidor:** `studentSubjectController.getSubjects` filtra `enrollments` por `es.user_id = req.user.user_id` haciendo `LEFT JOIN` con `students`, `users`, `subjects`, `schools` y `teachers`.
3. **Ordenamiento y paginación en cliente:** El backend devuelve todas las inscripciones sin paginar ni ordenar; el frontend ordena con `localeCompare(..., 'es', { sensitivity: 'base' })` y pagina en memoria de a 16 elementos cuando `viewMode === 'tarjeta'`.
4. **Carga de detalle:** Al pulsar una fila o *"Ver detalles"*, navega a `/student/subjects/${enrollment.inscripcion_id}`. `StudentSubjectDetail.jsx` despacha `fetchStudentEnrollmentById(id)` que llama a `GET /api/student/materias/:id` validando que `i.enrollment_id = ? AND es.user_id = ?`.

---

## 3. Estructura del Backend (Lado del Servidor)

### 3.1 Endpoints del módulo

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/student/materias` | `protect`, `student` | Lista todas las inscripciones del alumno autenticado con datos de materia, escuela y profesor. |
| `GET` | `/api/student/materias/:id` | `protect`, `student` | Devuelve el detalle de una inscripción específica verificando que pertenezca al usuario autenticado (`es.user_id`). |
| `GET` | `/api/student/enrollments/my-subjects` | `protect`, `student` | Endpoint de `enrollmentRoutes` que invoca `EnrollmentModel.getStudentSubjects(estudianteId)` (materias activas agrupadas con `dias_clase`). |

### 3.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Controladores y Modelos:**
  - `backend/controllers/student/studentSubjectController.js`: ejecuta SQL directo mediante `pool.query` sin modelo intermedio.
  - `backend/controllers/admin/enrollmentController.js` (`getStudentSubjects`) + `backend/models/modelsAdmin/enrollmentModel.js` (`EnrollmentModel.getStudentSubjects`): usado únicamente por el endpoint `/api/student/enrollments/my-subjects`.
- **Tablas de PostgreSQL involucradas:**
  - `enrollments` (`enrollment_id`, `student_id`, `subject_id`, `status`, `final_grade`, `enrolled_at`, `created_at`)
  - `students` (`student_id`, `user_id`)
  - `subjects` (`subject_id`, `teacher_id`, `school_id`, `name`, `description`, `credits`, `subject_code`, `is_active`)
  - `schools` (`school_id`, `school_name`)
  - `teachers` (`teacher_id`, `user_id`)
  - `users` (`user_id`, `first_name`, `last_name`, `second_last_name`)
  - `schedules` (`subject_id`, `day_of_week`) — únicamente en `EnrollmentModel.getStudentSubjects`.
- **Restauración de nombres por `db.js`:** Columnas seleccionadas sin alias como `i.enrollment_id`, `i.status`, `i.final_grade`, `i.enrolled_at`, `m.credits`, `m.subject_code` son devueltas al frontend como `inscripcion_id`, `estatus`, `calificacion_final`, `fecha_inscripcion`, `creditos` y `codigo_materia` gracias al mapa `RENAMED_COLUMNS_BY_TABLE` de `backend/config/Postgres/db.js`.
- **Seguridad y permisos:**
  - Requiere token JWT válido (`protect`) y `req.user.rol === 'estudiante'` (`student`).
  - `getSubjectById` restringe la consulta con `WHERE i.enrollment_id = ? AND es.user_id = ?`; si no hay coincidencia, responde `404 Inscripción no encontrada`.
  - **Observación sobre `/api/student/materias`:** A diferencia de `EnrollmentModel.getStudentSubjects` (que filtra `i.status = 'activa' AND m.is_active = 1`), `studentSubjectController.getSubjects` no filtra por `i.status`, por lo que devuelve inscripciones en cualquier estatus (lo cual coincide con los estilos para `activa`, `finalizada`, `inactiva` y `suspendida` en `StudentSubjectList.jsx`). Además, si un alumno tiene múltiples inscripciones de la misma materia por distintos bloques horarios, este query devuelve una fila por `enrollment_id`.

---

## 4. Estructura del Frontend (Lado del Cliente)

### 4.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js` (`studentSubjectsRoutes` y `studentMySubjectsRoutes`).
- **Rutas activas:**
  - `/student/subjects` &rarr; `StudentSubjectList.jsx`
  - `/student/subjects/:id` &rarr; `StudentSubjectDetail.jsx` (validada en `ProtectedRoute.jsx` por la regex `/^\/student\/(subjects|attendance)\/\d+$/`).
- **Ruta declarada pero bloqueada por `ProtectedRoute`:**
  - `/student/my-subjects` &rarr; `MySubjectsPage.jsx` (`MySubjectsClean.jsx`). Al no figurar en `allowedRoutes` de `ProtectedRoute.jsx` para `estudiante`, cualquier acceso redirige a `/student/dashboard`.
- **Menú de navegación:** Enlazado en `menuItems.js` (`studentMenuItems`) con la etiqueta *"Mis Materias"* y el icono `BookOpenIcon` hacia `/student/subjects`.

### 4.2 Servicio de API y Estado en Redux
- **Servicio (`StudentSubjectService.js`):**
  - `getSubjects()`: `GET /api/student/materias`
  - `getSubjectById(id)`: `GET /api/student/materias/${id}`
  - *(Nota: contiene métodos adicionales como `getSubjectsBySchool`, `getSubjectsByTeacher`, `getActiveSubjects`, `getEscuelas`, `getProfesores`, `getSchoolById`, `getTeacherById` que no son utilizados por los componentes actuales de estudiante.)*
- **Slice de Redux (`StudentSubjectSlice.js`):** Registrado en `core/store/index.js` bajo `studentSubjects`.
  - Estado: `list` (`[]`), `currentEnrollment` (`null`), `isLoading`, `error`.
  - Thunks: `fetchStudentEnrollments`, `fetchStudentEnrollmentById`.
  - Reducers: `clearError`, `clearCurrentSubject` *(nota: `clearCurrentSubject` asigna `state.currentSubject = null` aunque la clave del estado inicial es `currentEnrollment`)*.
- **Servicio secundario (`studentEnrollmentService.js`):** `getMySubjects()` llama a `GET /api/student/enrollments/my-subjects` con estado local en `MySubjectsClean.jsx` (sin Redux).

### 4.3 Componentes de Vista
- `StudentSubjectList.jsx`: Renderiza listado/tarjetas, ordenamiento alfabético, paginación y estados vacío/carga/error.
- `StudentSubjectDetail.jsx`: Muestra la ficha completa de la inscripción seleccionada.
- `MySubjectsPage.jsx` y `MySubjectsClean.jsx`: Implementación alternativa sin enlace en el menú ni acceso permitido en `ProtectedRoute.jsx`.

---

## 5. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas** | `backend/routes/students/student.Routes.js` | Declara `GET /materias` y `GET /materias/:id`. |
| **Backend: Rutas (Alt)** | `backend/routes/students/enrollment.routes.js` | Declara `GET /enrollments/my-subjects` bajo `/api/student`. |
| **Backend: Controlador** | `backend/controllers/student/studentSubjectController.js` | Consulta inscripciones y detalles del alumno en PostgreSQL. |
| **Backend: Modelo (Alt)** | `backend/models/modelsAdmin/enrollmentModel.js` | Implementa `getStudentSubjects` para la ruta `/enrollments/my-subjects`. |
| **Frontend: Páginas** | `frontend/src/domains/subjects/StudentPages/StudentSubjectList.jsx` y `StudentSubjectDetail.jsx` | Vistas principales de listado y detalle de materias del estudiante. |
| **Frontend: Servicio** | `frontend/src/domains/subjects/StudentServices/StudentSubjectService.js` | Peticiones `GET /student/materias` y `/student/materias/:id`. |
| **Frontend: Redux** | `frontend/src/domains/subjects/StudentStore/StudentSubjectSlice.js` | Slice `studentSubjects` y thunks de carga. |
| **Frontend: Enrutamiento** | `frontend/src/core/router/index.js`, `ProtectedRoute.jsx`, `menuItems.js` | Rutas, autorización por rol y enlace en sidebar. |
