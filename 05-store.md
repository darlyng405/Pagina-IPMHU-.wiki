<html><head></head><body><h1>Store</h1>
<h2>¿Qué es el store?</h2>
<p><code>store.js</code> es el gestor de estado global del frontend. Guarda en memoria los tres datos fundamentales de la sesión activa:</p>
<ul>
<li><code>user</code> — objeto con los datos del usuario autenticado</li>
<li><code>token</code> — el JWT firmado por el backend</li>
<li><code>role</code> — el rol del usuario (<code>'Docente'</code>, <code>'Estudiante'</code>, etc.)</li>
</ul>
<hr>
<h2>Implementación</h2>
<p>El store implementa un patrón observador (pub/sub) simple:</p>
<pre><code class="language-js">const _state     = {};
const _listeners = {};

export const store = {
    get(key) {
        return _state[key];
    },

    set(key, value) {
        _state[key] = value;
        (_listeners[key] || []).forEach(fn =&gt; fn(value));
    },

    on(key, fn) {
        if (!_listeners[key]) _listeners[key] = [];
        _listeners[key].push(fn);
    },

    reset() {
        Object.keys(_state).forEach(k =&gt; delete _state[k]);
        // notificar a suscriptores con null
        Object.keys(_listeners).forEach(k =&gt;
            (_listeners[k] || []).forEach(fn =&gt; fn(null))
        );
    }
};
</code></pre>
<hr>
<h2>Suscripciones activas</h2>
<p>En <code>app.js</code> se registran dos suscripciones al arrancar:</p>
<pre><code class="language-js">store.on('token', (token) =&gt; api.setToken(token));
store.on('role',  (role)  =&gt; { if (role) renderSidebar(); });
</code></pre>
<p><strong>Suscripción al token:</strong> Cada vez que el token cambia (login o logout), <code>api.js</code> se actualiza automáticamente. No hay que llamar a <code>api.setToken()</code> manualmente en ningún otro lugar.</p>
<p><strong>Suscripción al rol:</strong> Cuando el rol se establece después del login, el sidebar se regenera automáticamente con los ítems correctos para ese rol.</p>
<hr>
<h2>Datos del usuario</h2>
<p>El objeto <code>user</code> que devuelve el backend y se guarda en el store tiene esta forma según el rol:</p>
<p><strong>Docente / Admin:</strong></p>
<pre><code class="language-json">{
    "id_usuario": "DOC-001",
    "nombre_completo": "María González",
    "rol": "Docente",
    "cursos": [
        { "id": "4A-MAT", "nombre": "4to A — Matemáticas" },
        { "id": "5B-MAT", "nombre": "5to B — Matemáticas" }
    ],
    "cedula": "402-1234567-8",
    "telefono": "809-555-0001",
    "email": "mgonzalez@ipmhu.edu.do"
}
</code></pre>
<p><strong>Estudiante:</strong></p>
<pre><code class="language-json">{
    "id_usuario": "EST-042",
    "nombre_completo": "Pedro Ramírez",
    "rol": "Estudiante",
    "curso": "4to A",
    "cursoId": "4A",
    "id_sistema": "2024-042",
    "nombre_padre": "Carlos Ramírez",
    "tel_padre": "809-555-0002",
    "nombre_madre": "Ana Ramírez",
    "tel_madre": "809-555-0003"
}
</code></pre>
<hr>
<h2>Acceso al store desde los módulos de vista</h2>
<p>Todos los módulos importan el store directamente:</p>
<pre><code class="language-js">import { store } from './store.js';

// Leer datos
const user = store.get('user');
const role = store.get('role');

// El nombre del usuario logueado (para el formulario de pases)
const nombre = user.nombreCompleto || user.nombre;
</code></pre>
<hr>
<h2>Por qué no localStorage</h2>

Característica | localStorage | Store en memoria
-- | -- | --
Persiste al recargar | ✅ Sí | ❌ No
Persiste al cerrar pestaña | ✅ Sí | ❌ No
Accesible por XSS | ✅ Sí (riesgo) | ❌ No (seguro)
Requiere serialización | ✅ JSON.stringify | ❌ No
Reactivo | ❌ No | ✅ Sí


<p>Para un sistema escolar, que la sesión no persista al cerrar el navegador es el comportamiento correcto y más seguro. Un docente que deja su computadora abierta no deja la sesión accesible indefinidamente.</p>
<hr>
<h2>reset()</h2>
<p><code>store.reset()</code> se llama al hacer logout y limpia todo el estado:</p>
<pre><code class="language-js">function logout() {
    store.reset();
    // ...
}
</code></pre>
<p>Al limpiar el token con <code>null</code>, el suscriptor de <code>api.js</code> recibe <code>null</code> y establece <code>AUTH_TOKEN = null</code>. Cualquier request posterior enviará <code>Authorization: Bearer null</code> y el backend lo rechazará con 401.</p></body></html>