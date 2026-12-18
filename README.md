<a href="https://cespan.dev/"><img width="100%" src="assets/cover.svg" alt="César Pantoja · Backend e IA aplicada · Quito, Ecuador"></a>

<p align="center">
  <a href="https://cespan.dev/"><img alt="Portafolio" src="https://img.shields.io/badge/Portafolio-6046E9?style=for-the-badge&amp;logo=astro&amp;logoColor=white"></a>
  <a href="https://www.linkedin.com/in/pantoja-c%C3%A9sar-82799b275/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-1267B0?style=for-the-badge"></a>
  <a href="mailto:cesarpantoja475@gmail.com"><img alt="Correo" src="https://img.shields.io/badge/Correo-AD3830?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"></a>
  <a href="https://cespan.dev/Cesar-Pantoja-ES.pdf?v=aa2c61f9"><img alt="CV en español" src="https://img.shields.io/badge/CV-Espa%C3%B1ol-087E73?style=for-the-badge"></a>
  <a href="https://cespan.dev/Cesar-Pantoja-EN.pdf?v=aa2c61f9"><img alt="English résumé" src="https://img.shields.io/badge/CV-English-087E73?style=for-the-badge"></a>
</p>

## 👋 ¡Hola! Soy César

¿Cómo sabe un agente de IA que entendió lo que pidió un usuario? Pasé un año explorando esa pregunta como ayudante de investigación en [KOSMO](https://github.com/kosmo-platform/KOSMO). Hoy me gusta trabajar en los dos lados de esa conversación: **los agentes que hacen las preguntas y las APIs que llevan las respuestas al editor**.

- 🎓 Curso el último semestre de **Ingeniería de Software** en la Escuela Politécnica Nacional.
- 🛰️ Terminé **KOSMO Lite**, mi proyecto de titulación. Fui responsable de DevOps y codesarrollé el backend.
- ☕ Me preparo para el examen **Java SE 21 Developer** y practico con Spring Boot, JUnit y Mockito.
- 🛡️ Obtuve la certificación **DevSecOps Essentials** de EC-Council.

## 🚀 Proyectos destacados

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/CesarPantoja1/KOSMO-lite"><img width="100%" src="assets/kosmo.svg" alt="KOSMO Lite"></a>
<h3>🪐 KOSMO Lite</h3>
Un editor donde el equipo convierte una conversación con un agente en requisitos verificables.
<p><code>FastAPI</code> <code>Next.js</code> <code>SSE</code></p>
<a href="https://github.com/CesarPantoja1/KOSMO-lite">Código</a> · <a href="https://cespan.dev/proyectos/kosmo-lite/">Ver editor ↗</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/CesarPantoja1/entre-estantes"><img width="100%" src="assets/estantes.svg" alt="Entre Estantes"></a>
<h3>📚 Entre Estantes</h3>
Un catálogo que muestra cada libro una sola vez y cuenta cuántos ejemplares se pueden retirar.
<p><code>Spring Boot</code> <code>Angular</code> <code>SQL</code></p>
<a href="https://github.com/CesarPantoja1/entre-estantes">Código</a> · <a href="https://cespan.dev/proyectos/entre-estantes/">Ver catálogo ↗</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/CesarPantoja1/pasalibro-microservices"><img width="100%" src="assets/pasalibro.svg" alt="PasaLibro"></a>
<h3>💬 PasaLibro</h3>
Una plataforma para buscar libros por nivel de inglés y conversar con el vendedor en tiempo real.
<p><code>Flask</code> <code>React</code> <code>WebSockets</code></p>
<a href="https://github.com/CesarPantoja1/pasalibro-microservices">Código</a> · <a href="https://cespan.dev/proyectos/pasalibro/">Ver proyecto ↗</a>
</td>
</tr>
</table>

## 🧰 Mi caja de herramientas

<table>
<tr><td><b>⚙️ Backend y datos</b></td><td><img height="38" alt="Java, Spring, Python, FastAPI, Flask, PostgreSQL" src="https://skillicons.dev/icons?i=java,spring,python,fastapi,flask,postgres"></td></tr>
<tr><td><b>☁️ Cloud y DevOps</b></td><td><img height="38" alt="Docker, GitHub Actions, AWS, Azure, Prometheus, Grafana" src="https://skillicons.dev/icons?i=docker,githubactions,aws,azure,prometheus,grafana"></td></tr>
<tr><td><b>🎨 Frontend</b></td><td><img height="38" alt="TypeScript, Angular, React, Next.js, Astro, Tailwind CSS" src="https://skillicons.dev/icons?i=ts,angular,react,nextjs,astro,tailwind"></td></tr>
<tr><td><b>🧠 IA aplicada</b></td><td><code>LangGraph</code> <code>LangChain</code> <code>LangSmith</code> <code>PydanticAI</code> <code>RAG</code> <code>MCP</code></td></tr>
<tr><td><b>🧪 Calidad y operación</b></td><td><code>JUnit</code> <code>Mockito</code> <code>pytest</code> <code>Loki</code> <code>CI/CD</code></td></tr>
</table>

## 🔎 Por dentro de KOSMO Lite

<details>
<summary><b>🤖 ¿Cómo llega una sugerencia del agente al editor?</b></summary>

Cuando el usuario describe una funcionalidad, el equipo puede revisar la propuesta sin esperar a que se genere toda la respuesta. Integré **Server-Sent Events** en el backend para que el editor muestre cada fragmento a medida que llega.

~~~mermaid
flowchart LR
    A[Editor en Next.js] -->|Solicitud| B[API en FastAPI]
    B --> C[Agente de IA]
    C -->|Fragmentos| B
    B -->|Server-Sent Events| A
~~~

[Ver capturas del editor](https://cespan.dev/proyectos/kosmo-lite/)
</details>

<details>
<summary><b>🐳 ¿Qué pasa entre un cambio de código y producción?</b></summary>

Configuré **GitHub Actions** para desplegar en Oracle Cloud la misma imagen Docker que validamos en AWS EC2. Separé las bases de datos por entorno y automaticé las migraciones con Alembic.

Para investigar errores de la API, combiné métricas de **Prometheus** y registros de **Loki** en Grafana.

[Explorar los anexos técnicos](https://cesarpantoja1.github.io/kosmo-lite-anexos/)
</details>

---

<p align="center">💡 <b>¿Trabajas con Java, Python o agentes de IA?</b><br>Me encantaría conocer tu proyecto. <a href="mailto:cesarpantoja475@gmail.com">Escríbeme</a> · <a href="https://cespan.dev/">cespan.dev</a></p>
