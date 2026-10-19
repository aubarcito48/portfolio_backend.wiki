<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Backend del CV y Portfolio Web de Nahuel Argandoña</span></h1><p><span>Bienvenidos a la wiki del </span><strong><span>backend del portfolio</span></strong><span>, una aplicación destinada a almacenar, administrar y proporcionar la información de mi perfil profesional, formación, experiencia y proyectos de desarrollo de software.</span></p><p><span>Esta wiki será el punto de acceso a la documentación y al seguimiento de la construcción del backend con </span><strong><span>Python, Django y PostgreSQL</span></strong><span>.</span></p><h2><span>Presentación</span></h2><p><span>Soy Nahuel Argandoña, desarrollador de Córdoba, Argentina, y estoy completando la Tecnicatura Superior en Desarrollo de Software en el Instituto Superior Politécnico de Córdoba (ISPC).</span></p><p><span>Este proyecto da continuidad al frontend del portfolio y busca incorporar una fuente dinámica de información, con persistencia de datos y administración de contenido.</span></p><h2><span>Objetivo</span></h2><p><span>Desarrollar un backend que permita gestionar la información del portfolio y ofrecerla al frontend de Angular mediante una API.</span></p><p><span>La administración del contenido se realizará mediante </span><strong><span>Django Admin</span></strong><span>, con acceso restringido a usuarios autorizados.</span></p><p><span>El backend estará preparado para su publicación en </span><strong><span>Render</span></strong><span>, mientras que el frontend continuará alojado en </span><strong><span>Vercel</span></strong><span>. El proveedor de alojamiento de PostgreSQL queda pendiente de definición.</span></p><h2><span>Alcance del segundo sprint</span></h2><p><span>La segunda entrega estará enfocada en una </span><strong><span>versión dinámica</span></strong><span>, con información almacenada en PostgreSQL y consultada desde el frontend mediante una API.</span></p><p><span>Incluirá:</span></p><ul><li><p><span>Configuración del proyecto con Python y Django.</span></p></li><li><p><span>Configuración de entornos y variables de entorno.</span></p></li><li><p><span>Conexión con PostgreSQL.</span></p></li><li><p><span>Creación de modelos y migraciones.</span></p></li><li><p><span>Gestión del perfil y la presentación personal.</span></p></li><li><p><span>Gestión de conocimientos técnicos.</span></p></li><li><p><span>Gestión de experiencia profesional.</span></p></li><li><p><span>Gestión de formación y certificaciones.</span></p></li><li><p><span>Gestión de proyectos destacados y enlaces profesionales.</span></p></li><li><p><span>Administración de contenido mediante Django Admin.</span></p></li><li><p><span>Control de publicación para distinguir contenido público y borradores.</span></p></li><li><p><span>API de consulta pública e integración con Angular.</span></p></li><li><p><span>Validación de datos y manejo de errores.</span></p></li><li><p><span>Autenticación y permisos para la administración.</span></p></li><li><p><span>Pruebas funcionales, de seguridad, integración y regresión.</span></p></li><li><p><span>Preparación del despliegue, verificación de disponibilidad y recuperación de datos.</span></p></li></ul><p><span>La API pública estará orientada a la lectura de contenido. Las modificaciones se realizarán desde Django Admin.</span></p><p><span>El registro de visitantes, el panel de administración en Angular, la carga de archivos y el procesamiento de un formulario de contacto quedan fuera del alcance inicial.</span></p><h2><span>Tecnologías previstas</span></h2>
Área | Tecnología
-- | --
Lenguaje | Python
Framework backend | Django
Desarrollo de API | Django REST Framework, propuesto
Base de datos | PostgreSQL
Administración de contenido | Django Admin
Integración frontend | Angular y TypeScript
Control de versiones | Git y GitHub
Publicación del backend | Render, previsto
Publicación del frontend | Vercel
Alojamiento de PostgreSQL | Proveedor pendiente de definición
Documentación | GitHub Wiki, Word y Excel

<p><span>Las actividades de calidad abarcan pruebas de modelos, validaciones, persistencia, endpoints, autenticación, permisos, seguridad e integración con Angular.</span></p><p><span>También se realizarán pruebas manuales, de regresión y recorridos automatizados con Playwright para verificar el funcionamiento del portfolio conectado al backend.</span></p><p><span>Cada caso comenzará como </span><strong><span>No ejecutado</span></strong><span>. Los resultados se registrarán junto con su fecha, entorno, resultado real y evidencia.</span></p><h2><span>Proyecto destacado</span></h2><h3><span>Portfolio personal con contenido dinámico</span></h3><p><span>Evolución del CV y portfolio web para incorporar administración de contenido y persistencia de datos.</span></p><p><span>El proyecto integrará el frontend desarrollado con Angular con un backend construido con Python y Django, utilizando PostgreSQL como base de datos.</span></p><ul><li><p><a href="https://github.com/aubarcito48/portfolio"><span>Repositorio actual del portfolio</span></a></p></li><li><p><a href="https://github.com/aubarcito48/portfolio/wiki"><span>Wiki del proyecto</span></a></p></li></ul><p><strong><span>Repositorio independiente del backend:</span></strong><span> pendiente de definición.</span></p><p><strong><span>API pública:</span></strong><span> pendiente de implementación y despliegue.</span></p><h2><span>Enlaces</span></h2><ul><li><p><a href="https://github.com/aubarcito48/portfolio"><span>Repositorio de este proyecto</span></a></p></li><li><p><a href="https://github.com/aubarcito48"><span>Perfil de GitHub</span></a></p></li><li><p><a href="https://www.linkedin.com/in/aubar48/"><span>Perfil de LinkedIn</span></a></p></li></ul><p><strong><span>Backend en Render:</span></strong><span> pendiente de despliegue.</span></p><h2><span>Estado actual</span></h2><p><span>Frontend terminado según el avance informado del proyecto.</span></p><p><span>Backend en etapa de documentación y planificación del </span><strong><span>Sprint 2</span></strong><span>, con el documento técnico y la planilla de gestión inicial creados.</span></p><p><span>Las tareas del backend se encuentran pendientes y sus casos de prueba todavía no fueron ejecutados.</span></p><p><strong><span>Responsable:</span></strong><span> Nahuel Argandoña.</span></p></body></html><!--EndFragment-->
</body>
</html># Backend del CV y Portfolio Web de Nahuel Argandoña

Bienvenidos a la wiki del **backend del portfolio**, una aplicación destinada a almacenar, administrar y proporcionar la información de mi perfil profesional, formación, experiencia y proyectos de desarrollo de software.

Esta wiki será el punto de acceso a la documentación y al seguimiento de la construcción del backend con **Python, Django y PostgreSQL**.

## Presentación

Soy Nahuel Argandoña, desarrollador de Córdoba, Argentina, y estoy completando la Tecnicatura Superior en Desarrollo de Software en el Instituto Superior Politécnico de Córdoba (ISPC).

Este proyecto da continuidad al frontend del portfolio y busca incorporar una fuente dinámica de información, con persistencia de datos y administración de contenido.

## Objetivo

Desarrollar un backend que permita gestionar la información del portfolio y ofrecerla al frontend de Angular mediante una API.

La administración del contenido se realizará mediante **Django Admin**, con acceso restringido a usuarios autorizados.

El backend estará preparado para su publicación en **Render**, mientras que el frontend continuará alojado en **Vercel**. El proveedor de alojamiento de PostgreSQL queda pendiente de definición.

## Alcance del segundo sprint

La segunda entrega estará enfocada en una **versión dinámica**, con información almacenada en PostgreSQL y consultada desde el frontend mediante una API.

Incluirá:

- Configuración del proyecto con Python y Django.
- Configuración de entornos y variables de entorno.
- Conexión con PostgreSQL.
- Creación de modelos y migraciones.
- Gestión del perfil y la presentación personal.
- Gestión de conocimientos técnicos.
- Gestión de experiencia profesional.
- Gestión de formación y certificaciones.
- Gestión de proyectos destacados y enlaces profesionales.
- Administración de contenido mediante Django Admin.
- Control de publicación para distinguir contenido público y borradores.
- API de consulta pública e integración con Angular.
- Validación de datos y manejo de errores.
- Autenticación y permisos para la administración.
- Pruebas funcionales, de seguridad, integración y regresión.
- Preparación del despliegue, verificación de disponibilidad y recuperación de datos.

La API pública estará orientada a la lectura de contenido. Las modificaciones se realizarán desde Django Admin.

El registro de visitantes, el panel de administración en Angular, la carga de archivos y el procesamiento de un formulario de contacto quedan fuera del alcance inicial.

## Tecnologías previstas

| Área | Tecnología |
|---|---|
| Lenguaje | Python |
| Framework backend | Django |
| Desarrollo de API | Django REST Framework, propuesto |
| Base de datos | PostgreSQL |
| Administración de contenido | Django Admin |
| Integración frontend | Angular y TypeScript |
| Control de versiones | Git y GitHub |
| Publicación del backend | Render, previsto |
| Publicación del frontend | Vercel |
| Alojamiento de PostgreSQL | Proveedor pendiente de definición |
| Documentación | GitHub Wiki, Word y Excel |

## Organización del trabajo

El desarrollo se organizará mediante sprints, con planificación, implementación, pruebas y revisión de cada incremento.

El **Sprint 1** estuvo enfocado en la construcción del frontend estático del portfolio.

El **Sprint 2** tendrá como objetivo construir el backend, configurar PostgreSQL e integrar la información dinámica con el frontend.

La planificación inicial del backend contempla:

- **10 historias de usuario.**
- **20 tareas de desarrollo y validación.**
- **27 casos de prueba.**

El Gantt utiliza **25 jornadas relativas propuestas**, sujetas a revisión según la disponibilidad y la complejidad del trabajo. No representa fechas de calendario acordadas.

Los identificadores del backend utilizarán el prefijo **BE** para distinguir sus requisitos, historias, tareas y pruebas de los correspondientes al frontend.

## Documentación

| Documento | Contenido | Estado |
|---|---|---|
| Documento del backend | Descripción, objetivos, alcance, requisitos, arquitectura, modelos de datos, API, seguridad, riesgos y calidad. | Creado. Enlace pendiente de incorporación. |
| Planilla de gestión del backend | Product Backlog, Sprint Backlog, INVEST, trazabilidad, Gantt y casos de prueba. | Creada. Enlace pendiente de incorporación. |

Los archivos correspondientes son:

- **Documentacion_Backend_Portfolio_Nahuel_Argandona.docx**
- **Planificacion_Backend_Portfolio_Nahuel_Argandona.xlsx**

## Seguimiento de tareas y calidad

Las tareas y las actividades de calidad del backend se gestionarán mediante GitHub Issues. Cada issue permitirá consultar su descripción, criterios de aceptación, avances y evidencias de validación.

Los siguientes accesos utilizan el repositorio actual del portfolio. Si el backend se organiza en un repositorio independiente, se actualizarán los enlaces.

| Categoría | Acceso directo |
|---|---|
| Todas las issues | [[Consultar issues del proyecto](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue) |
| Tareas pendientes | [[Consultar issues abiertas](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aopen)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aopen) |
| Backend | [[Consultar issues de backend](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20backend)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20backend) |
| Base de datos | [[Consultar issues de PostgreSQL](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20PostgreSQL)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20PostgreSQL) |
| API e integración | [[Consultar issues de API](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20API)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20API) |
| Seguridad | [[Consultar issues de seguridad](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20seguridad)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20seguridad) |
| QA y pruebas | [[Consultar issues de QA y testing](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20%28QA%20OR%20testing%20OR%20pruebas%29)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20%28QA%20OR%20testing%20OR%20pruebas%29) |
| Automatización | [[Consultar issues de automatización y Playwright](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20%28automatizacion%20OR%20automatizaci%C3%B3n%20OR%20Playwright%29)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20%28automatizacion%20OR%20automatizaci%C3%B3n%20OR%20Playwright%29) |
| Tareas finalizadas | [[Consultar issues cerradas](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aclosed)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aclosed) |

Las actividades de calidad abarcan pruebas de modelos, validaciones, persistencia, endpoints, autenticación, permisos, seguridad e integración con Angular.

También se realizarán pruebas manuales, de regresión y recorridos automatizados con Playwright para verificar el funcionamiento del portfolio conectado al backend.

Cada caso comenzará como **No ejecutado**. Los resultados se registrarán junto con su fecha, entorno, resultado real y evidencia.

## Proyecto destacado

### Portfolio personal con contenido dinámico

Evolución del CV y portfolio web para incorporar administración de contenido y persistencia de datos.

El proyecto integrará el frontend desarrollado con Angular con un backend construido con Python y Django, utilizando PostgreSQL como base de datos.

- [[Repositorio actual del portfolio](https://github.com/aubarcito48/portfolio)](https://github.com/aubarcito48/portfolio)
- [[Wiki del proyecto](https://github.com/aubarcito48/portfolio/wiki)](https://github.com/aubarcito48/portfolio/wiki)

**Repositorio independiente del backend:** pendiente de definición.

**API pública:** pendiente de implementación y despliegue.

## Enlaces

- [[Repositorio de este proyecto](https://github.com/aubarcito48/portfolio)](https://github.com/aubarcito48/portfolio)
- [[Perfil de GitHub](https://github.com/aubarcito48)](https://github.com/aubarcito48)
- [[Perfil de LinkedIn](https://www.linkedin.com/in/aubar48/)](https://www.linkedin.com/in/aubar48/)

**Backend en Render:** pendiente de despliegue.

## Estado actual

Frontend terminado según el avance informado del proyecto.

Backend en etapa de documentación y planificación del **Sprint 2**, con el documento técnico y la planilla de gestión inicial creados.

Las tareas del backend se encuentran pendientes y sus casos de prueba todavía no fueron ejecutados.

**Responsable:** Nahuel Argandoña.