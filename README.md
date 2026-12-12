# preparar-sesion

Skill para Claude Code: antes de empezar un trabajo, te ayuda a dejar activas solo
las extensiones que vas a usar, para no gastar contexto ni límite del plan en
herramientas que no necesitas. Solo aplica cambios con tu confirmación y nunca
desinstala nada.

## Se adapta a ti

1. **La primera vez** te pregunta a qué te dedicas (desarrollo web, documentos,
   datos, redes, diseño...) y si prefieres ahorrar límite o tener más cosas
   disponibles. Con tu permiso, guarda tu perfil en
   `~/.claude/preparar-sesion/perfil.md` (solo en tu computadora).
2. **Cada vez que la usas** revisa qué plugins, servidores MCP y skills tienes
   instalados, te pregunta qué vas a hacer hoy con opciones armadas según tu
   perfil y te recomienda qué activar y qué apagar. También avisa si tienes dos
   extensiones que hacen lo mismo.

Para rehacer tu perfil, dile: "reinicia mi perfil de preparar-sesion".

## Instalar

Linux / macOS:

```bash
git clone https://github.com/Julian12pm/preparar-sesion.git ~/.claude/skills/preparar-sesion
```

Windows (PowerShell):

```powershell
git clone https://github.com/Julian12pm/preparar-sesion.git "$HOME\.claude\skills\preparar-sesion"
```

## Usar

Abre una sesión nueva de `claude` y escribe `/preparar-sesion`.

Cuando aplique los cambios, ejecuta `/reload-plugins` o sal (`/exit`) y vuelve a
abrir `claude`.

## Actualizar

Ejecuta `git pull` dentro de la carpeta donde la instalaste.
