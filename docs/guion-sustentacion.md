# Guion de sustentación: Inventario Chill (entrega semanas 7 y 8)

Es una **guía de grabación**, no un video ya hecho. El docente pidió **un solo video** en el que participen todos, de unos **5 a 10 minutos**. Cada integrante puede grabar su parte por separado, pero los segmentos se unen en un único video antes de entregarlo. Cada persona explica **su aporte real** y **lo que aprendió**.

Los tiempos son una sugerencia: en total suman unos 8 minutos y 45 segundos.

## 1. Presentación y objetivo (0:45)

- **Quién:** [PENDIENTE]
- **Pantalla:** portada del documento y repositorio `JulianCodeLab/inventario-chill` en GitHub.
- **Qué decir:** nombre del proyecto, integrantes y módulo. Objetivo: una aplicación CRUD de inventario que se construye, se prueba y se despliega de forma automática.

## 2. Docker (1:30)

- **Quién:** [PENDIENTE]
- **Pantalla:** `docker-compose.yml` y el resultado de `docker compose ps` con los servicios `app` y `db` en estado *healthy*.
- **Qué decir:** dos contenedores comunicados por la red `inventario-red`; la aplicación encuentra la base por el nombre `db`; el volumen `postgres_data` conserva los datos; la aplicación se publica en `127.0.0.1:5000` y PostgreSQL no se publica.
- **Cuidado:** no mostrar el archivo `.env` ni contraseñas.

## 3. Jenkins (1:45)

- **Quién:** [PENDIENTE: idealmente Julián, en su equipo]
- **Pantalla:** `http://localhost:8080`, job `inventario-chill-ci`: vista de etapas, resultados de las pruebas y consola con `Aplicacion: HTTP 200`.
- **Qué decir:** qué hace cada etapa (Checkout, Build, Test y Deploy local) y que esta ejecución es la nueva, sobre `main` después de unir el pull request #2.
- **Cuidado:** de las credenciales solo se muestran los IDs (`inventario-db-*`), nunca sus valores.

## 4. Pruebas automatizadas (1:15)

- **Quién:** [PENDIENTE]
- **Pantalla:** `app/tests/test_app.py` y la terminal con `37 passed` (Figura 2 del documento).
- **Qué decir:** hay al menos una prueba por operación CRUD y revisan el SQL, los datos y la respuesta; la protección CSRF sigue activa; las pruebas usan una base simulada y la base real la comprueba Jenkins.

## 5. GitHub Actions (1:15)

- **Quién:** [PENDIENTE]
- **Pantalla:** pull request #2, pestaña **Checks**; luego la pestaña **Actions** con la ejecución en verde y el artefacto `reporte-pytest`.
- **Qué decir:** se activa con cada push y cada pull request; aporta frente a Jenkins una validación automática en la nube, sin depender de un equipo encendido, con el resultado dentro del pull request.

## 6. Travis CI y Codeship (1:15)

- **Quién:** [PENDIENTE]
- **Pantalla:** archivo `.travis.yml`; captura real de Travis CI si se obtuvo; aviso de fin de vida de CodeShip (Figura 6 del documento).
- **Qué decir:** lo que realmente pasó al conectar Travis CI y por qué se usó GitHub Actions, con la autorización del docente. CodeShip no tiene soporte desde enero de 2026: qué aportaba, su equivalencia con la integración actual y la respuesta del docente, si ya la hay.

## 7. Resultado y conclusión (1:00)

- **Quién:** [PENDIENTE: cada integrante puede decir una frase]
- **Pantalla:** la aplicación en `http://localhost:5000`, registrando, editando y eliminando un producto de prueba.
- **Qué decir:** qué aprendió el equipo y qué mejoraría.

## Lista de verificación antes de entregar

- [ ] Participan todos los integrantes y cada uno explica su propio aporte.
- [ ] Los segmentos están unidos en un solo archivo de video.
- [ ] La duración total está entre 5 y 10 minutos.
- [ ] El audio se escucha claro y con un volumen parecido en todas las partes.
- [ ] El texto en pantalla se lee bien (con zoom en el código y la terminal).
- [ ] No aparecen secretos: ni el `.env`, ni valores de credenciales, ni tokens, ni la contraseña inicial de Jenkins.
- [ ] El enlace se abre en una ventana de incógnito. El docente advirtió que muchas veces no tiene acceso a los videos de Drive.
- [ ] El enlace está en la sección Sustentación del documento y en la entrega del aula.
