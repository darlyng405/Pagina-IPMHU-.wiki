<html><head></head><body><h1>Pases de Salida y PDF</h1>
<h2>Descripción del módulo</h2>
<p>El módulo de pases de salida permite al personal de orientación registrar la salida anticipada de un estudiante y generar un documento PDF oficial que sirve como comprobante.</p>
<hr>
<h2>Arquitectura del flujo (dos requests)</h2>
<p>El sistema usa dos requests separados, siguiendo el principio de responsabilidad única:</p>
<pre><code>┌─────────────────────────────────────────────────────┐
│                  Request 1 — Guardar                 │
│                                                      │
│  POST /api/pase                                      │
│  Body: { idEstudiante, motivo, horaSalida, ... }    │
│                                                      │
│  Respuesta: { success: true, id: 47 }               │
└─────────────────────────────────────────────────────┘
                         ↓
             Confirmación visible en pantalla
             Botón "⬇ DESCARGAR PDF" aparece
                         ↓
┌─────────────────────────────────────────────────────┐
│                  Request 2 — PDF                     │
│                                                      │
│  GET /api/pase/47/pdf                               │
│                                                      │
│  Respuesta: [bytes del PDF]                         │
└─────────────────────────────────────────────────────┘
                         ↓
             Descarga automática en el navegador
</code></pre>
<p><strong>¿Por qué dos requests?</strong></p>
<ol>
<li><strong>Separación de responsabilidades</strong> — guardar en BD y generar PDF son operaciones distintas</li>
<li><strong>Reimpresión</strong> — en el futuro, cualquier pase puede reimprimirse con <code>GET /api/pase/:id/pdf</code> sin re-registrarlo</li>
<li><strong>Resiliencia</strong> — si la generación del PDF falla, el registro ya quedó guardado en la BD</li>
</ol>
<hr>
<h2>Flujo completo en el frontend</h2>
<h3>Paso 1: Buscar al estudiante</h3>
<pre><code class="language-js">async function datosPase() {
    const id  = document.getElementById('p-id').value.trim();
    const res = await api.buscarEstudiante(id);
    if (res?.success) {
        document.getElementById('p-nom').value = res.data.nombre;
        document.getElementById('p-cur').value = res.data.curso;
    }
}
</code></pre>
<p>Los campos de nombre y curso son <code>readonly</code> — solo se pueden llenar via búsqueda, no manualmente.</p>
<h3>Paso 2: Llenar el formulario</h3>
<p>El orientador completa:</p>
<ul>
<li>Hora de salida (precompletada con la hora actual)</li>
<li>Motivo (selector)</li>
<li>Descripción opcional</li>
<li>Nombre y cédula de quien retira</li>
<li>Parentesco</li>
</ul>
<p>El campo "Autorizado por" se autocompleta con el nombre del usuario logueado y no es editable.</p>
<h3>Paso 3: Registrar el pase</h3>
<pre><code class="language-js">async function generarPase() {
    // validaciones...
    const btnRegistrar    = document.getElementById('btn-pase');
    btnRegistrar.disabled  = true;
    btnRegistrar.innerText = 'Registrando...';

    const res = await api.guardarPase({ tipo: 'pase', idEstudiante, ... });

    btnRegistrar.disabled  = false;
    btnRegistrar.innerText = 'REGISTRAR PASE';

    if (!res?.success) { ui.toast(res?.msg || 'Error', 'error'); return; }

    // Mostrar confirmación
    const conf = document.getElementById('p-confirmacion');
    conf.style.display = 'block';
    conf.innerText = `✅ Pase N° ${String(res.id).padStart(6,'0')} registrado.`;

    // Mostrar botón de descarga
    const btnPdf = document.getElementById('btn-descargar-pdf');
    btnPdf.style.display = 'inline-block';
    btnPdf.onclick = () =&gt; descargarPdf(res.id);
}
</code></pre>
<p>El botón se deshabilita durante el request para evitar doble envío. El número de pase se formatea con ceros a la izquierda (<code>000047</code>).</p>
<h3>Paso 4: Descargar el PDF</h3>
<pre><code class="language-js">async function descargarPdf(paseId) {
    const btn     = document.getElementById('btn-descargar-pdf');
    btn.disabled  = true;
    btn.innerText = 'Generando PDF...';

    const blob = await api.getPasePdf(paseId);

    btn.disabled  = false;
    btn.innerText = '⬇ DESCARGAR PDF';

    if (!blob) { ui.toast('Error al generar el PDF', 'error'); return; }

    const url = URL.createObjectURL(blob);
    const a   = document.createElement('a');
    a.href     = url;
    a.download = `pase-${String(paseId).padStart(6,'0')}.pdf`;
    a.click();
    URL.revokeObjectURL(url); // liberar memoria
}
</code></pre>
<p><code>URL.createObjectURL()</code> crea una URL temporal en memoria para el Blob. <code>URL.revokeObjectURL()</code> la libera inmediatamente después de disparar la descarga.</p>
<hr>
<h2>Validaciones del formulario</h2>

Campo | Validación
-- | --
ID Estudiante | Debe haber buscado y encontrado al estudiante
Motivo | Selección obligatoria
Nombre de quien retira | Obligatorio
Cédula/Pasaporte | Obligatorio
Parentesco | Selección obligatoria


<p>Si alguna validación falla, se muestra un toast de error y no se hace el request.</p>
<hr>
<h2>El PDF generado (backend)</h2>
<p>El PDF se genera en el backend con <code>pdfkit</code>. Su diseño incluye:</p>
<ul>
<li><strong>Encabezado azul institucional</strong> con logo del IPMHU y nombre de la institución</li>
<li><strong>Título "PASE DE SALIDA"</strong> en rojo</li>
<li><strong>Número de pase</strong> formateado con ceros (<code>000047</code>)</li>
<li><strong>Tabla de datos</strong> con filas alternando color de fondo para facilitar la lectura:
<ul>
<li>Estudiante</li>
<li>Curso / Sección</li>
<li>Motivo de salida</li>
<li>Detalle</li>
<li>Nombre de quien retira</li>
<li>Cédula / Pasaporte</li>
<li>Parentesco / Relación</li>
<li>Autorizado por</li>
</ul>
</li>
<li><strong>Área de firmas</strong> para orientación y quien retira</li>
<li><strong>Pie de página</strong> con el texto "Documento generado por SIA-IPMHU · válido únicamente en la fecha indicada"</li>
</ul>
<p>El PDF se genera en formato A4 y se devuelve como <code>application/pdf</code> con header <code>Content-Disposition: attachment</code>.</p>
<hr>
<h2>Campos enviados al backend</h2>
<pre><code class="language-js">{
    tipo:          'pase',         // siempre 'pase'
    idEstudiante:  'EST-042',
    motivo:        'Cita médica',
    detalle:       'Cita con el pediatra',  // opcional
    horaSalida:    '14:30',
    parentesco:    'Madre',
    autorizadoPor: 'María González',        // del store
    cedulaRetira:  '402-1234567-8',
    nombreRetira:  'Ana Ramírez',
}
</code></pre></body></html>