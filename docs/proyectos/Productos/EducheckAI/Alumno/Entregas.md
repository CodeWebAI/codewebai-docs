# Documentación Técnica: Módulo "Entregas" (Portal Estudiante)

**Sistema:** EduCheck AI  
**Módulo:** Portal Estudiante &rarr; Entregas  
**Ruta en la aplicación:** `/student/surrender`  
**Rol con acceso:** Estudiante (`estudiante`)  
**Stack principal:** React 19 + Tailwind CSS 4 + Redux Toolkit + RTK Query, Multer + Google Drive API, Node.js + Express, PostgreSQL (`pg`)  

## 1. ¿Qué es este módulo y para qué sirve?

El módulo **"Mis Entregas"** permite al estudiante gestionar el envío de sus trabajos y evidencias de tareas asignadas. Desde esta vista puede consultar todas las entregas realizadas, revisar su estado (*Entregada* o *Calificada*), ver la calificación y retroalimentación obtenida, crear una nueva entrega adjuntando un archivo (subido a Google Drive) y editar o reemplazar el archivo o comentarios de una entrega siempre que aún no haya sido calificada por el profesor.

Soporta además apertura directa desde otros módulos mediante parámetros de consulta:
- `/student/surrender?tarea=<id>` (desde el botón *"Entregar"* de **Mis Tareas**): abre el modal precargando esa tarea o su entrega existente.
- `/student/surrender?entrega=<id>` (desde **Notificaciones**): abre directamente la entrega específica.

![Entregas](../../../../assets/img/alumno/Entregas.png){: width="860px"}

### Elementos principales de la pantalla:
1. **Cabecera y Acciones:**
   - Alternador `ViewModeToggle` (`lista` por defecto o `tarjeta`) y botón **Nueva Entrega** que abre `DeliveryModal`.
2. **Tarjetas de Conteo (`StatCard`):**
   - Muestra únicamente el conteo de entregas **Entregadas** (con `archivo_ruta` y sin calificación) y **Calificadas** (`calificacion !== null`).
3. **Listado / Tarjetas de Entregas:**
   - En modo tarjeta (`DeliveryCard`) muestra insignia de estado, etiqueta de materia, título de la tarea, vista previa de `comentarios`, barra de progreso con `calificacion / puntos_maximos` cuando está calificada, fechas de entrega/límite e indicador de archivo.
4. **Modal de Creación / Edición / Consulta (`DeliveryModal.jsx`):**
   - **Creación:** Filtra `tasks` de `useGetStudentTasksQuery` excluyendo tareas que ya están en `deliveries`, requiere archivo obligatorio y envía `FormData` (`tarea_id`, `comentarios`, `file`).
   - **Edición:** Si `calificacion === null`, permite editar comentarios y/o subir un archivo de reemplazo.
   - **Solo lectura:** Si `calificacion !== null`, bloquea inputs y botón de guardado, mostrando la calificación obtenida y el enlace externo al archivo en Google Drive.

---

## 2. ¿Cómo funciona por dentro? (Flujo de Datos)

```mermaid
flowchart LR
    A["1. Alumno selecciona tarea y adjunta archivo"] --> B["2. DeliveryModal crea FormData"]
    B --> C["3. studentDeliveriesService envía POST/PUT multipart"]
    C --> D["4. Multer guarda archivo temporal y valida MIME"]
    D --> E["5. Controlador verifica perfil, inscripción y duplicados/calificación"]
    E --> F["6. Sube a Google Drive y da permiso anyone:reader"]
    F --> G["7. Inserta o actualiza submissions en PostgreSQL"]
    G --> H["8. Registra eventos de notificación y responde JSON"]
```

### Paso a paso:
1. **Carga inicial:** `StudentDeliveries.jsx` despacha `fetchDeliveries()` (`GET /api/student/entregas`) y limpia estado al desmontar (`clearDeliveryState()`).
2. **Preparación de `FormData`:** Al enviar el formulario en `DeliveryModal.jsx`, se arma `FormData` con `tarea_id`, `comentarios` y `file`. `studentDeliveriesService` elimina el header `Content-Type` para que el navegador genere el `boundary` multipart y usa `UPLOAD_TIMEOUT_MS` de 1 hora (`60 * 60 * 1000`).
3. **Validación de archivo en servidor:** `studentDeliveriesController.js` sobrescribe dinámicamente `upload.fileFilter` de `uploadMiddleware.js` para aceptar imágenes, PDF, Word, Excel, PowerPoint, texto plano y CSV, usando `upload.any()` en disco temporal (`backend/uploads/logos`).
4. **Reglas de negocio en controlador:**
   - En `createDelivery` (`POST`): verifica que la tarea exista, esté activa (`is_active = 1`) y que el alumno tenga inscripción `activa` en la materia; valida que no exista entrega previa para `(assignment_id, student_id)` (si existe devuelve `409`).
   - En `updateDelivery` (`PUT`): valida propiedad (`entrega.estudiante_id === estudiante_id`) y que `entrega.calificacion === null` (si ya fue calificada devuelve `409`). Si llega un archivo nuevo, intenta borrar el anterior de Google Drive extrayendo el ID de la URL (`/\/d\/([^/]+)\//`).
5. **Subida a Google Drive y rollback:** Sube el stream con `drive.files.create`, habilita lectura pública (`role: 'reader', type: 'anyone'`), borra el temporal local con `fsPromises.unlink`, e inserta/actualiza en `submissions`. Si falla la BD tras subir a Drive, elimina el archivo en Drive (`eliminarArchivoDrive`).
6. **Notificaciones:** Tras `createDelivery`, registra en segundo plano `delivery.submitted` (para docentes de la materia) y `delivery.confirmed` (para el propio alumno). Si falla Drive, registra `system.drive_error`.

## 3. Estructura del Backend (Lado del Servidor)

### 3.1 Endpoints del módulo

| Método | Endpoint | Middleware | ¿Qué hace? |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/student/entregas` | `protect`, `student`, `upload.any()` | Sube el archivo a Google Drive, crea el registro en `submissions` y emite notificaciones. |
| `GET` | `/api/student/entregas` | `protect`, `student` | Lista todas las entregas del estudiante ordenadas por `submitted_at DESC`. |
| `GET` | `/api/student/entregas/:entrega_id` | `protect`, `student` | Obtiene el detalle de una entrega específica si pertenece al alumno. |
| `PUT` | `/api/student/entregas/:entrega_id` | `protect`, `student`, `upload.any()` | Actualiza comentarios y/o reemplaza archivo en Drive si la entrega no está calificada. |

### 3.2 Lógica de Negocio, Modelos, Tablas PostgreSQL y Seguridad

- **Controlador:** `backend/controllers/student/studentDeliveriesController.js` (consulta directa con `pool.query` y uso de `googleDrive.js` y `activityService.js`).
- **Tablas de PostgreSQL involucradas:**
  - `submissions` (`submission_id`, `assignment_id`, `student_id`, `submitted_at`, `grade`, `feedback`, `file_path`, `graded_at`)
  - `assignments` (`assignment_id`, `subject_id`, `title`, `description`, `due_date`, `max_points`, `is_active`)
  - `subjects` (`subject_id`, `teacher_id`, `school_id`, `name`, `subject_code`)
  - `enrollments` (`student_id`, `subject_id`, `status`)
  - `students` (`student_id`, `user_id`)
  - `teachers` (`teacher_id`, `user_id`) y `users` (`user_id`, `first_name`, `last_name`, `second_last_name`)
- **Mapeo de claves (`db.js`):** Las columnas de `submissions` (`submission_id`, `assignment_id`, `student_id`, `submitted_at`, `grade`, `feedback`, `file_path`, `graded_at`) son restauradas por `db.js` a `entrega_id`, `tarea_id`, `estudiante_id`, `fecha_entrega`, `calificacion`, `comentarios`, `archivo_ruta` y `fecha_calificacion`.
- **Nota de integridad observada en el código:**
  - En `createDelivery` (líneas 306 y 318) el query selecciona `t.title` (sin alias `titulo`) y lee `tareaRows[0].titulo` para el texto de la notificación; al ser renombrado `assignments.title -> titulo` por `db.js`, la propiedad sí llega como `titulo`.
  - En `updateDelivery` (línea 578), al actualizar sin nuevo comentario (`comentarios ?? entrega.comentarios`), el `SELECT` previo (línea 489) no incluye la columna `feedback`, por lo que `entrega.comentarios` es `undefined` si el cliente no envía `comentarios`. En la práctica, `DeliveryModal.jsx` siempre envía `fd.append('comentarios', comentarios)`.
- **Permisos requeridos:**
  - `protect` + `student` (`req.user.rol === 'estudiante'`) aplicados a nivel de router en `studentDeliveries.routes.js`.
  - Verificación de inscripción activa en la materia al crear y de titularidad (`estudiante_id`) al consultar detalle o actualizar.

## 4. Estructura del Frontend (Lado del Cliente)

### 4.1 Enrutamiento y Protección
- **Archivo:** `frontend/src/core/router/index.js` (`studentDeliveriesRoutes`).
- **Ruta declarada:** `/student/surrender` (carga diferida de `StudentDeliveries.jsx`).
- **Protección (`ProtectedRoute.jsx`):** Exige sesión autenticada, `user.rol === 'estudiante'` y `/student/surrender` en `allowedRoutes`.
- **Menú de navegación:** Enlazado en `menuItems.js` (`studentMenuItems`) como *"Entregas"* con `DocumentTextIcon`.

### 4.2 Servicio de API y Estado en Redux
- **Servicio (`studentDeliveriesService.js`):**
  - `getDeliveries()` &rarr; `GET /api/student/entregas`
  - `getDeliveryById(id)` &rarr; `GET /api/student/entregas/:id`
  - `createDelivery(formData)` &rarr; `POST /api/student/entregas` (timeout 60 min, multipart sin `Content-Type` manual)
  - `updateDelivery(id, formData)` &rarr; `PUT /api/student/entregas/:id` (timeout 60 min, multipart sin `Content-Type` manual)
- **Slice de Redux (`studentDeliveriesSlice.js`):** Registrado en `core/store/index.js` como `studentDeliveries`.
  - Estado: `deliveries`, `currentDelivery`, `isLoading`, `error`, `successMessage`.
  - Thunks: `fetchDeliveries`, `fetchDeliveryById`, `createDelivery`, `updateDelivery`.
  - Reducers: `clearDeliveryState`, `clearMessages`.
- **Integración con RTK Query:** `DeliveryModal.jsx` usa `useGetStudentTasksQuery(undefined, { skip: !isOpen })` de `studentTaskService.js` para poblar el selector de tareas disponibles al crear una entrega.

### 4.3 Componentes de Vista
- `StudentDeliveries.jsx`: Pantalla principal con estadísticas, vista lista/tarjeta, manejo de query params (`?entrega=` y `?tarea=`) y apertura del modal.
- `DeliveryModal.jsx`: Formulario modal con selector de tarea, comentarios, zona Drag & Drop (`ACCEPTED = '.pdf,.doc,.docx,.xls,.xlsx,.ppt,.pptx,.png,.jpg,.jpeg'`), visualización de archivo previo en Drive y bloqueo automático si la entrega está calificada.

## 5. Guía Rápida de Archivos para Desarrolladores

| Capa | Archivo | Responsabilidad |
| :--- | :--- | :--- |
| **Backend: Rutas** | `backend/routes/students/studentDeliveries.routes.js` | Define `POST /`, `GET /`, `GET /:entrega_id`, `PUT /:entrega_id` con `protect`, `student` y `upload.any()`. |
| **Backend: Controlador** | `backend/controllers/student/studentDeliveriesController.js` | Validación de inscripción/titularidad, subida y reemplazo en Google Drive, persistencia en `submissions`. |
| **Backend: Subida Multer** | `backend/middleware/uploadMiddleware.js` | Almacenamiento temporal en disco (`uploads/logos`) adaptado en tiempo de ejecución para ofimática. |
| **Backend: Cloud Drive** | `backend/config/googleDrive.js` | Cliente autenticado de Google Drive API. |
| **Frontend: Página** | `frontend/src/domains/students/pages/ViewStudent/StudentDeliveries.jsx` | Listado de entregas, tarjetas resumen y soporte de query params. |
| **Frontend: Modal** | `frontend/src/domains/students/components/ViewStudent/DeliveryModal.jsx` | Drag & drop, creación/edición de entregas y visualización de calificación. |
| **Frontend: Servicio** | `frontend/src/domains/students/services/studentDeliveriesService.js` | Llamadas REST y subida `FormData` con timeout extendido. |
| **Frontend: Redux** | `frontend/src/domains/students/store/studentDeliveriesSlice.js` | Thunks y estado `studentDeliveries`. |
