# docenteView.js — Módulo del Rol Docente

## Responsabilidad

`docenteView.js` maneja todas las vistas y lógica del rol Docente. Es invocado por `app.js` cuando el usuario autenticado tiene rol `'Docente'` (o cuando el Admin navega a una vista de docente).

## Función principal

```js
export async function loadDocenteView(view, { setActiveNav, on }) {
    setActiveNav(view);
    const content = document.getElementById('content-area');
    content.innerHTML = '<p>Cargando...</p>';
    // ...despacha según view
}
```

Recibe el nombre de la vista y el contexto `{ setActiveNav, on }` de `app.js`.

---

## Vistas implementadas

### `asistencia` — Pase de Lista Diario

Muestra un selector de curso y un selector de fecha (por defecto hoy). Al seleccionar el curso, llama a `cargarAlumnos(idCurso, 'asist')`.

**Flujo:**
1. Docente selecciona curso → `cargarAlumnos(id, 'asist')`
2. Se renderiza `ui.renderTablaAsistencia(data)` con un select P/A/E por alumno
3. Docente selecciona estado por alumno
4. Presiona GUARDAR → `guardar('asistencia', idCurso)`
5. Se hace `POST /guardarAsistencia` con el array de estados

**Idempotente:** Si el docente guarda la asistencia dos veces el mismo día para el mismo curso, el segundo guardado actualiza el primero (`ON CONFLICT DO UPDATE` en el backend).

---

### `calificaciones` — Registro de Calificaciones

Similar a asistencia, pero con campos adicionales antes de la tabla:
- **Actividad** — nombre de la evaluación (ej. "Examen Parcial")
- **Puntos Máx.** — máximo posible
- **Periodo / RA** — a qué periodo pertenece (ej. "P1", "RA1")

**Validaciones en el frontend:**
- Los tres campos son obligatorios
- Solo se envían las filas donde se ingresó una nota (las vacías se ignoran)

**Validaciones en el backend:**
- La nota debe estar entre 0 y el máximo
- El máximo debe ser mayor a 0
- El docente debe tener el curso asignado

---

### `reportes` — Reporte de Conducta

Muestra un selector de curso, un selector de estudiante (cargado dinámicamente), un selector de tipo (Leve/Grave) y un textarea de descripción.

**Validaciones:**
- Todos los campos son obligatorios
- La descripción tiene un límite de 500 caracteres (validado en backend)
- El estudiante debe pertenecer al curso (validado en backend)

---

### `excusas` — Ver Excusas

Carga las excusas del curso seleccionado y las renderiza con `ui.renderExcusas()`. Las excusas se dividen en activas (fecha fin ≥ hoy) e historial.

---

### `listados` — Listados Oficiales

Carga la lista de alumnos del curso y genera una tabla imprimible con `ui.renderListado()`. Incluye número, nombre y espacio para firma.

---

### `historial` — Historial Mensual de Asistencia

Permite seleccionar curso, mes y año para generar un reporte completo de asistencia del período. El reporte muestra una fila por estudiante y una columna por día del mes, con colores:
- 🟢 Verde = Presente
- 🔴 Rojo = Ausente
- 🟠 Naranja = Excusa

---

### `reporteNotas` — Consulta de Calificaciones

Genera una tabla con todas las actividades del período seleccionado. Permite filtrar por actividad específica. La tabla es imprimible y muestra una columna por actividad y una fila por estudiante.

---

### `tareas` — Blackboard

**Publicar tarea:**
- Título, descripción, fecha límite y opción "Completada en Aula"
- La fecha límite debe ser hoy o futura (validado en backend)

**Gestión de tareas existentes:**
Al seleccionar un curso se cargan sus tareas en una tabla con dos acciones por fila:
- **Completar/Reabrir** — cambia el estado de la tarea
- **Eliminar** — borra la tarea permanentemente

Ambas acciones piden confirmación antes de ejecutarse.

---

### `perfil` y `horario`

`perfil` → `ui.renderPerfil(store.get('user'))`

`horario` → llama a `api.getHorario(user.id, 'docente')` y renderiza con `ui.renderHorarioTable()`

---

## cargarAlumnos(idCurso, modo)

Función interna que carga la lista de alumnos y renderiza según el modo:

```js
async function cargarAlumnos(idCurso, modo) {
    if (!idCurso) return;
    const data = await api.getAlumnos(idCurso);
    if (!data || !Array.isArray(data) || data.length === 0) {
        div.innerHTML = '<p>No hay alumnos en este curso.</p>';
        return;
    }
    if (modo === 'asist') { /* tabla de asistencia */ }
    if (modo === 'notas') { /* tabla de notas */ }
    if (modo === 'repo')  { /* formulario de reporte */ }
    if (modo === 'lista') { /* listado imprimible */ }
}
```

---

## guardar(tipo, idCurso)

Función interna que maneja el guardado de todos los tipos de datos:

```js
async function guardar(tipo, idCurso) {
    if (tipo === 'asistencia') { /* ... */ }
    if (tipo === 'notas')      { /* ... */ }
    if (tipo === 'reporte')    { /* ... */ }
    if (tipo === 'tarea')      { /* ... */ }
}
```

El `nombreAsig` (nombre de la materia) se obtiene de los cursos del usuario en el store:
```js
const cursoObj   = user.cursos?.find(c => c.id == idCurso);
const nombreAsig = cursoObj?.modulo || cursoObj?.materia || '';
```