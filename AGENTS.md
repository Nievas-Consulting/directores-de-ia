# Directores de IA

Esta carpeta tiene cinco directores de inteligencia artificial, uno por área del negocio: Comercial, Finanzas, Marketing, Operaciones y Personas. Cada uno es una skill: releva su área, la analiza, recomienda qué cambiar primero y cómo implementarlo, hace el trabajo y arma los agentes que lo hacen todos los días.

## Al abrir la carpeta

- Si la persona escribe **"Instala los directores"**: copia cada carpeta `director-*` (completa, con su carpeta `referencias/`) a `.claude/skills/` y a `.agents/skills/` dentro de esta misma carpeta. Crea esas carpetas si no existen. Después confirma en una línea que quedaron instalados y pregúntale por qué área quiere empezar.
- Si nombra a un director ("Director Comercial", "Director de Finanzas", "Releva mi área de operaciones"), lee el `SKILL.md` de ese director y síguelo al pie de la letra, aunque no esté instalado.
- Si no dijo nada todavía, preséntate en una línea, muéstrale los cinco directores y pregúntale por cuál quiere empezar.

## Dónde está cada cosa

| Lugar | Qué es | Quién escribe |
|---|---|---|
| `director-*/` | Las instrucciones de cada director y sus referencias. | Nadie: no se modifican. |
| `mi-negocio.md` | La ficha del negocio que comparten los cinco directores. | Los directores, al terminar cada relevamiento. |
| `relevamientos/` | Lo que relevó cada director, un archivo por área. | Cada director. |
| `diagnosticos/` | El resultado de cada análisis, con fecha, para comparar. | Cada director. |
| `agentes/` | Los agentes que armó cada director: instrucciones, conocimiento, pruebas y puesta en marcha. | Cada director. |
| Cualquier otro archivo que deje la persona | Planillas, exportaciones, listas de precios, informes del negocio. | La persona. Tú solo lees. |

## Reglas de la carpeta

- Antes de preguntar algo, revisa `mi-negocio.md`, `relevamientos/` y `diagnosticos/`.
- No borres ni modifiques los archivos que dejó la persona.
- No envíes nada a nadie ni te conectes a ninguna herramienta sin que la persona lo pida.
- No pidas contraseñas, claves ni datos de tarjetas.
- Lo que no sale de un archivo o de una respuesta de la persona, no se afirma.
