<html><head></head><body><h1>SIA-IPMHU Frontend — Documentación Técnica</h1>
<p>Bienvenido a la wiki técnica del frontend del Sistema Interno Académico (SIA) del Instituto Politécnico Max Henrríquez Ureña (IPMHU).</p>
<p>Esta documentación está dirigida a desarrolladores que trabajan o van a trabajar en el proyecto. Cubre la arquitectura, decisiones de diseño, funcionamiento interno de cada módulo, convenciones de código y guías para extender el sistema.</p>
<hr>
<h2>Índice General</h2>

# | Página | Descripción
-- | -- | --
1 | Arquitectura General | Visión de alto nivel del sistema completo
2 | Autenticación y Sesión | Login, JWT, store reactivo, logout automático
3 | Router y Navegación | Sistema de routing, sidebar dinámico, vistas por rol
4 | API Layer | api.js, authFetch, manejo de errores, PDFs
5 | Store | Estado global reactivo, por qué no localStorage
6 | UI Layer | ui.js, funciones de render, sanitización XSS
7 | docenteView.js | Módulo del rol Docente
8 | estudianteView.js | Módulo del rol Estudiante
9 | orientacionView.js | Módulo del rol Orientación
10 | coordinacionView.js | Módulo del rol Coordinación
11 | adminView.js | Módulo del rol Admin
12 | Pases de Salida y PDF | Flujo completo del módulo de pases
13 | Seguridad Frontend | XSS, almacenamiento, validaciones, CORS
14 | Convenciones de Código | Nomenclatura, patrones, estructura
15 | Guía para Agregar Funcionalidades | Cómo extender el sistema correctamente
16 | Historial de Versiones | Changelog técnico por versión


<hr>
<h2>Contacto</h2>
<p><strong>Desarrollador:</strong> Darlyng Mateo<br>
<strong>Email:</strong> mateodarlyng5@gmail.com<br>
<strong>Repositorio:</strong> https://github.com/darlyng405/Pagina-IPMHU-</p></body></html># SIA-IPMHU Frontend — Documentación Técnica

Bienvenido a la wiki técnica del frontend del Sistema de Información Académica del Instituto Politécnico Max Henrríquez Ureña (IPMHU).

Esta documentación está dirigida a desarrolladores que trabajan o van a trabajar en el proyecto. Cubre la arquitectura, decisiones de diseño, funcionamiento interno de cada módulo, convenciones de código y guías para extender el sistema.

---

## Índice General

| # | Página | Descripción |
|---|---|---|
| 1 | [[Arquitectura General](https://claude.ai/chat/01-Arquitectura-General)](01-Arquitectura-General) | Visión de alto nivel del sistema completo |
| 2 | [[Autenticación y Sesión](https://claude.ai/chat/02-Autenticacion-y-Sesion)](02-Autenticacion-y-Sesion) | Login, JWT, store reactivo, logout automático |
| 3 | [[Router y Navegación](https://claude.ai/chat/03-Router-y-Navegacion)](03-Router-y-Navegacion) | Sistema de routing, sidebar dinámico, vistas por rol |
| 4 | [[API Layer](https://claude.ai/chat/04-API-Layer)](04-API-Layer) | api.js, authFetch, manejo de errores, PDFs |
| 5 | [[Store](https://claude.ai/chat/05-Store)](05-Store) | Estado global reactivo, por qué no localStorage |
| 6 | [[UI Layer](https://claude.ai/chat/06-UI-Layer)](06-UI-Layer) | ui.js, funciones de render, sanitización XSS |
| 7 | [[docenteView.js](https://claude.ai/chat/07-docenteView)](07-docenteView) | Módulo del rol Docente |
| 8 | [[estudianteView.js](https://claude.ai/chat/08-estudianteView)](08-estudianteView) | Módulo del rol Estudiante |
| 9 | [[orientacionView.js](https://claude.ai/chat/09-orientacionView)](09-orientacionView) | Módulo del rol Orientación |
| 10 | [[coordinacionView.js](https://claude.ai/chat/10-coordinacionView)](10-coordinacionView) | Módulo del rol Coordinación |
| 11 | [[adminView.js](https://claude.ai/chat/11-adminView)](11-adminView) | Módulo del rol Admin |
| 12 | [[Pases de Salida y PDF](https://claude.ai/chat/12-Pases-de-Salida-y-PDF)](12-Pases-de-Salida-y-PDF) | Flujo completo del módulo de pases |
| 13 | [[Seguridad Frontend](https://claude.ai/chat/13-Seguridad-Frontend)](13-Seguridad-Frontend) | XSS, almacenamiento, validaciones, CORS |
| 14 | [[Convenciones de Código](https://claude.ai/chat/14-Convenciones-de-Codigo)](14-Convenciones-de-Codigo) | Nomenclatura, patrones, estructura |
| 15 | [[Guía para Agregar Funcionalidades](https://claude.ai/chat/15-Guia-para-Agregar-Funcionalidades)](15-Guia-para-Agregar-Funcionalidades) | Cómo extender el sistema correctamente |
| 16 | [[Historial de Versiones](https://claude.ai/chat/16-Historial-de-Versiones)](16-Historial-de-Versiones) | Changelog técnico por versión |

---

## Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| HTML5 | — | Estructura de la SPA |
| CSS3 | — | Variables CSS, Flexbox, diseño responsive |
| JavaScript | ES2022+ | Lógica del cliente con ES Modules nativos |
| pdfkit | 0.15.x | Generación de PDFs (en el backend) |

> El frontend no tiene dependencias de npm ni paso de build. Todo corre directamente en el navegador.

---

## Entorno de producción

| Componente | Servicio | URL |
|---|---|---|
| Frontend | GitHub Pages | https://darlyng405.github.io/Pagina-IPMHU-/ |
| Backend | Render.com | Variable en `api.js` |
| Base de datos | Supabase (PostgreSQL) | Gestionada desde backend |

---

## Contacto

**Desarrollador:** Darlyng Mateo
**Email:** mateodarlyng5@gmail.com  
**Repositorio:** https://github.com/darlyng405/Pagina-IPMHU-