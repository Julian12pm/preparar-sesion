---
name: "preparar-sesion"
description: "Al iniciar un trabajo: pregunta qué se va a desarrollar, revisa los plugins, MCP y skills instalados y recomienda y aplica cuáles activar o apagar para esa tarea."
---

# Preparar sesión

Objetivo: antes de empezar un trabajo, dejar activas solo las extensiones que sirven para esa tarea. Cada plugin y servidor MCP activo ocupa contexto en cada mensaje y gasta el límite del plan, así que lo que no se usa se apaga.

Usa esta skill cuando el usuario la invoque (`/preparar-sesion`), cuando diga que va a empezar un trabajo nuevo, o cuando pregunte qué extensiones conviene tener activas.

## Paso 1: ver qué hay instalado

Ejecuta y lee:

- `claude plugin list` (plugins, marketplace y si están enabled o disabled)
- `claude mcp list` (servidores MCP configurados y su estado)

Revisa también qué skills tienes disponibles en la sesión y los servidores MCP conectados (incluidos los conectores que vienen de la cuenta de claude.ai).

Si el usuario tiene un archivo propio donde registra sus extensiones y te dice dónde está, léelo también y úsalo como referencia.

Clasifica cada extensión en una categoría según su nombre y descripción:

| Categoría | Ejemplos |
|---|---|
| Base (estilo de código, memoria, aprendizaje) | estilo minimalista, memoria entre sesiones, aprendizaje de skills |
| Proceso de desarrollo | planeación, TDD, revisión de código (por ejemplo Superpowers) |
| Interfaz / diseño | frontend-design |
| Documentación de librerías | Context7 |
| Pruebas de navegador | Playwright |
| Base de datos / backend | Supabase, Firebase, Postgres |
| Despliegue / hosting | Vercel, Netlify |
| Repositorios | GitHub, GitLab |
| Documentos y redacción | docx, pdf, pptx, doc-coauthoring, skills de redacción |
| Redes | Packet Tracer, GNS3 |
| Notas / investigación | sistemas de notas, grafos de conocimiento |
| Otra | lo que no encaje; descríbelo con su función |

## Paso 2: preguntar qué se va a hacer

Pregunta (con opciones si hay herramienta de preguntas, si no en texto):

1. Documentación / redacción (informe, protocolo, reporte, presentación)
2. Desarrollo web o app (frontend, backend, base de datos, despliegue)
3. Redes (simuladores como Packet Tracer)
4. Programa o tarea de código pequeña (script, ejercicio, práctica)
5. Investigación, notas o entender un proyecto grande
6. Otro (que lo describa)

Haz como máximo una pregunta extra solo si cambia la recomendación (por ejemplo, en desarrollo web: "¿vas a desplegar o tocar la base de datos hoy?").

## Paso 3: recomendar

Reglas por tipo de trabajo:

| Categoría | Documentación | Desarrollo web/app | Redes | Código pequeño | Investigación/notas |
|---|---|---|---|---|---|
| Base | dejar | dejar | dejar | dejar | dejar |
| Proceso de desarrollo | apagar | activar si el proyecto es grande | apagar | apagar | apagar |
| Interfaz / diseño | apagar | activar si hay interfaz | apagar | apagar | apagar |
| Documentación de librerías | apagar | activar | apagar | opcional | apagar |
| Pruebas de navegador | apagar | solo si hay pruebas web | apagar | apagar | apagar |
| Base de datos / backend | apagar | solo si se toca la BD | apagar | apagar | apagar |
| Despliegue / hosting | apagar | solo si se despliega | apagar | apagar | apagar |
| Repositorios | sin cambios | sin cambios | sin cambios | sin cambios | sin cambios |
| Documentos y redacción | activar | apagar | apagar | apagar | opcional |
| Redes | apagar | apagar | activar | apagar | apagar |
| Notas / investigación | opcional | apagar | apagar | apagar | activar |

Prioriza apagar los servidores MCP grandes (los que traen decenas de herramientas), porque son los que más contexto ocupan. Las skills sueltas casi no pesan (solo cargan su descripción).

Muestra una tabla corta con:

- **Activar**: qué y por qué (una línea).
- **Apagar**: qué y por qué no hace falta hoy.
- **Sin cambios**: lo demás.

Agrega una línea con las skills que conviene usar para la tarea.

## Paso 4: aplicar (solo con permiso)

Pide confirmación antes de cambiar algo. Con el sí:

- Plugins: `claude plugin enable <nombre@marketplace>` o `claude plugin disable <nombre@marketplace>`.
- Servidores MCP y conectores de la cuenta: si no hay un comando claro para activarlos o apagarlos, indica al usuario que lo haga en `/mcp`, uno por uno.

Como los cambios no se aplican a la sesión en curso, dile que ejecute `/reload-plugins` o que salga (`/exit`) y vuelva a abrir `claude`.

Nunca desinstales nada: solo activar o desactivar. Nunca agregues API keys ni conectes la cuenta de Claude a servicios de terceros.

Si la skill se usa fuera de Claude Code (por ejemplo, en el chat de claude.ai), no puede cambiar nada: solo da la recomendación y los comandos para que el usuario los ejecute en Claude Code.

## Paso 5: cierre

Resume en dos o tres líneas qué quedó activo, qué se apagó y con qué skill conviene empezar.