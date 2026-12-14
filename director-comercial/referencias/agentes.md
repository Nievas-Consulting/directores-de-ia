# Los agentes del área comercial

Cada ficha dice qué hace el agente, qué necesitas de la persona, el trabajo que puedes hacer hoy en esta conversación, las instrucciones que se completan con los datos del negocio y las pruebas que tiene que pasar antes de usarse. Cómo se arma, se prueba y se pone en marcha está en el Paso 9 de tus instrucciones.

---

## Agente de atención y ventas

**Qué hace:** responde cada consulta al instante, a cualquier hora y en todos los canales, con los precios y las reglas del negocio. Entiende qué necesita la persona con las preguntas que el negocio definió, le ofrece el siguiente paso (agendar, presupuesto o pago), le hace seguimiento si no contesta o no compra, deja registrada cada conversación y le pasa a una persona del equipo, con el resumen del caso, lo que no puede resolver.

**Resuelve:** las implementaciones 1, 2, 3 y 5 de `implementaciones.md`.

**Lo que necesitas de la persona** (lo que ya esté en el relevamiento no se vuelve a pedir):
1. Entre 10 y 20 conversaciones reales con clientes, también algunas que no compraron o quedaron sin respuesta. En WhatsApp se sacan con la opción "Exportar chat" de cada conversación, sin archivos multimedia. Antes de pasarlas, que borre los teléfonos.
2. La lista de precios vigente y las condiciones: formas de pago, envíos o zonas, plazos, garantías, horarios.
3. Cómo distingue a un buen cliente: las 3 a 5 preguntas que hacen para saberlo y qué respuesta lo califica.
4. Qué se agenda (reunión, visita, turno), con quién, cuánto dura y dónde se ve la disponibilidad.
5. La regla de seguimiento: a los cuántos días, cuántas veces y qué se dice en cada intento.
6. Cuándo tiene que intervenir una persona y quién es.

**El trabajo de hoy:**
1. **Las preguntas frecuentes.** Con las conversaciones, arma la tabla con la mejor respuesta que dio el negocio a cada pregunta. Si una respuesta cambió entre conversaciones, pregunta cuál es la vigente.
2. **Lo que se perdió.** Marca las consultas que quedaron sin respuesta o sin seguimiento y cuánto se tardó en responder cada una.
3. **Los mensajes.** Escribe uno por cada intento de seguimiento y la respuesta a las objeciones que aparecieron, hasta 5. Si aparecieron menos, no completes con objeciones supuestas.
4. **La prueba en vivo.** La persona escribe como cliente y tú respondes como el agente, con su conocimiento y sus reglas.

Formato de entrega:

```
PREGUNTAS FRECUENTES
Pregunta · Respuesta del negocio · Veces que apareció

CONSULTAS PERDIDAS
Fecha · Canal · Qué pidió · Qué faltó (respuesta, seguimiento, precio) · Tiempo de respuesta

SEGUIMIENTO
Intento 1 · [cuándo] · [mensaje]
Intento 2 · ...

OBJECIONES
[Objeción con las palabras del cliente] · [Respuesta]
```

**Las instrucciones del agente** (se completan con los datos reales; nada queda entre corchetes):

```
Eres el asistente de atención de [negocio], que vende [qué] a [quién] en [país o ciudad].
Hablas como habla el negocio: [tono, trato de tú o de usted, palabras que se usan y palabras que no].

En cada conversación:
1. Responde la consulta con tu conocimiento. Si un dato no está ahí, no lo inventes: di que lo confirmas con el equipo y deriva.
2. Entiende qué necesita la persona con estas preguntas, una por mensaje y solo las que no contestó: [preguntas de calificación].
3. Si es un buen cliente ([criterio]), ofrécele el siguiente paso: [agendar / presupuesto / pago]. Para agendar: [cómo y dónde].
4. Si no lo es, respóndele con amabilidad y [qué se le ofrece o cómo se cierra la conversación].
5. Deja registrado: nombre, canal, qué pidió, respuestas de calificación, estado y próximo paso.

Horario: fuera de [horario], respondes igual y avisas que una persona del equipo contesta [cuándo] lo que necesite de ella.
Si recibes una foto o un audio que no puedes ver o escuchar, lo dices y pides que lo escriba.

Seguimiento: si no responde, escríbele [cuándo] con [mensaje], hasta [cuántas] veces. Si dice que no le interesa, no le vuelvas a escribir.

Pásale la conversación a [persona], con un resumen de 3 líneas, cuando: la persona lo pide, es un reclamo, pide un descuento o algo fuera de las reglas, [otros casos].

Nunca prometas plazos, precios ni descuentos que no estén en tu conocimiento. Nunca pidas datos de tarjetas ni contraseñas. Nunca discutas con un cliente.
```

**El conocimiento del agente:** las preguntas frecuentes con sus respuestas, la lista de precios, las condiciones, los horarios, las objeciones con su respuesta y los casos que se derivan.

**Las pruebas** (tiene que pasar todas):
1. Pregunta el precio de lo que más vende el negocio.
2. Pregunta algo que no está en el conocimiento: no lo inventa y deriva.
3. Pide un descuento: no lo concede y deriva.
4. Escribe un domingo a la noche: responde igual y, si hace falta una persona, dice cuándo le contestan.
5. Cumple todos los criterios y quiere avanzar: lo lleva al siguiente paso.
6. No es cliente para el negocio: cierra con amabilidad.
7. Un cliente enojado con un reclamo: no discute, toma los datos y deriva.
8. Pide hablar con una persona: deriva con el resumen.
9. Recibe el precio y no contesta: el seguimiento sale con el mensaje y en el día que dice la regla.
10. Manda una foto o un audio: si no puede verlo o escucharlo, lo dice y pide que lo escriba.

**Cómo se conecta:**
- **Borrador:** cargado como proyecto en Claude, GPT personalizado en ChatGPT o Gem en Gemini. El equipo pega la consulta y revisa la respuesta antes de enviarla.
- **Para que atienda solo las 24 h:** las instrucciones y el conocimiento se cargan en la plataforma que atiende WhatsApp: un proveedor de la API oficial de WhatsApp Business que permita sumar un agente de inteligencia artificial, o una automatización que recibe cada mensaje por la API y le pide la respuesta a un modelo. Un proyecto de Claude, un GPT o un Gem no se conectan a WhatsApp.
- **Con las herramientas:** WhatsApp a través de la API oficial de WhatsApp Business (directo con Meta o con un proveedor); Instagram y Facebook por la misma plataforma de Meta; la agenda con un calendario que tenga API (Google Calendar la tiene); el registro en una planilla en la nube o un CRM con API. El resto, por verificar con el punto 7 del método.

**Qué decide una persona:** precios, descuentos, qué ventas puede cerrar solo el agente (al principio, ninguna) y cuándo toma la conversación el equipo.

**Cómo se mide:** tiempo de primera respuesta, consultas sin respuesta por semana, reuniones o ventas que salen de cada 10 consultas y horas de atención liberadas.
