<html><head></head><body><h1>Router y Navegación</h1>
<h2>Cómo funciona el router</h2>
<p>El SIA no usa un router de terceros. El sistema de navegación es una función <code>navigate(view)</code> en <code>app.js</code> que determina qué módulo de vista cargar según el rol del usuario autenticado:</p>
<pre><code class="language-js">function navigate(view) {
    const role = store.get('role');

    if (role === 'Admin') {
        if (['usuarios', 'perfil'].includes(view))
            loadAdminView(view, ctx());
        else if (['asistencia','calificaciones','reportes','excusas','listados','tareas','historial','reporteNotas'].includes(view))
            loadDocenteView(view, ctx());
        else if (['bus','pas','exc'].includes(view))
            loadOrientacionView(view, ctx());
        else if (['horarios','auditoria'].includes(view))
            loadCoordinacionView(view, ctx());
    }
    else if (role === 'Docente')      loadDocenteView(view, ctx());
    else if (role === 'Orientacion')  loadOrientacionView(view, ctx());
    else if (role === 'Coordinacion') loadCoordinacionView(view, ctx());
    else if (role === 'Estudiante')   loadStudentView(view, ctx());
}
</code></pre>
<p><strong>El Admin es un caso especial:</strong> tiene acceso a las funcionalidades de todos los demás roles. Por eso su bloque en el router despacha a múltiples módulos de vista dependiendo de la vista solicitada.</p>
<hr>
<h2>Views disponibles por rol</h2>
<h3>Docente</h3>

View | Descripción
-- | --
asistencia | Pase de lista diario
calificaciones | Registro de calificaciones
reportes | Reporte de conducta
excusas | Ver excusas activas e historial
listados | Listados oficiales para imprimir
tareas | Blackboard — asignar y gestionar tareas
historial | Historial mensual de asistencia
reporteNotas | Consulta de calificaciones por actividad
perfil | Mi perfil
horario | Mi horario


<hr>
<h2>El sidebar dinámico</h2>
<p>El sidebar se construye dinámicamente según el rol del usuario. Los ítems están definidos en el objeto <code>NAV_ITEMS</code>:</p>
<pre><code class="language-js">const NAV_ITEMS = {
    Docente: [
        ['asistencia',    'Asistencia'],
        ['calificaciones','Calificaciones'],
        // ...
    ],
    Estudiante: [
        ['perfil',    'Mi Perfil'],
        ['tareas',    'Mis Tareas'],
        // ...
    ],
    // ...
};
</code></pre>
<p><code>renderSidebar()</code> toma el rol del store, busca su lista en <code>NAV_ITEMS</code>, y genera un botón por cada ítem:</p>
<pre><code class="language-js">function renderSidebar() {
    const role  = store.get('role');
    const nav   = document.getElementById('sidebar-nav');
    const items = NAV_ITEMS[role] || [];

    nav.innerHTML = items
        .map(([view, label]) =&gt; `&lt;button class="nav-btn" data-view="${view}"&gt;${label}&lt;/button&gt;`)
        .join('');

    nav.querySelectorAll('.nav-btn').forEach(btn =&gt; {
        btn.addEventListener('click', () =&gt; {
            navigate(btn.dataset.view);
            closeMobileMenu();
        });
    });
}
</code></pre>
<p><code>renderSidebar()</code> se dispara automáticamente cuando el rol cambia en el store (al hacer login).</p>
<hr>
<h2>setActiveNav(view)</h2>
<p>Marca el botón activo del sidebar con la clase CSS <code>active</code>:</p>
<pre><code class="language-js">function setActiveNav(view) {
    document.querySelectorAll('.nav-btn').forEach(btn =&gt; {
        btn.classList.toggle('active', btn.dataset.view === view);
    });
}
</code></pre>
<p>Cada módulo de vista llama a <code>setActiveNav(view)</code> como primera línea, antes de renderizar nada. Esto asegura que el botón correcto siempre esté resaltado.</p>
<hr>
<h2>El contexto ctx()</h2>
<p>Cada módulo de vista recibe un objeto de contexto con dos helpers:</p>
<pre><code class="language-js">const ctx = () =&gt; ({ setActiveNav, on });
</code></pre>
<ul>
<li><strong><code>setActiveNav</code></strong> — para marcar el ítem activo del sidebar</li>
<li><strong><code>on(id, event, fn)</code></strong> — atajo para <code>document.getElementById(id)?.addEventListener(event, fn)</code></li>
</ul>
<p>El helper <code>on</code> es conveniente porque:</p>
<ol>
<li>Es null-safe (el <code>?.</code> evita errores si el elemento no existe)</li>
<li>Hace el código de las vistas más limpio y conciso</li>
<li>Centraliza el patrón de event listeners</li>
</ol>
<p><strong>Ejemplo de uso en una vista:</strong></p>
<pre><code class="language-js">on('btn-buscar', 'click', buscar);
on('o-bus-id',   'keydown', e =&gt; { if (e.key === 'Enter') buscar(); });
</code></pre>
<hr>
<h2>Menú móvil</h2>
<p>Para dispositivos móviles, el sidebar se oculta y aparece con un botón de hamburguesa:</p>
<pre><code class="language-js">function toggleMenu() {
    document.getElementById('sidebar').classList.toggle('active');
    document.getElementById('sidebar-overlay').classList.toggle('active');
}

function closeMobileMenu() {
    document.getElementById('sidebar').classList.remove('active');
    document.getElementById('sidebar-overlay').classList.remove('active');
}
</code></pre>
<p><code>closeMobileMenu()</code> se llama automáticamente después de cada navegación, para que el menú se cierre al seleccionar una vista en móvil. El <code>sidebar-overlay</code> es un fondo semitransparente que también cierra el menú al hacer clic en él.</p>
<hr>
<h2>No hay URLs dinámicas</h2>
<p>El router no modifica la URL del navegador. Navegar entre vistas no genera entradas en el historial del navegador ni cambia la barra de direcciones. Esto es una limitación conocida — si el usuario recarga la página, siempre vuelve al estado inicial (pantalla de login).</p>
<p>Esto es intencional para simplificar el sistema. En una versión futura se podría implementar con la History API.</p></body></html>