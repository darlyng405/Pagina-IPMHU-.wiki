# UI Layer

## Responsabilidad de ui.js

`ui.js` contiene funciones puras que reciben datos y devuelven strings de HTML. No hace fetch, no lee el store, no tiene efectos secundarios. Su única responsabilidad es construir fragmentos de HTML a partir de datos limpios.

Esto permite:
- Reutilizar el mismo render en múltiples vistas
- Testear las funciones de render de forma aislada
- Mantener la lógica de presentación separada de la lógica de negocio

---

## La función s() — Sanitización XSS

```js
function s(val) {
    if (val === null || val === undefined) return '';
    return String(val)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
}
```

**Todo dato que viene del backend debe pasar por `s()` antes de inyectarse en innerHTML.**

Sin esta función, si un nombre de estudiante en la DB contuviera `<script>alert('xss')</script>`, ese código se ejecutaría en el navegador de todos los usuarios que vieran esa vista.

`s()` convierte los caracteres peligrosos en entidades HTML seguras:
- `<` → `&lt;`
- `>` → `&gt;`
- `"` → `&quot;`
- `'` → `&#39;`
- `&` → `&amp;`

**Ejemplo correcto:**
```js
html += `<td>${s(alumno.nombre)}</td>`;
```

**Ejemplo incorrecto (no hacer esto):**
```js
html += `<td>${alumno.nombre}</td>`; // vulnerable a XSS
```

---

## renderPerfil(usuario)

Renderiza la tarjeta de perfil. El HTML varía según el rol:

**Para Estudiante** — muestra nombre, curso, ID del sistema, padre y madre con teléfonos.

**Para cualquier otro rol** — muestra nombre, cédula, teléfono, email, dirección y fecha de ingreso.

```js
export function renderPerfil(usuario) {
    const rol = usuario.rol;
    if (rol === 'Estudiante') {
        return `<div class="card">...</div>`;
    } else {
        return `<div class="card">...</div>`;
    }
}
```

**Usado en:** `docenteView`, `estudianteView`, `orientacionView`, `coordinacionView`, `adminView`.

---

## renderTablaAsistencia(alumnos)

Genera la tabla de pase de lista con un selector de estado por fila:

```js
export function renderTablaAsistencia(alumnos) {
    let html = `<table class="web-table">
        <thead><tr><th>Estudiante</th><th>Asistencia</th></tr></thead>
        <tbody>`;
    alumnos.forEach(a => {
        html += `<tr class="d-row" data-id="${s(a.id)}" data-name="${s(a.nombre)}">
                    <td>${s(a.nombre)}</td>
                    <td><select class="d-val">
                        <option value="P">Presente</option>
                        <option value="A">Ausente</option>
                        <option value="E">Excusa</option>
                    </select></td>
                 </tr>`;
    });
    return html + `</tbody></table>`;
}
```

Las clases `d-row` y `d-val` son selectores que usa `docenteView.js` para recoger los datos al guardar:
```js
document.querySelectorAll('.d-row').forEach(r => {
    payload.push({
        idEstudiante: r.dataset.id,
        estado: r.querySelector('.d-val').value,
        // ...
    });
});
```

---

## renderTablaNotas(alumnos)

Similar a `renderTablaAsistencia` pero con un input numérico por fila:

```js
export function renderTablaNotas(alumnos) {
    let html = `<table class="web-table">
        <thead><tr><th>Estudiante</th><th>Nota</th></tr></thead><tbody>`;
    alumnos.forEach(a => {
        html += `<tr class="d-row" data-id="${s(a.id)}">
                    <td>${s(a.nombre)}</td>
                    <td><input type="number" class="d-val"></td>
                 </tr>`;
    });
    return html + `</tbody></table>`;
}
```

---

## renderTareas(tareas)

Divide las tareas en dos secciones: pendientes e historial/completadas:

```js
export function renderTareas(tareas) {
    const hoy      = new Date(); hoy.setHours(0,0,0,0);
    const pendientes = tareas.filter(t => !t.completada && new Date(t.fecha) >= hoy);
    const historial  = tareas.filter(t => t.completada || new Date(t.fecha) < hoy);
    // ...
}
```

Una tarea va al historial si está marcada como completada O si su fecha límite ya pasó.

---

## renderHorarioTable(data)

Genera una tabla de horario con columnas por día de la semana:

```js
export function renderHorarioTable(data) {
    let h = `<table class="web-table">
        <thead><tr>
            <th>Hora</th><th>Lunes</th><th>Martes</th>
            <th>Miércoles</th><th>Jueves</th><th>Viernes</th>
        </tr></thead><tbody>`;
    data.forEach(r => {
        h += `<tr>
            <td>${s(r.hora)}</td><td>${s(r.lunes)}</td>
            <td>${s(r.martes)}</td><td>${s(r.miercoles)}</td>
            <td>${s(r.jueves)}</td><td>${s(r.viernes)}</td>
        </tr>`;
    });
    return h + '</tbody></table>';
}
```

---

## renderExcusas(excusas)

Divide las excusas en activas e inactivas según la fecha actual:

```js
export function renderExcusas(excusas) {
    const hoy      = new Date(); hoy.setHours(0,0,0,0);
    const activas   = excusas.filter(e => new Date(e.hasta) >= hoy);
    const inactivas = excusas.filter(e => new Date(e.hasta) < hoy);
    // ...
}
```

Las excusas activas se muestran con color verde, las del historial con opacidad reducida.

---

## renderListado(alumnos)

Genera una tabla imprimible con número, nombre y espacio para firma:

```js
export function renderListado(alumnos) {
    return `
        <button onclick="window.print()" class="btn-primary no-print">IMPRIMIR</button>
        <table class="hoja-cuadriculada">
            <thead><tr><th>#</th><th>Nombre</th><th>Firma</th></tr></thead>
            <tbody>
                ${alumnos.map((a, i) =>
                    `<tr><td>${i+1}</td><td>${s(a.nombre)}</td><td></td></tr>`
                ).join('')}
            </tbody>
        </table>`;
}
```

La clase `no-print` oculta el botón al imprimir. La clase `hoja-cuadriculada` aplica el estilo de papel cuadriculado del CSS.

---

## renderHistorial(datos, diasDelMes)

Genera la tabla de historial mensual con una columna por día del mes:

```js
export function renderHistorial(datos, diasDelMes) {
    // Agrupar por estudiante
    let reporte = {};
    datos.forEach(r => {
        if (!reporte[r.id_estudiante])
            reporte[r.id_estudiante] = { nombre: r.nombre, dias: {} };
        reporte[r.id_estudiante].dias[r.dia] = r.estado;
    });
    // Generar tabla con colores por estado
    // P = verde, A = rojo, E = naranja
}
```

`diasDelMes` se calcula en `docenteView.js`:
```js
const diasDelMes = new Date(anio, parseInt(mes) + 1, 0).getDate();
```

---

## renderReporteNotas(estudiantes, colsArray, materiaNombre)

Genera la tabla de reporte de calificaciones para imprimir, con una columna por actividad:

- `estudiantes` — objeto con `{ id: { nombre, notas: { actividad: nota } } }`
- `colsArray` — array de nombres de actividades ordenadas
- `materiaNombre` — nombre del módulo/materia

Los estudiantes se ordenan alfabéticamente antes de renderizar.

---

## filtrarTabla(tableId, colIndex, val)

Filtra las filas de una tabla por el texto de una columna específica:

```js
export function filtrarTabla(tableId, colIndex, val) {
    const filter = val.toUpperCase();
    const rows   = document.getElementById(tableId).getElementsByTagName('tr');
    for (let i = 1; i < rows.length; i++) {
        const td  = rows[i].getElementsByTagName('td')[colIndex];
        const txt = td?.textContent || td?.innerText || '';
        rows[i].style.display = txt.toUpperCase().includes(filter) ? '' : 'none';
    }
}
```

Se expone en `window.ui` porque los selects generados dinámicamente en HTML usan `onchange`:
```js
window.ui = { filtrarTabla: ui.filtrarTabla };
```

```html
<select onchange="window.ui.filtrarTabla('t-asist', 1, this.value)">
```

Esta es la única función que vive en `window` — todo lo demás usa `addEventListener`.