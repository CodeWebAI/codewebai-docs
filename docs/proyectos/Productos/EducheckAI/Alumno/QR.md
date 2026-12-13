# Documentación Técnica: Módulo "QR Códigos" (Portal Estudiante)

**Sistema:** EduCheck AI  
**Módulo:** Portal Estudiante &rarr; QR Códigos / Asistencias QR  
**Ruta en la aplicación:** `/student/qr` y `/student/qr-scanner`  
**Rol con acceso:** Estudiante (`estudiante`)  
**Stack principal:** React 19 + Tailwind CSS 4 + Redux Toolkit + RTK Query, Node.js + Express, PostgreSQL (`pg`)  

## 1. ¿Qué es este módulo y para qué sirve?

El módulo **"Asistencias QR"** permite al estudiante registrar su asistencia diaria a las clases en las que el docente haya generado un código QR activo. En el código coexisten dos rutas:
1. **`/student/qr` (`StudentQRAttendance.jsx` — flujo activo en producción):** Enlazada en el menú lateral (*"QR Códigos"*). Consulta en tiempo real (con polling cada 30 segundos) los códigos QR vigentes del día para las materias del alumno en las que aún no ha registrado asistencia, muestra un temporizador con minutos restantes y permite registrar asistencia directa con un clic en *"Pasar Asistencia"*.
2. **`/student/qr-scanner` (`StudentQRScannerFixed.jsx` — vista alternativa/simulada):** Ruta accesible desde el enlace de notificaciones de `attendance.qr_opened` (`notificationLink.js`), aunque su implementación actual en `StudentQRScannerFixed.jsx` tiene la cámara deshabilitada (`alert(...)`) y simula localmente el ingreso manual con datos de ejemplo (`Matemáticas`, `Prof. María López`).

![QR](../../../../assets/img/alumno/QR.png){: width="860px"}

### Elementos principales de la pantalla (`/student/qr`):
1. **Encabezado y Banner de Retroalimentación:**
   - Muestra el estado devuelto al registrar asistencia (éxito para `presente` o `retardo`, alerta/advertencia para `ausente`, o error en rojo).
2. **Tarjetas de QRs Activos (`activeQRs`):**
   - Cada tarjeta presenta nombre de la materia, código de materia, docente, componente `QRTimer` (actualiza cada 60 segundos y remueve la tarjeta al llegar a 0 min) y el botón **"Pasar Asistencia"**.
3. **Estado Vacío y Actualización Automática:**
   - Si no hay QRs vigentes pendientes de marcar, muestra *"No hay asistencias disponibles"*.
   - Ejecuta `fetchActiveQRs()` al montar, cada 30 segundos automáticamente y manualmente con el botón **Actualizar**.

## 2. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno abre /student/qr"] --> B["2. Polling cada 30s a GET /api/student/qr/active-qrs"]
    B --> C["3. AttendanceQRModel.getActiveQRsForStudent filtra hoy y sin asistencia"]
    C --> D["4. Alumno pulsa Pasar Asistencia"]
    D --> E["5. POST /api/student/qr/mark-attendance con qrId"]
    E --> F["6. Valida grado/grupo, ventana de horario y duplicados"]
    F --> G["7. Calcula presente/retardo/ausente e inserta en attendances"]
    G --> H["8. Registra evento attendance.registered e invalida caché RTK Query"]
```

### Paso a paso:
1. **Obtención de QRs activos:** `StudentQRAttendance.jsx` consulta `GET /api/student/qr/active-qrs`. El controlador obtiene `student_id` y llama a `AttendanceQRModel.getActiveQRsForStudent(estudiante_id)`.
2. **Elegibilidad de QRs en PostgreSQL:** El modelo busca registros en `qr_codes` de hoy (`DATE(qr.expires_at) = CURRENT_DATE`, `is_active = 1`) cuya materia coincida con una inscripción `activa` del alumno y el mismo `grade` y `section`, excluyendo (`NOT EXISTS`) cualquier materia en la que el alumno ya tenga asistencia hoy.
3. **Registro de asistencia:** Al pulsar **"Pasar Asistencia"**, el cliente envía `POST /api/student/qr/mark-attendance` con `{ qrId }`.
4. **Validaciones en `markDirectAttendance`:**
   - Verifica que el QR exista, esté activo hoy, que el usuario del alumno tenga `users.is_active = 1` y pertenezca al mismo `grade` y `section`.
   - Resuelve la inscripción canónica (`AttendanceQRModel.getCanonicalEnrollmentId`) para garantizar que múltiples registros simultáneos choquen en `UNIQUE (enrollment_id, date)`.
   - Valida ventana de horario mediante `checkAttendanceWindow` (`qrScheduleWindowService.js`) usando las tolerancias `QR_SCHEDULE_TOLERANCE_BEFORE_MINUTES` y `QR_SCHEDULE_TOLERANCE_AFTER_MINUTES` (15 min por defecto); si está fuera de horario, devuelve `409 QR_OUT_OF_SCHEDULE`.
   - Comprueba si ya existe asistencia hoy en cualquier inscripción de esa materia (`getTodayAttendanceForStudentSubject`); si existe o ocurre violación `23505`, responde `400`.
5. **Cálculo de estado e inserción:**
   - Si `minutosDesdeExpiracion < 0`: `'presente'`.
   - Si `0 <= minutosDesdeExpiracion <= 5`: `'retardo'`.
   - Si `minutosDesdeExpiracion > 5`: `'ausente'`.
   - Inserta en `attendances` con `recorded_via = 'qr'`, registra notificación `attendance.registered` con `activityService.record` y en el frontend invalida el tag `'StudentAttendance'` en `studentAttendanceApi`.

## 3. Estructura del Backend (Lado del Servidor)

### 3.1 Endpoints del módulo

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/student/qr/active-qrs` | `protect` | Lista los códigos QR activos del día para las materias y grupo del alumno en los que aún no tiene asistencia hoy. |
| `POST` | `/api/student/qr/mark-attendance` | `protect` | Valida elegibilidad, ventana horaria y unicidad diaria; inserta asistencia `'qr'` en `attendances` y emite notificación. |
| `GET` | `/api/student/qr/attendance-history` | `protect` | Devuelve historial paginado (`limit`, `offset`, `materiaId` opcional) y estadísticas de asistencia del estudiante. |
| `GET` | `/api/student/qr/subjects` | `protect` | Lista materias activas en las que está inscrito el alumno con datos del profesor. |

### 3.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Controlador y Modelo/Servicio:**
  - `backend/controllers/student/studentQRController.js`
  - `backend/models/modelsTeacher/attendanceQRModel.js` (`getActiveQRsForStudent`, `getCanonicalEnrollmentId`, `getTodayAttendanceForStudentSubject`, `getAttendanceWindows`, `getLocalDateString`)
  - `backend/services/qrScheduleWindowService.js` (`checkAttendanceWindow`)
  - `backend/services/activityService.js` (`record` para `'attendance.registered'`)
- **Tablas de PostgreSQL involucradas:**
  - `qr_codes` (`qr_id`, `enrollment_id`, `qr_token`, `generated_at`, `expires_at`, `is_active`)
  - `attendances` (`attendance_id`, `enrollment_id`, `date`, `recorded_at`, `status`, `recorded_via`, constraint `attendances_enrollment_date_unique` sobre `(enrollment_id, date)`)
  - `enrollments` (`enrollment_id`, `student_id`, `subject_id`, `schedule_id`, `status`)
  - `schedules` (`schedule_id`, `subject_id`, `day_of_week`, `start_time`, `end_time`, `grade`, `section`)
  - `students` (`student_id`, `user_id`, `student_number`, `grade`, `section`)
  - `subjects` (`subject_id`, `teacher_id`, `name`, `subject_code`)
  - `teachers` (`teacher_id`, `user_id`, `specialization`)
  - `users` (`user_id`, `first_name`, `last_name`, `is_active`)
- **Nota de seguridad:** Al igual que `attendance.routes.js`, `backend/routes/students/qr.routes.js` utiliza únicamente `router.use(protect)` (sin middleware `student`), pero el controlador restringe cada operación buscando en `students WHERE user_id = req.user.user_id` (`404` si no es estudiante) y verificando `users.is_active = 1` más coincidencia de `grade` y `section` al registrar asistencia.

---

## 4. Estructura del Frontend (Lado del Cliente)

### 4.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js` (`studentQRRoutes`).
- **Rutas declaradas:**
  - `/student/qr` &rarr; `StudentQRAttendance.jsx` (flujo activo principal).
  - `/student/qr-scanner` &rarr; `StudentQRScannerFixed.jsx` (escáner manual simulado; destino de la notificación `attendance.qr_opened` en `notificationLink.js`).
- **Protección (`ProtectedRoute.jsx`):** Exige sesión activa y `user.rol === 'estudiante'`; ambas rutas están listadas en `allowedRoutes`.
- **Menú de navegación:** Enlazado en `menuItems.js` (`studentMenuItems`) como *"QR Códigos"* hacia `/student/qr` con `QrCodeIcon`.

### 4.2 Servicio de API y Estado en Redux
- **En `StudentQRAttendance.jsx`:**
  - Realiza llamadas directas con `fetchWithTimeout` a `${API_BASE_URL}/student/qr/active-qrs` y `${API_BASE_URL}/student/qr/mark-attendance`, guardando los datos en estado local (`useState`).
  - Despacha `studentAttendanceApi.util.invalidateTags(['StudentAttendance'])` para refrescar el caché RTK Query del módulo de Asistencias.
- **Slice `studentQRSlice.js` y servicio `studentQRService.js` (código heredado/no usado por `/student/qr`):**
  - Registrado en `core/store/index.js` bajo `studentQR` (`scanResult`, `scanHistory`, `isLoading`, `error`, `success`).
  - **Desajuste observado en código:** `studentQRService.js` apunta a `${API_URL}/students/qr/scan-qr` y `${API_URL}/students/qr/attendance-history` (en plural `/students/` y un endpoint `/scan-qr` inexistente en el backend), por lo que ante el fallo de red cae en respuestas simuladas locales. Lo mismo aplica a `StudentQRScanner.jsx` (archivo no enlazado en el router) y `StudentQRScannerFixed.jsx`.

### 4.3 Componentes de Vista
- `StudentQRAttendance.jsx`: Vista principal de asistencias QR en vivo con temporizador interno `QRTimer`.
- `StudentQRScannerFixed.jsx`: Vista secundaria de escáner manual simulado (cámara deshabilitada).
- `StudentQRScanner.jsx` y `SimpleQRTest.jsx`: Archivos presentes en `pages/ViewStudent/`, no montados en `core/router/index.js`.

---

## 5. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas** | `backend/routes/students/qr.routes.js` | Expone `/active-qrs`, `/mark-attendance`, `/attendance-history` y `/subjects` bajo `/api/student/qr`. |
| **Backend: Controlador** | `backend/controllers/student/studentQRController.js` | Consulta QRs activos, valida elegibilidad/ventana y registra asistencias en PostgreSQL. |
| **Backend: Modelo** | `backend/models/modelsTeacher/attendanceQRModel.js` | Consultas de QRs activos, ventanas horarias, inscripción canónica y asistencia diaria. |
| **Backend: Servicio** | `backend/services/qrScheduleWindowService.js` | Valida que el registro ocurra dentro de la tolerancia horaria de la clase. |
| **Frontend: Página Principal** | `frontend/src/domains/students/pages/ViewStudent/StudentQRAttendance.jsx` | Interfaz activa de QRs disponibles, temporizador y botón *Pasar Asistencia*. |
| **Frontend: Página Secundaria** | `frontend/src/domains/students/pages/ViewStudent/StudentQRScannerFixed.jsx` | Vista `/student/qr-scanner` con entrada manual simulada. |
| **Frontend: Servicio/Slice (Legacy)** | `frontend/src/domains/students/services/studentQRService.js` y `store/studentQRSlice.js` | Slice `studentQR` no conectado a `StudentQRAttendance.jsx`. |
| **Frontend: Enrutamiento** | `frontend/src/core/router/index.js`, `ProtectedRoute.jsx`, `menuItems.js` | Registro y protección de `/student/qr` y `/student/qr-scanner`. |