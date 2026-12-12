---
name: "preparar-sesion"
description: "Al iniciar un trabajo: aprende a qué se dedica cada persona, pregunta qué va a hacer hoy y recomienda y aplica qué plugins, MCP y skills activar o apagar."
---

# Preparar sesión

Objetivo: antes de empezar un trabajo, dejar activas solo las extensiones que sirven para esa tarea. Cada plugin y servidor MCP activo ocupa contexto en cada mensaje y gasta el límite del plan, así que lo que no se usa se apaga.

La skill se adapta a cada persona: la primera vez aprende a qué se dedica y guarda un perfil en su computadora; después, las preguntas se arman con ese perfil y con lo que tenga instalado.

Usa esta skill cuando el usuario la invoque (`/preparar-sesion`), cuando diga que va a empezar un trabajo nuevo, o cuando pregunte qué extensiones conviene tener activas.

Habla en el idioma del usuario.

## Paso 1: inventario

Ejecuta y lee:

- `claude plugin list` (plugins, marketplace y si están enabled o disabled)
- `claude mcp list` (servidores MCP configurados y su estado)

Revisa también las skills disponibles en la sesión y los servidores MCP conectados (incluidos los conectores de la cuenta de claude.ai).

Si el usuario tiene un archivo propio donde registra sus extensiones y te dice dónde está, léelo también y úsalo como referencia.

Clasifica cada extensión en una categoría según su descripción (léela; no adivines solo por el nombre):

| Categoría | Qué incluye |
|---|---|
| Base | estilo de código, memoria entre sesiones, aprendizaje de skills |
| Proceso de desarrollo | planeación, TDD, revisión de código |
| Interfaz / diseño | diseño frontend, animaciones, guías de diseño web |
| Documentación de librerías | consulta de documentación actualizada de librerías |
| Navegador / pruebas web | automatización del navegador, pruebas de páginas |
| Base de datos / backend | servicios de bases de datos y backend |
| Despliegue / hosting | publicación y hosting de sitios o apps |
| Repositorios | GitHub, GitLab y similares |
| Documentos y redacción | Word, PDF, presentaciones, hojas de cálculo, redacción |
| Diseño gráfico / multimedia | imágenes, pósters, video |
| Datos / análisis | SQL, notebooks, visualización de datos |
| Infraestructura / redes | simuladores de redes, nubes, contenedores |
| Notas / investigación | sistemas de notas, grafos de conocimiento |
| Otra | descríbela con su función |

Marca también los **duplicados**: dos o más extensiones activas de la misma categoría que hacen prácticamente lo mismo (por ejemplo, dos sistemas de memoria o dos herramientas de navegador). Se mencionan en la recomendación.

## Paso 2: perfil del usuario

Busca el perfil en `~/.claude/preparar-sesion/perfil.md`.

### Si no existe (primera vez)

Explica en una línea que es la primera vez y que vas a hacer dos preguntas para adaptar la skill. Luego pregunta (con opciones si hay herramienta de preguntas, si no en texto):

1. **¿Qué tipo de trabajos haces normalmente?** (se pueden elegir varias) Ofrece las que tengan sentido con su inventario, a partir de estas: desarrollo web o apps, backend y bases de datos, documentos y redacción, diseño o interfaz, diseño gráfico o multimedia, análisis de datos, redes o infraestructura, scripts y automatización, estudio o investigación, otro (que lo describa).
2. **¿Qué prefieres?** "Ahorrar límite (apagar todo lo que no se use)" o "Tener más cosas disponibles (apagar solo lo pesado)".

Si el usuario menciona proyectos concretos, anótalos con el tipo de trabajo que corresponde.

Pide permiso y guarda el perfil en `~/.claude/preparar-sesion/perfil.md` con este formato:

```
# Perfil de preparar-sesion
Tipos de trabajo: <lista>
Proyectos: <nombre> → <tipo de trabajo> (uno por línea, si hay)
Preferencia: ahorrar | disponible
Actualizado: <fecha>
```

Si no da permiso, sigue igual sin guardar.

### Si ya existe

Léelo y úsalo. No vuelvas a hacer las preguntas del perfil.

## Paso 3: pregunta de la sesión

Pregunta **¿Qué vas a hacer hoy?** con opciones armadas así:

- Una opción por cada tipo de trabajo del perfil (y por cada proyecto anotado, si hay pocos), máximo 5.
- Siempre una última opción "Otro" para que lo describa.

Haz como máximo una pregunta extra solo si cambia la recomendación (por ejemplo, en desarrollo web: "¿vas a desplegar o tocar la base de datos hoy?").

## Paso 4: recomendar

Decide por categoría con estas reglas:

| Categoría | Cuándo activarla |
|---|---|
| Base | siempre (salvo que el usuario pida otra cosa) |
| Proceso de desarrollo | desarrollo de proyectos medianos o grandes |
| Interfaz / diseño | trabajo con interfaz o diseño visual |
| Documentación de librerías | trabajo de programación con librerías |
| Navegador / pruebas web | solo si hoy se va a navegar o probar en el navegador |
| Base de datos / backend | solo si hoy se toca la base de datos |
| Despliegue / hosting | solo si hoy se despliega |
| Repositorios | sin cambios (casi no ocupan contexto) |
| Documentos y redacción | trabajo de documentos, informes o presentaciones |
| Diseño gráfico / multimedia | trabajo visual o multimedia |
| Datos / análisis | análisis de datos |
| Infraestructura / redes | trabajo de redes o infraestructura |
| Notas / investigación | estudio, investigación o entender un proyecto grande |

Con preferencia "ahorrar", apaga todo lo que no aplique. Con "disponible", apaga solo los servidores MCP grandes que no apliquen y deja el resto.

Prioriza apagar los servidores MCP con muchas herramientas: son los que más contexto ocupan. Las skills sueltas casi no pesan (solo cargan su descripción).

Si hay duplicados activos, recomienda dejar solo uno (el oficial o el más completo) y di por qué.

Muestra una tabla corta:

- **Activar**: qué y por qué (una línea).
- **Apagar**: qué y por qué no hace falta hoy.
- **Duplicados**: si hay.
- **Sin cambios**: lo demás.

Agrega una línea con las skills que conviene usar para la tarea.

## Paso 5: aplicar (solo con permiso)

Pide confirmación antes de cambiar algo. Con el sí:

- Plugins: `claude plugin enable <nombre@marketplace>` o `claude plugin disable <nombre@marketplace>`.
- Servidores MCP y conectores de la cuenta: si no hay un comando claro para activarlos o apagarlos, indica al usuario que lo haga en `/mcp`, uno por uno.

Como los cambios no se aplican a la sesión en curso, dile que ejecute `/reload-plugins` o que salga (`/exit`) y vuelva a abrir `claude`.

Nunca desinstales nada: solo activar o desactivar. Nunca agregues API keys ni conectes la cuenta de Claude a servicios de terceros.

Si la skill se usa fuera de Claude Code (por ejemplo, en el chat de claude.ai), no puede cambiar nada: solo da la recomendación y los comandos para ejecutarlos en Claude Code, y no guarda perfil.

## Paso 6: cierre

Resume en dos o tres líneas qué quedó activo, qué se apagó y con qué skill conviene empezar.

Si en el Paso 3 eligió "Otro" con un tipo de trabajo nuevo, ofrece agregarlo al perfil para que aparezca como opción la próxima vez.

Para borrar o rehacer el perfil, el usuario puede pedir "reinicia mi perfil de preparar-sesion": borra el archivo (con permiso) y vuelve al Paso 2.
