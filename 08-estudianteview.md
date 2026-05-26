# estudianteView.js — Módulo del Rol Estudiante

## Responsabilidad

`estudianteView.js` maneja todas las vistas de solo lectura del rol Estudiante. Los estudiantes no crean ni modifican datos — solo consultan su información académica.

## Función principal

```js
export async function loadStudentView(view, { setActiveNav }) {
    setActiveNav(view);
    const content = document.getElementById('content-area');
    // ...despacha según view
}
```

A diferencia de los otros módulos, el estudiante no necesita el helper `on` porque sus vistas no tienen formularios con event listeners complejos (solo filtros de tabla con `onchange` inline).

---

## El helper studentRender()

La mayoría de las vistas de estudiante siguen el mismo patrón: llamar a un endpoint, renderizar los datos o mostrar error. Este patrón está encapsulado en `studentRender()`:

```js
async function studentRender(apiFn, container, renderFn) {
    container.innerHTML = '<p>Cargando...</p>';
    const data = await apiFn();
    if (data?.success) {
        container.innerHTML = `<div class="card">${renderFn(data.data)}</div>`;
    } else {
        container.innerHTML = '<p>Error al cargar datos.</p>';
    }
}
```

**Uso:**
```js
await studentRender(api.getStudentReports, content, data => {
    // función que recibe data.data y devuelve HTML
    return `<table>...</table>`;
});
```

Esto elimina la duplicación de código de carga/error en cada vista.

---

## Vistas implementadas

### `perfil`
```js
content.innerHTML = ui.renderPerfil(store.get('user'));
```
Muestra nombre, curso, ID del sistema, nombre y teléfono de padre y madre.

---

### `reportes` — Reportes de Conducta
Tabla con fecha, tipo (Leve/Grave) y docente que reportó. Si no hay reportes, muestra un mensaje informativo.

---

### `asistencia` — Mi Asistencia
Tabla con fecha, materia y estado (P/A/E). Incluye un filtro por materia:

```html
<select onchange="window.ui.filtrarTabla('t-asist', 1, this.value)">
    <option value="">Todas las Materias</option>
    <!-- opciones generadas dinámicamente -->
</select>
```

Las materias disponibles en el filtro se extraen de los datos:
```js
const materias = [...new Set(data.map(d => d.materia))];
```

---

### `calificaciones` — Calificaciones Detalle
Tabla con materia, periodo, actividad y nota. Incluye tres filtros:
- Por módulo/materia
- Por periodo
- Por actividad (búsqueda de texto)

---

### `rendimiento` — Rendimiento por RA
Tabla con módulo, RA (Rendimiento Académico) y nota final. Incluye filtro por módulo.

---

### `periodos` — Notas por Periodo
Tabla resumen con una columna por periodo (P1, P2, P3, P4) y columna de nota final. Muestra `'-'` si el periodo no tiene nota registrada aún:
```js
data.forEach(r => h += `<tr>
    <td>${r.materia}</td>
    <td>${r.p1 ?? '-'}</td>
    <td>${r.p2 ?? '-'}</td>
    <td>${r.p3 ?? '-'}</td>
    <td>${r.p4 ?? '-'}</td>
    <td>${r.pFinal ?? '-'}</td>
</tr>`);
```

---

### `excusas` — Mis Excusas
Usa `ui.renderExcusas()` con un mapeo de campos porque el endpoint de estudiante devuelve nombres de campos diferentes:

```js
await studentRender(api.getStudentExcuses, content, data =>
    ui.renderExcusas(data.map(e => ({
        nombre: '',
        desde:  e.fechaInicio || e.fecha_inicio,  // fallback por snake_case
        hasta:  e.fechaFin    || e.fecha_fin,
        motivo: e.motivo,
    })))
);
```

El fallback `e.fechaInicio || e.fecha_inicio` existe para manejar posibles inconsistencias en el naming de campos del backend.

---

### `tareas` — Mis Tareas
```js
await studentRender(api.getTareasEstudiante, content, data => ui.renderTareas(data));
```

Usa directamente `ui.renderTareas()` que divide las tareas en pendientes e historial.

---

### `horario` — Mi Horario
El estudiante consulta el horario de su curso (no el suyo propio como el docente):

```js
const user = store.get('user');
const res  = await api.getHorario(user.cursoId || user.cursoid, 'curso');
```

El fallback `user.cursoId || user.cursoid` maneja posibles variaciones en el casing del campo que venga del backend.