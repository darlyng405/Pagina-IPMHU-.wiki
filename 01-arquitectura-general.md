# Arquitectura General

## Visión de alto nivel

El SIA-IPMHU es una aplicación web full-stack compuesta por tres capas independientes que se comunican entre sí:

```
┌─────────────────────────────────────────┐
│           USUARIO (Navegador)           │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │         FRONTEND (SPA)          │   │
│  │   GitHub Pages — Vanilla JS     │   │
│  │                                 │   │
│  │  app.js → *View.js → ui.js     │   │
│  │         ↕ api.js               │   │
│  └──────────────┬──────────────────┘   │
└─────────────────│───────────────────────┘
                  │ HTTPS / REST API
                  │ JWT en Authorization header
┌─────────────────▼───────────────────────┐
│           BACKEND (API REST)            │
│        Render.com — Node.js             │
│                                         │
│  server.js → middleware → routes/       │
└─────────────────┬───────────────────────┘
                  │ node-postgres (pg)
                  │ SSL
┌─────────────────▼───────────────────────┐
│          BASE DE DATOS                  │
│       Supabase — PostgreSQL             │
└─────────────────────────────────────────┘
```

---

## Estructura de archivos del frontend

```
frontend/
├── index.html              # Punto de entrada único — toda la app vive aquí
├── logo.png                # Logo institucional IPMHU
├── css/
│   └── styles.css          # Todos los estilos con variables CSS
└── js/
    ├── app.js              # Orquestador principal
    ├── api.js              # Capa de comunicación con el backend
    ├── store.js            # Estado global reactivo
    ├── ui.js               # Funciones de render reutilizables
    ├── docenteView.js      # Vistas y lógica del rol Docente
    ├── estudianteView.js   # Vistas y lógica del rol Estudiante
    ├── orientacionView.js  # Vistas y lógica del rol Orientación
    ├── coordinacionView.js # Vistas y lógica del rol Coordinación
    └── adminView.js        # Vistas y lógica del rol Admin
```

---

## Flujo de datos

```
Usuario hace clic en botón del sidebar
        ↓
app.js → navigate(view)
        ↓
*View.js → loadXxxView(view, ctx)
        ↓
api.js → authFetch('/endpoint')
        ↓
Backend valida JWT → ejecuta query → devuelve JSON
        ↓
api.js → devuelve datos a *View.js
        ↓
*View.js → ui.renderXxx(datos)
        ↓
ui.js → genera HTML con s() para sanitizar
        ↓
DOM actualizado → usuario ve la vista
```

---

## Por qué Vanilla JS sin framework

Esta decisión fue tomada al inicio del proyecto por varias razones:

**1. Cero dependencias de build**
No hay Webpack, Vite, ni npm en el frontend. El código se despliega directamente en GitHub Pages sin ningún paso de compilación. Esto elimina una fuente importante de errores y hace el despliegue trivial.

**2. ES Modules nativos**
El navegador moderno soporta `import/export` de forma nativa. El archivo `index.html` incluye:
```html
<script type="module" src="js/app.js"></script>
```
Y desde ahí cada módulo importa lo que necesita.

**3. Tamaño del proyecto**
El SIA maneja un conjunto bien definido de funcionalidades. Un framework como React o Vue agregaría complejidad sin beneficio real para este caso.

**4. Depuración directa**
El código que escribimos es exactamente el código que corre en el navegador. No hay transpilación ni sourcemaps que gestionar.

---

## Patrón de módulos por rol

Uno de los cambios más importantes de v1.2 fue separar `app.js` en módulos por rol:

**Antes (v1.1):** `app.js` tenía más de 1200 líneas con funciones para todos los roles mezcladas. Agregar una funcionalidad requería navegar por un archivo enorme.

**Después (v1.2):** `app.js` tiene ~209 líneas y solo maneja auth, routing y sidebar. Cada rol tiene su propio módulo:

```
app.js          → orquestador puro
docenteView.js  → todo lo relacionado con el docente
estudianteView.js → todo lo relacionado con el estudiante
orientacionView.js → todo lo relacionado con orientación
coordinacionView.js → todo lo relacionado con coordinación
adminView.js    → todo lo relacionado con el admin
```

Cuando se necesita agregar una funcionalidad para un rol específico, solo se toca el archivo de ese rol.

---

## El archivo index.html

`index.html` es el único archivo HTML del proyecto. Contiene:

1. **La pantalla de login** (`#login-overlay`) — visible por defecto
2. **La aplicación principal** (`#app`) — oculta hasta que el usuario se autentica
3. **El sidebar** con navegación
4. **El área de contenido** (`#content-area`) — donde cada vista renderiza su HTML

Las vistas no son páginas separadas — son fragmentos de HTML generados dinámicamente por JavaScript e inyectados en `#content-area`.

---

## Variables CSS

Todos los colores, espaciados y tipografías del sistema están definidos como variables CSS en `styles.css`:

```css
:root {
    --primary:    #003087;  /* Azul institucional */
    --secondary:  #CE1126;  /* Rojo institucional */
    --success:    #28a745;
    --danger:     #dc3545;
    --accent:     #f0a500;
    --text-light: #6c757d;
    --border:     #e0e0e0;
}
```

Esto permite cambiar la paleta de colores completa editando un solo lugar.