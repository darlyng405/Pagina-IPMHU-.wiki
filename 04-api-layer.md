# API Layer

## Responsabilidad de api.js

`api.js` es el único archivo del frontend que se comunica con el backend. Ningún otro módulo hace `fetch` directamente. Toda comunicación con el servidor pasa por aquí.

Esto centraliza:
- La URL base del backend
- El token de autenticación
- El manejo de errores HTTP
- El callback de sesión expirada

---

## Configuración base

```js
let API_BASE  = 'https://sia-ipmhu.onrender.com/api';
let AUTH_TOKEN = null;

export function setToken(token) {
    AUTH_TOKEN = token;
}

export function onUnauthorized(fn) {
    _onUnauthorized = fn;
}
```

`setToken()` se llama automáticamente cuando el token cambia en el store:
```js
store.on('token', (token) => api.setToken(token));
```

---

## authFetch()

La función central de toda la capa API:

```js
async function authFetch(path, options = {}) {
    try {
        const res = await fetch(`${API_BASE}${path}`, {
            ...options,
            headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${AUTH_TOKEN}`,
                ...(options.headers || {}),
            },
        });

        if (res.status === 401) {
            _onUnauthorized?.();
            return null;
        }

        const data = await res.json();
        data._status = res.status;
        return data;

    } catch (err) {
        console.error('API error:', err);
        return null;
    }
}
```

**Lo que hace:**
1. Agrega automáticamente `Content-Type` y `Authorization` a todos los requests
2. Si recibe 401, dispara el logout automático via `_onUnauthorized`
3. Parsea el JSON de respuesta y agrega `_status` con el código HTTP
4. Si hay error de red, devuelve `null` en lugar de lanzar una excepción

**El `_status` en la respuesta** permite que los módulos de vista distingan entre tipos de error:
```js
if (res?._status === 404) {
    ui.toast('Estudiante no encontrado', 'error');
} else if (!res?.success) {
    ui.toast('Error al buscar', 'error');
}
```

---

## Convención de respuestas del backend

Todos los endpoints del backend siguen la misma estructura:

```json
// Éxito
{ "success": true, "data": [...] }

// Error
{ "success": false, "msg": "Descripción del error" }
```

Los módulos de vista siempre verifican `res?.success` antes de usar los datos:
```js
const res = await api.getAlumnos(idCurso);
if (!res?.success) {
    div.innerHTML = '<p>Error al cargar alumnos.</p>';
    return;
}
// usar res.data
```

---

## Endpoints implementados

### Autenticación
```js
export async function login(usuario, password)
// POST /login — público, sin token
```

### Docente
```js
export async function getAlumnos(idCurso)
// GET /getAlumnos?curso=X

export async function guardarAsistencia(payload)
// POST /guardarAsistencia — body: { datos: [...] }

export async function guardarMasivo(payload)
// POST /guardarMasivo — body: { datos: [...] }

export async function guardarReporte(payload)
// POST /guardarReporte — body: { datos: { idEstudiante, idCurso, tipo, descripcion } }

export async function getExcusas(idCurso)
// GET /getExcusas?curso=X

export async function guardarTarea(payload)
// POST /guardarTarea — body: { idCurso, titulo, descripcion, fecha, completada }

export async function getTareasDocente(idCurso)
// GET /getTareasDocente?curso=X

export async function manageTarea(id, accion)
// POST /manageTarea — body: { id, accion } — accion: 'toggle' | 'delete'

export async function getHistorial(idCurso, mes, anio)
// GET /getHistorial?curso=X&mes=Y&anio=Z

export async function getReporteNotas(idCurso, periodo, filtro)
// GET /getReporteNotas?curso=X&periodo=Y&filtro=Z

export async function calcularPromedios(idCurso, periodo)
// GET /calcularPromedios?curso=X&periodo=Y
```

### Estudiante
```js
export async function getStudentGradesDetail()
// GET /getStudentGradesDetail — el ID viene del token

export async function getStudentGradesP()
// GET /getStudentGradesP

export async function getStudentGradesRA()
// GET /getStudentGradesRA

export async function getStudentAttendance()
// GET /getStudentAttendance

export async function getStudentExcuses()
// GET /getStudentExcuses

export async function getTareasEstudiante()
// GET /getTareasEstudiante

export async function getStudentReports()
// GET /getStudentReports
```

### Orientación
```js
export async function buscarEstudiante(id)
// GET /buscarEstudiante?id=X

export async function guardarExcusa(payload)
// POST /excusa

export async function guardarPase(payload)
// POST /pase — devuelve { success: true, id: N }

export async function getPasePdf(id)
// GET /pase/:id/pdf — devuelve Blob (PDF binario)
```

### Coordinación
```js
export async function getHorario(id, tipo)
// GET /getHorario?id=X&tipo=docente|curso

export async function getAuditoriaAsistencia()
// GET /getAuditoriaAsistencia
```

### Admin
```js
export async function adminGetUsuarios({ buscar, rol, pagina, porPagina })
// GET /adminGetUsuarios?buscar=X&rol=Y&pagina=Z&porPagina=W

export async function adminGetUsuario(id)
// GET /adminGetUsuario?id=X

export async function adminCrearUsuario(payload)
// POST /adminCrearUsuario

export async function adminEditarUsuario(id, payload)
// PUT /adminEditarUsuario/:id

export async function adminToggleActivo(id)
// POST /adminToggleActivo — body: { id }

export async function adminEliminarUsuario(id)
// DELETE /adminEliminarUsuario/:id

export async function adminGetCursos()
// GET /adminGetCursos
```

### Contraseña
```js
export async function cambiarPassword(actual, nueva)
// POST /cambiarPassword — el ID viene del token
```

---

## Manejo de respuestas binarias (PDF)

El endpoint de PDF devuelve bytes, no JSON. Por eso `getPasePdf` no usa `authFetch`:

```js
export async function getPasePdf(id) {
    try {
        const res = await fetch(`${API_BASE}/pase/${id}/pdf`, {
            headers: { Authorization: `Bearer ${AUTH_TOKEN}` },
        });
        if (!res.ok) return null;
        return await res.blob();
    } catch (err) {
        console.error('Error al obtener PDF del pase:', err);
        return null;
    }
}
```

Devuelve un `Blob` que el módulo de vista convierte en URL de descarga:

```js
const blob = await api.getPasePdf(paseId);
const url  = URL.createObjectURL(blob);
const a    = document.createElement('a');
a.href     = url;
a.download = `pase-000047.pdf`;
a.click();
URL.revokeObjectURL(url); // limpiar memoria
```

---

## Cómo agregar un nuevo endpoint

1. Agregar la función en `api.js` siguiendo el patrón:
```js
export async function miNuevoEndpoint(param) {
    return await authFetch(`/miRuta?param=${param}`);
}
```

2. Si es un POST/PUT:
```js
export async function guardarAlgo(payload) {
    return await authFetch('/miRuta', {
        method: 'POST',
        body: JSON.stringify(payload),
    });
}
```

3. Importar y usar en el módulo de vista correspondiente:
```js
import * as api from './api.js';
const res = await api.miNuevoEndpoint(valor);
```