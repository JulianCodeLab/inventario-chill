# Guion de sustentación: Inventario Chill (entrega semanas 7 y 8)

El docente pidió un solo video en el que participen todos, de 5 a 10 minutos. Este guion trae el texto que dice cada integrante y lo que se muestra en pantalla mientras habla. No hace falta leerlo palabra por palabra: se puede decir con las propias palabras, siempre que se mantengan los datos. Las frases de la conclusión son una propuesta; cada uno puede cambiarlas por lo que de verdad aprendió.

**Integrantes:** Jhoan Camacho Olarte, Sebastian Serrano Almanza y Julian David Ortiz Bedoya.

| Integrante | Partes | Tiempo aproximado |
|---|---|---|
| Julian David Ortiz Bedoya | 1. Presentación y objetivo; 2. Docker | 2:15 |
| Jhoan Camacho Olarte | 3. Pruebas automatizadas; 4. GitHub Actions | 2:30 |
| Sebastian Serrano Almanza | 5. Jenkins; 6. Travis CI y Codeship | 3:00 |
| Los tres | 7. Conclusión | 1:00 |

Jenkins y la aplicación corren en el equipo de Sebastian, por eso él comparte la pantalla en esas partes. Lo demás se puede mostrar desde cualquier equipo en `https://github.com/JulianCodeLab/inventario-chill`.

## 1. Presentación y objetivo (0:45)

**Habla:** Julian David Ortiz Bedoya.

**En pantalla:** portada del documento y luego el repositorio en GitHub.

> Hola, profesor Edward. Somos Jhoan Camacho, Sebastian Serrano y Julian Ortiz, y esta es la sustentación de las semanas 7 y 8 del proyecto de Énfasis Profesional I, Integración Continua.
>
> Nuestro proyecto se llama Inventario Chill. Es una aplicación web hecha en Flask para registrar, consultar, editar y eliminar productos de un inventario, con una base de datos PostgreSQL. El código está en este repositorio de GitHub. La idea de todo el proyecto es que cada cambio que hacemos se construya, se pruebe y se despliegue de forma automática, sin hacerlo a mano.

## 2. Docker (1:30)

**Habla:** Julian David Ortiz Bedoya.

**En pantalla:** el archivo `docker-compose.yml` en GitHub. Al final, la Figura 9 del documento, con los servicios `app` y `db` en estado *healthy*.

> La aplicación corre en contenedores Docker. Aquí en el docker-compose tenemos dos servicios. El primero es app, que es la aplicación Flask y se construye con el Dockerfile del proyecto. El segundo es db, que usa la imagen oficial de PostgreSQL 16.
>
> Los dos contenedores están en la misma red, que se llama inventario-red. Por eso la aplicación encuentra la base de datos usando el nombre db, sin poner ninguna dirección IP. Los datos de PostgreSQL se guardan en el volumen postgres_data, así que no se pierden si el contenedor se reinicia.
>
> La aplicación se publica en el puerto 5000 solo para el mismo equipo, y la base de datos no se publica hacia afuera. Las credenciales tampoco están en el código: se leen de variables de entorno. Cada servicio tiene además un healthcheck, y la aplicación no arranca hasta que la base de datos esté lista. Aquí se ve el resultado: los dos servicios en estado healthy.
>
> Ahora Jhoan les explica las pruebas.

## 3. Pruebas automatizadas (1:15)

**Habla:** Jhoan Camacho Olarte.

**En pantalla:** el archivo `app/tests/test_app.py` en GitHub y luego la Figura 2 del documento, con `37 passed`.

> Gracias, Julian. Las pruebas están en el archivo test_app.py y se hacen con pytest. Para esta entrega pasamos de 33 a 37 pruebas.
>
> Hay pruebas para cada operación del CRUD: registrar, consultar, actualizar y eliminar productos. Revisan la respuesta de la aplicación y también la sentencia SQL y los datos que se envían a la base. Por ejemplo, que la búsqueda trate el texto como parámetro y no lo pegue dentro del SQL. También probamos que, si un formulario llega sin el token CSRF o con un token incorrecto, la aplicación no toque la base de datos.
>
> Estas pruebas usan una base de datos simulada, así que corren rápido y en cualquier equipo. La conexión con la base real la comprueba Jenkins cuando despliega. Aquí se ve el resultado: 37 pruebas aprobadas, sin fallos.

## 4. GitHub Actions (1:15)

**Habla:** Jhoan Camacho Olarte.

**En pantalla:** el pull request #2, pestaña **Checks**. Luego la pestaña **Actions** con la ejecución en verde y el artefacto `reporte-pytest`.

> Como herramienta de integración continua en la nube usamos GitHub Actions, con autorización del profesor, porque Travis CI pedía tarjeta de crédito. Sebastian explica eso más adelante.
>
> El flujo se ejecuta solo cada vez que alguien sube cambios a main o a la rama de la entrega, y en cada pull request hacia main. Instala Python 3.12 y las dependencias, corre las mismas 37 pruebas que corre Jenkins y construye la imagen Docker. Aquí en el pull request número 2 se ve el chequeo en verde, y en la pestaña Actions está la ejecución completa, que tardó 31 segundos. El reporte de las pruebas queda guardado como artefacto.
>
> Lo que nos da frente a Jenkins es que no depende de que un computador esté prendido. Cualquier cambio se revisa en los servidores de GitHub, y el resultado aparece en el pull request antes de unirlo a main. Ahora le paso a Sebastian para la parte de Jenkins.

## 5. Jenkins (1:45)

**Habla:** Sebastian Serrano Almanza, compartiendo su pantalla.

**En pantalla:** `http://localhost:8080`, job `inventario-chill-ci`: primero el Stage View, después Resultado de los tests y al final la Salida de consola con `Aplicacion: HTTP 200` y `Finished: SUCCESS`. No abrir las credenciales.

> Gracias, Jhoan. Este es Jenkins, corriendo en mi computador. Lo instalé en Docker siguiendo los mismos pasos que documentamos en la semana 5: un contenedor con Jenkins y otro con Docker por dentro, para que Jenkins pueda construir y levantar contenedores.
>
> El job se llama inventario-chill-ci y lee el Jenkinsfile que está en el repositorio, en la rama main. El pipeline tiene cuatro etapas. Checkout descarga el código de GitHub. Build construye la imagen Docker de la aplicación. Test corre las 37 pruebas dentro de un contenedor de Python. Y Deploy local levanta la aplicación con la base de datos PostgreSQL real y comprueba que responda.
>
> Esta ejecución la hicimos después de unir el pull request número 2 a main, y como se ve, las cuatro etapas pasaron. En el resultado de los tests están las 37 pruebas aprobadas. Y en la consola aparece la línea "Aplicacion: HTTP 200", los dos servicios en estado healthy y al final SUCCESS.
>
> Los datos de la base de datos están guardados como credenciales de Jenkins, así que no aparecen en el código. Por eso en la consola se ven asteriscos: Jenkins tapa esos valores.

## 6. Travis CI y Codeship (1:15)

**Habla:** Sebastian Serrano Almanza.

**En pantalla:** el archivo `.travis.yml` en GitHub, la Figura 3 del documento (Travis CI pidiendo la tarjeta) y la Figura 6 (aviso de fin de vida de CodeShip).

> Para Travis CI dejamos listo el archivo .travis.yml. Hace lo mismo que GitHub Actions: instala las dependencias, corre las pruebas y construye la imagen Docker.
>
> Cuando entré a Travis CI con mi cuenta de GitHub, lo primero que pidió fue verificar la cuenta con una tarjeta de crédito. Aquí está la captura. No registramos ninguna tarjeta. Además, el repositorio no me aparecía, porque en Travis solo el administrador del repositorio lo puede activar. Por eso el profesor nos autorizó usar GitHub Actions, y el archivo de Travis queda preparado por si se activa más adelante.
>
> Con Codeship pasa algo distinto: la empresa dueña, CloudBees, anunció que desde enero de 2026 ya no le da soporte, como se ve en este aviso. En el documento explicamos lo que ofrecía, como construir con contenedores en su plan Pro, y con qué parte de nuestro proyecto se cubre hoy cada cosa.

## 7. Conclusión (1:00)

**Hablan:** los tres, uno después del otro.

**En pantalla:** la aplicación en `http://localhost:5000`, en el equipo de Sebastian, registrando, editando y eliminando un producto de prueba.

> **Sebastian:** Aquí está la aplicación funcionando después del despliegue de Jenkins. Voy a registrar un producto, editarlo y eliminarlo. De este trabajo me quedo con que montar Jenkins desde cero me hizo entender qué hace cada etapa y por qué las credenciales no van en el código.
>
> **Jhoan:** Yo aprendí que las pruebas automáticas sirven más cuando se corren solas en cada cambio. Con GitHub Actions vemos en el pull request si algo se dañó antes de unirlo a main.
>
> **Julian:** Y yo me quedo con que Docker hace que la aplicación funcione igual en cualquier equipo. Por eso Jenkins pudo correr en otro computador con los mismos pasos. Como mejora, nos gustaría tener Jenkins en un servidor compartido. Muchas gracias, profesor.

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
