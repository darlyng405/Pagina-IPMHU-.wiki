# Autenticación y Sesión

## Flujo completo de login

```
Usuario ingresa credenciales
        ↓
handleLogin() en app.js
        ↓
api.login(usuario, password)
        ↓
POST /api/login → Backend
        ↓
Backend verifica credenciales con bcrypt
Backend firma JWT con { id, rol, nombreCompleto, cursos }
        ↓
{ success: true, token: "eyJ...", user: { ... } }
        ↓
store.set('user', data.user)
store.set('token', data.token)   → api.setToken(token) automático
store.set('role', data.user.rol) → renderSidebar() automático
        ↓
setupUI() → oculta login, muestra app, navega a vista inicial
```

---

## handleLogin()

```js
async function handleLogin() {
    const u   = document.getElementById('login-user').value.trim();
    const p   = document.getElementById('login-pass').value;
    const msg = document.getElementById('login-msg');
    const btn = document.getElementById('btn-login');

    if (!u || !p) { msg.innerText = 'Ingrese usuario y contraseña'; return; }
    msg.innerText = 'Verificando...';
    btn.disabled  = true;

    const data = await api.login(u, p);
    // ...
}
```

**Validaciones antes del request:**
- Ambos campos deben estar llenos
- El botón se deshabilita para evitar doble envío
- Se muestra "Verificando..." como feedback inmediato

---

## Rate limiting en el login

Si el backend devuelve status 429 (demasiados intentos), se activa un contador regresivo en la UI:

```js
if (data?._status === 429) {
    let restantes = data.retryafter ?? 900;
    const iv = setInterval(() => {
        restantes--;
        msg.innerText = `Demasiados intentos. Reintentá en ${Math.ceil(restantes / 60)} min. (${restantes}s)`;
        if (restantes <= 0) {
            clearInterval(iv);
            btn.disabled  = false;
            msg.innerText = 'Podés intentar de nuevo.';
        }
    }, 1000);
}
```

El backend permite **5 intentos por IP cada 15 minutos**. El contador muestra el tiempo restante en tiempo real sin recargar la página.

---

## El token JWT

El token que devuelve el backend es un JWT firmado que contiene:

```json
{
  "id": "EST-001",
  "rol": "Estudiante",
  "nombreCompleto": "Juan Pérez",
  "cursos": [],
  "iat": 1234567890,
  "exp": 1234596690
}
```

**Duración:** 8 horas desde el momento del login.

**Cómo se usa:** Se envía en el header `Authorization: Bearer <token>` en cada request protegido. El backend lo valida en el middleware `verifyToken` antes de ejecutar cualquier ruta privada.

---

## Por qué el token vive en memoria (no en localStorage)

El token se guarda en `store.js` — un objeto JavaScript en memoria — y no en `localStorage` ni `sessionStorage`.

**Las razones:**

1. **`localStorage` es vulnerable a XSS.** Si un atacante logra ejecutar JavaScript en la página (a pesar de las protecciones), puede leer `localStorage.getItem('token')` y robar la sesión. Un token en memoria no es accesible desde scripts externos.

2. **La sesión expira naturalmente.** Al cerrar la pestaña o el navegador, la memoria se limpia y el token desaparece. El usuario debe hacer login nuevamente. Esto es el comportamiento correcto para un sistema escolar.

3. **El store es reactivo.** Cuando el token cambia, `api.js` se actualiza automáticamente via suscripción.

---

## El store reactivo

`store.js` implementa un patrón de observador simple:

```js
store.on('token', (token) => api.setToken(token));
store.on('role',  (role)  => { if (role) renderSidebar(); });
```

Cuando se llama a `store.set('token', value)`, todos los suscriptores del evento `'token'` son notificados automáticamente. Esto desacopla el login de la lógica de actualización de la API y el sidebar.

---

## Logout automático por token expirado

Si cualquier request al backend devuelve 401, el handler de `onUnauthorized` dispara el logout automáticamente:

```js
api.onUnauthorized(() => {
    logout();
    document.getElementById('login-msg').innerText = 'Tu sesión expiró. Vuelve a ingresar.';
});
```

El usuario ve la pantalla de login con el mensaje de sesión expirada. No es necesario que él haga nada — el sistema detecta el 401 y limpia el estado.

---

## setupUI()

Después de un login exitoso, `setupUI()` prepara la interfaz:

```js
function setupUI() {
    const user = store.get('user');
    const role = store.get('role');

    document.getElementById('login-overlay').classList.add('hidden');
    document.getElementById('app').classList.remove('hidden');
    document.getElementById('user-display').innerText = user.nombreCompleto || user.nombre || '';
    document.getElementById('role-display').innerText = role;

    if      (role === 'Admin')        navigate('usuarios');
    else if (role === 'Docente')      navigate('asistencia');
    else if (role === 'Orientacion')  navigate('bus');
    else if (role === 'Estudiante')   navigate('perfil');
    else if (role === 'Coordinacion') navigate('horarios');
}
```

Cada rol tiene una vista inicial diferente que tiene sentido para su flujo de trabajo:
- **Docente** → asistencia (lo primero que hace al llegar)
- **Estudiante** → perfil (ver su información)
- **Orientación** → buscador (su herramienta principal)
- **Coordinación** → horarios
- **Admin** → gestión de usuarios

---

## logout()

```js
function logout() {
    store.reset();
    document.getElementById('login-overlay').classList.remove('hidden');
    document.getElementById('app').classList.add('hidden');
    document.getElementById('login-user').value    = '';
    document.getElementById('login-pass').value    = '';
    document.getElementById('login-msg').innerText = '';
}
```

`store.reset()` limpia todo el estado — token, usuario, rol. Al limpiar el token, el suscriptor en `api.js` automáticamente establece `Authorization: null`, por lo que cualquier request posterior fallará correctamente.