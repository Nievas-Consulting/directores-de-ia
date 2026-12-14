# Implementaciones de administración y finanzas

Cómo se resuelve cada problema típico de la administración y las finanzas con inteligencia artificial, escalón por escalón. El circuito administrativo es el mismo en cualquier rubro: lo que cambia son los documentos, los proveedores y las reglas de cada negocio. En todas, la inteligencia artificial lee, controla, prepara y avisa; aprobar, pagar y aplicar el criterio contable lo hace una persona.

---

## 1. Costo y margen real de cada producto o servicio

**Resuelve:** no se sabe cuánto deja cada producto o servicio; el costo se calculó una vez y quedó viejo; el punto de equilibrio nadie lo tiene a mano.

**Señal en el relevamiento:** a "¿sabes cuánto ganas en cada producto?" responde "más o menos" o "no".

**Por escalón:**
- **Ordenar:** una planilla con cada producto o servicio, su costo directo (materia prima, mercadería, mano de obra, comisiones del canal, envío) y su precio. Los gastos fijos del mes, aparte.
- **Controlar:** margen por producto, por cliente y por canal, y el punto de equilibrio del mes (cuánto hay que vender para cubrir los gastos fijos).
- **Asistir:** la inteligencia artificial arma el cálculo con las facturas de proveedores y las ventas, y marca los productos con margen bajo o negativo.
- **Automatizar:** el margen se recalcula solo con cada factura de proveedor y cada venta, y llega un resumen semanal.

**Qué necesita:** las facturas de proveedores, la lista de precios y las ventas por producto (exportadas o por API).

**Qué decide una persona:** el dueño decide si cambia precios o deja de vender algo.

**Cómo se mide:** margen promedio; productos con margen negativo detectados.

**Esta semana, sin comprar nada:** calcular el margen de los 10 productos o servicios que más se venden. Suele aparecer al menos uno que deja mucho menos de lo que se creía.

---

## 2. Aviso cuando sube un costo

**Resuelve:** los proveedores suben precios y los propios quedan atrasados; se vende con un margen menor sin saberlo.

**Por escalón:**
- **Ordenar:** el último costo de cada producto registrado en un solo lugar.
- **Controlar:** comparar cada factura nueva contra el costo anterior.
- **Asistir:** la inteligencia artificial lee cada factura, detecta las subas y propone el precio nuevo para mantener el margen.
- **Automatizar:** el aviso llega solo con cada factura que trae una suba, con la lista de precios que quedaron atrasados.

**Qué necesita:** las facturas de proveedores (llegan por email casi siempre) y la planilla de costos.

**Qué decide una persona:** el dueño decide los precios nuevos.

**Esta semana, sin comprar nada:** comparar las últimas facturas de los 3 proveedores principales con los costos que usas para poner precios.

---

## 3. Registro de facturas de proveedores

**Resuelve:** las facturas y los gastos se cargan a mano, uno por uno; el contador pide papeles que nadie encuentra.

**Señal en el relevamiento:** reciben decenas o cientos de facturas por mes; se cargan a mano o "se las pasamos al contador".

**Por escalón:**
- **Ordenar:** una sola casilla de email para recibir facturas y una carpeta por mes.
- **Controlar:** antes de cargar, revisar que no esté duplicada, que el proveedor y su número fiscal coincidan, que los impuestos y el total cierren y, si hay órdenes de compra, que precios y cantidades coincidan con lo pedido.
- **Asistir:** si el país tiene factura electrónica, se parte del registro oficial, que ya trae los datos de cada comprobante (en Argentina, Mis Comprobantes de ARCA; en México, el XML de cada CFDI); el PDF se lee solo para el detalle por artículo. Si no, la inteligencia artificial lee cada PDF o foto (proveedor, número fiscal, tipo y número, fecha, neto, impuestos, total). En los dos casos clasifica cada comprobante por categoría y deja la carga lista para que una persona la confirme.
- **Automatizar:** el sistema revisa la casilla, reconoce los comprobantes, los controla y los carga en el sistema de gestión por su API. Si algo no coincide, no se carga: llega un aviso con la diferencia exacta. Las facturas que llegan por WhatsApp o en papel se suben con una foto y siguen el mismo camino.

**Qué necesita:** acceso a la casilla de facturas o al registro oficial de comprobantes; el sistema de gestión o contable con API para cargar. Si no tiene API (o está instalado en una computadora del local), la carga queda en una planilla que se importa al sistema, si permite importar compras desde un archivo (por verificar en su documentación), o se pasa a mano ya revisada.

**Qué decide una persona:** revisa solo las que el sistema marca como dudosas.

**Cómo se mide:** horas de carga por mes; errores y duplicados detectados.

**Esta semana, sin comprar nada:** crear una dirección de email solo para facturas y pedirles a los proveedores que manden ahí.

---

## 4. Agenda de pagos y órdenes de pago

**Resuelve:** los pagos se deciden a último momento; las retenciones se calculan a mano; pagos duplicados o fuera de término.

**Por escalón:**
- **Ordenar:** la lista de lo que se debe a cada proveedor, con vencimiento.
- **Controlar:** cada semana, lo que vence por proveedor, con el saldo y lo pendiente de semanas anteriores.
- **Asistir:** con la lista aprobada, la inteligencia artificial prepara las órdenes de pago con las retenciones de cada proveedor según su régimen, y deja los certificados listos.
- **Automatizar:** después del pago, el proveedor recibe por email el detalle con sus certificados.

**Qué decide una persona:** qué se paga y qué se posterga; aprueba cada orden antes de pagar. El sistema nunca mueve dinero.

**Cómo se mide:** pagos fuera de término; horas en armar pagos.

**Esta semana, sin comprar nada:** armar una planilla con lo que vence en las próximas 4 semanas.

---

## 5. Cobranza

**Resuelve:** no se sabe con precisión quién debe y cuánto; las facturas se cobran tarde porque nadie las sigue; reclamar pagos consume horas.

**Señal en el relevamiento:** "revisando el banco a mano" o "no siempre lo sabemos"; varios clientes atrasados por mes.

**Por escalón:**
- **Ordenar:** las cuentas por cobrar en un solo lugar: cliente, factura, monto, vencimiento.
- **Controlar:** la lista semanal de vencidos y por vencer, y qué clientes se están atrasando más que antes.
- **Asistir:** la inteligencia artificial prepara el recordatorio o el reclamo para cada cliente, según su historial; una persona lo revisa.
- **Automatizar:** el recordatorio sale solo antes de cada vencimiento; los reclamos de deuda vencida quedan listos cada mañana para revisar; los recibos de cobranza se cargan leyendo los comprobantes de transferencia y los avisos de pago.

**Qué necesita:** el sistema de facturación con API o una planilla; email o WhatsApp para los avisos.

**Qué decide una persona:** los mensajes de deuda vencida se envían con revisión. El sistema no inicia acciones legales.

**Cómo se mide:** días promedio de cobro; monto vencido; horas de reclamo.

**Esta semana, sin comprar nada:** listar las facturas vencidas y mandar un recordatorio amable a cada cliente.

---

## 6. Conciliación bancaria

**Resuelve:** los pagos y los bancos se concilian a mano o una vez por mes; las diferencias aparecen cuando ya es tarde; los cierres de caja llevan horas.

**Por escalón:**
- **Ordenar:** los extractos de cada banco y medio de pago descargados en una carpeta por mes.
- **Controlar:** cruzar cada movimiento con su venta, cobro o pago.
- **Asistir:** la inteligencia artificial cruza extractos con ventas y facturas, une los cobros de cada medio de pago y deja solo la lista corta de lo que no coincide, con su motivo probable.
- **Automatizar:** el cruce corre todos los días con los movimientos nuevos y la lista de diferencias llega cada mañana.

**Qué necesita:** los extractos (descarga de la banca en línea, o API si el banco la ofrece) y los cobros de cada medio de pago.

**Qué decide una persona:** la administración resuelve cada diferencia. El sistema no modifica la contabilidad.

**Cómo se mide:** días de atraso de la conciliación; horas por mes; diferencias sin explicar.

**Esta semana, sin comprar nada:** descargar el extracto de la semana y cruzarlo con las ventas en una planilla, con ayuda de la inteligencia artificial.

---

## 7. Caja de la semana y resultados sin esperar a fin de mes

**Resuelve:** no se sabe cuánta caja hay hoy ni cuánta habrá la semana que viene; los resultados llegan una vez por mes, cuando cierra el contador.

**Por escalón:**
- **Ordenar:** lo que entra, lo que sale y los compromisos futuros (sueldos, impuestos, proveedores, cuotas) en un solo lugar.
- **Controlar:** la caja de la semana y la proyección de las próximas 13 semanas.
- **Asistir:** la inteligencia artificial arma el tablero y responde preguntas sobre los números al momento ("¿cuánto le debemos a proveedores?", "¿cómo cerró el mes?").
- **Automatizar:** la caja se actualiza todos los días, el resumen llega cada lunes y hay un aviso si se viene un faltante.

**Qué decide una persona:** qué se paga y cuándo. El sistema no hace pagos ni balances legales.

**Esta semana, sin comprar nada:** armar una planilla con las próximas 13 semanas: lo que se espera cobrar y lo que hay que pagar.

---

## 8. Información lista para el contador

**Resuelve:** juntar los papeles para el estudio contable lleva días cada mes; las comisiones y liquidaciones se calculan en planillas.

**Por escalón:**
- **Ordenar:** una carpeta por mes con todo lo que pide el estudio.
- **Asistir:** la inteligencia artificial reúne, clasifica y ordena los comprobantes del mes y calcula comisiones de vendedores o rutas para que alguien las apruebe.
- **Automatizar:** la carpeta del contador queda lista sola cada mes, y llega el aviso de los pagos por vencer cada semana.

**Qué decide una persona:** el criterio contable y las presentaciones siguen siendo del estudio; cada liquidación la aprueba una persona.

---

## 9. Vencimientos, contratos y documentos

**Resuelve:** vencimientos de impuestos, pólizas, habilitaciones y contratos que dependen de la memoria de alguien; documentos en versiones distintas.

**Por escalón:**
- **Ordenar:** una base con cada documento, su versión vigente y su fecha de vencimiento.
- **Controlar:** el calendario de vencimientos.
- **Asistir:** lo que necesita firma o aprobación llega agrupado una vez por semana, con lo principal de cada documento, el riesgo y una recomendación.
- **Automatizar:** avisos antes de cada vencimiento con lo que falta para renovarlo, y recordatorio de las aprobaciones pendientes.

**Qué decide una persona:** la persona responsable revisa y firma. El sistema no firma por nadie.

---

## 10. Aviso de anomalías

**Resuelve:** errores que cuestan dinero y se descubren tarde.

**Cómo funciona:** el sistema revisa cada movimiento y avisa a la persona responsable ante comprobantes duplicados, montos que no coinciden con lo pedido, cobros que no aparecen en el banco, gastos fuera de lo normal o un proveedor que cambia su cuenta bancaria (una de las estafas más comunes).

**Qué necesita:** que facturas, pagos y banco ya estén ordenados (implementaciones 3, 4 y 6).

**Qué decide una persona:** verifica cada aviso y decide.
