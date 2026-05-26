# coordinacionView.js — Módulo del Rol Coordinación

## Responsabilidad

`coordinacionView.js` maneja las vistas del rol Coordinación. Es el módulo más pequeño del sistema — la coordinación tiene acceso de solo lectura a horarios y auditoría de asistencia.

---

## Vistas implementadas

### `horarios` — Consultar Horarios

Permite buscar horarios de dos maneras:
- **Por Docente** — ingresar el ID del docente
- **Por Curso** — ingresar el ID del curso

Ambas búsquedas usan el mismo endpoint `api.getHorario(id, tipo)` con diferente tipo:

```js
async function verHorario(tipo) {
    const id  = document.getElementById(
        tipo === 'docente' ? 'c-doc-id' : 'c-cur-id'
    ).value;
    const res = await api.getHorario(id, tipo);
    if (res?.success && res.data.length)
        div.innerHTML = ui.renderHorarioTable(res.data);
    else
        div.innerHTML = 'No se encontró horario.';
}
```

---

### `auditoria` — Auditoría de Asistencia

Ejecuta la auditoría del día actual con un botón. El backend devuelve la lista de docentes que no han pasado lista hoy.

**Si todos pasaron lista:**
```html
<div style="background:#d4edda;color:#155724;">
    ✅ Todos los docentes han pasado lista hoy.
</div>
```

**Si hay pendientes:**
Tabla con docente, curso, hora y estado "Pendiente" en rojo.

```js
async function auditar() {
    const res = await api.getAuditoriaAsistencia();
    if (!res?.success) { div.innerHTML = 'Error al realizar auditoría.'; return; }
    if (!res.data.length) {
        div.innerHTML = `<div style="...">✅ Todos los docentes han pasado lista hoy.</div>`;
        return;
    }
    // tabla de pendientes
}
```

---

### `perfil`
```js
content.innerHTML = ui.renderPerfil(store.get('user'));
```