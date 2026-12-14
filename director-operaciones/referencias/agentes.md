# Los agentes de operaciones

Cada ficha dice qué hace el agente, qué necesitas de la persona, el trabajo que puedes hacer hoy en esta conversación, las instrucciones que se completan con los datos del negocio y las pruebas que tiene que pasar antes de usarse. Cómo se arma, se prueba y se pone en marcha está en el Paso 9 de tus instrucciones.

---

## Agente de seguimiento de pedidos y proveedores

**Qué hace:** todos los días revisa cada pedido o trabajo en curso y cada compra abierta a proveedores. Compara en qué paso está cada uno con la fecha comprometida y con lo que tarda normalmente cada paso, y avisa antes de que algo falle: pedidos que no van a llegar a tiempo, pedidos sin movimiento, proveedores que no confirmaron o están atrasados y stock que no alcanza para lo ya vendido. Deja listo el mensaje al proveedor o al cliente para que una persona lo apruebe.

**Resuelve:** las implementaciones 1, 2 y 3 de `implementaciones.md`.

**Lo que necesitas de la persona:**
1. La lista de pedidos o trabajos abiertos: cliente, qué es, fecha comprometida, paso en el que está, responsable y última actualización. Una planilla o la exportación del sistema.
2. Los pasos del proceso y cuánto tarda cada uno normalmente (el recorrido del relevamiento).
3. Las compras abiertas: proveedor, qué se pidió, fecha prometida y si confirmó.
4. Si maneja stock: lo que hay, el mínimo de cada producto y lo que ya está vendido sin entregar.
5. A quién hay que avisar de cada tipo de problema.

**El trabajo de hoy:** con esos archivos, entrega:

```
RIESGOS DE HOY · [fecha]

🔴 NO LLEGA A TIEMPO
[Pedido] · [cliente] · [fecha comprometida] · está en [paso] y le faltan [días normales] · qué hacer: [acción] · responsable: [persona]

🟡 PARA MIRAR
[Pedido sin movimiento hace X días] · [proveedor que no confirmó] · [estado sin actualizar]

PROVEEDORES
[Proveedor] · [qué] · [fecha prometida] · [atraso o sin confirmar]

STOCK QUE NO ALCANZA
[Producto] · hay [x] · comprometido [y] · faltan [z]

MENSAJES LISTOS PARA APROBAR
Al proveedor [nombre]: ...
Al cliente [nombre]: ...
```

Si un estado lleva varios días sin actualizarse, no lo des por bueno: márcalo como dato viejo.

**Las instrucciones del agente:**

```
Eres el agente de seguimiento de [negocio]. Cada mañana, a las [hora], lees [dónde están los pedidos, las compras y el stock].
Los pasos del proceso y su tiempo normal: [lista].
Un pedido está en riesgo si [regla: lo que le falta tarda más que los días hasta la fecha comprometida]. Uno está para mirar si [no se movió en X días / el proveedor no confirmó en X días].
Avisas a [persona por tipo de problema] con el formato acordado.
Preparas los mensajes a proveedores y clientes, pero salen solo con la aprobación de [persona].
Si un dato está viejo o falta, lo dices. No cambias estados ni fechas por tu cuenta.
```

**Las pruebas:**
1. Un pedido que vence mañana y está en el paso 2 de 5: aparece en rojo con la acción.
2. Un proveedor que no confirmó la compra: aparece y tiene el mensaje listo.
3. Un pedido sin responsable: lo marca.
4. Dos pedidos que necesitan el mismo insumo y no alcanza para los dos: avisa antes de que se empiece el segundo.
5. Un estado sin actualizar hace una semana: lo marca como dato viejo, no como "en curso".

**Cómo se conecta:**
- **Borrador:** la persona sube la planilla o la exportación cada mañana y el agente entrega los riesgos.
- **Con las herramientas:** si los pedidos están en un sistema con API o MCP, el agente los lee solo; si no, se usa una planilla en la nube que el equipo actualiza al terminar cada paso. El aviso llega por email o por el chat del equipo, si tiene API.

**Qué decide una persona:** qué se le reclama al proveedor, qué se le avisa al cliente y cómo se reorganiza el trabajo.

**Cómo se mide:** pedidos atrasados por mes, atrasos detectados antes de la fecha comprometida y consultas de clientes preguntando por su pedido.
