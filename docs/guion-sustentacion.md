# Guion de sustentación: Inventario Chill (entrega 3, semanas 7 y 8)

> Es una **guía de grabación**, no un video ya hecho. El docente pidió un **solo video** en el que participen todos, de unos **5 a 10 minutos**. Cada integrante puede grabar su parte por separado, pero hay que **unir los segmentos en un único video** antes de entregarlo (Reyes Corredor, 2026, sesión del 30 de noviembre).

## Reparto orientativo

Los tiempos son una sugerencia. Cada persona explica **su aporte real** y **lo que aprendió**; no se trata de leer lo que hicieron otros.

| # | Segmento | Duración | Quién | Qué mostrar en pantalla |
|---|---|---|---|---|
| 1 | Presentación y objetivo de Inventario Chill | 0:45 | [PENDIENTE] | Portada del documento y repositorio en GitHub (`JulianCodeLab/inventario-chill`) |
| 2 | Docker: app, PostgreSQL, red, persistencia y puertos | 1:30 | [PENDIENTE] | `docker-compose.yml` (servicios `app` y `db`, red `inventario-red`, volumen `postgres_data`, `127.0.0.1:5000:5000`, PostgreSQL sin publicar) y `docker compose ps` con ambos servicios en estado *healthy* |
| 3 | Jenkins: Checkout, Build, Test, Deploy local | 1:45 | [PENDIENTE: idealmente Julián, en su PC] | `http://localhost:8080` → job `inventario-chill-ci` → Stage View con las 4 etapas, «Resultados de los tests» y consola con `Aplicacion: HTTP 200` |
| 4 | Pruebas CRUD y qué verifican | 1:15 | [PENDIENTE] | `app/tests/test_app.py` (crear, leer, actualizar, eliminar) y terminal con `37 passed` (captura E02) |
| 5 | CI remota: disparador, ejecución y resultados | 1:15 | [PENDIENTE] | Pull Request → pestaña **Checks**; pestaña **Actions** → run del workflow **CI** → pasos en verde y artefacto `reporte-pytest` |
| 6 | Travis y Codeship: límites, justificación y estado | 1:15 | [PENDIENTE] | `.travis.yml`; pantalla real de Travis (E06) si existe; aviso de fin de vida de CodeShip (E07); tabla de equivalencias del documento |
| 7 | Resultado de la aplicación y conclusión del equipo | 1:00 | [PENDIENTE] (cada integrante puede decir una frase) | Aplicación en `http://localhost:5000` registrando, editando y eliminando un producto de prueba |
| | **Total aproximado** | **~8:45** | | |

## Puntos clave por segmento

### 1. Presentación

- Nombre del proyecto, integrantes y módulo.
- Objetivo: una aplicación CRUD de inventario que se construye, se prueba y se despliega de forma automática.

### 2. Docker

- Dos contenedores comunicados: `app` (Flask, Python 3.12) y `db` (PostgreSQL 16).
- `DB_HOST=db`: la aplicación encuentra la base por el nombre del servicio dentro de la red.
- El volumen `postgres_data` conserva los datos aunque se recreen los contenedores.
- **No** mostrar el archivo `.env` ni contraseñas.

### 3. Jenkins

- Las credenciales se guardan en Jenkins con sus IDs (`inventario-db-*`). Solo se muestran los IDs, **nunca los valores**.
- Explicar qué hace cada etapa y que Deploy local usa la misma imagen construida en Build.
- Mencionar que esta ejecución es **nueva**, sobre `main` después del merge, y no la #2 de la semana 5.

### 4. Pruebas CRUD

- Una prueba por operación como mínimo, verificando el SQL, los parámetros y la respuesta.
- La protección CSRF sigue activa: un token ausente o falso da error 400 y no toca la base.
- Aclarar que las pruebas usan mocks: verifican el comportamiento de la aplicación, no la persistencia real. La base real se comprueba en el despliegue de Jenkins.

### 5. CI remota

- El evento que la dispara: push a la rama o Pull Request hacia `main`.
- Qué aporta frente a Jenkins: valida cada cambio en la nube, sin depender del PC de Julián, y muestra el resultado en el mismo PR.
- Los runners remotos **no** pueden acceder al `localhost` de Julián: por eso Jenkins sigue encargándose del despliegue local.

### 6. Travis y Codeship

- Travis: contar **lo que realmente pasó** al conectarlo (por ejemplo, si pidió tarjeta o un plan). El docente autorizó usar GitHub Actions si Travis cobra.
- Codeship: CloudBees anunció que desde enero de 2026 ya no da soporte al producto. Explicar qué aportaba (según la lectura 8), la equivalencia con la CI actual y que la consulta al docente sigue pendiente, si es el caso.

### 7. Conclusión

- Qué aprendió el equipo y qué mejoraría (por ejemplo, pruebas de integración con una base real en la CI).

## Lista de verificación antes de entregar

- [ ] Participan **todos** los integrantes y cada uno explica su propio aporte.
- [ ] Los segmentos están **unidos en un solo archivo de video**.
- [ ] La duración total está entre 5 y 10 minutos aproximadamente.
- [ ] El audio es claro en todos los segmentos (sin ruido ni volumen muy distinto entre partes).
- [ ] El texto en pantalla se lee bien (zoom en el código y la terminal, resolución mínima de 1080p si es posible).
- [ ] **No aparecen secretos**: ni `.env`, ni valores de credenciales de Jenkins, ni tokens, ni la contraseña inicial de Jenkins.
- [ ] El enlace (YouTube no listado, Drive u otro) se abre en una **ventana de incógnito** o desde otra cuenta. El docente advirtió que muchas veces no tiene acceso a los videos de Drive.
- [ ] El enlace está anotado en la sección 18 de `docs/entrega-semanas7-8.md` y en la entrega del aula.

> Los permisos para compartir el video y los archivos del grupo los configura el grupo manualmente. Este guion no publica ni modifica nada.
