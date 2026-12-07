# Proyecto de software basado en herramientas de integración continua

## Entrega 3 y sustentación (semanas 7 y 8): contenedores, Jenkins, Travis CI y Codeship

| Campo | Dato |
|---|---|
| Integrantes | Yenny Patricia Arias Siso · Jhoan Camacho Olarte · Sebastian Serrano Almanza · Julian David Ortiz Bedoya · Jhonatan David Lopez Bermudez *(tomados de la portada de la entrega de la semana 5; [PENDIENTE: el grupo confirma que la lista sigue vigente])* |
| Módulo | Énfasis Profesional I (Integración Continua) |
| Grupo | B03 |
| Docente | Edward Reyes Corredor |
| Institución | Politécnico Grancolombiano |
| Nivel académico / tipo de entrega | Pregrado / Proyecto |
| Repositorio | https://github.com/JulianCodeLab/inventario-chill |
| Rama de la entrega | `entrega-semanas7-8` |
| Pull Request | https://github.com/JulianCodeLab/inventario-chill/pull/2 |
| Fecha | [PENDIENTE: fecha de entrega definitiva] |
| Enlace del video | [PENDIENTE: enlace del video único; ver sección 18] |

> **Documento base.** Este archivo es una base técnica para que el grupo redacte el documento final. Los datos técnicos y las evidencias son reales y verificables; las responsabilidades, opiniones, fechas y enlaces marcados como [PENDIENTE] los completan los integrantes. Las capturas están en `docs/evidencias/`.
>
> **Nota de formato.** Este archivo está en Markdown. Contiene la estructura y las referencias, pero no es la versión final con formato APA paginado. En la sección 20 están las instrucciones para exportarlo a Word o PDF.

---

## Tabla de contenido

1. [Introducción](#1-introducción)
2. [Objetivos y alcance](#2-objetivos-y-alcance)
3. [Requisitos originales y aclaraciones del docente](#3-requisitos-originales-y-aclaraciones-del-docente)
4. [Estado inicial y arquitectura conservada](#4-estado-inicial-y-arquitectura-conservada)
5. [Pruebas CRUD](#5-pruebas-crud)
6. [Integración de GitHub, Docker y Jenkins](#6-integración-de-github-docker-y-jenkins)
7. [Travis CI y plataforma remota utilizada](#7-travis-ci-y-plataforma-remota-utilizada)
8. [Uso de GitHub Actions como alternativa](#8-uso-de-github-actions-como-alternativa)
9. [Situación de Codeship y consulta pendiente](#9-situación-de-codeship-y-consulta-pendiente)
10. [Qué aporta cada herramienta al proyecto](#10-qué-aporta-cada-herramienta-al-proyecto)
11. [Historial de cambios](#11-historial-de-cambios)
12. [Problemas reales y soluciones](#12-problemas-reales-y-soluciones)
13. [Procedimiento paso a paso](#13-procedimiento-paso-a-paso)
14. [Evidencias](#14-evidencias)
15. [Matriz de requisitos](#15-matriz-de-requisitos)
16. [Responsabilidades por integrante](#16-responsabilidades-por-integrante)
17. [Opiniones y aprendizajes individuales](#17-opiniones-y-aprendizajes-individuales)
18. [Video de sustentación](#18-video-de-sustentación)
19. [Limitaciones y tareas pendientes](#19-limitaciones-y-tareas-pendientes)
20. [Indicaciones para exportar a Word/PDF con normas APA 7](#20-indicaciones-para-exportar-a-wordpdf-con-normas-apa-7)
21. [Referencias](#21-referencias)

---

## 1. Introducción

Inventario Chill es una aplicación web en Flask que registra, consulta, actualiza y elimina productos (CRUD) sobre PostgreSQL 16. En la semana 3 se contenerizó con Docker en dos servicios comunicados, `app` y `db`. En la semana 5 se automatizó con un pipeline de Jenkins que tiene las etapas Checkout, Build, Test y Deploy local.

En esta tercera entrega, el enunciado pide que la plataforma quede integrada con contenedores, Jenkins, Travis CI y Codeship. También pide un documento con el historial de cambios, las soluciones a los problemas, las responsabilidades y las opiniones del equipo (Politécnico Grancolombiano, s.f.). Este documento explica qué se implementó, qué se verificó y qué sigue pendiente. Además, separa lo que se dijo en clase del estado actual de los servicios, consultado en su documentación oficial.

## 2. Objetivos y alcance

### 2.1 Objetivo general

Completar la integración continua de Inventario Chill añadiendo una CI remota, que se activa con cada push y con cada Pull Request de GitHub, a la integración local ya existente con Docker y Jenkins, sin modificar la aplicación ni su infraestructura.

### 2.2 Objetivos específicos

- Reforzar las pruebas pytest de las cuatro operaciones CRUD sin reducir la cobertura existente.
- Dejar `.travis.yml` preparado y reproducible en la raíz del repositorio.
- Implementar GitHub Actions como alternativa autorizada si Travis CI exige pago.
- Documentar el estado de Codeship con evidencia oficial y preparar la consulta académica correspondiente.
- Consolidar el historial, los problemas, las responsabilidades y las opiniones, y preparar el guion del video.

### 2.3 Alcance

**Incluido:** pruebas en `app/tests/test_app.py`, archivos `.travis.yml` y `.github/workflows/ci.yml`, este documento, `docs/guion-sustentacion.md` y las evidencias en `docs/evidencias/`.

**Fuera del alcance:** cambios en la aplicación, el Dockerfile, los archivos Compose, el SQL o el Jenkinsfile; publicar imágenes; desplegar en servicios externos; exponer el Jenkins local a Internet.

## 3. Requisitos originales y aclaraciones del docente

### 3.1 Enunciado original

Para las semanas 7 y 8, la guía del proyecto indica: «la plataforma de software debe estar totalmente integrada con contenedores, Jenkins, Travis CI y Codeship. El historial de cambios y sugerencias para la solución de problemas deben estar consolidados en un documento, así como las responsabilidades y opiniones» (Politécnico Grancolombiano, s.f., p. 5).

### 3.2 Aclaraciones de la sesión del 30 de noviembre de 2026

La siguiente información proviene de la transcripción de la sesión sincrónica del grupo B03 (Reyes Corredor, 2026). Es lo que dijo el docente en la clase. No es una verificación del estado actual de los servicios, que se revisa en las secciones 7 a 9.

| Tema | Lo dicho en la sesión (marca de tiempo) |
|---|---|
| Alternativas a Travis | Si Travis cobra, se puede usar otra herramienta similar, por ejemplo GitHub Actions, CircleCI, AppVeyor o Buildkite: «Es válido si ustedes ven que de pronto Travis [...] les va a cobrar» (10:43 a 14:44). A la propuesta de un estudiante de usar GitHub Actions responde que busquen una herramienta «que sea gratuita y que la puedan implementar. No hay problema» (59:55). |
| No pagar | «la idea es que no paguen [...] porque se supone que el proyecto la idea es integrarlo con herramientas de software libre» (aprox. 14:44 en adelante). |
| Travis frente a Jenkins | No se trata de reemplazar Jenkins, sino de explicar qué aporta la herramienta en la nube que Jenkins no ofrece (19:35 a 20:31). |
| Codeship | Hay que revisar qué características tiene y qué le aporta al proyecto, tomar pantallazos y documentarlo (1:00:18 en adelante). La autorización para reemplazar Travis **no** menciona a Codeship de forma explícita. |
| Documento | Debe incluir responsabilidades («Juan hizo esto...») y opiniones de cada integrante. |
| Video | Deben participar todos y puede durar de 5 a 10 minutos. Se puede grabar por partes, pero se entrega unido en un solo video. Hay que verificar que el docente pueda abrir el enlace (1:02:48 a 1:05:35). |
| Fechas | Según la sesión, la entrega se abre el sábado 5 de diciembre y cierra el 8 de diciembre de 2026. [PENDIENTE: confirmar fecha y hora efectivas en el aula virtual]. |

El tutorial del aula sobre Travis CI crea un repositorio de ejemplo con `hola.py` (*Integración de Travis CI con GitHub*, s.f.). En esta entrega se aplicó el mismo procedimiento al repositorio existente `inventario-chill` y a sus pruebas reales, sin crear un repositorio nuevo.

### 3.3 Requisitos definidos por el grupo

- Incluir `.travis.yml` en la raíz como configuración preparada.
- Usar formato APA 7. Es un requisito definido por el grupo; no se encontró en los materiales del docente que se revisaron.
- Documentar la limitación de Docker en el plan gratuito de Codeship (ver la sección 9.2 sobre qué se pudo verificar).

## 4. Estado inicial y arquitectura conservada

### 4.1 Diagnóstico inicial (6 de diciembre de 2026)

Se clonó el repositorio y se creó la rama `entrega-semanas7-8` a partir de `origin/main`, en el commit `fbb8d3d` («Merge pull request #1 from JulianCodeLab/semana5-jenkins»). El repositorio no tenía `AGENTS.md`. Todos los datos de referencia coincidieron con los archivos:

| Elemento | Valor verificado en `main` |
|---|---|
| Lenguaje y librerías | Python 3.12 (`python:3.12-slim`), `Flask>=3.1,<4`, `psycopg[binary]>=3.2,<4` |
| Base de datos | `postgres:16`, inicializada con `database/init.sql` (tabla `productos`) |
| Servicios / red / volumen | `app`, `db` / `inventario-red` / `postgres_data` |
| Puertos | App interno 5000; Compose local `127.0.0.1:5000:5000`; PostgreSQL 5432 sin publicar |
| Variables | `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (`DB_HOST=db`) |
| Override de Jenkins | `docker-compose.jenkins.yml`: `ports: !override` → `0.0.0.0:5000:5000` dentro de Docker-in-Docker; requiere Docker Compose 2.24.4 o superior |
| Pipeline | Checkout, Build (`inventario-chill-app:${BUILD_NUMBER}`), Test (pytest en `python:3.12-slim`, `pytest>=8,<10`), Deploy local (proyecto `inventario-chill-jenkins`) |
| Credenciales de Jenkins (solo IDs) | `inventario-db-host`, `inventario-db-name`, `inventario-db-user`, `inventario-db-password` |
| Pruebas | `app/tests/test_app.py`: **33 aprobadas** en la ejecución de línea base sobre `main` (evidencia E01) |

### 4.2 Arquitectura conservada

Esta entrega no modificó `app/`, salvo las pruebas, ni `Dockerfile`, `docker-compose.yml`, `docker-compose.jenkins.yml`, `database/init.sql` o `Jenkinsfile`. El comando de la etapa Test de Jenkins (`python -m pytest app/tests/ -v --junitxml=reports/pytest.xml`) sigue funcionando sin cambios con las pruebas nuevas.

```
             GitHub (repositorio inventario-chill)
              │ push / pull request          │ checkout scm (manual: Build Now)
              ▼                              ▼
   CI remota (GitHub Actions;          Jenkins en el PC de Julián
   .travis.yml preparado)              http://localhost:8080
   ─ Python 3.12 + pytest              ─ Build → Test → Deploy local
   ─ docker build (sin publicar)       ─ docker compose: app + db (PostgreSQL 16)
   ─ reporte JUnit como artefacto        red inventario-red, volumen postgres_data
```

Los runners remotos tienen su propio `localhost`: no pueden acceder a `localhost:5000` ni a `localhost:8080` del PC de Julián. Por eso las dos integraciones se complementan sin conectarse entre sí. La CI remota valida cada cambio en la nube y Jenkins mantiene el despliegue local con PostgreSQL real.

## 5. Pruebas CRUD

### 5.1 Pruebas por operación

| Operación | Ruta | Pruebas principales | Qué verifican |
|---|---|---|---|
| Crear | `POST /productos` | `test_registra_producto_y_confirma_al_usuario`, `test_registro_invalido_no_escribe` | La sentencia `INSERT INTO productos (...) VALUES (%s, %s, %s, %s)`, los parámetros ya limpios (`Decimal` para el precio), el mensaje de confirmación y que un dato inválido no llega a la base |
| Leer | `GET /` | `test_lista_productos_registrados` *(nueva)*, `test_consulta_inventario_vacio`, `test_busqueda_trata_el_texto_como_parametro`, `test_escapa_html_de_productos` | El `SELECT ... FROM productos ... ORDER BY id DESC`, los parámetros `%%` sin búsqueda, que cada fila se muestre con el precio en dos decimales y los enlaces Editar/Eliminar, que la búsqueda vaya como parámetro (no concatenada en el SQL) y que se escape el HTML |
| Actualizar | `POST /productos/<id>/actualizar` | `test_actualiza_producto` *(reforzada)*, `test_actualizacion_invalida_no_escribe`, `test_formulario_editar_muestra_producto` | El `UPDATE productos SET ... WHERE id = %s RETURNING id`, los parámetros con el id al final, la redirección a `/` y el mensaje «Producto actualizado correctamente.» |
| Eliminar | `POST /productos/<id>/eliminar` | `test_elimina_producto` *(reforzada)* | El `DELETE FROM productos WHERE id = %s RETURNING id`, el parámetro `(7,)`, la redirección y el mensaje «Producto eliminado correctamente.» |
| Transversales | — | `test_producto_inexistente_devuelve_404` (3), `test_cambios_sin_token_no_acceden_a_la_base` (3), `test_cambios_con_token_incorrecto_no_acceden_a_la_base` (3, *nueva*), validaciones (16), `/health`, error 503 | 404 cuando el producto no existe, protección CSRF con token ausente o falsificado, límites de los datos y que no se expongan detalles internos |

### 5.2 Cambios realizados

- Se conservaron las 33 pruebas existentes. Ninguna se eliminó ni se debilitó.
- Se agregaron 4 casos: 1 de lectura con productos y 3 de token CSRF incorrecto (parametrizado). Total: **37**.
- Se reforzaron las pruebas de crear, actualizar y eliminar para que verifiquen también la **sentencia SQL** y, en actualizar y eliminar, el **mensaje al usuario**.
- La protección CSRF de la aplicación no se desactivó: las pruebas usan un token válido de sesión de prueba (`token-pruebas`).
- No se agregó `pytest` a `app/requirements.txt`. Se instala solo en las pruebas, con el mismo rango que usa Jenkins (`pytest>=8,<10`), así que no hizo falta un archivo de dependencias de desarrollo.

### 5.3 Alcance de los dobles de prueba (mocks)

Las pruebas reemplazan la conexión a PostgreSQL por un `MagicMock`. Comprueban qué responde la aplicación y **qué SQL y qué parámetros envía**, pero **no comprueban la persistencia real en PostgreSQL** (restricciones `CHECK`, tipos `NUMERIC`, transacciones). La comunicación real con la base se comprueba en la etapa Deploy local de Jenkins, mediante el healthcheck de `/health` y la respuesta HTTP 200. No se agregaron pruebas de integración con una base real, porque requerirían un servicio PostgreSQL aislado y una ejecución separada; quedan como mejora opcional (sección 19).

### 5.4 Resultados reales

| Ejecución | Entorno | Resultado | Evidencia |
|---|---|---|---|
| Línea base (`main`, `fbb8d3d`) | Windows 11, Python 3.12.10, pytest 9.2.0, entorno virtual aislado | 33 aprobadas, 0 fallidas, 0 omitidas | E01 |
| Rama `entrega-semanas7-8` | Mismo entorno | **37 aprobadas, 0 fallidas, 0 omitidas** (0,56 s) | E02 |
| GitHub Actions, push (run 47761085194) | `ubuntu-24.04`, Python 3.12.16, pytest 9.2.0 | **37 aprobadas** (0,83 s); imagen `inventario-chill-app:ci-1` construida; artefacto `reporte-pytest` | E05 |
| GitHub Actions, pull_request (run 47761260361) | Mismo runner | Check aprobado (36 s) | E04 |
| Jenkins (PC de Julián) | `python:3.12-slim` | [PENDIENTE: ejecución nueva después del merge] | E09 |

La ejecución #2 de Jenkins sobre `main` (semana 5) terminó con 33 pruebas aprobadas. Es un **antecedente histórico** y no valida los cambios de esta entrega.

## 6. Integración de GitHub, Docker y Jenkins

- **GitHub:** aloja el código, el historial y las ramas. Esta entrega se trabajó en la rama `entrega-semanas7-8` y se integra con un Pull Request revisado, sin commits directos a `main`.
- **Docker:** se conservan los dos contenedores comunicados por la red `inventario-red` y la persistencia en `postgres_data`. La CI remota construye la imagen con el mismo `Dockerfile`, pero no la publica.
- **Jenkins:** mantiene el pipeline de la semana 5 sin cambios. Clonar el repositorio **no** clona el servidor Jenkins, sus credenciales ni sus contenedores, que siguen en el PC de Julián. Después del merge, Julián debe ejecutar de nuevo el job `inventario-chill-ci` (ver la sección 13.4).

## 7. Travis CI y plataforma remota utilizada

### 7.1 Configuración preparada (`.travis.yml`)

```yaml
os: linux
dist: noble
language: python
python:
  - "3.12"
services:
  - docker
install:
  - python -m pip install --upgrade pip
  - python -m pip install -r app/requirements.txt "pytest>=8,<10"
script:
  - python -m pytest app/tests/ -v --junitxml=reports/pytest.xml
  - docker build -t "inventario-chill-app:travis-${TRAVIS_BUILD_NUMBER}" .
```

Decisiones, según la documentación oficial:

- `dist: noble` (Ubuntu 24.04) es una distribución vigente en Travis, y Python 3.12 tiene paquetes disponibles para ella. La distribución por defecto es `focal` (Travis CI, s.f.-c, s.f.-a).
- `services: docker` habilita Docker en el build (Travis CI, s.f.-b).
- En proyectos Python, Travis exige la clave `script` (Travis CI, s.f.-a). Si un comando de `script` falla, el build queda marcado como fallido.
- No tiene filtro `branches`, así que se validan los push de todas las ramas y los Pull Requests. La lectura del módulo destaca justamente la validación de Pull Requests como característica de Travis (Oliveros Acosta, s.f.-b).
- No usa `.env`, credenciales de Jenkins ni la base real de Julián.

### 7.2 Condiciones actuales de Travis CI (documentación oficial)

Según el FAQ de facturación de Travis CI (s.f.-d), el plan de prueba gratuito ofrece **10.000 créditos de build** con fecha de vencimiento, y Travis aplica una **validación de tarjeta de crédito** a cada usuario nuevo, con un cargo temporal que luego se devuelve. Los créditos OSS para repositorios públicos no vienen incluidos en el plan de prueba: se piden a soporte. Estas condiciones son las de la fecha de consulta (6 de diciembre de 2026) y pueden cambiar.

En clase, el docente mencionó un cobro de 15 USD una vez agotados los créditos (Reyes Corredor, 2026). Ese valor no se verificó en la documentación oficial y no se presenta como precio vigente.

### 7.3 Resultado del intento de conexión

[PENDIENTE: completar con lo que realmente ocurra. Instrucciones:

1. El propietario del repositorio (Julián) entra a https://app.travis-ci.com con «Sign in with GitHub».
2. Autoriza la GitHub App de Travis CI solo para `JulianCodeLab/inventario-chill`.
3. Toma una captura de cada pantalla (E06). Si Travis pide tarjeta, elegir un plan o un pago, **no pagar**: capturar esa pantalla y anotar aquí el texto exacto que muestra.
4. Si Travis permite ejecutar, se dispara un build (push a la rama o «Trigger build») y se capturan el log y el resultado.

Un colaborador no puede autorizar la GitHub App de Travis en un repositorio de otra persona: ese paso le corresponde al propietario.]

**Plataforma que ejecutó realmente el proyecto (al 7 de diciembre de 2026):** **GitHub Actions** (sección 8.3). Travis CI **no se ha ejecutado**: `.travis.yml` es una configuración preparada. Esta línea se actualiza si el intento de la sección 7.3 consigue ejecutarla.

## 8. Uso de GitHub Actions como alternativa

### 8.1 Motivo

El docente autorizó usar alternativas gratuitas como GitHub Actions cuando Travis exige pago (sección 3.2). Además, la documentación oficial de GitHub indica que los runners estándar alojados por GitHub son gratuitos en repositorios públicos (GitHub, s.f.-b), e `inventario-chill` es público. El workflow quedó preparado desde el inicio para tener una CI remota funcional, independientemente del resultado con Travis.

### 8.2 Configuración (`.github/workflows/ci.yml`)

| Aspecto | Configuración |
|---|---|
| Disparadores | `push` a `main` y a `entrega-semanas7-8`; `pull_request` hacia `main`; ejecución manual (`workflow_dispatch`) |
| Runner | `ubuntu-24.04` (GitHub alojado, Linux) |
| Permisos | `contents: read` (mínimo para checkout); `persist-credentials: false` |
| Pasos | `actions/checkout@v7` → `actions/setup-python@v7` (3.12, caché pip) → instalar dependencias → pytest → subir `reports/pytest.xml` con `actions/upload-artifact@v7` **siempre** (`if: always()`) → `docker build` |
| No hace | No publica imágenes, no despliega, no usa secretos ni `pull_request_target` |

Las versiones mayores de las acciones se verificaron el 6 de diciembre de 2026 en sus repositorios oficiales: checkout v7.0.1, setup-python v7.1.0 y upload-artifact v7.0.2 (GitHub, s.f.-c, s.f.-d, s.f.-e). La sintaxis de disparadores y permisos se basa en GitHub (s.f.-a).

### 8.3 Ejecución

| Run | Evento | Resultado |
|---|---|---|
| [47761085194](https://github.com/JulianCodeLab/inventario-chill/actions/runs/47761085194) | `push` a `entrega-semanas7-8` (commit `1d35840`), 7 de diciembre de 2026 | ✅ Success en 31 s: Python 3.12.16, **37 aprobadas** en 0,83 s, imagen `inventario-chill-app:ci-1` construida, 1 artefacto (`reporte-pytest`) |
| [47761260361](https://github.com/JulianCodeLab/inventario-chill/actions/runs/47761260361) | `pull_request` #2 hacia `main` | ✅ Check aprobado en 36 s |

Evidencias: captura del resumen del run (E05), log del paso de pruebas (`E05-github-actions-log-pytest.txt`) y el PR con sus checks (E04).

## 9. Situación de Codeship y consulta pendiente

### 9.1 Requisito original y qué se esperaba

El enunciado pide que la plataforma quede integrada con Codeship (Politécnico Grancolombiano, s.f.). En clase, el docente pidió revisar sus características, explicar qué le aporta al proyecto y documentarlo con pantallazos (Reyes Corredor, 2026).

### 9.2 Características históricas de Codeship

Según la lectura del módulo (Oliveros Acosta, s.f.-a), Codeship era una herramienta paga con funciones gratuitas limitadas, integrada con GitHub, Bitbucket y GitLab. Tenía dos modalidades:

- **Codeship Basic:** se configuraba desde la interfaz web, usaba máquinas preconfiguradas y, según la lectura, «no tiene soporte de Docker».
- **Codeship Pro:** se configuraba desde archivos del repositorio, definía contenedores para los ambientes y tenía «soporte nativo de Docker».

Otras funciones que describe la lectura: un tablero con el historial de builds en tres estados (completado, con fallas, en proceso), comandos de preparación y de prueba, y despliegue automático hacia servicios como Heroku o Amazon S3.

**Qué no se pudo verificar:** la diferencia entre Basic y Pro respecto a Docker proviene de la lectura del módulo. Las páginas oficiales de documentación de CodeShip que se consultaron el 6 de diciembre de 2026 («Basic vs. Pro» y «VM and infrastructure specifics») muestran ahora solo el aviso de fin de vida, y la página de precios de codeship.com responde con un error 404. Por eso **no se presenta como una condición actual** que «el plan gratuito no soporta Docker»: es una característica histórica documentada en la lectura del curso.

### 9.3 Estado actual (evidencia oficial)

El aviso oficial de CloudBees (s.f.), titulado «CloudBees CodeShip product end-of-life announcement», dice textualmente: «As of January 2026, Cloudbees no longer supports the Cloudbees CodeShip product» («Desde enero de 2026, CloudBees ya no da soporte al producto CloudBees CodeShip»). Recomienda migrar a CloudBees Unify y dirige las preguntas a CloudBees Support. El aviso no tiene fecha de actualización visible.

El aviso habla de **fin del soporte**. No dice expresamente si el servicio sigue aceptando registros o ejecutando builds, y eso no se comprobó.

### 9.4 Qué se comprobó y qué quedó bloqueado

| Aspecto | Estado |
|---|---|
| Aviso oficial de fin de vida | Verificado (captura E07) |
| Documentación técnica actual de Basic/Pro | No disponible: las páginas redirigen al aviso |
| Crear cuenta, conectar el repositorio o ejecutar un build | **No se intentó** ni se simuló. No hay cuentas, builds ni capturas de Codeship en esta entrega |
| Archivos de configuración de Codeship | No se agregaron, para no aparentar una integración que no existe |

### 9.5 Equivalencia funcional propuesta

| Función de Codeship (según la lectura) | Equivalente en el proyecto |
|---|---|
| Build automático en cada push, con estado verde/rojo | GitHub Actions (y `.travis.yml` preparado): pruebas y build en cada push y PR |
| Comandos de preparación y de prueba | Pasos de instalación y `pytest` del workflow |
| Builds basados en contenedores (Pro) | `docker build` con el Dockerfile del proyecto en la CI remota; Docker Compose en Jenkins |
| Historial de builds y log de errores | Pestaña Actions de GitHub e historial de Jenkins con reporte JUnit |
| Despliegue después de un build exitoso | Etapa Deploy local de Jenkins (no se despliega a servicios externos) |

### 9.6 Consulta sugerida para el docente

El grupo debe hacer esta consulta. No se envió ningún mensaje en su nombre.

> Profesor Edward, buenas. En la entrega 3 debemos integrar Codeship, pero CloudBees publicó que desde enero de 2026 ya no da soporte a CodeShip y que recomienda migrar a CloudBees Unify (https://docs.cloudbees.com/docs/cloudbees-common/latest/cloudbees-codeship-eol). Su documentación técnica ya no está disponible. En clase usted autorizó reemplazar Travis por GitHub Actions si había cobro, pero no mencionó Codeship. ¿Podemos acreditar el punto de Codeship documentando sus características (según la lectura 8), su estado actual con la evidencia oficial y la equivalencia funcional con nuestra CI en GitHub Actions? ¿O prefiere que usemos otra herramienta en su lugar? Grupo B03 – Inventario Chill.

**Respuesta del docente:** [PENDIENTE].

## 10. Qué aporta cada herramienta al proyecto

| Herramienta | Aporte a Inventario Chill |
|---|---|
| GitHub | Control de versiones, ramas y Pull Requests revisables; dispara la CI remota |
| Docker / Docker Compose | Entornos idénticos para la aplicación y PostgreSQL, red privada, persistencia y despliegue reproducible |
| Jenkins | Pipeline local completo con credenciales propias y despliegue con base real; lo administra el equipo |
| Travis CI | CI en la nube sin servidor propio y validación de PRs (Oliveros Acosta, s.f.-b); configuración preparada en `.travis.yml` |
| GitHub Actions | La misma validación en la nube, integrada en GitHub y gratuita en repositorios públicos (GitHub, s.f.-b); muestra el estado en cada PR y guarda el reporte JUnit |
| Codeship | Históricamente: CI/CD en la nube con modalidades Basic y Pro (Oliveros Acosta, s.f.-a); hoy sin soporte oficial (CloudBees, s.f.) |

Frente a Jenkins, la CI en la nube (Travis o GitHub Actions) valida cada push y cada PR de forma automática, sin depender de que el PC de Julián esté encendido, y muestra el resultado en el mismo PR antes del merge. Jenkins aporta lo que la nube no puede hacer aquí: desplegar con las credenciales y la base PostgreSQL reales del entorno local.

## 11. Historial de cambios

| Fecha | Commit | Autor | Cambio | Archivos |
|---|---|---|---|---|
| 2026-11-08 | `f8cd355` | JulianOrtiz1020 | Entrega semana 3: CRUD con Flask y PostgreSQL en Docker | Aplicación, Dockerfile, Compose, SQL |
| 2026-11-24 | `ba2fd41` | JulianOrtiz1020 | Entrega semana 5: pipeline Jenkins y pruebas automatizadas | Jenkinsfile, override de Jenkins, pruebas |
| 2026-11-24 | `fbb8d3d` | Julián David Ortiz | Merge del PR #1 (`semana5-jenkins`) | — |
| 2026-12-06 | `e58f4a7` | SebastianMax | Pruebas CRUD: SQL, lectura con productos y token CSRF incorrecto | `app/tests/test_app.py`, evidencias E01–E02 |
| 2026-12-06 | `e2f96e8` | SebastianMax | Configuración de Travis CI y workflow de GitHub Actions | `.travis.yml`, `.github/workflows/ci.yml` |
| 2026-12-06 | `1d35840` | SebastianMax | Documentación base, guion del video y capturas de evidencia | `docs/` |
| 2026-12-07 | [ver PR #2] | SebastianMax | Resultados de GitHub Actions y evidencias E04–E05 | `docs/` |

Un commit muestra quién hizo ese cambio, pero no recoge toda la participación de cada integrante. Las responsabilidades completas están en la sección 16.

## 12. Problemas reales y soluciones

| # | Problema | Causa | Solución comprobada |
|---|---|---|---|
| 1 | En el equipo del colaborador no había Git, GitHub CLI ni Python (solo el acceso directo de la Microsoft Store) | Equipo sin preparar | Instalación con `winget` de Git, GitHub CLI 2.106.1 y Python 3.12.10 |
| 2 | `gh auth login` no terminó en los 2 minutos de espera | El código de un solo uso esperaba la autorización en el navegador | Introducir el código en https://github.com/login/device; luego `gh auth status` confirmó la sesión |
| 3 | `git push` rechazado: «refusing to allow an OAuth App to create or update workflow `.github/workflows/ci.yml` without `workflow` scope» (E03) | El token de GitHub CLI no tenía el alcance `workflow` | `gh auth refresh -h github.com -s workflow` (el token quedó con `workflow`) y repetir el push: aceptado el 7 de diciembre de 2026 |
| 4 | Avisos «LF will be replaced by CRLF» al hacer commit | Conversión de fin de línea de Git en Windows; también apareció en la semana 5 | No afecta a Jenkins ni a la CI; los archivos se guardan con LF en el repositorio |
| 5 | Travis exige validar una tarjeta (según su FAQ) | Política actual de Travis CI | Usar GitHub Actions como alternativa autorizada. [PENDIENTE: evidencia propia, E06] |
| 6 | Codeship sin soporte desde enero de 2026 | Fin de vida anunciado por CloudBees | Documentación y equivalencia funcional; consulta al docente (sección 9.6) |

## 13. Procedimiento paso a paso

### 13.1 Equipo del colaborador (Windows)

1. Instalar las herramientas:
   ```powershell
   winget install --id Git.Git -e
   winget install --id GitHub.cli -e
   winget install --id Python.Python.3.12 -e
   ```
2. Iniciar sesión con la propia cuenta: `gh auth login --web --git-protocol https`. Agregar el alcance para workflows: `gh auth refresh -h github.com -s workflow`. Configurar Git con `gh auth setup-git`.
3. Clonar fuera de OneDrive y crear la rama:
   ```powershell
   git clone https://github.com/JulianCodeLab/inventario-chill.git
   cd inventario-chill
   git switch -c entrega-semanas7-8 origin/main
   ```
4. Ejecutar las pruebas en un entorno aislado:
   ```powershell
   py -3.12 -m venv .venv
   .\.venv\Scripts\python -m pip install -r app/requirements.txt "pytest>=8,<10"
   .\.venv\Scripts\python -m pytest app/tests/ -v --junitxml=reports/pytest.xml
   ```
   `.venv/` y `reports/` están en `.gitignore`.
5. Hacer commit, ejecutar `git push -u origin entrega-semanas7-8` y abrir el Pull Request hacia `main`.

### 13.2 Runner remoto (GitHub Actions)

1. Con cada push a la rama o a `main`, y con cada PR hacia `main`, GitHub ejecuta `.github/workflows/ci.yml` en `ubuntu-24.04`.
2. Para verlo: pestaña **Actions** del repositorio → workflow **CI** → abrir el run → job «Pruebas pytest y build Docker».
3. El reporte `reporte-pytest` se descarga en la sección **Artifacts** del run.

### 13.3 Travis CI (si el propietario lo activa)

Seguir las instrucciones de la sección 7.3. El archivo `.travis.yml` ya está en la raíz del repositorio.

### 13.4 PC de Julián (Jenkins), después del merge

1. Revisar y aprobar el PR en GitHub y hacer el merge a `main`.
2. Abrir http://localhost:8080 → job `inventario-chill-ci` → **Configure** y confirmar que la rama es `*/main`.
3. Pulsar **Build Now**. Comprobar que el checkout use el commit del merge (en la consola aparece «Checking out Revision ...»).
4. Verificar las cuatro etapas en verde (Checkout, Build, Test, Deploy local), el reporte de pruebas (37 aprobadas), que en la consola aparezca `Aplicacion: HTTP 200` y que la salida de `docker compose ps` muestre `app` y `db` en estado `healthy`.
5. Abrir la aplicación en el navegador del PC de Julián en http://localhost:5000.
6. **No** usar `docker compose down -v` ni `docker system prune`: borrarían el volumen con los datos.

## 14. Evidencias

Las evidencias de las semanas 3 y 5 son antecedentes históricos y conservan su numeración en sus propios documentos (por ejemplo, Figuras 1 a 34 de la entrega de la semana 5). Las evidencias de esta entrega usan el prefijo **E** y están en `docs/evidencias/`.

| N.º | Evidencia | Acción realizada | Propósito | Resultado | Requisito demostrado | Estado |
|---|---|---|---|---|---|---|
| E01 | `E01-pytest-linea-base-33-aprobadas.png` y `E01-pytest-linea-base-main.txt` (salida completa) | pytest sobre `main` antes de cualquier cambio | Tener una línea base real | 33 aprobadas | Pruebas existentes | ✅ Obtenida |
| E02 | `E02-pytest-37-aprobadas.png` y `E02-pytest-rama-entrega.txt` (salida completa) | pytest sobre la rama con las pruebas reforzadas | Validar los cambios en local | 37 aprobadas | Pruebas CRUD | ✅ Obtenida |
| E03 | `E03-push-rechazado-sin-scope-workflow.txt` | Primer `git push` de la rama | Registrar un problema real | Rechazado por falta del alcance `workflow` | Solución de problemas | ✅ Obtenida |
| E04 | `E04-pull-request-2.png` | Crear el PR #2 de `entrega-semanas7-8` hacia `main` | Mostrar la integración revisable | PR abierto, 3 commits, 2 checks | GitHub / historial | ✅ Obtenida |
| E05 | `E05-github-actions-run-exitoso.png` y `E05-github-actions-log-pytest.txt` | El push dispara el workflow CI | Demostrar una CI remota ejecutada | Success en 31 s; 37 aprobadas; 1 artefacto | CI remota (alternativa a Travis) | ✅ Obtenida |
| E06 | [Captura: pantallas de Travis CI] | El propietario intenta conectar Travis | Documentar el resultado real con Travis | [PENDIENTE] | Travis CI | ⏳ Pendiente (Julián) |
| E07 | `E07-aviso-fin-de-vida-codeship.png` | Abrir el aviso oficial de CloudBees (6 de diciembre de 2026) | Respaldar el estado de Codeship | Se ven la URL oficial y el texto completo del aviso | Codeship | ✅ Obtenida |
| E08 | [Captura: configuración del job en Jenkins con `*/main`] | Revisar el job después del merge | Confirmar la rama | [PENDIENTE] | Jenkins | ⏳ Pendiente (Julián) |
| E09 | [Captura: Stage View con 4 etapas + resultados de tests] | Build Now después del merge | Validar en Jenkins los cambios nuevos | [PENDIENTE] | Jenkins + pruebas | ⏳ Pendiente (Julián) |
| E10 | [Captura: consola con `Aplicacion: HTTP 200` y `docker compose ps`] | Etapa Deploy local | Salud de los contenedores y respuesta HTTP | [PENDIENTE] | Contenedores | ⏳ Pendiente (Julián) |
| E11 | [Captura: aplicación en localhost:5000] | Abrir el navegador en el PC de Julián | Mostrar la aplicación funcionando | [PENDIENTE] | Resultado final | ⏳ Pendiente (Julián) |

Reglas para las capturas: que sean legibles, que no muestren secretos (contraseñas, tokens, valores de `.env` o de las credenciales de Jenkins) y que en el documento final cada una lleve número de figura, título en cursiva y la nota «Elaboración propia».

## 15. Matriz de requisitos

| Requisito | Implementación | Evidencia | Estado |
|---|---|---|---|
| Integración con contenedores | Dockerfile y Compose conservados; `docker build` en la CI | E05, E10 | ✅ Build verificado en GitHub Actions · ⏳ Despliegue en Jenkins pendiente |
| Jenkins | Pipeline de la semana 5 sin cambios, compatible con las 37 pruebas | E08–E10 | ⏳ Ejecución nueva pendiente (Julián) |
| Travis CI | `.travis.yml` preparado | E06 | 🟡 Preparado, no ejecutado |
| Alternativa a Travis | `.github/workflows/ci.yml` | E04, E05 | ✅ Ejecutado en remoto (push y PR) |
| Codeship | Documentación, estado oficial y equivalencia funcional | E07 | 🔴 Bloqueado (fin de vida) · consulta pendiente |
| Pruebas CRUD | 37 pruebas (crear, leer, actualizar, eliminar) | E02 | ✅ Verificado en local |
| Historial de cambios | Sección 11 | `git log`, PR | ✅ |
| Solución de problemas | Sección 12 | E03 | ✅ |
| Responsabilidades | Sección 16 | — | ⏳ Pendiente (grupo) |
| Opiniones | Sección 17 | — | ⏳ Pendiente (grupo) |
| Video único (5–10 min) | `docs/guion-sustentacion.md` | Sección 18 | ⏳ Pendiente (grupo) |

## 16. Responsabilidades por integrante

[PENDIENTE: cada integrante completa su fila con su participación real. No se deben inferir responsabilidades solo a partir de los commits].

| Integrante | Rol | Responsabilidades y aportes en las semanas 3, 5 y 7–8 |
|---|---|---|
| Yenny Patricia Arias Siso | [PENDIENTE] | [PENDIENTE] |
| Jhoan Camacho Olarte | [PENDIENTE] | [PENDIENTE] |
| Sebastian Serrano Almanza | [PENDIENTE] | [PENDIENTE] |
| Julian David Ortiz Bedoya | [PENDIENTE] | [PENDIENTE] |
| Jhonatan David Lopez Bermudez | [PENDIENTE] | [PENDIENTE] |

## 17. Opiniones y aprendizajes individuales

[PENDIENTE: cada integrante escribe su opinión con sus propias palabras].

### 17.1 Yenny Patricia Arias Siso

- Opinión sobre el proyecto: [PENDIENTE]
- Aprendizaje principal: [PENDIENTE]

### 17.2 Jhoan Camacho Olarte

- Opinión sobre el proyecto: [PENDIENTE]
- Aprendizaje principal: [PENDIENTE]

### 17.3 Sebastian Serrano Almanza

- Opinión sobre el proyecto: [PENDIENTE]
- Aprendizaje principal: [PENDIENTE]

### 17.4 Julian David Ortiz Bedoya

- Opinión sobre el proyecto: [PENDIENTE]
- Aprendizaje principal: [PENDIENTE]

### 17.5 Jhonatan David Lopez Bermudez

- Opinión sobre el proyecto: [PENDIENTE]
- Aprendizaje principal: [PENDIENTE]

## 18. Video de sustentación

- Enlace: [PENDIENTE]
- Duración: [PENDIENTE] (orientativa: 5 a 10 minutos)
- Antes de entregar, verificar que el enlace se abra en una ventana de incógnito o con una cuenta distinta. El docente advirtió que muchas veces no tiene acceso a los videos subidos a Drive.
- El guion está en `docs/guion-sustentacion.md`.

## 19. Limitaciones y tareas pendientes

- Las pruebas usan mocks: no validan la persistencia real en PostgreSQL. Como mejora opcional, se podría agregar una prueba de integración con un servicio PostgreSQL aislado en la CI, separada del comando de Jenkins.
- Travis CI: falta que el propietario intente conectarlo y documente el resultado real (E06).
- Codeship: falta la respuesta del docente a la consulta de la sección 9.6.
- Jenkins: falta una ejecución nueva sobre `main` después del merge (E08–E11).
- Docker no estaba instalado en el equipo del colaborador. La construcción de la imagen se verifica en la CI remota y en Jenkins.
- Falta completar las responsabilidades, las opiniones, el enlace del video, la fecha de entrega y el formato final APA.

## 20. Indicaciones para exportar a Word/PDF con normas APA 7

1. Abrir el archivo en Word (o convertirlo con `pandoc docs/entrega-semanas7-8.md -o entrega.docx`) y revisarlo visualmente. Este Markdown **no** fue revisado con formato final.
2. Márgenes de 2,54 cm, tamaño carta; número de página arriba a la derecha.
3. Letra Times New Roman 12, Calibri 11 o Arial 11; interlineado doble; sangría de 1,27 cm en la primera línea de cada párrafo.
4. Títulos con los estilos «Título 1» a «Título 3»: nivel 1 centrado y en negrita; nivel 2 alineado a la izquierda y en negrita; nivel 3 alineado a la izquierda, en negrita y cursiva.
5. Portada de estudiante: título, integrantes, institución, módulo, docente y fecha.
6. Insertar la tabla de contenido automática de Word (Referencias → Tabla de contenido) para que se actualice con los números de página.
7. Tablas y figuras: número en negrita (*Tabla 1*, *Figura 1*), título en cursiva en la línea siguiente y nota «Elaboración propia» debajo de cada captura.
8. Referencias: en una página nueva, en orden alfabético, con **sangría francesa de 1,27 cm** e interlineado doble.
9. Quitar los marcadores [PENDIENTE] antes de entregar y revisar el documento final completo.

## 21. Referencias

CloudBees. (s.f.). *CloudBees CodeShip product end-of-life announcement*. Recuperado el 6 de diciembre de 2026, de https://docs.cloudbees.com/docs/cloudbees-common/latest/cloudbees-codeship-eol

GitHub. (s.f.-a). *Workflow syntax for GitHub Actions*. GitHub Docs. https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax

GitHub. (s.f.-b). *GitHub Actions billing*. GitHub Docs. Recuperado el 6 de diciembre de 2026, de https://docs.github.com/en/billing/concepts/product-billing/github-actions

GitHub. (s.f.-c). *actions/checkout* [Repositorio de software]. https://github.com/actions/checkout

GitHub. (s.f.-d). *actions/setup-python* [Repositorio de software]. https://github.com/actions/setup-python

GitHub. (s.f.-e). *actions/upload-artifact* [Repositorio de software]. https://github.com/actions/upload-artifact

*Integración de Travis CI con GitHub* [Material de apoyo del aula virtual]. (s.f.). Módulo Énfasis Profesional I (Integración Continua), Politécnico Grancolombiano.

Jenkins. (s.f.). *Using a Jenkinsfile*. https://www.jenkins.io/doc/book/pipeline/jenkinsfile/

Oliveros Acosta, E. E. (s.f.-a). *Codeship, deployment pipelines y browser testing* [Lectura fundamental, Unidad 4, Escenario 8]. Politécnico Grancolombiano.

Oliveros Acosta, E. E. (s.f.-b). *Travis-CI, branch build flow y pull request build flow* [Lectura fundamental, Unidad 4, Escenario 7]. Politécnico Grancolombiano.

Politécnico Grancolombiano. (s.f.). *Proyecto grupal: Proyecto de software basado en herramientas de integración continua* [Enunciado de la entrega, módulo Énfasis Profesional I (Integración Continua)].

Reyes Corredor, E. (2026, 30 de noviembre). *Segundo bloque – Proyecto – Virtual, Integración Continua [Grupo B03]* [Transcripción de la sesión sincrónica]. Politécnico Grancolombiano.

Travis CI. (s.f.-a). *Build a Python project*. https://docs.travis-ci.com/user/languages/python/

Travis CI. (s.f.-b). *Use Docker in builds*. https://docs.travis-ci.com/user/docker/

Travis CI. (s.f.-c). *Build environment overview*. https://docs.travis-ci.com/user/reference/overview/

Travis CI. (s.f.-d). *Billing FAQ*. Recuperado el 6 de diciembre de 2026, de https://docs.travis-ci.com/user/billing-faq/
