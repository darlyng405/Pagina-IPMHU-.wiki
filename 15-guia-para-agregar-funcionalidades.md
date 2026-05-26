# Guía para Agregar Funcionalidades

## Cómo agregar una vista nueva a un rol existente

**Ejemplo:** Agregar una vista `'estadisticas'` al rol Docente.

### Paso 1 — Agregar el ítem al sidebar

En `app.js`, en el objeto `NAV_ITEMS`:

```js
Docente: [
    ['asistencia',    'Asistencia'],
    // ...
    ['estadisticas',  'Estadísticas'],  // ← agregar aquí
],
```

### Paso 2 — Implementar la vista en el módulo del rol

En `docenteView.js`, dentro de `loadDocenteView()`:

```js
} else if (view === 'estadisticas') {
    content.innerHTML = `
        <div class="card">
            <h3>Estadísticas</h3>
            <select id="d-curso-est">
                <option value="">-- Seleccione Curso --</option>${cursosOpts}
            </select>
            <div id="est-area" style="margin-top:20px;"></div>
        </div>`;
    on('d-curso-est', 'change', e => cargarEstadisticas(e.target.value));
}
```

### Paso 3 — Implementar la función de carga

```js
async function cargarEstadisticas(idCurso) {
    if (!idCurso) return;
    const div = document.getElementById('est-area');
    div.innerHTML = 'Cargando...';
    const res = await api.getEstadisticas(idCurso);
    if (!res?.success) { div.innerHTML = 'Error al cargar.'; return; }
    div.innerHTML = renderEstadisticas(res.data);
}
```

### Paso 4 — Agregar el endpoint en api.js

```js
export async function getEstadisticas(idCurso) {
    return await authFetch(`/getEstadisticas?curso=${idCurso}`);
}
```

### Paso 5 — Si el Admin también necesita esta vista

En `app.js`, en el bloque del Admin dentro de `navigate()`:

```js
if (role === 'Admin') {
    // ...
    else if (['asistencia','calificaciones','reportes','excusas','listados',
              'tareas','historial','reporteNotas','estadisticas'].includes(view))  // ← agregar
        loadDocenteView(view, ctx());
}
```

Y en `NAV_ITEMS.Admin`:
```js
Admin: [
    // ...
    ['estadisticas', 'Estadísticas'],
],
```

---

## Cómo agregar un endpoint a api.js

### GET con parámetros
```js
export async function miEndpoint(param1, param2) {
    return await authFetch(`/miRuta?param1=${param1}&param2=${encodeURIComponent(param2)}`);
}
```

### POST con body JSON
```js
export async function guardarAlgo(payload) {
    return await authFetch('/miRuta', {
        method: 'POST',
        body: JSON.stringify(payload),
    });
}
```

### PUT (editar)
```js
export async function editarAlgo(id, payload) {
    return await authFetch(`/miRuta/${id}`, {
        method: 'PUT',
        body: JSON.stringify(payload),
    });
}
```

### DELETE
```js
export async function eliminarAlgo(id) {
    return await authFetch(`/miRuta/${id}`, { method: 'DELETE' });
}
```

### Respuesta binaria (PDF, imagen)
```js
export async function descargarArchivo(id) {
    try {
        const res = await fetch(`${API_BASE}/miRuta/${id}`, {
            headers: { Authorization: `Bearer ${AUTH_TOKEN}` },
        });
        if (!res.ok) return null;
        return await res.blob();
    } catch (err) {
        console.error('Error al descargar:', err);
        return null;
    }
}
```

---

## Cómo agregar un rol nuevo

**Ejemplo:** Agregar el rol `'Secretaria'`.

### 1. Crear el módulo de vista

Crear `js/secretariaView.js` siguiendo el patrón de los otros módulos:

```js
import { store } from './store.js';
import * as api  from './api.js';
import * as ui   from './ui.js';

export function loadSecretariaView(view, { setActiveNav, on }) {
    setActiveNav(view);
    const content = document.getElementById('content-area');

    if (view === 'miVista') {
        // implementar
    }
}
```

### 2. Importar en app.js

```js
import { loadSecretariaView } from './secretariaView.js';
```

### 3. Agregar ítems al sidebar

```js
const NAV_ITEMS = {
    // ...
    Secretaria: [
        ['solicitudes', 'Solicitudes'],
        ['historial',   'Historial'],
        ['perfil',      'Mi Perfil'],
    ],
};
```

### 4. Agregar al router

```js
function navigate(view) {
    const role = store.get('role');
    // ...
    else if (role === 'Secretaria') loadSecretariaView(view, ctx());
}
```

### 5. Agregar vista inicial en setupUI()

```js
function setupUI() {
    // ...
    else if (role === 'Secretaria') navigate('solicitudes');
}
```

---

## Cómo agregar una función de render a ui.js

```js
// 1. Definir la función con s() en todos los datos externos
export function renderMiComponente(datos) {
    let html = `<div class="mi-componente">`;
    datos.forEach(item => {
        html += `
            <div class="item">
                <span>${s(item.nombre)}</span>
                <span>${s(item.valor)}</span>
            </div>`;
    });
    return html + `</div>`;
}
```

```js
// 2. Importar y usar en el módulo de vista
import * as ui from './ui.js';
div.innerHTML = ui.renderMiComponente(res.data);
```

---

## Cómo agregar un filtro de tabla

```js
// En la vista, agregar el select con onchange:
`<select onchange="window.ui.filtrarTabla('mi-tabla', 2, this.value)">
    <option value="">Todos</option>
    ${opciones.map(o => `<option>${s(o)}</option>`).join('')}
</select>`

// El segundo argumento es el índice de la columna a filtrar (0-based)
// 'mi-tabla' es el id del elemento <table>
```

---

## Checklist para una funcionalidad nueva

- [ ] ¿Se agregó la vista al `NAV_ITEMS` del rol correspondiente?
- [ ] ¿Se implementó la vista en el módulo de vista del rol?
- [ ] ¿Se agregó el endpoint en `api.js`?
- [ ] ¿Todos los datos del backend pasan por `s()` al inyectarse en HTML?
- [ ] ¿Las acciones destructivas tienen confirmación?
- [ ] ¿Se manejan los casos de error y lista vacía?
- [ ] ¿Si el Admin también necesita esta vista, se agregó al router y NAV_ITEMS del Admin?
- [ ] ¿Se probó en móvil (sidebar, formularios)?