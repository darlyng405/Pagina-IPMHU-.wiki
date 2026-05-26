<html><head></head><body><h1>adminView.js — Módulo del Rol Admin</h1>
<h2>Responsabilidad</h2>
<p><code>adminView.js</code> maneja la gestión completa de usuarios del sistema. El Admin también tiene acceso a todas las vistas de los demás roles (manejadas por sus respectivos módulos), pero <code>adminView.js</code> se encarga exclusivamente de la vista de usuarios.</p>
<hr>
<h2>Estado interno del módulo</h2>
<pre><code class="language-js">let _pagina = 1;
let _buscar = '';
let _rol    = '';
export let _cursos = [];
</code></pre>
<p>Estas variables mantienen el estado de los filtros de búsqueda y paginación entre renders. Son variables de módulo (no del store) porque solo son relevantes mientras el admin está en la vista de usuarios.</p>
<hr>
<h2>Vista <code>usuarios</code> — Gestión de Usuarios</h2>
<h3>Estructura de la vista</h3>
<pre><code>┌─────────────────────────────────────┐
│ Gestión de Usuarios    [+ Nuevo]    │
│─────────────────────────────────────│
│ [Buscar por nombre/ID] [Rol▼] [BUSCAR] │
│─────────────────────────────────────│
│ Tabla de usuarios con acciones      │
│─────────────────────────────────────│
│ [1] [2] [3] ... paginación          │
└─────────────────────────────────────┘
</code></pre>
<h3>Carga inicial</h3>
<p>Al entrar a la vista, se cargan los cursos disponibles (necesarios para el modal de crear/editar):</p>
<pre><code class="language-js">const resCursos = await api.adminGetCursos?.();
if (resCursos?.success) _cursos = resCursos.data;
</code></pre>
<p>Luego se llama a <code>cargarTabla()</code> con los filtros vacíos.</p>
<hr>
<h2>cargarTabla()</h2>
<p>Carga y renderiza la tabla de usuarios con los filtros actuales:</p>
<pre><code class="language-js">async function cargarTabla() {
    const res = await api.adminGetUsuarios({
        buscar: _buscar,
        rol:    _rol,
        pagina: _pagina,
    });
    // renderiza tabla + paginación
}
</code></pre>
<h3>Delegación de eventos en la tabla</h3>
<p>En lugar de agregar un listener por cada botón de la tabla, se usa delegación de eventos:</p>
<pre><code class="language-js">document.getElementById('tbl-usuarios').addEventListener('click', async (e) =&gt; {
    const btn = e.target.closest('button[data-accion]');
    if (!btn) return;
    const { accion, id } = btn.dataset;

    if (accion === 'editar')   abrirModal(id);
    if (accion === 'toggle')   { /* activar/desactivar */ }
    if (accion === 'eliminar') { /* eliminar con confirmación */ }
});
</code></pre>
<p>Este patrón es más eficiente que N listeners individuales y funciona correctamente cuando la tabla se re-renderiza.</p>
<h3>Paginación</h3>
<pre><code class="language-js">if (res.paginas &gt; 1) {
    for (let i = 1; i &lt;= res.paginas; i++) {
        const btn = document.createElement('button');
        btn.innerText = i;
        btn.addEventListener('click', () =&gt; { _pagina = i; cargarTabla(); });
        pag.appendChild(btn);
    }
}
</code></pre>
<p>El botón de la página activa recibe estilos diferentes para indicar la posición actual.</p>
<hr>
<h2>abrirModal(id)</h2>
<p>Abre el modal de creación o edición de usuario. Si <code>id</code> es <code>null</code>, es creación; si tiene valor, es edición.</p>
<p><strong>En modo edición:</strong> Carga los datos del usuario con <code>api.adminGetUsuario(id)</code> y pre-rellena todos los campos.</p>
<p><strong>En modo creación:</strong> Campos vacíos con valores por defecto (<code>rol: 'Docente'</code>).</p>
<h3>Campos del modal</h3>

Campo | Requerido | Notas
-- | -- | --
ID de Usuario | ✅ (creación) | No editable en modo edición
Nombre Completo | ✅ | Máx. 200 chars
Rol | ✅ | Selector: Docente, Estudiante, Orientacion, Coordinacion, Admin
Curso | ❌ | Solo relevante para Docente y Estudiante
Cédula | ❌ | Máx. 30 chars
Teléfono | ❌ | Máx. 20 chars
Email | ❌ | Máx. 200 chars
Contraseña | ✅ (creación) | Opcional en edición — vacío = no cambiar


<h3>Cierre del modal</h3>
<p>El modal se puede cerrar con:</p>
<ul>
<li>El botón ✕</li>
<li>El botón Cancelar</li>
</ul>
<p>Ambos simplemente agregan la clase <code>hidden</code> al contenedor del modal.</p>
<hr>
<h2>guardarUsuario(id)</h2>
<pre><code class="language-js">async function guardarUsuario(id = null) {
    const payload = {
        id:       document.getElementById('m-id').value.trim(),
        nombre:   document.getElementById('m-nombre').value.trim(),
        // ...
    };

    if (!payload.nombre) { ui.toast('El nombre es obligatorio', 'error'); return; }
    if (!id &amp;&amp; !payload.password) {
        ui.toast('La contraseña es obligatoria para usuarios nuevos', 'error');
        return;
    }

    const res = id
        ? await api.adminEditarUsuario(id, payload)
        : await api.adminCrearUsuario(payload);

    if (res?.success) {
        ui.toast(res.msg);
        document.getElementById('adm-modal').classList.add('hidden');
        cargarTabla(); // refresca la tabla
    }
}
</code></pre>
<hr>
<h2>Acciones sobre usuarios</h2>
<h3>Activar/Desactivar</h3>
<pre><code class="language-js">const r = await api.adminToggleActivo(id);
r?.success ? (ui.toast(r.msg), cargarTabla()) : ui.toast(r?.msg || 'Error', 'error');
</code></pre>
<h3>Eliminar</h3>
<p>Pide confirmación con el nombre del usuario antes de ejecutar:</p>
<pre><code class="language-js">if (!confirm(`¿Seguro que quieres ELIMINAR permanentemente a ${user?.nombre}? Esta acción no se puede deshacer.`)) return;
</code></pre>
<p>La eliminación es permanente — no hay papelera de reciclaje. Para deshabilitar temporalmente un usuario, usar Desactivar.</p></body></html>