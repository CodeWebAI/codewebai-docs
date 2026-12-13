# Documentación Técnica: Módulo "Mi Horario" (Portal Estudiante)

**Sistema:** EduCheck AI  
**Módulo:** Portal Estudiante &rarr; Mi Horario  
**Ruta en la aplicación:** `/student/schedule`  
**Rol con acceso:** Estudiante (`estudiante`)  
**Stack principal:** React 19 + Tailwind CSS 4 + Redux Toolkit, Node.js + Express, PostgreSQL (`pg`)  


## 1. ¿Qué es este módulo y para qué sirve?

El módulo **"Mi Horario"** muestra al estudiante su horario semanal completo de clases organizado en una tabla por día de la semana y franja horaria. Permite identificar fácilmente el nombre de cada materia, horario de inicio y fin, aula asignada, profesor que imparte el bloque y descarga del horario como imagen PNG generada directamente en el navegador.

Además, el estado de Redux de este módulo (`studentSchedule`) es reutilizado por el widget **Horario de Hoy** (`StudentTodaySchedule.jsx`) dentro del Dashboard del estudiante.

![Horario](../../../../assets/img/alumno/Horario.png){: width="860px"}

### Elementos principales de la pantalla:
1. **Tabla Semanal (`WeeklyTimetable.jsx`):**
   - Muestra columnas para los días de la semana (`highlightToday` resalta el día actual) y filas dinámicas generadas por `buildTimeSlots(classes)` sin redondear horas.
   - Cada tarjeta de clase (`ClassCard`) muestra materia (con color asignado determinísticamente por `getSubjectColor`), rango horario (`startLabel – endLabel`), aula (`Aula ...`) y docente (`showTeacher={true}`).
2. **Botón "Descargar imagen":**
   - Obtiene datos del perfil (`GET /api/users/me`) y de la escuela (`GET /api/schools/:id` usando el `escuela_id` del horario o del usuario) para generar y descargar un PNG en el navegador mediante `downloadTimetableImage`.
3. **Estados de Carga, Error y Vacío:**
   - Muestra spinner mientras `loading === true`, mensaje de error si falla la petición, o ícono `AcademicCapIcon` con *"No tienes clases asignadas"* si el arreglo queda vacío.

---

## 3. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno accede a /student/schedule"] --> B["2. StudentSchedulesList despacha fetchStudentSchedule"]
    B --> C["3. studentScheduleService llama GET /api/student/schedule"]
    C --> D["4. Express valida protect + student"]
    D --> E["5. studentScheduleController consulta students + enrollments + subjects + schedules"]
    E --> F["6. Ordena por día (lunes..domingo) y hora_inicio"]
    F --> G["7. WeeklyTimetable transforma con toTimetableClass y renderiza grilla"]
```

### Paso a paso:
1. **Despacho en montaje:** `studentScheduleList.jsx` ejecuta `dispatch(fetchStudentSchedule())` en `useEffect`.
2. **Petición autenticada:** `getStudentSchedule()` realiza `GET ${API_BASE_URL}/student/schedule` con token Bearer y timeout de 5 segundos.
3. **Consulta SQL en backend:** `studentScheduleController.getSchedules` parte de `students` filtrado por `e.user_id = ?`, enlaza `enrollments`, `subjects` y `schedules` haciendo coincidir `h.subject_id = m.subject_id`, `h.grade = e.grade` y `UPPER(h.section) = UPPER(e.section)`.
4. **Transformación en cliente:** `toTimetableClass` normaliza `dia_semana` (quitando acentos y minúsculas), convierte `hora_inicio`/`hora_fin` a minutos y arma los bloques semanales con `buildTimeSlots` y `buildDayBlocks`.

---

## 4. Estructura del Backend (Lado del Servidor)

### 4.1 Endpoints del módulo

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/student/schedule` | `protect`, `student` | Devuelve los bloques de horario de las materias en las que está inscrito el alumno para su grado y grupo. |
| `GET` | `/api/users/me` | `protect` | Usado opcionalmente al pulsar *"Descargar imagen"* para completar matrícula, grado y grupo en el encabezado del PNG. |
| `GET` | `/api/schools/:id` | `protect` | Usado opcionalmente al pulsar *"Descargar imagen"* para obtener datos/logo de la escuela (`escuela_id`). |

### 4.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Controlador:** `backend/controllers/student/studentScheduleController.js` (consulta directa con `pool.query`, sin modelo separado).
- **Tablas de PostgreSQL involucradas:**
  - `students` (`student_id`, `user_id`, `grade`, `section`)
  - `enrollments` (`student_id`, `subject_id`)
  - `subjects` (`subject_id`, `name`, `school_id`)
  - `schedules` (`subject_id`, `day_of_week`, `start_time`, `end_time`, `classroom`, `grade`, `section`, `teacher_id`)
  - `teachers` (`teacher_id`, `user_id`)
  - `users` (`user_id`, `first_name`, `last_name`, `second_last_name`)
- **Consulta y ordenamiento:**
  - Proyecta los alias en español: `nombre_materia`, `dia_semana`, `hora_inicio`, `hora_fin`, `aula`, `nombre_profesor`, `escuela_id`.
  - Ordena en PostgreSQL con `ARRAY_POSITION(ARRAY['lunes', 'martes', 'miercoles', 'jueves', 'viernes', 'sabado', 'domingo'], h.day_of_week), h.start_time`.
  - **Observación de código:** La consulta no filtra por `i.status = 'activa'` ni por `i.schedule_id = h.schedule_id`; enlaza todas las inscripciones del alumno con todos los bloques de `schedules` de esa materia que coincidan con su `grade` y `section` actual.
- **Permisos requeridos:**
  - Token JWT válido y usuario activo (`protect`).
  - Rol exacto `estudiante` (`student`).

---

## 5. Estructura del Frontend (Lado del Cliente)

### 5.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js` (`studentScheduleRoutes`).
- **Ruta declarada:** `/student/schedule` (carga diferida de `domains/students/pages/ViewStudent/studentScheduleList.jsx`).
- **Protección (`ProtectedRoute.jsx`):** Exige usuario autenticado con `user.rol === 'estudiante'`; `/student/schedule` está permitido en `allowedRoutes`.
- **Menú de navegación:** Enlazado en `menuItems.js` (`studentMenuItems`) como *"Mi Horario"* con `ClockIcon`.

### 5.2 Servicio de API y Estado en Redux
- **Servicio (`studentScheduleService.js`):** Expone `getStudentSchedule()` (`GET /api/student/schedule`).
- **Slice de Redux (`studentScheduleSlice.js`):** Registrado en `core/store/index.js` bajo la clave `studentSchedule`.
  - Estado inicial: `{ schedule: [], loading: false, error: null }`.
  - Thunk: `fetchStudentSchedule` (`studentSchedule/fetchStudentSchedule`).

### 5.3 Componentes de Vista
- `studentScheduleList.jsx`: Página del alumno que carga el horario, transforma clases con `toTimetableClass` y renderiza estados de carga/error/vacío o `WeeklyTimetable`.
- `WeeklyTimetable.jsx`: Componente compartido (del dominio `schedules`) que construye la matriz semanal, aplica colores por materia y exporta la imagen PNG.
- `StudentLayout.jsx`: Marco de navegación del portal estudiante.

---

## 6. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas** | `backend/routes/students/student.Routes.js` | Expone `GET /schedule` bajo `/api/student`. |
| **Backend: Controlador** | `backend/controllers/student/studentScheduleController.js` | Consulta y ordena los bloques horarios del estudiante en PostgreSQL. |
| **Frontend: Página** | `frontend/src/domains/students/pages/ViewStudent/studentScheduleList.jsx` | Vista de horario del estudiante y conexión con Redux. |
| **Frontend: Tabla compartida** | `frontend/src/domains/schedules/components/WeeklyTimetable.jsx` | Grilla semanal responsive, leyenda y exportación PNG. |
| **Frontend: Utilidades** | `frontend/src/domains/schedules/utils/weeklyTimetable.js` | Normalización de días/horas y agrupación de bloques (`toTimetableClass`, `buildTimeSlots`). |
| **Frontend: Servicio** | `frontend/src/domains/students/services/studentScheduleService.js` | Llamada `GET /student/schedule`. |
| **Frontend: Redux** | `frontend/src/domains/students/store/studentScheduleSlice.js` | Thunk `fetchStudentSchedule` y estado `studentSchedule`. |
| **Frontend: Enrutamiento** | `frontend/src/core/router/index.js`, `ProtectedRoute.jsx`, `menuItems.js` | Declaración de ruta protegida `/student/schedule` y enlace en menú. |