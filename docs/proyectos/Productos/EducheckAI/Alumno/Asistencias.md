# Documentación Técnica: Módulo "Asistencias" (Portal Estudiante)

**Sistema:** EduCheck AI  
**Módulo:** Portal Estudiante &rarr; Asistencias  
**Ruta en la aplicación:** `/student/attendance` y `/student/attendance/detail/:asistenciaId`  
**Rol con acceso:** Estudiante (`estudiante`)  
**Stack principal:** React 19 + Tailwind CSS 4 + Redux Toolkit (RTK Query), Node.js + Express, PostgreSQL (`pg`)  

## 1. ¿Qué es este módulo y para qué sirve?

El módulo **"Mis Asistencias"** permite al estudiante consultar su historial de asistencias registradas (tanto por código QR como por pase de lista manual), visualizar su porcentaje global de asistencia, revisar contadores por estado (*Presentes*, *Ausentes*, *Retardos*, *Justificados*), consultar un desglose agregado por materia y filtrar registros por materia y período de fechas (*Última semana*, *Este mes*, *Este semestre* o *Personalizado*). Además, ofrece una vista de detalle por registro con opción de imprimir comprobante.

![Asistencia](../../../../assets/img/alumno/Asistencia.png){: width="860px"}

### Elementos principales de la pantalla:
1. **Indicador de Asistencia General y Botón Actualizar:**
   - Calcula `attendancePercentage` en el cliente a partir de los registros filtrados del período (`(presente + justificado) / total * 100`) con código de color (`>= 85` verde, `>= 70` amarillo, `< 70` rojo).
   - Refresca automáticamente al montar, al volver el foco a la ventana (`focus`), al reactivar la pestaña (`visibilitychange`) o manualmente con `handleManualRefresh`.
2. **Tarjetas de Estadísticas Rápidas:**
   - Contadores de `presente`, `ausente`, `retardo` y `justificado` sobre el conjunto filtrado en `attendanceData`.
3. **Desglose por Materia:**
   - Consume `summary.por_materia` desde `GET /api/student/attendance/summary` mostrando totales históricos y porcentaje por materia.
4. **Filtros Colapsables:**
   - Filtro por materia (poblado con `GET /api/student/subjects`) y período (`week`, `month`, `semester`, `custom` con dos `<input type="date">`).
5. **Historial y Vista de Detalle:**
   - Cada fila enlaza mediante el botón del icono `EyeIcon` a `/student/attendance/detail/${attendance.asistencia_id}`, donde `StudentAttendanceDetail.jsx` muestra los datos de clase, profesor, hora de registro, `qr_id` (si coincide en fecha) y botón `window.print()`.

## 2. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno abre /student/attendance"] --> B["2. RTK Query lanza 3 consultas en paralelo"]
    B --> C["3. /subjects, /attendance/summary y /attendance/range"]
    C --> D["4. Express valida JWT (protect)"]
    D --> E["5. studentAttendanceController resuelve student_id"]
    E --> F["6. Consulta attendances + enrollments + subjects + teachers"]
    F --> G["7. Cliente renderiza métricas, desglose y lista"]
    G --> H["8. Clic en detalle -> /attendance/detail/:asistenciaId"]
```

### Paso a paso:
1. **Consultas simultáneas al montar:** `StudentAttendance.jsx` ejecuta los hooks de `studentAttendanceApi`:
   - `useGetStudentSubjectsQuery()` &rarr; `GET /api/student/subjects`
   - `useGetStudentAttendanceSummaryQuery()` &rarr; `GET /api/student/attendance/summary`
   - `useGetStudentAttendanceByDateRangeQuery({ fechaInicio, fechaFin, materiaId })` &rarr; `GET /api/student/attendance/range`
2. **Cálculo de fechas locales:** `attendanceDateUtils.js` (`formatLocalDateKey` y `parseLocalDateOnly`) evita desfases de zona horaria interpretando fechas `YYYY-MM-DD` a mediodía local (`12:00`).
3. **Resolución en backend:** Cada handler en `studentAttendanceController.js` consulta `students WHERE user_id = ?`. Si no existe estudiante para ese usuario, responde `404`.
4. **Invalidación cruzada:** Cuando el alumno registra asistencia en el módulo **Asistencias QR**, dicho módulo invalida el tag `'StudentAttendance'` en RTK Query para que esta pantalla se actualice automáticamente.
5. **Detalle individual:** `StudentAttendanceDetail.jsx` usa `useGetAttendanceDetailQuery(asistenciaId)` (`GET /api/student/attendance/detail/:asistenciaId`), que valida `a.attendance_id = ? AND est.student_id = ?` y hace `LEFT JOIN qr_codes` por `enrollment_id` y fecha (`DATE(qr.generated_at) = DATE(a.date)`).

## 3. Estructura del Backend (Lado del Servidor)

### 3.1 Endpoints del módulo

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/student/attendance/summary` | `protect` | Devuelve estadísticas globales (`total_registros`, `presentes`, `ausentes`, `retardos`, `justificados`, `porcentaje_asistencia`), desglose `por_materia` y últimas 5 asistencias `recientes`. |
| `GET` | `/api/student/attendance/range` | `protect` | Lista asistencias filtradas por `fechaInicio`, `fechaFin` (requeridos, `400` si faltan) y `materiaId` opcional. |
| `GET` | `/api/student/attendance/subject/:materiaId` | `protect` | Lista asistencias de una materia para una `fecha` específica (o fecha actual). *(No consumido por la UI actual, aunque expuesto en RTK Query.)* |
| `GET` | `/api/student/attendance/detail/:asistenciaId` | `protect` | Devuelve el detalle de una asistencia específica del alumno, incluyendo datos del profesor y `qr_id` asociado ese día. |
| `GET` | `/api/student/subjects` | `protect` | Lista materias distintas con inscripción `activa` del alumno para el selector de filtro. |

### 3.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Controlador:** `backend/controllers/student/studentAttendanceController.js` (consultas directas mediante `pool.query`).
- **Tablas de PostgreSQL involucradas:**
  - `attendances` (`attendance_id`, `enrollment_id`, `date`, `recorded_at`, `status`, `recorded_via`)
  - `enrollments` (`enrollment_id`, `student_id`, `subject_id`, `status`)
  - `students` (`student_id`, `user_id`, `grade`, `section`, `student_number`)
  - `subjects` (`subject_id`, `teacher_id`, `name`, `subject_code`)
  - `teachers` (`teacher_id`, `user_id`)
  - `users` (`user_id`, `first_name`, `last_name`, `email`)
  - `qr_codes` (`qr_id`, `enrollment_id`, `generated_at`)
- **Mapeo de columnas (`db.js`):** Columnas como `attendance_id`, `date`, `recorded_at`, `status`, `grade`, `section`, `student_number` y `subject_code` se restauran a `asistencia_id`, `fecha`, `hora_registro`, `estado`, `grado`, `grupo`, `matricula` y `codigo_materia`.
- **Seguridad y permisos:**
  - **Detalle relevante del código:** `backend/routes/students/attendance.routes.js` aplica `router.use(protect)`, **sin** el middleware `student`. No obstante, el acceso está acotado al `student_id` correspondiente al `req.user.user_id` autenticado (si el usuario no tiene fila en `students`, devuelve `404 Estudiante no encontrado`) y en `getAttendanceDetail` exige `a.attendance_id = ? AND est.student_id = ?`.
- **Nota sobre inconsistencia menor en UI:** En `StudentAttendanceDetail.jsx` líneas 383–396 se contempla `attendanceDetail.observaciones`, campo que no se selecciona ni existe en la tabla `attendances` del esquema PostgreSQL, por lo que nunca se muestra. Asimismo, `porcentaje_asistencia` en el resumen SQL cuenta `'presente'` y `'justificado'` (excluyendo `'retardo'`), mientras que el dashboard cuenta `'presente'` y `'retardo'`.

---

## 4. Estructura del Frontend (Lado del Cliente)

### 4.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js` (`studentAttendanceRoutes`).
- **Rutas declaradas:**
  - `/student/attendance` &rarr; `StudentAttendance.jsx`
  - `/student/attendance/detail/:asistenciaId` &rarr; `StudentAttendanceDetail.jsx`
- **Protección (`ProtectedRoute.jsx`):** Exige usuario autenticado con `user.rol === 'estudiante'`; `/student/attendance` está en `allowedRoutes` y `/student/attendance/detail/:asistenciaId` está autorizado mediante la expresión regular `/^\/student\/(subjects|attendance)\/\d+$|^\/student\/attendance\/detail\/\d+$/`.
- **Menú de navegación:** Enlazado en `menuItems.js` (`studentMenuItems`) como *"Asistencias"* con `UserIcon`.

### 4.2 Servicio de API y Estado en Redux
- **RTK Query (`studentAttendanceService.js`):** Registrado en `core/store/index.js` con `reducerPath: 'studentAttendanceApi'` y su middleware.
  - Base URL: `${API_BASE_URL}/student`, con `Authorization: Bearer <token>`.
  - `tagTypes`: `['StudentAttendance']`.
  - Hooks exportados:
    - `useGetStudentAttendanceBySubjectQuery`
    - `useGetStudentAttendanceSummaryQuery`
    - `useGetStudentAttendanceByDateRangeQuery`
    - `useGetStudentSubjectsQuery`
    - `useGetAttendanceDetailQuery`
    - `useMarkQRAttendanceMutation` (`POST /qr/mark-attendance`, invalida `'StudentAttendance'`)

### 4.3 Componentes de Vista
- `StudentAttendance.jsx`: Panel principal con KPIs, desglose por materia, filtros por materia/rango y listado de asistencias.
- `StudentAttendanceDetail.jsx`: Tarjeta detallada de un registro de asistencia con botón de impresión (`window.print()`).
- `attendanceDateUtils.js`: Utilidades `parseLocalDateOnly` y `formatLocalDateKey` para evitar errores de zona horaria en rangos `YYYY-MM-DD`.

---

## 5. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas** | `backend/routes/students/attendance.routes.js` | Monta las 5 rutas `GET` de asistencia estudiantil bajo `/api/student` con `protect`. |
| **Backend: Controlador** | `backend/controllers/student/studentAttendanceController.js` | Consultas de resumen, rango de fechas, materia, detalle y materias activas. |
| **Frontend: Páginas** | `frontend/src/domains/students/pages/ViewStudent/StudentAttendance.jsx` y `StudentAttendanceDetail.jsx` | Vistas de historial/filtros y detalle imprimible de asistencia. |
| **Frontend: RTK Query** | `frontend/src/domains/students/services/studentAttendanceService.js` | API slice `studentAttendanceApi` y sus hooks. |
| **Frontend: Utilidades** | `frontend/src/domains/students/utils/attendanceDateUtils.js` | Manejo seguro de fechas locales sin desfase UTC. |
| **Frontend: Store** | `frontend/src/core/store/index.js` | Registro del reducer y middleware de `studentAttendanceApi`. |
| **Frontend: Enrutamiento** | `frontend/src/core/router/index.js`, `ProtectedRoute.jsx`, `menuItems.js` | Rutas protegidas `/student/attendance` y detalle. |