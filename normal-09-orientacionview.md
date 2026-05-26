# orientacionView.js — Módulo del Rol Orientación

## Responsabilidad

`orientacionView.js` maneja las vistas del personal de orientación: búsqueda disciplinaria de estudiantes, pases de salida, registro de excusas y consulta de horarios.

---

## Vistas implementadas

### `bus` — Buscador y Consulta Disciplinaria

El buscador es la vista principal del rol. Permite buscar un estudiante por ID y ver:
- Nombre y curso
- Total de reportes de conducta
- Si tiene excusa activa y su detalle
- Historial completo de reportes (fecha, tipo, docente)
- Botones para ver sus notas (detalle, por periodo, por RA)

**Flujo de búsqueda:**
1. Orientador ingresa el ID del estudiante
2. Presiona CONSULTAR o Enter
3. `buscar()` llama a `api.buscarEstudiante(id)`
4. Se renderiza la tarjeta de información y el historial de reportes
5. Los botones de notas llaman a `verNotas(endpoint)` que carga las calificaciones en un área debajo

**Soporte para Enter:**
```js
on('o-bus-id', 'keydown', e => { if (e.key === 'Enter') buscar(); });
```

---

### `pas` — Pases de Salida

El formulario más completo del módulo. Ver [[Pases de Salida y PDF](https://claude.ai/chat/12-Pases-de-Salida-y-PDF)](12-Pases-de-Salida-y-PDF) para la documentación completa del flujo.

**Campos del formulario:**
- ID del estudiante + botón BUSCAR (autocompleta nombre y curso)
- Fecha (solo lectura — hoy automático)
- Hora de salida (precompletada con la hora actual)
- Motivo de salida (selector: Cita médica, Emergencia familiar, Diligencia personal, Otro)
- Descripción/detalle (opcional, máx. 500 chars)
- Nombre de quien retira
- Cédula/Pasaporte de quien retira (obligatorio)
- Parentesco/Relación (selector)
- Autorizado por (solo lectura — nombre del orientador logueado)

**Autocompletado del nombre del orientador:**
```js
const user = store.get('user');
// en el HTML:
`<input id="p-autoriza" value="${user.nombreCompleto || user.nombre}" readonly>`
```

---

### `exc` — Registrar Excusa

Formulario para registrar una excusa de un estudiante:
- ID del estudiante
- Fecha de inicio y fecha de fin
- Motivo (máx. 500 chars, validado en backend)

**Validación de fechas:**
```js
if (new Date(fInicio) > new Date(fFin)) {
    ui.toast('La fecha de inicio no puede ser mayor a la fecha fin', 'error');
    return;
}
```

**Autorizador:** Se toma automáticamente del store:
```js
autorizadoPor: user.nombreCompleto || user.nombre,
```

---

### `horario` — Consultar Horario de Curso

Campo de texto para ingresar el ID del curso y un botón para buscar. Útil cuando necesitan consultar el horario de un curso para coordinar una salida.

---

### `per` — Mi Perfil

```js
content.innerHTML = ui.renderPerfil(store.get('user'));
```

---

## verNotas(endpoint)

Carga las calificaciones del estudiante buscado en el área de notas dentro del resultado de búsqueda:

```js
async function verNotas(endpoint) {
    const fnMap = {
        getStudentGradesDetail: api.getStudentGradesDetail,
        getStudentGradesP:      api.getStudentGradesP,
        getStudentGradesRA:     api.getStudentGradesRA,
    };
    const res = await fnMap[endpoint]?.();
    // renderiza tabla genérica con las keys del primer objeto
}
```

La tabla se genera dinámicamente según las keys del primer objeto de la respuesta, sin asumir columnas fijas.

---

## datosPase()

Autocompleta el formulario de pase al buscar el estudiante:

```js
async function datosPase() {
    const id = document.getElementById('p-id').value.trim();
    if (!id) { ui.toast('Ingrese el ID del estudiante', 'error'); return; }
    const res = await api.buscarEstudiante(id);
    if (res?.success) {
        document.getElementById('p-nom').value = res.data.nombre;
        document.getElementById('p-cur').value = res.data.curso;
        ui.toast(`Estudiante encontrado: ${res.data.nombre}`);
    } else {
        ui.toast(res?._status === 404 ? 'Estudiante no encontrado' : 'Error al buscar', 'error');
        document.getElementById('p-nom').value = '';
        document.getElementById('p-cur').value = '';
    }
}
```

Si el estudiante no se encuentra, limpia los campos autocompletados para evitar que quede información de una búsqueda anterior.