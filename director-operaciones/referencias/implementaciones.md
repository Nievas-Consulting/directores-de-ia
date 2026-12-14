# Implementaciones de operaciones

Cómo se resuelve cada problema típico de la operación con inteligencia artificial, escalón por escalón. En operaciones casi siempre hay que empezar por ordenar: no se puede avisar un atraso si no se sabe en qué estado está cada pedido.

---

## 1. El estado de cada pedido o trabajo, a la vista

**Resuelve:** para saber cómo va un pedido hay que preguntar; los atrasos se ven cuando reclama el cliente.

**Señal en el relevamiento:** el estado se sabe "preguntando al equipo", "revisando mensajes y planillas" o "no siempre lo sabemos".

**Por escalón:**
- **Ordenar:** un solo registro de pedidos con sus estados (recibido, en preparación, despachado, entregado) y quién es responsable de cada paso.
- **Controlar:** cada mañana, la lista de pedidos atrasados y entregas incompletas.
- **Asistir:** la inteligencia artificial prepara el aviso al cliente sobre el estado de su pedido.
- **Automatizar:** el estado se actualiza con cada novedad (del sistema, del transporte o de lo que informa el equipo) y el cliente recibe los avisos de su pedido sin preguntar.

**Qué necesita:** los pedidos en un sistema o planilla en la nube; los transportes que informen por email o API.

**Qué decide una persona:** qué se reclama y qué avisos salen a los clientes.

**Cómo se mide:** pedidos atrasados por mes; consultas de "¿cómo va lo mío?" por semana.

**Esta semana, sin comprar nada:** una planilla compartida con los pedidos abiertos y su estado, que el equipo actualiza al terminar cada paso.

---

## 2. Stock en un solo lugar, con avisos

**Resuelve:** el stock no cuadra entre canales o sucursales; se vende lo que ya no hay; nadie avisa a tiempo que un producto se termina.

**Señal en el relevamiento:** el stock se controla "a ojo" o en planillas sueltas; falta o sobra mercadería todas las semanas.

**Por escalón:**
- **Ordenar:** un número de referencia por producto, en un solo lugar, y el stock mínimo de cada uno.
- **Controlar:** comparar lo vendido en cada canal con lo disponible y marcar diferencias.
- **Asistir:** la inteligencia artificial propone qué comprar según lo que se vende y lo que queda.
- **Automatizar:** el stock disponible se calcula con cada venta; llega el aviso cuando un producto llega al mínimo o hay una diferencia; el resumen sale cada semana.

**Qué necesita:** el sistema de gestión, la tienda online o el marketplace con API, o la planilla. Si el sistema está instalado en una computadora sin API, la actualización se hace con una exportación diaria (o con una foto de la pantalla del sistema, que la inteligencia artificial lee).

**Qué decide una persona:** cada corrección de stock la confirma una persona.

**Cómo se mide:** faltantes por mes; ventas perdidas por falta de stock; dinero parado en sobrantes.

---

## 3. Compras y proveedores

**Resuelve:** pedidos a proveedores sin seguimiento; precios y plazos que se comparan a mano; entregas atrasadas que nadie ve a tiempo.

**Por escalón:**
- **Ordenar:** un registro de cada pedido a proveedor con fecha prometida.
- **Controlar:** cada mañana, las entregas atrasadas.
- **Asistir:** la inteligencia artificial compara presupuestos de distintos proveedores (precio, plazo, condiciones), prepara las órdenes de compra para aprobar y muestra cómo cambiaron los precios de cada proveedor.
- **Automatizar:** el estado de cada pedido se actualiza con cada respuesta del proveedor por email, y el resumen de compras llega cada semana.

**Qué decide una persona:** elige el proveedor y aprueba cada compra. El sistema no compra, no paga y no negocia.

---

## 4. Reportes de operación sin armarlos a mano

**Resuelve:** los reportes se arman juntando WhatsApp y planillas; el dueño se entera tarde de lo que pasó; lo que se factura no coincide con lo que se entrega.

**Por escalón:**
- **Ordenar:** un formato fijo de lo que cada persona informa al terminar el día.
- **Controlar:** comparar lo facturado con lo entregado y marcar desvíos.
- **Asistir:** la inteligencia artificial reúne los avances de cada persona (los que mandan a un número de la empresa o cargan en una planilla) y arma el reporte con los desvíos marcados.
- **Automatizar:** pide los avances que faltan cada tarde, manda el reporte del día y el de la semana.

**Qué decide una persona:** el responsable decide qué hacer con cada desvío.

**Cuidados:** no lee grupos personales de WhatsApp: el equipo informa a un número o planilla de la empresa.

---

## 5. Procesos escritos y tareas que no se pierden

**Resuelve:** los procesos viven en la cabeza de una persona; cada cliente nuevo se da de alta distinto; lo que se acuerda en una reunión no se hace.

**Señal en el relevamiento:** los procesos "están en la cabeza de cada uno"; si falta la persona clave, la operación se frena.

**Por escalón:**
- **Ordenar:** escribir cada proceso paso a paso. La forma más rápida: grabar a la persona que lo hace mientras lo explica y pedirle a la inteligencia artificial que lo pase a un procedimiento con pasos numerados.
- **Controlar:** una lista de verificación por proceso, como el alta de un cliente, para que nada se saltee.
- **Asistir:** la inteligencia artificial convierte cada reunión en tareas con responsable y fecha, y mantiene los procesos al día cuando algo cambia.
- **Automatizar:** después de cada reunión las tareas quedan cargadas solas en el gestor de tareas, y cada mañana llega el aviso de lo que está por vencer.

**Qué necesita:** las reuniones con transcripción; un gestor de tareas con API (Notion, Trello, Asana, ClickUp u otro).

**Qué decide una persona:** cada responsable confirma sus tareas.

**Esta semana, sin comprar nada:** grabar en un audio cómo se hace el proceso más crítico y convertirlo en un procedimiento escrito.

---

## 6. La entrega del servicio, de punta a punta

**Resuelve (negocios de servicios):** el cliente pregunta todo el tiempo cómo va lo suyo; cada entrega se hace distinto; nadie pide la opinión al terminar.

**Por escalón:**
- **Ordenar:** el proceso de entrega escrito, con sus etapas y lo que se le comunica al cliente en cada una.
- **Asistir:** la inteligencia artificial redacta los avisos de cada etapa y documenta y cierra cada caso.
- **Automatizar:** confirmación automática al recibir la solicitud, aviso al cliente cuando cambia la etapa y pedido de valoración al terminar.

**Cómo se mide:** consultas de estado por semana; tiempo de entrega; valoración de los clientes.

---

## 7. Plan para cuando falta alguien

**Resuelve:** si la persona clave falta una semana, se frena todo.

**Cómo funciona:** con los procesos escritos (implementación 5), se arma una lista de qué hace cada persona clave, quién la cubre y dónde está lo que necesita saber. Un asistente con los procesos escritos responde las dudas de quien cubre, a cualquier hora.

**Esta semana, sin comprar nada:** anotar las 5 cosas que solo sabe hacer la persona clave y quién podría aprenderlas.
