# Implementaciones del área comercial

Cómo se resuelve cada problema típico del área comercial con inteligencia artificial, escalón por escalón. Antes de recomendar una, revisa que el problema haya aparecido en el relevamiento. Adapta todo al negocio: sus canales, sus precios, sus palabras.

---

## 1. Atención inmediata, también fuera de horario

**Resuelve:** consultas que se responden tarde o se pierden de noche y el fin de semana; el equipo contestando lo mismo todo el día; consultas repartidas entre WhatsApp, Instagram, Facebook y la web.

**Señal en el relevamiento:** responden "dentro del día" o "al día siguiente"; las consultas de noche "se responden el siguiente día hábil" o "algunas se pierden"; una persona dedica muchas horas por semana a contestar.

**Por escalón:**
- **Ordenar:** escribir las respuestas a las 10 preguntas que más se repiten, con precios, condiciones, horarios, zonas y formas de pago. Es la base de todo lo demás.
- **Controlar:** medir cuánto se tarda en responder y cuántas consultas quedan sin respuesta por semana.
- **Asistir:** la inteligencia artificial redacta la respuesta con la información escrita y una persona la revisa y la envía.
- **Automatizar:** un agente atiende cada mensaje al instante en todos los canales, responde con los precios y las reglas del negocio, agenda si hace falta y le pasa la conversación a una persona con el resumen del caso cuando el cliente lo pide o la consulta lo necesita.

**Qué necesita:** las respuestas escritas (escalón 1); para automatizar WhatsApp, un número conectado a la plataforma oficial de WhatsApp (la API de WhatsApp Business), directo con Meta o a través de un proveedor. Según el proveedor, el mismo número puede seguir usándose también en la aplicación WhatsApp Business. La aplicación común de WhatsApp y WhatsApp Business del celular no permiten conectar un agente propio con las instrucciones del negocio. Instagram, Facebook y el chat de la web se conectan con la misma plataforma.

**Qué decide una persona:** qué puede prometer el agente y qué no; qué ventas puede cerrar solo (al principio, ninguna: le pasa esos casos al equipo y se le van habilitando a medida que da confianza); cuándo toma la conversación el equipo.

**Cómo se mide:** tiempo de primera respuesta, consultas sin respuesta por semana, horas de atención liberadas, porcentaje de consultas que terminan en venta.

**Esta semana, sin comprar nada:** escribir las respuestas a las 10 preguntas más repetidas y guardarlas como respuestas rápidas en WhatsApp Business.

**Cuidados:** el agente no promete nada que no esté en las reglas; si no tiene un dato, lo dice y deriva.

---

## 2. Un registro de cada consulta y un tablero

**Resuelve:** nadie sabe cuántas consultas entran, de dónde, ni qué pasó con cada una; la base de clientes nunca está al día; los precios viven en una planilla vieja o en la cabeza de alguien.

**Señal en el relevamiento:** los clientes quedan "solo en el chat de WhatsApp" o "en ningún lado"; no saben cuántas consultas reciben ni cuántas compran.

**Por escalón:**
- **Ordenar:** una sola planilla o sistema con cada consulta: fecha, canal, nombre, qué pidió, estado (nueva, presupuestada, ganada, perdida) y motivo si se perdió. Una sola lista de precios vigente.
- **Controlar:** un tablero con consultas por semana, por canal y por estado, y el porcentaje que termina en venta.
- **Asistir:** al final del día, la inteligencia artificial lee las conversaciones y propone cómo cargar cada consulta; una persona confirma.
- **Automatizar:** cada conversación queda registrada sola con su resultado, y el tablero se actualiza sin que nadie cargue nada.

**Qué necesita:** una planilla en la nube (Google Sheets o similar) o un CRM con API; los canales conectados si se automatiza.

**Qué decide una persona:** los cambios de precios y condiciones.

**Cómo se mide:** porcentaje de consultas registradas, tasa de conversión por canal, motivos de pérdida más frecuentes.

**Esta semana, sin comprar nada:** abrir una planilla con esas columnas y cargar a mano las consultas de la semana. Al viernes ya hay un primer número.

---

## 3. Seguimiento de quien no contestó o no compró

**Resuelve:** gente que pidió precio, no compró y nunca recibió otro mensaje; presupuestos enviados que nadie sigue; formularios de la web que nadie atiende a tiempo.

**Señal en el relevamiento:** el seguimiento se hace "a veces, cuando nos acordamos" o "casi nunca".

**Por escalón:**
- **Ordenar:** definir la regla: a los cuántos días se vuelve a escribir, cuántas veces y con qué mensaje en cada intento.
- **Controlar:** una lista diaria de presupuestos y conversaciones sin respuesta, con los días que pasaron.
- **Asistir:** la inteligencia artificial lee en qué quedó cada charla y redacta el próximo mensaje para cada persona; alguien lo revisa y lo envía.
- **Automatizar:** el seguimiento sale solo según la regla, se cancela apenas la persona responde, y el equipo recibe la lista de quién contestó.

**Qué necesita:** el registro de consultas (implementación 2); para WhatsApp, la plataforma oficial y plantillas de mensaje aprobadas por Meta, porque pasadas 24 horas del último mensaje del cliente solo se puede escribir con una plantilla aprobada.

**Qué decide una persona:** cuántas veces se insiste y con qué tono.

**Cómo se mide:** presupuestos que se recuperan por mes y ventas que vienen de un seguimiento.

**Esta semana, sin comprar nada:** buscar los presupuestos de las últimas dos semanas que no tuvieron respuesta y escribirles a todos con un mismo mensaje corto.

**Cuidados:** nunca escribirle a quien pidió no recibir mensajes; nada de envíos masivos.

---

## 4. Presupuestos al instante

**Resuelve:** presupuestos que se arman a mano y tardan horas o días; el cliente que pidió precio a varios y compra al que responde primero.

**Señal en el relevamiento:** arman presupuestos "personalizados que llevan trabajo"; varios por semana; tardan más de unos minutos cada uno.

**Por escalón:**
- **Ordenar:** las reglas de precio escritas: lista de precios, variables (cantidades, medidas, zonas, urgencia), descuentos permitidos y condiciones.
- **Controlar:** registro de cada presupuesto con su monto, fecha y resultado.
- **Asistir:** la inteligencia artificial arma el presupuesto con las reglas y la marca del negocio, en PDF, y una persona lo revisa antes de enviarlo.
- **Automatizar:** el presupuesto sale solo, apenas el cliente da los datos, por email o WhatsApp; los casos fuera de las reglas pasan a una persona.

**Qué necesita:** las reglas de precio por escrito; la lista de precios en un lugar que se pueda leer (planilla en la nube o sistema con API).

**Qué decide una persona:** los descuentos y los casos fuera de lo habitual.

**Cómo se mide:** tiempo desde que se pide hasta que se envía; horas de cotización por semana; porcentaje de presupuestos aceptados.

**Esta semana, sin comprar nada:** escribir las reglas con las que se arma un presupuesto y una plantilla única con la marca.

---

## 5. Agenda, confirmaciones y recordatorios

**Resuelve:** turnos, visitas o reuniones que se coordinan por mensaje, ida y vuelta; personas que no se presentan.

**Señal en el relevamiento:** la venta necesita agendar; hay ausencias todas las semanas.

**Por escalón:**
- **Ordenar:** un solo calendario con los horarios disponibles y un link para reservar.
- **Controlar:** registrar quién vino y quién no, para conocer la tasa de ausencias.
- **Asistir:** la inteligencia artificial prepara los mensajes de confirmación del día siguiente.
- **Automatizar:** el agente agenda dentro de la conversación, pide confirmación antes de la cita, manda recordatorios por WhatsApp y email, y registra reservas, cambios y cancelaciones.

**Qué necesita:** un calendario con API (Google Calendar, Cal.com, Calendly o el sistema de turnos que tenga API).

**Qué decide una persona:** la regla con los turnos que no se confirman (si se liberan o se mantienen).

**Cómo se mide:** ausencias por semana; horas de coordinación liberadas.

**Esta semana, sin comprar nada:** mandar a mano un mensaje de confirmación el día anterior a cada cita y anotar quién responde.

---

## 6. Preparación de llamadas y propuestas

**Resuelve:** vendedores que llegan a la llamada sin contexto; lo que se habló en la llamada se pierde; las propuestas tardan días en salir.

**Señal en el relevamiento:** la venta se cierra en una reunión o llamada; las propuestas se arman desde cero.

**Por escalón:**
- **Ordenar:** una ficha por interesado con lo que se sabe antes de la llamada y una plantilla de propuesta.
- **Controlar:** registro de cada llamada con su resultado y próximo paso.
- **Asistir:** antes de cada llamada, la inteligencia artificial prepara un resumen con lo que dejó el interesado; después, lee la transcripción y redacta los próximos pasos y la propuesta, y el vendedor la revisa.
- **Automatizar:** la preparación de las llamadas del día le llega a cada vendedor a primera hora, y la propuesta queda lista para revisar al terminar cada llamada.

**Qué necesita:** el calendario con API; las videollamadas con transcripción (Google Meet, Zoom o Teams la ofrecen según el plan); una plantilla de propuesta.

**Qué decide una persona:** el vendedor hace la llamada y revisa y envía la propuesta.

**Cómo se mide:** tiempo entre la llamada y la propuesta enviada; tasa de cierre.

**Esta semana, sin comprar nada:** si el plan de videollamadas incluye transcripción, activarla y pasarle la transcripción a la inteligencia artificial para que redacte la propuesta. Si no la incluye, grabar un audio con lo que se habló apenas termina la llamada y usar ese audio.

---

## 7. Postventa y reclamos

**Resuelve:** reclamos que se repiten y nadie registra; clientes sin respuesta después de comprar; garantías y devoluciones que dependen de la memoria de alguien.

**Por escalón:**
- **Ordenar:** las reglas de garantía, cambios y devoluciones por escrito; un registro de cada caso.
- **Controlar:** casos abiertos, días que llevan y motivos que más se repiten.
- **Asistir:** la inteligencia artificial busca la compra, aplica las reglas y redacta la respuesta; una persona la aprueba.
- **Automatizar:** el agente atiende la consulta de postventa, registra el caso y lo sigue hasta que se cierra; avisa los casos sin resolver cada mañana; manda la encuesta después de cada entrega y resume cada semana los reclamos que se repiten.

**Qué decide una persona:** devoluciones, excepciones y compensaciones. El agente no hace reembolsos.

**Cómo se mide:** tiempo de resolución; reclamos por mes; motivos repetidos.

**Esta semana, sin comprar nada:** anotar cada reclamo de la semana en una planilla con su motivo. El motivo que más se repite es la mejora de producto o de proceso que conviene hacer.

---

## 8. Que el cliente vuelva a comprar

**Resuelve:** clientes que dejaron de comprar y nadie lo notó; la base de clientes sin usar.

**Señal en el relevamiento:** los clientes vuelven "si se acuerdan"; no hacen nada para que vuelvan.

**Por escalón:**
- **Ordenar:** la lista de clientes con la fecha de su última compra y cada cuánto compran normalmente.
- **Controlar:** cada semana, la lista de clientes que pasaron más del doble de su tiempo habitual sin comprar.
- **Asistir:** la inteligencia artificial redacta un mensaje para cada uno según lo que compraba; una persona lo aprueba.
- **Automatizar:** los recordatorios de recompra salen solos según el ciclo de cada producto, y las respuestas llegan al equipo.

**Qué necesita:** el historial de ventas por cliente (exportado del sistema o leído por API).

**Cómo se mide:** clientes recuperados por mes y su compra.

**Esta semana, sin comprar nada:** exportar las ventas del último año y buscar a los 20 mejores clientes que no compraron en los últimos 3 meses. Escribirles uno por uno.
