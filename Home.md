<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Backend del CV y Portfolio Web de Nahuel Argandoña</span></h1><p><span>Bienvenidos a la wiki del </span><strong><span>backend del portfolio de Nahuel Argandoña</span></strong><span>, desarrollado con </span><strong><span>Python, Django y PostgreSQL</span></strong><span>.</span></p><p><span>Esta wiki será el punto de acceso a la documentación técnica, la planificación y el seguimiento del backend y su integración con el frontend desarrollado en Angular.</span></p><h2><span>Presentación</span></h2><p><span>Soy Nahuel Argandoña, desarrollador de Córdoba, Argentina, y estoy completando la Tecnicatura Superior en Desarrollo de Software en el Instituto Superior Politécnico de Córdoba (ISPC).</span></p><p><span>Con el frontend terminado, esta etapa busca transformar el portfolio en una aplicación dinámica, incorporando persistencia de datos y herramientas para administrar su contenido.</span></p><h2><span>Objetivo</span></h2><p><span>Desarrollar un backend que permita almacenar, administrar y proporcionar la información del portfolio mediante una API, utilizando Django y PostgreSQL.</span></p><p><span>Se busca actualizar el contenido desde un panel de administración y reflejar esos cambios en el frontend sin modificar sus archivos de contenido.</span></p><h2><span>Alcance del segundo sprint</span></h2><p><span>El </span><strong><span>Sprint 2</span></strong><span> estará enfocado en la implementación del backend, la configuración de la base de datos y la integración con el frontend.</span></p><p><span>El alcance propuesto incluirá:</span></p><ul><li><p><span>Configuración del proyecto con Python y Django.</span></p></li><li><p><span>Configuración de PostgreSQL.</span></p></li><li><p><span>Modelado de los datos del portfolio.</span></p></li><li><p><span>Creación y aplicación de migraciones.</span></p></li><li><p><span>Administración de contenido mediante Django Admin.</span></p></li><li><p><span>Desarrollo de una API para consultar la información publicada.</span></p></li><li><p><span>Integración de la API con el frontend en Angular.</span></p></li><li><p><span>Validación de datos y manejo de errores.</span></p></li><li><p><span>Configuración de permisos para proteger la administración del contenido.</span></p></li><li><p><span>Pruebas del backend y de su integración.</span></p></li><li><p><span>Preparación del despliegue y documentación de la configuración.</span></p></li></ul><p><span>La información que se prevé administrar comprende:</span></p><ul><li><p><span>Perfil y presentación personal.</span></p></li><li><p><span>Biografía y conocimientos técnicos.</span></p></li><li><p><span>Experiencia profesional.</span></p></li><li><p><span>Formación y certificaciones.</span></p></li><li><p><span>Proyectos destacados.</span></p></li><li><p><span>Enlaces profesionales.</span></p></li></ul><p><span>Los modelos, campos y endpoints se definirán en las páginas técnicas de esta wiki y en las tareas del sprint.</span></p><h2><span>Tecnologías previstas</span></h2>
Área | Tecnología
-- | --
Lenguaje | Python
Framework backend | Django
API | Django REST Framework, propuesto
Base de datos | PostgreSQL
Administración de contenido | Django Admin
Frontend existente | Angular y TypeScript
Control de versiones | Git y GitHub
Publicación del frontend | Vercel
Publicación del backend | Render, previsto
Alojamiento de PostgreSQL | Proveedor por definir
Documentación | GitHub Wiki, Word y Excel

<p><span>Estos accesos filtran las issues por su estado o por palabras presentes en su contenido.</span></p><p><span>Las actividades de calidad previstas abarcan:</span></p><ul><li><p><span>Pruebas unitarias de modelos y validaciones.</span></p></li><li><p><span>Pruebas de integración con la base de datos.</span></p></li><li><p><span>Pruebas de endpoints y respuestas de la API.</span></p></li><li><p><span>Verificación de autenticación y permisos.</span></p></li><li><p><span>Pruebas de datos inválidos y manejo de errores.</span></p></li><li><p><span>Pruebas funcionales del frontend conectado al backend.</span></p></li><li><p><span>Pruebas de regresión y recorridos de extremo a extremo con Playwright.</span></p></li></ul><p><span>La accesibilidad de la interfaz seguirá verificándose en el frontend después de integrar los datos dinámicos.</span></p><h2><span>Configuración y seguridad</span></h2><p><span>La configuración deberá contemplar:</span></p><ul><li><p><span>Uso de variables de entorno para credenciales y datos sensibles.</span></p></li><li><p><span>Exclusión de secretos del repositorio.</span></p></li><li><p><span>Restricción de las operaciones de modificación a usuarios autorizados.</span></p></li><li><p><span>Validación de la información recibida.</span></p></li><li><p><span>Configuración de los orígenes permitidos para la integración con el frontend.</span></p></li><li><p><span>Configuración de protección CSRF cuando corresponda al mecanismo de autenticación.</span></p></li><li><p><span>Desactivación del modo de depuración en producción.</span></p></li><li><p><span>Uso de HTTPS en producción.</span></p></li></ul><p><span>Las decisiones de seguridad se documentarán junto con su implementación.</span></p><h2><span>Enlaces</span></h2><ul><li><p><a href="https://github.com/aubarcito48/portfolio"><span>Repositorio actual del portfolio</span></a></p></li><li><p><a href="https://github.com/aubarcito48"><span>Perfil de GitHub</span></a></p></li><li><p><a href="https://www.linkedin.com/in/aubar48/"><span>Perfil de LinkedIn</span></a></p></li></ul><p><strong><span>Repositorio del backend:</span></strong><span> pendiente de definir si será independiente o estará dentro del repositorio actual.</span></p><p><strong><span>URL pública de la API:</span></strong><span> pendiente de despliegue.</span></p><h2><span>Estado actual</span></h2><p><span>Frontend terminado, según el avance informado del proyecto.</span></p><p><span>Backend en etapa de documentación y planificación del Sprint 2. La implementación con Python, Django y PostgreSQL constituye la siguiente etapa.</span></p><p><strong><span>Responsable:</span></strong><span> Nahuel Argandoña.</span></p></body></html><!--EndFragment-->
</body>
</html># Backend del CV y Portfolio Web de Nahuel Argandoña

Bienvenidos a la wiki del **backend del portfolio de Nahuel Argandoña**, desarrollado con **Python, Django y PostgreSQL**.

Esta wiki será el punto de acceso a la documentación técnica, la planificación y el seguimiento del backend y su integración con el frontend desarrollado en Angular.

## Presentación

Soy Nahuel Argandoña, desarrollador de Córdoba, Argentina, y estoy completando la Tecnicatura Superior en Desarrollo de Software en el Instituto Superior Politécnico de Córdoba (ISPC).

Con el frontend terminado, esta etapa busca transformar el portfolio en una aplicación dinámica, incorporando persistencia de datos y herramientas para administrar su contenido.

## Objetivo

Desarrollar un backend que permita almacenar, administrar y proporcionar la información del portfolio mediante una API, utilizando Django y PostgreSQL.

Se busca actualizar el contenido desde un panel de administración y reflejar esos cambios en el frontend sin modificar sus archivos de contenido.

## Alcance del segundo sprint

El **Sprint 2** estará enfocado en la implementación del backend, la configuración de la base de datos y la integración con el frontend.

El alcance propuesto incluirá:

- Configuración del proyecto con Python y Django.
- Configuración de PostgreSQL.
- Modelado de los datos del portfolio.
- Creación y aplicación de migraciones.
- Administración de contenido mediante Django Admin.
- Desarrollo de una API para consultar la información publicada.
- Integración de la API con el frontend en Angular.
- Validación de datos y manejo de errores.
- Configuración de permisos para proteger la administración del contenido.
- Pruebas del backend y de su integración.
- Preparación del despliegue y documentación de la configuración.

La información que se prevé administrar comprende:

- Perfil y presentación personal.
- Biografía y conocimientos técnicos.
- Experiencia profesional.
- Formación y certificaciones.
- Proyectos destacados.
- Enlaces profesionales.

Los modelos, campos y endpoints se definirán en las páginas técnicas de esta wiki y en las tareas del sprint.

## Tecnologías previstas

| Área | Tecnología |
|---|---|
| Lenguaje | Python |
| Framework backend | Django |
| API | Django REST Framework, propuesto |
| Base de datos | PostgreSQL |
| Administración de contenido | Django Admin |
| Frontend existente | Angular y TypeScript |
| Control de versiones | Git y GitHub |
| Publicación del frontend | Vercel |
| Publicación del backend | Render, previsto |
| Alojamiento de PostgreSQL | Proveedor por definir |
| Documentación | GitHub Wiki, Word y Excel |

Las versiones y dependencias se registrarán al configurar el entorno de desarrollo.

## Arquitectura prevista

El sistema estará compuesto por tres partes:

| Componente | Responsabilidad |
|---|---|
| Frontend Angular | Presentar la información y consumir la API. |
| Backend Django | Consultar y validar datos, aplicar permisos y exponer la API. |
| Base de datos PostgreSQL | Almacenar de forma persistente la información del portfolio. |

El frontend solicitará la información al backend mediante HTTP. Django accederá a PostgreSQL a través de su ORM y devolverá las respuestas de la API en formato JSON.

La administración del contenido se realizará mediante Django Admin, con acceso restringido a usuarios autorizados.

## Organización del trabajo

El desarrollo se organizará mediante sprints, con planificación, implementación, pruebas y revisión de cada incremento.

El **Sprint 1** estuvo enfocado en construir el frontend estático del portfolio.

El **Sprint 2** incorporará el backend y la base de datos, y conectará el frontend con la información persistida.

Cada tarea tendrá una descripción, criterios de aceptación y evidencias de validación.

## Documentación

| Documento o página | Contenido | Estado |
|---|---|---|
| Documento del backend | Objetivos, alcance, requisitos, arquitectura y riesgos. | Pendiente de creación |
| Planilla de gestión | Product Backlog, Sprint Backlog, INVEST, trazabilidad, Gantt y casos de prueba. | Pendiente de incorporar el backend |
| Instalación y configuración | Entorno virtual, dependencias y variables de entorno. | Pendiente |
| Modelo de datos | Entidades, campos, relaciones y restricciones. | Pendiente |
| Documentación de la API | Endpoints, métodos, permisos y ejemplos de solicitudes y respuestas. | Pendiente |
| Administración de contenido | Configuración y uso de Django Admin. | Pendiente |
| Pruebas | Casos de prueba, ejecución y resultados. | Pendiente |
| Despliegue | Publicación del backend y conexión con PostgreSQL. | Pendiente |

Los enlaces se incorporarán cuando los documentos y las páginas estén disponibles.

## Seguimiento de tareas y calidad

Las tareas del backend se gestionarán mediante **GitHub Issues**. Cada issue permitirá consultar su descripción, criterios de aceptación, avances y evidencias.

Hasta definir si el backend tendrá un repositorio independiente, se utilizará el repositorio actual del portfolio como referencia de seguimiento.

| Categoría | Acceso directo |
|---|---|
| Todas las issues | [[Consultar issues del proyecto](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue) |
| Tareas pendientes | [[Consultar issues abiertas](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aopen)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aopen) |
| Backend | [[Consultar issues de backend](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20backend)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20backend) |
| Base de datos | [[Consultar issues de PostgreSQL](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20PostgreSQL)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20PostgreSQL) |
| API e integración | [[Consultar issues de API](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20API)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20API) |
| QA y pruebas | [[Consultar issues de QA y testing](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20%28QA%20OR%20testing%20OR%20pruebas%29)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20%28QA%20OR%20testing%20OR%20pruebas%29) |
| Tareas finalizadas | [[Consultar issues cerradas](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aclosed)](https://github.com/aubarcito48/portfolio/issues?q=is%3Aissue%20is%3Aclosed) |

Estos accesos filtran las issues por su estado o por palabras presentes en su contenido.

Las actividades de calidad previstas abarcan:

- Pruebas unitarias de modelos y validaciones.
- Pruebas de integración con la base de datos.
- Pruebas de endpoints y respuestas de la API.
- Verificación de autenticación y permisos.
- Pruebas de datos inválidos y manejo de errores.
- Pruebas funcionales del frontend conectado al backend.
- Pruebas de regresión y recorridos de extremo a extremo con Playwright.

La accesibilidad de la interfaz seguirá verificándose en el frontend después de integrar los datos dinámicos.

## Configuración y seguridad

La configuración deberá contemplar:

- Uso de variables de entorno para credenciales y datos sensibles.
- Exclusión de secretos del repositorio.
- Restricción de las operaciones de modificación a usuarios autorizados.
- Validación de la información recibida.
- Configuración de los orígenes permitidos para la integración con el frontend.
- Configuración de protección CSRF cuando corresponda al mecanismo de autenticación.
- Desactivación del modo de depuración en producción.
- Uso de HTTPS en producción.

Las decisiones de seguridad se documentarán junto con su implementación.

## Enlaces

- [[Repositorio actual del portfolio](https://github.com/aubarcito48/portfolio)](https://github.com/aubarcito48/portfolio)
- [[Perfil de GitHub](https://github.com/aubarcito48)](https://github.com/aubarcito48)
- [[Perfil de LinkedIn](https://www.linkedin.com/in/aubar48/)](https://www.linkedin.com/in/aubar48/)

**Repositorio del backend:** pendiente de definir si será independiente o estará dentro del repositorio actual.

**URL pública de la API:** pendiente de despliegue.

## Estado actual

Frontend terminado, según el avance informado del proyecto.

Backend en etapa de documentación y planificación del Sprint 2. La implementación con Python, Django y PostgreSQL constituye la siguiente etapa.

**Responsable:** Nahuel Argandoña.