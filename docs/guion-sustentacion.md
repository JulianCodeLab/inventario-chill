# Guion de sustentación: Inventario Chill (entrega semanas 7 y 8)

Es una **guía de grabación**, no un video ya hecho. El docente pidió **un solo video** en el que participen todos, de unos **5 a 10 minutos**. Cada integrante explica **su parte** y **lo que aprendió**.

**Integrantes:** Jhoan Camacho Olarte, Sebastian Serrano Almanza y Julian David Ortiz Bedoya.

Los tiempos son una sugerencia: en total suman unos 8 minutos y 45 segundos.

| Integrante | Partes | Tiempo aproximado |
|---|---|---|
| Julian David Ortiz Bedoya | 1. Presentación y objetivo; 2. Docker | 2:15 |
| Jhoan Camacho Olarte | 3. Pruebas automatizadas; 4. GitHub Actions | 2:30 |
| Sebastian Serrano Almanza | 5. Jenkins; 6. Travis CI y Codeship | 3:00 |
| Los tres | 7. Resultado y conclusión | 1:00 |

Jenkins y la aplicación corren en el equipo de Sebastian, por eso él comparte la pantalla en esas partes. Las demás pantallas (archivos del repositorio, pull request y pestaña Actions) se pueden mostrar desde cualquier equipo en `https://github.com/JulianCodeLab/inventario-chill`.

## 1. Presentación y objetivo (0:45)

- **Quién:** Julian David Ortiz Bedoya.
- **Pantalla:** portada del documento y repositorio `JulianCodeLab/inventario-chill` en GitHub.
- **Qué decir:** nombre del proyecto, integrantes y módulo. Objetivo: una aplicación CRUD de inventario que se construye, se prueba y se despliega de forma automática.

## 2. Docker (1:30)

- **Quién:** Julian David Ortiz Bedoya.
- **Pantalla:** `docker-compose.yml` en GitHub y la Figura 9 del documento, donde la consola de Jenkins muestra los servicios `app` y `db` en estado *healthy*.
- **Qué decir:** dos contenedores comunicados por la red `inventario-red`; la aplicación encuentra la base por el nombre `db`; el volumen `postgres_data` conserva los datos; la aplicación se publica en `127.0.0.1:5000` y PostgreSQL no se publica.
- **Cuidado:** no mostrar el archivo `.env` ni contraseñas.

## 3. Pruebas automatizadas (1:15)

- **Quién:** Jhoan Camacho Olarte.
- **Pantalla:** `app/tests/test_app.py` en GitHub y la terminal con `37 passed` (Figura 2 del documento).
- **Qué decir:** hay al menos una prueba por operación CRUD y revisan el SQL, los datos y la respuesta; la protección CSRF sigue activa; las pruebas usan una base simulada y la base real la comprueba Jenkins.

## 4. GitHub Actions (1:15)

- **Quién:** Jhoan Camacho Olarte.
- **Pantalla:** pull request #2, pestaña **Checks**; luego la pestaña **Actions** con la ejecución en verde y el artefacto `reporte-pytest`.
- **Qué decir:** se activa con cada push y cada pull request; aporta frente a Jenkins una validación automática en la nube, sin depender de un equipo encendido, con el resultado dentro del pull request.

## 5. Jenkins (1:45)

- **Quién:** Sebastian Serrano Almanza, en su equipo.
- **Pantalla:** `http://localhost:8080`, job `inventario-chill-ci`: Stage View, Resultado de los tests (37 aprobadas) y Salida de consola con `Aplicacion: HTTP 200` y `Finished: SUCCESS`.
- **Qué decir:** qué hace cada etapa (Checkout, Build, Test y Deploy local); que para esta entrega Jenkins se instaló en el equipo de Sebastian con los mismos pasos de la Semana 5; y que la ejecución #1 corrió sobre `main` después de unir el pull request #2 y terminó con *SUCCESS*.
- **Cuidado:** de las credenciales solo se muestran los IDs (`inventario-db-*`), nunca sus valores. Si en la consola se ven `****`, es Jenkins ocultando un valor secreto.

## 6. Travis CI y Codeship (1:15)

- **Quién:** Sebastian Serrano Almanza.
- **Pantalla:** archivo `.travis.yml`; la Figura 3 del documento (Travis CI pidiendo la tarjeta de crédito) y el aviso de fin de vida de CodeShip (Figura 6).
- **Qué decir:** al ingresar con GitHub, Travis CI pidió verificar la cuenta con una tarjeta de crédito; no se registró ninguna. Además, el repositorio no apareció porque solo su administrador puede activarlo. Por eso se usó GitHub Actions, con la autorización del docente, y `.travis.yml` quedó preparado. CodeShip no tiene soporte desde enero de 2026: qué aportaba, su equivalencia con la integración actual y la respuesta del docente, si ya la hay.

## 7. Resultado y conclusión (1:00)

- **Quién:** los tres; cada integrante dice una o dos frases.
- **Pantalla:** la aplicación en `http://localhost:5000` (equipo de Sebastian), registrando, editando y eliminando un producto de prueba.
- **Qué decir:** qué aprendió cada uno y qué mejoraría.

## Cómo grabar el video

**Opción 1 (recomendada): una sola videollamada grabada.** Los tres se conectan a una videollamada en Zoom o Google Meet. Sebastian comparte su pantalla y muestra lo que indica cada parte mientras habla quien corresponde. Si la llamada no se puede grabar, Sebastian graba su pantalla con la Herramienta Recortes de Windows o con OBS Studio, con el audio del sistema activado para que se escuchen todas las voces. Al terminar ya queda un solo video.

**Opción 2: voces por separado.** Si no logran coincidir en horario:

1. Cada integrante graba el audio de su parte con el celular, en un lugar sin ruido, y lo envía como documento (no como nota de voz) para que no pierda calidad.
2. Sebastian graba la pantalla de cada sección.
3. En Clipchamp (incluido en Windows 11) se importan las grabaciones y los audios, se pone cada audio debajo de su parte de pantalla y se exporta en 1080p.

**Para entregar:** subir el video a YouTube como **No listado**, probar el enlace en una ventana de incógnito y agregarlo a la sección Sustentación del documento.

## Lista de verificación antes de entregar

- [ ] Participan los tres integrantes y cada uno explica su parte.
- [ ] Los segmentos están unidos en un solo archivo de video.
- [ ] La duración total está entre 5 y 10 minutos.
- [ ] El audio se escucha claro y con un volumen parecido en todas las partes.
- [ ] El texto en pantalla se lee bien (con zoom en el código y la terminal).
- [ ] Jenkins está encendido antes de grabar (`docker start jenkins-docker jenkins`) y la aplicación abre en `http://localhost:5000`.
- [ ] No aparecen secretos: ni el `.env`, ni valores de credenciales, ni tokens, ni la contraseña inicial de Jenkins.
- [ ] El enlace se abre en una ventana de incógnito. El docente advirtió que muchas veces no tiene acceso a los videos de Drive.
- [ ] El enlace está en la sección Sustentación del documento y en la entrega del aula.
