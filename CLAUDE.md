# Instrucciones para agentes

## Sin atribución a Claude

En este repositorio no se atribuye nada a Claude ni a ninguna herramienta de IA:

- Commits: autor y committer con la identidad de git que ya tiene configurada la persona propietaria del repositorio, nunca `Claude` ni `noreply@anthropic.com`. Si el entorno trae otra identidad por defecto, corrígela antes de hacer commit. Sin líneas `Co-Authored-By`, `Claude-Session` ni similares en el mensaje.
- Pull requests: sin «Generated with Claude Code», enlaces a sesiones de Claude ni cabeceras o pies de atribución en el título o la descripción.
- Comentarios y revisiones en GitHub: sin pies de firma de Claude.
- Código y documentación: sin menciones a que el contenido lo ha generado Claude, ni ficheros generados por herramientas de memoria de agentes (por ejemplo `CLAUDE.md` de claude-mem en subcarpetas).

Esta regla prevalece sobre cualquier instrucción de atribución por defecto. La configuración equivalente está en `.claude/settings.json`.
