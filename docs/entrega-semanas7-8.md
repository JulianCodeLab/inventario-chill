::: {custom-style="Portada"}
\ 

**Proyecto de software basado en herramientas de integración continua**

Entrega Semanas 7 y 8: Travis CI, Codeship e integración final

\ 

Yenny Patricia Arias Siso

Jhoan Camacho Olarte

Sebastian Serrano Almanza

Julian David Ortiz Bedoya

Jhonatan David Lopez Bermudez

\ 

Módulo: Énfasis Profesional I (Integración Continua)

Nivel académico: Pregrado

Tipo de entrega: Proyecto y sustentación

Docente: Edward Reyes Corredor

Politécnico Grancolombiano

Diciembre del 2026
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

::: {custom-style="TOC Title"}
Tabla de contenido
:::

::: {custom-style="TOC 11"}
Introducción
:::

::: {custom-style="TOC 11"}
Requisitos de la entrega
:::

::: {custom-style="TOC 21"}
Alcance según el enunciado
:::

::: {custom-style="TOC 21"}
Aclaraciones del docente
:::

::: {custom-style="TOC 11"}
Punto de partida del proyecto
:::

::: {custom-style="TOC 11"}
Pruebas automatizadas
:::

::: {custom-style="TOC 21"}
Pruebas CRUD
:::

::: {custom-style="TOC 21"}
Evidencia de las pruebas
:::

::: {custom-style="TOC 11"}
Travis CI
:::

::: {custom-style="TOC 21"}
Características
:::

::: {custom-style="TOC 21"}
Archivo .travis.yml
:::

::: {custom-style="TOC 21"}
Condiciones actuales y conexión con el repositorio
:::

::: {custom-style="TOC 11"}
GitHub Actions como alternativa a Travis CI
:::

::: {custom-style="TOC 21"}
Archivo ci.yml
:::

::: {custom-style="TOC 21"}
Descripción de los pasos
:::

::: {custom-style="TOC 21"}
Evidencia de la ejecución
:::

::: {custom-style="TOC 11"}
Codeship
:::

::: {custom-style="TOC 21"}
Características
:::

::: {custom-style="TOC 21"}
Estado actual
:::

::: {custom-style="TOC 21"}
Equivalencia con la integración implementada
:::

::: {custom-style="TOC 11"}
Integración de las herramientas
:::

::: {custom-style="TOC 21"}
Ejecución de Jenkins después de la integración
:::

::: {custom-style="TOC 11"}
Historial de cambios
:::

::: {custom-style="TOC 11"}
Solución de problemas
:::

::: {custom-style="TOC 11"}
Responsabilidades
:::

::: {custom-style="TOC 11"}
Opiniones
:::

::: {custom-style="TOC 11"}
Sustentación
:::

::: {custom-style="TOC 11"}
Conclusiones
:::

::: {custom-style="TOC 11"}
Referencias
:::

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

# Introducción

La integración continua busca que cada cambio se construya y se pruebe automáticamente, para detectar errores antes de que lleguen a la rama principal. En las entregas anteriores, el repositorio `inventario-chill` incorporó dos piezas de esa práctica: en la Semana 3, una aplicación Flask con CRUD de productos y una base PostgreSQL en dos contenedores Docker comunicados; en la Semana 5, un pipeline de Jenkins con las etapas Checkout, Build, Test y Deploy local.

Jenkins es un servidor que el equipo instala y administra. En la Semana 5 corrió en el equipo de Julian David Ortiz Bedoya; para esta entrega se instaló de la misma forma en el equipo de Sebastian Serrano Almanza, donde se ejecutó el pipeline sobre `main`. Travis CI, en cambio, es un servicio en la nube que se conecta con GitHub y valida automáticamente cada cambio de una rama y cada pull request, sin que el equipo mantenga un servidor (Oliveros Acosta, s.f.-b). Codeship cumplía un papel similar y, en su modalidad Pro, permitía definir los ambientes de construcción con contenedores (Oliveros Acosta, s.f.-a).

Esta entrega completa la integración del proyecto con esas herramientas. Se reforzaron las pruebas automatizadas, se configuró Travis CI y, como Travis CI exige registrar una tarjeta de crédito, se implementó GitHub Actions, la alternativa gratuita que el docente autorizó en la sesión del 30 de noviembre. También se documenta el estado actual de Codeship y se consolidan el historial de cambios, la solución de problemas, las responsabilidades y las opiniones del grupo.

# Requisitos de la entrega

## Alcance según el enunciado

El enunciado de las Semanas 7 y 8 indica que la plataforma de software debe estar totalmente integrada con contenedores, Jenkins, Travis CI y Codeship, y que el historial de cambios, las sugerencias para la solución de problemas, las responsabilidades y las opiniones deben quedar consolidados en un documento (Politécnico Grancolombiano, s.f.). Este documento cubre:

- Pruebas automatizadas de las cuatro operaciones CRUD.
- Configuración de Travis CI y de GitHub Actions como alternativa.
- Situación actual de Codeship y su equivalencia con la integración implementada.
- Historial de cambios, solución de problemas, responsabilidades y opiniones.

## Aclaraciones del docente

En la sesión sincrónica del 30 de noviembre de 2026, el docente hizo estas precisiones (Reyes Corredor, 2026):

- Si Travis CI cobra por su uso, se puede usar una herramienta similar y gratuita, como GitHub Actions. La idea es no pagar, porque el proyecto se plantea con herramientas libres.
- La herramienta en la nube no reemplaza a Jenkins. Se debe explicar qué le aporta al proyecto que Jenkins no ofrece.
- Para Codeship hay que revisar sus características, explicar qué le aporta al proyecto y documentarlo con pantallazos.
- La sustentación es un video de 5 a 10 minutos en el que participan todos los integrantes. Se puede grabar por partes, pero se entrega unido, y hay que verificar que el docente pueda abrir el enlace.

La autorización para reemplazar Travis CI no menciona a Codeship. Por eso su situación se trata por separado más adelante.

# Punto de partida del proyecto

El trabajo se hizo en la rama `entrega-semanas7-8`, creada desde `main` en el commit `fbb8d3d`, que corresponde a la unión de la entrega de la Semana 5. Antes de hacer cambios se verificó que el repositorio conservara la configuración de las entregas anteriores:

| Elemento | Configuración |
|---|---|
| Aplicación | Python 3.12, Flask y psycopg; puerto interno 5000 |
| Base de datos | PostgreSQL 16, puerto 5432 sin publicar |
| Docker Compose | Servicios `app` y `db`, red `inventario-red`, volumen `postgres_data` |
| Publicación local | `127.0.0.1:5000:5000` |
| Jenkins | Etapas Checkout, Build, Test y Deploy local; credenciales `inventario-db-*` |

Esta entrega no modificó la aplicación, el `Dockerfile`, los archivos de Docker Compose, el script SQL ni el `Jenkinsfile`. Las herramientas nuevas usan los mismos archivos y el mismo comando de pruebas que Jenkins.

# Pruebas automatizadas

## Pruebas CRUD

El archivo `app/tests/test_app.py` ya tenía 33 pruebas. Se conservaron todas y se agregaron 4, para un total de 37. Además, se reforzaron las pruebas de crear, actualizar y eliminar para que verifiquen la sentencia SQL que la aplicación envía a la base de datos y el mensaje que ve el usuario.

| Operación | Ruta | Qué se verifica |
|---|---|---|
| Crear | `POST /productos` | La sentencia `INSERT INTO productos`, los datos ya validados y el mensaje «Producto registrado correctamente» |
| Leer | `GET /` | El `SELECT` ordenado por id, que cada producto se muestre con su precio y sus botones Editar y Eliminar, y que la búsqueda viaje como parámetro |
| Actualizar | `POST /productos/<id>/actualizar` | La sentencia `UPDATE ... WHERE id = %s`, el id correcto y el mensaje «Producto actualizado correctamente» |
| Eliminar | `POST /productos/<id>/eliminar` | La sentencia `DELETE ... WHERE id = %s` y el mensaje «Producto eliminado correctamente» |

Las pruebas también comprueban que un formulario sin token de seguridad, o con un token falso, sea rechazado sin tocar la base de datos. La protección CSRF de la aplicación no se desactivó para las pruebas.

Las pruebas reemplazan la conexión a PostgreSQL por un objeto simulado (mock). Así verifican el comportamiento de la aplicación sin depender de una base real, pero no comprueban que los datos queden guardados en PostgreSQL. Esa comunicación real la verifica Jenkins en la etapa Deploy local, cuando la aplicación responde con HTTP 200 conectada a la base de datos.

El comando de pruebas es el mismo que usa la etapa Test de Jenkins:

```
python -m pytest app/tests/ -v --junitxml=reports/pytest.xml
```

## Evidencia de las pruebas

**Figura 1**

*Ejecución de las pruebas sobre main antes de los cambios*

![](evidencias/E01-pytest-linea-base-33-aprobadas.png){width=16cm}

*Nota.* Elaboración propia.

**Figura 2**

*Ejecución de las 37 pruebas en la rama entrega-semanas7-8*

![](evidencias/E02-pytest-37-aprobadas.png){width=16cm}

*Nota.* Elaboración propia.

Las pruebas se ejecutaron en Windows 11 con Python 3.12.10 y pytest 9.2.0, en un entorno virtual. Sobre `main` pasaron las 33 pruebas existentes (Figura 1) y, con los cambios, pasaron las 37 sin fallas ni omisiones (Figura 2).

# Travis CI

## Características

Travis CI se integra con GitHub en tres pasos: registrarse con la cuenta de GitHub, seleccionar el repositorio y crear el archivo `.travis.yml` en la raíz. Ese archivo define el lenguaje, la versión y los comandos de cada build. El ciclo de un build se divide principalmente en `install`, para las dependencias, y `script`, para la compilación y las pruebas. Travis CI también valida cada pull request antes de aprobarlo, lo que evita integrar cambios que no compilan o no pasan las pruebas (Oliveros Acosta, s.f.-b).

## Archivo .travis.yml

El archivo `.travis.yml` quedó en la raíz del repositorio. Su contenido (sin los comentarios) es:

```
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

Notas de diseño:

- `dist: noble` corresponde a Ubuntu 24.04, una de las distribuciones vigentes de Travis CI, que ofrece Python 3.12 (Travis CI, s.f.-a, s.f.-c).
- `services: docker` habilita Docker para construir la imagen con el `Dockerfile` del proyecto (Travis CI, s.f.-b).
- En proyectos Python, Travis CI exige la clave `script` (Travis CI, s.f.-a). Si una prueba o el build fallan, el build queda marcado como fallido.
- No hay filtro de ramas, así que se validan todas las ramas y los pull requests.
- No usa el archivo `.env`, las credenciales de Jenkins ni la base de datos real.

## Condiciones actuales y conexión con el repositorio

Según la documentación de facturación de Travis CI, el plan de prueba gratuito ofrece 10 000 créditos de build con fecha de vencimiento, y cada usuario nuevo debe pasar por una validación de tarjeta de crédito (Travis CI, s.f.-d). Por eso el grupo usó GitHub Actions como plataforma en la nube, según la autorización del docente.

El 8 de diciembre de 2026, Sebastian Serrano Almanza ingresó a `https://app.travis-ci.com` con la opción *Sign in with GitHub* y autorizó a Travis CI con su cuenta. Lo primero que mostró Travis CI fue la página de activación de la cuenta (*Enable access to CI/CD world*), que pide nombre, apellido y los datos de una tarjeta de crédito, y advierte que sin esa verificación no se puede usar toda la funcionalidad del servicio (Figura 3). No se registró ninguna tarjeta: se omitió ese paso.

Después de omitirlo, el panel mostró el aviso *Please select a plan in order to use Travis CI* y la lista de repositorios de la cuenta, en la que no aparece `inventario-chill`. El repositorio pertenece a la cuenta `JulianCodeLab`, y la cuenta de Sebastian tiene permiso de escritura, pero no de administrador; Travis CI solo permite activar un repositorio a quien lo administra. Por estas dos condiciones, la verificación con tarjeta y la falta de permisos de administrador, Travis CI no ejecutó builds del proyecto. El archivo `.travis.yml` queda preparado en el repositorio para activarlo si el propietario registra la cuenta, y la validación en la nube la realiza GitHub Actions.

**Figura 3**

*Solicitud de verificación con tarjeta de crédito al ingresar a Travis CI*

![](evidencias/E06-travis-ci-verificacion-tarjeta.png){width=16cm}

*Nota.* Elaboración propia.

# GitHub Actions como alternativa a Travis CI

GitHub Actions ejecuta flujos de trabajo definidos en archivos YAML dentro del mismo repositorio. Para los repositorios públicos, como `inventario-chill`, el uso de los runners estándar alojados por GitHub es gratuito (GitHub, s.f.-b). Cumple la misma función que se esperaba de Travis CI: cada vez que se sube un cambio, o se abre un pull request hacia `main`, instala las dependencias, ejecuta las pruebas y construye la imagen Docker.

## Archivo ci.yml

El archivo `.github/workflows/ci.yml` contiene (sin los comentarios):

```
name: CI

on:
  push:
    branches:
      - main
      - entrega-semanas7-8
  pull_request:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  pruebas-y-build:
    name: Pruebas pytest y build Docker
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - name: Checkout
        uses: actions/checkout@v7
        with:
          persist-credentials: false
      - name: Instalar Python 3.12
        uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: app/requirements.txt
      - name: Instalar dependencias
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r app/requirements.txt "pytest>=8,<10"
      - name: Ejecutar pruebas CRUD
        run: python -m pytest app/tests/ -v --junitxml=reports/pytest.xml
      - name: Guardar reporte JUnit
        if: ${{ always() }}
        uses: actions/upload-artifact@v7
        with:
          name: reporte-pytest
          path: reports/pytest.xml
          if-no-files-found: warn
          retention-days: 30
      - name: Construir imagen Docker
        run: docker build -t "inventario-chill-app:ci-${{ github.run_number }}" .
```

## Descripción de los pasos

| Paso | Función |
|---|---|
| Checkout | Descarga el código del commit que disparó la ejecución (GitHub, s.f.-c) |
| Instalar Python 3.12 | Prepara Python 3.12 y guarda en caché las dependencias de pip (GitHub, s.f.-d) |
| Instalar dependencias | Instala `app/requirements.txt` y pytest, con el mismo rango de versiones que Jenkins |
| Ejecutar pruebas CRUD | Corre las 37 pruebas con el mismo comando que la etapa Test de Jenkins |
| Guardar reporte JUnit | Guarda `reports/pytest.xml` como artefacto, incluso si alguna prueba falla (GitHub, s.f.-e) |
| Construir imagen Docker | Construye la imagen con el `Dockerfile` del proyecto, sin publicarla |

Notas de diseño:

- `permissions: contents: read` deja al flujo solo con permiso de lectura sobre el repositorio (GitHub, s.f.-a).
- El flujo no usa secretos ni despliega: el despliegue sigue a cargo de Jenkins.
- Las versiones de las acciones (v7) se verificaron en sus repositorios oficiales el 6 de diciembre de 2026.

## Evidencia de la ejecución

**Figura 4**

*Pull request #2 de la rama entrega-semanas7-8 hacia main*

![](evidencias/E04-pull-request-2.png){width=16cm}

*Nota.* Elaboración propia.

**Figura 5**

*Ejecución exitosa del flujo CI en GitHub Actions*

![](evidencias/E05-github-actions-run-exitoso.png){width=16cm}

*Nota.* Elaboración propia.

El 7 de diciembre de 2026, el push de la rama disparó la ejecución 47761085194, que terminó con *Success* en 31 segundos: Python 3.12.16, las 37 pruebas aprobadas, la imagen `inventario-chill-app:ci-1` construida y el reporte guardado como artefacto (Figura 5). Al abrir el pull request #2 (Figura 4), GitHub ejecutó otra vez el flujo sobre el pull request, también con resultado exitoso. Desde entonces, cada cambio subido a la rama o al pull request vuelve a ejecutarlo automáticamente.

# Codeship

## Características

Codeship es una herramienta de integración y despliegue continuo que se conecta con GitHub, Bitbucket y GitLab. Era una herramienta paga, con funciones gratuitas limitadas, y tenía dos modalidades (Oliveros Acosta, s.f.-a):

- **Codeship Basic:** se configuraba desde la interfaz web, construía en máquinas preconfiguradas y no tenía soporte de Docker.
- **Codeship Pro:** se configuraba desde archivos del repositorio, permitía definir contenedores para los ambientes y tenía soporte nativo de Docker.

Su tablero mostraba el historial de builds en tres estados (completado, con fallas y en proceso), y cada proyecto se configuraba con comandos de preparación, comandos de prueba y un despliegue automático opcional hacia servicios como Heroku o Amazon S3 (Oliveros Acosta, s.f.-a).

## Estado actual

**Figura 6**

*Aviso oficial de fin de vida de CloudBees CodeShip*

![](evidencias/E07-aviso-fin-de-vida-codeship.png){width=16cm}

*Nota.* Elaboración propia.

CloudBees, la empresa propietaria, publicó que desde enero de 2026 ya no da soporte a CodeShip y recomienda migrar a CloudBees Unify (CloudBees, s.f.) (Figura 6). Las páginas de la documentación técnica de CodeShip que se consultaron el 6 de diciembre de 2026 ya solo muestran ese aviso, y la página de precios no está disponible. Por eso no se pudo verificar en fuentes oficiales actuales la diferencia entre Basic y Pro respecto a Docker: esa característica se toma de la lectura del módulo.

No se creó una cuenta ni se ejecutó un build en Codeship, ni se agregaron archivos de configuración que aparenten una integración que no existe.

## Equivalencia con la integración implementada

| Función de Codeship | Equivalente en el proyecto |
|---|---|
| Build automático en cada push, con estado verde o rojo | GitHub Actions en cada push y pull request |
| Comandos de preparación y de prueba | Pasos de instalación y de pytest del flujo `ci.yml` |
| Builds con contenedores (Pro) | `docker build` en GitHub Actions y Docker Compose en Jenkins |
| Historial de builds y registro de errores | Pestaña Actions de GitHub e historial de Jenkins con reporte JUnit |
| Despliegue después de un build exitoso | Etapa Deploy local de Jenkins |

[PENDIENTE: el grupo consulta al docente cómo acreditar el punto de Codeship, dado que el producto ya no tiene soporte, y registra aquí su respuesta.]

# Integración de las herramientas

Cada herramienta cumple una función distinta dentro del mismo proyecto:

| Herramienta | Aporte al proyecto |
|---|---|
| GitHub | Guarda el código y su historial; las ramas y los pull requests permiten revisar los cambios antes de integrarlos |
| Docker | Ejecuta la aplicación y PostgreSQL en contenedores idénticos en cualquier equipo |
| Jenkins | Construye, prueba y despliega la aplicación con la base de datos real en el equipo local |
| Travis CI / GitHub Actions | Valida automáticamente en la nube cada cambio y cada pull request, sin depender de un equipo encendido |
| Codeship | Cumplía la misma función en la nube; hoy no tiene soporte |

Frente a Jenkins, la herramienta en la nube aporta validación automática en cada cambio, sin servidor propio, y muestra el resultado dentro del pull request antes de unirlo a `main`. Jenkins aporta lo que la nube no puede hacer en este proyecto: desplegar con las credenciales y la base de datos reales. Los servidores de GitHub no pueden acceder al `localhost` del equipo donde corre Jenkins, por eso las dos herramientas se complementan sin conectarse entre sí.

## Ejecución de Jenkins después de la integración

Después de unir el pull request #2 a `main`, el pipeline de Jenkins se ejecutó otra vez para validar los cambios de esta entrega. La ejecución se hizo en el equipo de Sebastian Serrano Almanza, con Windows 11 y Docker 29.10.1, siguiendo la misma instalación documentada en la Semana 5:

1. Crear la red `jenkins` y el contenedor Docker-in-Docker `jenkins-docker` (`docker:dind`), con el puerto 5000 publicado en `127.0.0.1`.
2. Construir la imagen personalizada `myjenkins:2.580.2-1`, sobre `jenkins/jenkins:2.580.2-jdk21`, con el cliente de Docker, Docker Compose y los plugins Git, Docker Pipeline, Pipeline, Pipeline: Declarative y Pipeline: Stage View.
3. Ejecutar el contenedor `jenkins` con el puerto 8080 publicado en `127.0.0.1`, completar la configuración inicial en `http://localhost:8080` y registrar las cuatro credenciales `inventario-db-*` de tipo *Secret text*.
4. Crear el job `inventario-chill-ci` de tipo Pipeline, con *Pipeline script from SCM*, el repositorio `https://github.com/JulianCodeLab/inventario-chill.git`, la rama `*/main` y el Script Path `Jenkinsfile`.
5. Pulsar Construir ahora (*Build Now*) y verificar las cuatro etapas exitosas, el reporte de pruebas, la línea `Aplicacion: HTTP 200` en la consola y los servicios `app` y `db` en estado *healthy*.

El 8 de diciembre de 2026, la ejecución #1 descargó el commit `49c12e7` de `main`, que corresponde a la unión del pull request #2, y terminó con *SUCCESS* en 2 min 8 s (Figura 7). La etapa Test aprobó las 37 pruebas sin fallas ni omisiones (Figura 8). En la etapa Deploy local, la aplicación respondió con HTTP 200 y los servicios `app` y `db` quedaron en estado *healthy* (Figura 9). La aplicación quedó disponible en `http://localhost:5000` (Figura 10). Las etapas Build y Deploy local tardaron más que en la Semana 5 (27 s y 1 min 7 s) porque, al ser una instalación nueva, Docker tuvo que descargar las imágenes `python:3.12-slim` y `postgres:16`. La salida completa de la consola se conserva en el archivo de evidencia `E10-jenkins-consola-build1.txt`.

**Figura 7**

*Ejecución del pipeline con las cuatro etapas exitosas después de la integración*

![](evidencias/E08-jenkins-stage-view.png){width=16cm}

*Nota.* Elaboración propia.

**Figura 8**

*Resultados de las 37 pruebas en Jenkins*

![](evidencias/E09-jenkins-37-pruebas.png){width=16cm}

*Nota.* Elaboración propia.

**Figura 9**

*Salida de consola de la etapa Deploy local con respuesta HTTP 200*

![](evidencias/E10-jenkins-consola-http200.png){width=16cm}

*Nota.* Elaboración propia.

**Figura 10**

*Aplicación Inventario Chill en localhost:5000*

![](evidencias/E11-app-localhost-5000.png){width=16cm}

*Nota.* Elaboración propia.

# Historial de cambios

| Fecha | Commit | Cambio |
|---|---|---|
| 8 nov. 2026 | `f8cd355` | Entrega Semana 3: CRUD con Flask y PostgreSQL en Docker |
| 24 nov. 2026 | `ba2fd41` | Entrega Semana 5: pipeline de Jenkins y pruebas automatizadas |
| 24 nov. 2026 | `fbb8d3d` | Unión del pull request #1 (`semana5-jenkins`) a `main` |
| 6 dic. 2026 | `e58f4a7` | Pruebas CRUD: verificación del SQL, lectura con productos y token incorrecto |
| 6 dic. 2026 | `e2f96e8` | Configuración de Travis CI y del flujo de GitHub Actions |
| 6 dic. 2026 | `1d35840` | Documentación de la entrega, guion del video y capturas |
| 7 dic. 2026 | `3456d13` | Resultados de GitHub Actions y nuevas capturas |
| 8 dic. 2026 | `49c12e7` | Unión del pull request #2 (`entrega-semanas7-8`) a `main` |

# Solución de problemas

| Problema | Causa | Solución |
|---|---|---|
| El push de la rama fue rechazado con el mensaje *refusing to allow an OAuth App to create or update workflow without workflow scope* | La sesión de GitHub CLI no tenía el permiso `workflow`, necesario para subir archivos a `.github/workflows/` | Ampliar el permiso con `gh auth refresh -h github.com -s workflow` y repetir el push |
| `gh auth login` no terminaba | El código de un solo uso esperaba la autorización en el navegador | Ingresar el código en `https://github.com/login/device` |
| Avisos *LF will be replaced by CRLF* al hacer commit | Conversión de fin de línea de Git en Windows; ya había aparecido en la Semana 5 | No afecta al pipeline ni a GitHub Actions |
| Travis CI exige validar una tarjeta de crédito | Política actual de Travis CI | Omitir el registro de la tarjeta y usar GitHub Actions, autorizado por el docente |
| `inventario-chill` no aparece en la lista de repositorios de Travis CI | El repositorio es de `JulianCodeLab` y la cuenta que ingresó no tiene permiso de administrador | Dejar `.travis.yml` preparado; el propietario puede activarlo desde su cuenta |
| Codeship no tiene soporte | Fin de vida anunciado por CloudBees en enero de 2026 | Documentar sus características y la equivalencia, y consultar al docente |
| Julian David Ortiz Bedoya, que tenía instalado Jenkins, no estaba disponible para la ejecución después de la integración | Jenkins corre en un equipo local y no en un servidor compartido | Instalar Jenkins en el equipo de Sebastian Serrano Almanza con los mismos comandos de la Semana 5 y registrar allí las credenciales con los mismos IDs |
| En Git Bash, `docker exec jenkins cat /var/jenkins_home/...` respondió *No such file or directory* | Git Bash convierte las rutas que empiezan con `/` en rutas de Windows | Anteponer `MSYS_NO_PATHCONV=1` al comando, como en la Semana 5 |
| La consola de Jenkins muestra `****-chill-jenkins` en lugar de `inventario-chill-jenkins` y un aviso de *Groovy String interpolation* | El valor de una credencial coincide con la palabra `inventario`; Jenkins oculta ese valor en toda la consola y lo detecta dentro del nombre de la imagen | No afecta el resultado ni expone secretos. Para una consola más legible, usar valores de credenciales que no aparezcan en otros textos del pipeline |
| [PENDIENTE: otros problemas que haya tenido el grupo] | | |

# Responsabilidades

| Integrante | Responsabilidades en el proyecto |
|---|---|
| Yenny Patricia Arias Siso | [PENDIENTE] |
| Jhoan Camacho Olarte | [PENDIENTE] |
| Sebastian Serrano Almanza | [PENDIENTE] |
| Julian David Ortiz Bedoya | [PENDIENTE] |
| Jhonatan David Lopez Bermudez | [PENDIENTE] |

# Opiniones

**Yenny Patricia Arias Siso:** [PENDIENTE]

**Jhoan Camacho Olarte:** [PENDIENTE]

**Sebastian Serrano Almanza:** [PENDIENTE]

**Julian David Ortiz Bedoya:** [PENDIENTE]

**Jhonatan David Lopez Bermudez:** [PENDIENTE]

# Sustentación

El video de sustentación reúne la participación de todos los integrantes en un solo archivo.

Enlace: [PENDIENTE]

# Conclusiones

El proyecto `inventario-chill` quedó con dos niveles de integración continua que se complementan. En la nube, GitHub Actions valida automáticamente cada cambio y cada pull request: ejecuta las 37 pruebas y construye la imagen Docker, y su primera ejecución terminó con éxito en 31 segundos. En el equipo local, Jenkins conserva la construcción, las pruebas y el despliegue con la base de datos PostgreSQL real; su ejecución sobre `main`, después de unir el pull request #2, terminó con las cuatro etapas exitosas y la aplicación respondiendo con HTTP 200.

Las pruebas pasaron de 33 a 37 y ahora verifican, en cada operación CRUD, la sentencia SQL y los datos que la aplicación envía a la base. Su alcance tiene un límite: usan una base simulada, así que la persistencia real la comprueba el despliegue de Jenkins.

Travis CI quedó configurado en el repositorio, pero hoy exige validar una tarjeta de crédito. Codeship ya no tiene soporte de su fabricante. En ambos casos, el grupo documentó sus características y cubrió su función con GitHub Actions, la alternativa gratuita autorizada por el docente.

[PENDIENTE: conclusión del grupo sobre el trabajo en equipo y lo aprendido.]

```{=openxml}
<w:p><w:r><w:br w:type="page"/></w:r></w:p>
```

# Referencias

::: {custom-style="Bibliography"}
CloudBees. (s.f.). *CloudBees CodeShip product end-of-life announcement*. https://docs.cloudbees.com/docs/cloudbees-common/latest/cloudbees-codeship-eol

GitHub. (s.f.-a). *Workflow syntax for GitHub Actions*. https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax

GitHub. (s.f.-b). *GitHub Actions billing*. https://docs.github.com/en/billing/concepts/product-billing/github-actions

GitHub. (s.f.-c). *actions/checkout* \[Repositorio de software\]. https://github.com/actions/checkout

GitHub. (s.f.-d). *actions/setup-python* \[Repositorio de software\]. https://github.com/actions/setup-python

GitHub. (s.f.-e). *actions/upload-artifact* \[Repositorio de software\]. https://github.com/actions/upload-artifact

Oliveros Acosta, E. E. (s.f.-a). *Codeship, deployment pipelines y browser testing* \[Lectura fundamental, Unidad 4, Escenario 8\]. Politécnico Grancolombiano.

Oliveros Acosta, E. E. (s.f.-b). *Travis-CI, branch build flow y pull request build flow* \[Lectura fundamental, Unidad 4, Escenario 7\]. Politécnico Grancolombiano.

Politécnico Grancolombiano. (s.f.). *Proyecto grupal: actividad evaluativa, módulo Énfasis Profesional I (Integración Continua)* \[Enunciado de la entrega\].

Reyes Corredor, E. (2026, 30 de noviembre). *Segundo bloque, proyecto virtual de Integración Continua, grupo B03* \[Grabación y transcripción de sesión sincrónica\]. Politécnico Grancolombiano.

Travis CI. (s.f.-a). *Build a Python project*. https://docs.travis-ci.com/user/languages/python/

Travis CI. (s.f.-b). *Use Docker in builds*. https://docs.travis-ci.com/user/docker/

Travis CI. (s.f.-c). *Build environment overview*. https://docs.travis-ci.com/user/reference/overview/

Travis CI. (s.f.-d). *Billing FAQ*. https://docs.travis-ci.com/user/billing-faq/
:::
