# Convenciones de Código

## Nomenclatura

### Archivos
- `camelCase` para archivos JavaScript: `docenteView.js`, `adminView.js`
- `kebab-case` para archivos CSS: `styles.css`
- Nombres descriptivos que indiquen el rol o responsabilidad

### Funciones
- `camelCase` para todas las funciones
- Verbos descriptivos: `cargarAlumnos`, `guardarAsistencia`, `renderTabla`
- Funciones internas (no exportadas) en minúscula: `cargarAlumnos`, `buscar`
- Funciones exportadas explícitas: `export async function loadDocenteView`

### Variables
- `camelCase`: `idCurso`, `nombreAsig`, `btnRegistrar`
- Constantes globales en `UPPER_SNAKE_CASE`: `ALLOWED_ORIGINS`, `NAV_ITEMS`
- Prefijo `_` para variables privadas de módulo: `_pagina`, `_buscar`, `_onUnauthorized`

### IDs del DOM
- `kebab-case` con prefijo por contexto:
  - `d-` para elementos del módulo docente: `d-curso`, `d-fecha`, `d-area`
  - `p-` para elementos del formulario de pases: `p-id`, `p-nom`, `p-cedula`
  - `o-` para orientación: `o-bus-id`, `o-res`
  - `h-` para historial: `h-curso`, `h-mes`
  - `m-` para el modal de admin: `m-id`, `m-nombre`
  - `adm-` para el panel de admin: `adm-tabla`, `adm-buscar`
  - `c-` para coordinación: `c-doc-id`, `c-hor-res`
  - `btn-` para botones de acción: `btn-pase`, `btn-buscar`, `btn-historial`

---

## Estructura de una vista

Toda vista en un módulo sigue esta estructura:

```js
} else if (view === 'nombre-vista') {
    // 1. Construir el HTML del esqueleto de la vista
    content.innerHTML = `
        <div class="card">
            <h3>Título de la Vista</h3>
            <!-- controles -->
            <div id="area-resultado"></div>
        </div>`;

    // 2. Inicializar valores por defecto (fechas, etc.)
    document.getElementById('mi-input').value = valorInicial;

    // 3. Registrar event listeners
    on('btn-accion', 'click', miFuncion);
    on('mi-input',   'keydown', e => { if (e.key === 'Enter') miFuncion(); });
}
```

---

## El helper on()

Siempre usar `on()` en lugar de `document.getElementById().addEventListener()`:

```js
// ✅ Correcto
on('btn-guardar', 'click', guardar);

// ❌ Más verboso, innecesario
document.getElementById('btn-guardar').addEventListener('click', guardar);
```

`on()` es null-safe — si el elemento no existe, no lanza error. Esto evita crashes si el HTML cambia.

---

## Manejo de errores en vistas

```js
// ✅ Patrón correcto
const res = await api.getAlumnos(idCurso);
if (!data || !Array.isArray(data) || data.length === 0) {
    div.innerHTML = '<p>No hay alumnos en este curso.</p>';
    return;
}
// usar data

// ✅ Para errores de API
if (!res?.success) {
    ui.toast(res?.msg || 'Error al cargar', 'error');
    return;
}
```

Siempre verificar `res?.success` con optional chaining. Si `res` es `null` (error de red), `res?.success` es `undefined` (falsy) sin lanzar TypeError.

---

## Toasts de feedback

Para feedback al usuario, siempre usar `ui.toast()`:

```js
// Éxito (verde)
ui.toast('Asistencia guardada');

// Error (rojo)
ui.toast('Error al guardar', 'error');

// Con mensaje del backend
ui.toast(res?.msg || 'Error al guardar', 'error');
```

No usar `alert()` ni `console.log()` para mensajes al usuario.

---

## Delegación de eventos en tablas

Para tablas con múltiples botones de acción, siempre usar delegación de eventos:

```js
// ✅ Correcto — un solo listener en la tabla
document.getElementById('mi-tabla').addEventListener('click', async (e) => {
    const btn = e.target.closest('button[data-accion]');
    if (!btn) return;
    const { accion, id } = btn.dataset;
    // manejar accion
});

// ❌ Incorrecto — N listeners, se rompen al re-renderizar
document.querySelectorAll('.btn-accion').forEach(btn => {
    btn.addEventListener('click', () => { /* ... */ });
});
```

La delegación también funciona correctamente cuando la tabla se re-renderiza (los listeners en elementos individuales se perderían).

---

## Confirmaciones antes de acciones destructivas

Cualquier acción que borre o desactive datos debe pedir confirmación:

```js
if (!confirm(`¿Seguro que quieres eliminar a ${nombre}? Esta acción no se puede deshacer.`)) return;
```

El mensaje debe ser específico — incluir el nombre del elemento afectado.

---

## Sanitización en HTML generado

Regla sin excepciones: todo dato externo (del backend, del usuario) que se inyecte en `innerHTML` debe pasar por `s()`:

```js
// Datos del backend
html += `<td>${s(r.nombre)}</td>`;

// Datos que el usuario ingresó y volvieron del backend
html += `<td>${s(alumno.descripcion)}</td>`;
```

La única excepción son valores numéricos simples donde XSS no es posible:
```js
html += `<td>${i + 1}</td>`; // número puro, no necesita s()
```

---

## Importaciones

Cada módulo importa solo lo que usa:

```js
import { store } from './store.js';
import * as api  from './api.js';
import * as ui   from './ui.js';
```

No importar el módulo completo si solo se necesita una función:
```js
// ✅ Si solo se necesita store
import { store } from './store.js';

// Solo si se necesitan muchas funciones de api
import * as api from './api.js';
```