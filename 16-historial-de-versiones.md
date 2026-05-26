# Historial de Versiones

## v1.2 — Seguridad y Refactorización *(En progreso)*

### Nuevas funcionalidades
- **Pases de Salida con PDF** — flujo de dos requests (POST guardar → GET PDF), generación en el backend con pdfkit, diseño institucional con logo, tabla de datos y área de firmas
- **calcularPromedios** — nuevo endpoint que calcula promedios por estudiante, materia y periodo con manejo de valores nulos

### Seguridad
- **XSS** — función `s()` aplicada en todos los renders de `ui.js`
- **CORS restringido** — solo acepta requests desde `darlyng405.github.io` y localhost
- **Helmet.js** — headers HTTP de seguridad
- **Validación de pertenencia al curso (B-SEC-05)** — docentes no pueden escribir en cursos ajenos
- **Validación de rango de notas (B-SEC-06)** — notas deben estar entre 0 y el máximo
- **Validación de estudiante en curso (B-VAL-01)** — el estudiante debe existir y pertenecer al curso antes de crear reportes
- **Límite de 500 caracteres** en descripciones de reportes y motivos de excusas

### Refactorización
- **`app.js` modularizado** — de 1242 líneas a 209. Toda la lógica de vistas separada en 5 módulos por rol
- **Nuevos módulos** — `docenteView.js`, `estudianteView.js`, `orientacionView.js`, `coordinacionView.js`, `adminView.js`
- **Pino logger** — reemplaza `console.log/error` en el backend con logging estructurado en JSON

### Infraestructura
- **13 índices de BD** agregados en las tablas más consultadas
- **Migraciones SQL** organizadas en `backend/migrations/`

### Campos nuevos en BD
```sql
ALTER TABLE pases_salida
  ADD COLUMN IF NOT EXISTS hora_salida  TIME,
  ADD COLUMN IF NOT EXISTS detalle      TEXT,
  ADD COLUMN IF NOT EXISTS parentesco   VARCHAR(100);
```

---

## v1.1 — Roles Completos

### Nuevas funcionalidades
- **Rol Estudiante** — calificaciones (detalle, por periodo, por RA), asistencia, excusas, tareas, reportes, horario, perfil
- **Rol Orientación** — buscador disciplinario, pases de salida (versión inicial), excusas, horarios
- **Rol Coordinación** — consulta de horarios por docente/curso, auditoría de asistencia
- **Rol Admin** — gestión completa de usuarios con búsqueda, paginación, creación, edición, activar/desactivar, eliminar
- **Blackboard de Tareas** — publicación y gestión de tareas por curso, vista de estudiante con pendientes e historial

### Backend
- Rutas protegidas para administración de usuarios
- Endpoints de coordinación (`getHorario`, `getAuditoriaAsistencia`)
- Rate limiting en login (5 intentos / 15 min por IP)
- Cambio de contraseña seguro (ID siempre del token)

### Frontend
- Sidebar dinámico por rol
- Módulo de filtros de tabla (`filtrarTabla`)
- Listados imprimibles con CSS de impresión
- Historial de asistencia con tabla mensual y colores por estado

---

## v1.0 — MVP

### Funcionalidades iniciales
- **Autenticación** — login con JWT, sesión en memoria, logout automático
- **Rol Docente** — pase de lista diario, registro de calificaciones, reportes de conducta, excusas, listados, historial de asistencia, reporte de notas, perfil, horario
- **Base de datos** — PostgreSQL en Supabase con tablas: `usuarios`, `cursos`, `docente_cursos`, `asistencia`, `calificaciones`, `reportes_conducta`, `excusas`, `tareas`, `horarios`, `pases_salida`
- **Infraestructura** — frontend en GitHub Pages, backend en Render.com, BD en Supabase

### Decisiones técnicas fundacionales
- Vanilla JS con ES Modules nativos (sin framework, sin bundler)
- `app.js` como orquestador único (refactorizado en v1.2)
- JWT en memoria (nunca en localStorage)
- Respuestas del backend siempre con `{ success, data }` o `{ success, msg }`

---

## Próximas versiones

### v1.3 — Administración *(Planificado)*
- Panel admin completo con todas las vistas
- Notificaciones de conducta (pendiente de emails en BD)
- Rol Secretaria con historial de solicitudes y formulario de recogida

### v1.4 — Comunicación y Tutores *(Planificado)*
- Sistema completo de tutores vinculados a estudiantes
- Tabla `tutores` y tabla `estudiante_tutores`
- Emails de estudiantes y tutores en la BD
- Envío automático de correo al registrar reporte de conducta (via Resend + dominio `ipmhu.edu.do`)
- Toast diferenciado: "Reporte enviado y notificación enviada" vs "sin email registrado"