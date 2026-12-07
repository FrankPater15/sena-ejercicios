# Ejercicios del SENA (2024)

Ejercicios y evaluaciones de mi formación como **Tecnólogo en Análisis y Desarrollo de Software** en el SENA (ficha 2821731). Antes estaban repartidos en varios repositorios; aquí quedan juntos y ordenados.

Son trabajos de aprendizaje y los dejo tal como los entregué. Mis proyectos principales están en mi [portafolio](https://frankpater15.github.io).

| # | Carpeta | Qué es | Tecnologías |
|---|---------|--------|-------------|
| 01 | [01-git-primeros-pasos](01-git-primeros-pasos) | Mi primera práctica con Git y GitHub: una página de servicios muy sencilla | HTML |
| 02 | [02-pagina-cursos-desarrollo-web](02-pagina-cursos-desarrollo-web) | Evaluación: página de cursos de desarrollo (Android Studio, Flutter, Ionic, Azure…) | HTML, CSS |
| 03 | [03-blog-travis-scott](03-blog-travis-scott) | Taller de maquetación: blog de un artista con álbumes, conciertos, tienda y formulario | HTML, CSS |
| 04 | [04-maquetado-spa-unas](04-maquetado-spa-unas) | Primer maquetado de un sistema para un spa de uñas: login, dashboard, agenda y clientes. Fue el inicio de [NailSoft](https://github.com/FrankPater15/NailSoftMejorado) | HTML, CSS, JavaScript |
| 05 | [05-java-poo-herencia](05-java-poo-herencia) | Evaluación de POO: clase `Persona` y sus subclases `Estudiante` y `Empleado` | Java |
| 06 | [06-java-arreglos](06-java-arreglos) | Sustentación: ejercicios con arreglos | Java |
| 07 | [07-api-node-mongo](07-api-node-mongo) | API REST de usuarios con login: CRUD y contraseñas cifradas con bcrypt | Node.js, Express, MongoDB |

## Cómo verlos

- **Páginas (01 a 04):** abre el `index.html` de cada carpeta en el navegador.
- **Java (05 y 06):** `javac *.java && java Main` (en 06, `java Arreglos` o `java Arreglo2`).
- **API (07):** copia `.env.example` como `.env`, pon tu propia cadena de conexión de MongoDB y ejecuta `npm install && node index.js`. Rutas: `GET/POST/PUT/DELETE /api/usuarios`, `GET /api/usuarios/promedio` y `POST /api/auth/login`.

> Quité los videos de las páginas 02 y 03 para que el repositorio no pese tanto. Las páginas funcionan igual, pero los reproductores aparecen vacíos.
