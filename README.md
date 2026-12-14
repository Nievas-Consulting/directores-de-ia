# Directores de IA

Cinco directores de inteligencia artificial, uno por cada área de tu negocio. Ninguno te recomienda nada antes de entender cómo funciona hoy su área por dentro. Recién ahí te dice qué cambiar primero, cuánto vale cada cambio y cómo implementarlo. Y no se queda en el consejo: hace el trabajo con tus datos y te deja armados los agentes de inteligencia artificial que lo hacen todos los días.

| Director | Qué releva antes de recomendar | Los agentes que te arma |
|---|---|---|
| [Comercial](director-comercial/SKILL.md) | El recorrido de la venta, de la consulta al cobro | Atención y ventas: responde al instante a cualquier hora, entiende qué necesita cada persona, agenda y hace el seguimiento |
| [Finanzas](director-finanzas/SKILL.md) | Los costos, los precios y el margen real | Conciliación, cobranza y caja: cruza el banco, prepara cada reclamo y te avisa antes de quedarte sin caja |
| [Marketing](director-marketing/SKILL.md) | A quién le vendes y por qué te compran | Competencia y contenido: estudia a tus competidores y arma el contenido de la semana |
| [Operaciones](director-operaciones/SKILL.md) | Cada proceso, paso a paso | Seguimiento de pedidos y proveedores: avisa antes de que algo falle |
| [Personas](director-personas/SKILL.md) | Quién hace qué y cuánto tarda | Formación y equipo: forma a cada persona nueva y responde las dudas del equipo |

## Cómo trabaja cada director

1. **Revisa lo que ya sabe de tu negocio** y solo te pregunta lo que falta.
2. **Releva su área con preguntas, una por vez**, y te muestra el recorrido como lo entendió para que lo corrijas.
3. **Lo analiza con un método de consultoría:** qué tipo de problema es cada cosa que encontró, cómo está el área en seis indicadores y cuánto te cuesta cada problema por mes, con tus números.
4. **Te da las 3 mejoras que conviene hacer primero**, ordenadas por impacto y facilidad. Cada una con cómo funciona, qué herramientas necesitas, si se pueden conectar o requieren un paso manual, cuántas horas o cuánto dinero cambia, y qué puedes hacer esta semana sin comprar nada.
5. **Si eliges una, te arma el paso a paso** para implementarla.
6. **Hace el trabajo o te deja el agente armado.** Con tus archivos hace hoy el trabajo de ese agente (concilia el extracto, analiza a la competencia, revisa los pedidos abiertos). Si quieres que salga solo todas las semanas, te arma el agente con tus datos, lo prueba con situaciones reales antes de entregártelo y te dice cómo ponerlo en marcha.

Los cinco comparten la ficha de tu negocio: lo que le cuentas a uno, los demás ya lo saben.

## Cómo usarlos

Hay tres formas. Si no trabajas con herramientas de programación, usa la 1 o la 2.

### 1 · En un chat, también desde el celular

1. Descarga el archivo del director que quieras (si se abre como texto, usa "Guardar como"):
   - [Director Comercial](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/para-chat/director-comercial.md)
   - [Director de Finanzas](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/para-chat/director-finanzas.md)
   - [Director de Marketing](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/para-chat/director-marketing.md)
   - [Director de Operaciones](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/para-chat/director-operaciones.md)
   - [Director de Personas](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/para-chat/director-personas.md)
2. Adjúntalo en un chat nuevo de ChatGPT, Claude o Gemini.
3. Escribe: **"Director Comercial"** (o el que corresponda).

### 2 · Instalados como skills, en todas tus conversaciones

1. Descarga los que quieras. No los descomprimas:
   - [Director Comercial](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/zips/director-comercial.zip)
   - [Director de Finanzas](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/zips/director-finanzas.zip)
   - [Director de Marketing](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/zips/director-marketing.zip)
   - [Director de Operaciones](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/zips/director-operaciones.zip)
   - [Director de Personas](https://github.com/Nievas-Consulting/directores-de-ia/raw/main/zips/director-personas.zip)
2. Súbelos como skills:
   - **Claude:** en Personalizar, entra a Skills, toca "+" y elige subir una skill. Si no ves la opción, activa antes la creación y edición de archivos en Configuración, Capacidades.
   - **ChatGPT:** en la sección Skills, toca Añadir y elige subir desde tu computadora. Depende de que tu cuenta tenga skills habilitadas.
3. Abre un chat nuevo y escribe: **"Director Comercial"** (o el que quieras).

Los nombres de los menús pueden cambiar un poco según la versión de la aplicación.

### 3 · En tu computadora, con Claude Code o Codex (la forma más completa)

Claude Code y Codex son las versiones de Claude y ChatGPT que trabajan sobre las carpetas de tu computadora. Así, cada director guarda lo que relevó y lo que recomendó, lee las planillas que dejes en la carpeta y la próxima vez compara qué mejoró.

1. Descarga el repositorio: [directores-de-ia.zip](https://github.com/Nievas-Consulting/directores-de-ia/archive/refs/heads/main.zip). Descomprímelo.
2. Abre la carpeta con Claude Code o Codex.
3. Escribe: **"Instala los directores"**.
4. Después, el que necesites: **"Director Comercial"**, **"Director de Finanzas"**, etc.

## Por cuál empezar

Por el área que hoy más te preocupa. Cada director, al terminar, te sugiere cuál conviene usar después según lo que encontró.

## Qué trae el repositorio

| Lugar | Para qué sirve |
|---|---|
| `director-*/` | Cada director: sus instrucciones (`SKILL.md`), el método de análisis, las implementaciones de su área y los agentes que arma (`referencias/`). |
| `zips/` | Los directores como skills comprimidas, para subirlas a Claude o ChatGPT. |
| `para-chat/` | Cada director en un solo archivo, para adjuntarlo en un chat. |
| `mi-negocio.md` | La ficha de tu negocio que comparten los cinco. La completan ellos. |
| `AGENTS.md` y `CLAUDE.md` | Le dicen a Codex y a Claude Code qué es esta carpeta apenas la abren. |

## Antes de empezar

- Responde con los números que tengas en la cabeza. "Más o menos" alcanza.
- Nunca escribas contraseñas, claves ni datos de tarjetas. Los directores no los necesitan.
- Ningún director envía mensajes ni se conecta a tus herramientas sin que se lo pidas.

---

Saber qué cambiar es la primera parte. Si quieres implementarlo en tu negocio con nuestro equipo, [agenda una llamada aquí](https://nievasconsulting.com/agenda/?utm_source=instagram&utm_medium=recurso&utm_campaign=directores-de-ia).

Hecho por [Nievas Consulting](https://nievasconsulting.com) · Instagram: https://instagram.com/lautaronievas.ia · YouTube: https://youtube.com/@nievaslautaro
