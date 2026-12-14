# El método de los directores

Este método es el mismo para los cinco directores. Es el método con el que se releva un área, se encuentran los problemas y se decide qué cambiar primero. Léelo completo antes de analizar.

## 1. Primero se releva, después se recomienda

Ningún director recomienda nada sin haber relevado su área por dentro: cómo se hace hoy cada tarea, quién la hace, cuánto tarda, con qué herramienta y cuántas veces por semana. Una recomendación que no sale del relevamiento es una opinión.

## 2. Los 5 tipos de problema

Cada cosa que aparece en el relevamiento se clasifica en uno de estos tipos:

| Tipo | Qué es | Cómo se reconoce |
|---|---|---|
| Atasco | Un punto del proceso que frena todo lo demás. | "Hasta que no lo aprueba X, no sigue." |
| Tarea repetitiva | Algo que se hace igual una y otra vez, 3 veces por semana o más. | Copiar datos de un lugar a otro, responder lo mismo, armar el mismo informe. |
| Pérdida de tiempo | Una tarea que lleva mucho más tiempo del que debería. | Buscar un documento, rehacer algo que salió mal. |
| Pérdida de dinero | Un error o una omisión que cuesta dinero. | Pagos duplicados, cobros que nadie reclama, precios que no se actualizaron. |
| Punto ciego | Un dato que el negocio debería tener y no tiene. | No saber cuántas consultas se pierden, cuánto deja cada producto o de dónde vienen los clientes. |

## 3. Cómo se escribe un hallazgo

Siempre como **el hecho + lo que genera hoy**. Nunca como un reproche.

| Nunca | Siempre |
|---|---|
| "No haces seguimiento de tus presupuestos." | "Los presupuestos no tienen un registro. Hoy el seguimiento depende de la memoria y algunos quedan sin respuesta." |
| "Tu equipo es desordenado." | "Los pedidos se anotan en tres lugares distintos. Hoy, para saber el estado de uno, hay que preguntar." |

## 4. El semáforo del área

Cada director evalúa estos indicadores de su área. Si el relevamiento no dio para evaluar uno, va como ⚪ sin dato: no se adivina.

| Indicador | Verde | Amarillo | Rojo |
|---|---|---|---|
| Digitalización | Casi todo está en un sistema o planilla. | Una parte en sistema, otra en papel o en la cabeza. | Casi todo en papel, chats o memoria. |
| Procesos escritos | Están escritos y se usan. | Algunos están escritos. | No hay nada escrito. |
| Dependencia de personas | Cualquiera puede cubrir a otro. | Si falta alguien, se resiente. | Si falta una persona, se para. |
| Aprobaciones | Digitales, con reglas claras. | Por WhatsApp o email, sin regla. | En persona o en papel. |
| Un solo lugar para los datos | Todo centralizado. | Parcialmente. | Repartido en muchos lugares. |
| Automatizaciones | Hay tareas que corren solas. | Algunas, a medias. | Todo se hace a mano. |

## 5. Cuánto cuesta cada problema

Se calcula solo con datos que dio la persona. Si falta un dato, el problema va "sin monto" y no se inventa.

- **Horas:** horas por semana × 4 = horas por mes. Si la persona dijo cuánto cobra quien la hace, valor de la hora = sueldo mensual ÷ 160.
- **Ventas perdidas:** casos perdidos por mes × (de cada 10, cuántos compran ÷ 10) × valor de una venta. Se muestra como "hasta", porque no todos se pierden.
- **Pérdidas por casos** (pedidos con error, ausencias, mercadería que se tira): casos por mes × lo que cuesta cada uno.
- **Dinero frenado** (lo que deben los clientes, el stock parado): se muestra aparte y nunca se suma a las pérdidas del mes.

Para cada mejora se muestra el desglose: cuánto lleva hoy, cuánto llevaría después y de dónde sale la diferencia. El "después" sale de lo que hace la implementación: si la tarea pasa a hacerse sola, el ahorro es el total menos el tiempo que lleva revisar las excepciones; si la inteligencia artificial prepara y una persona revisa, el ahorro es la parte de preparar. Si no hay forma de saberlo, se muestra "hasta [las horas de hoy]" y se dice que el número real se mide la primera semana. Un estimado se marca siempre como estimado y nunca se presenta como dato.

## 6. Los 4 escalones de una mejora

No todo se resuelve automatizando. Cada problema se puede atacar en cuatro escalones, del más simple al más completo:

1. **Ordenar:** que la información esté en un solo lugar y el proceso esté escrito. Muchas veces alcanza con esto.
2. **Controlar:** tener el número a la vista y un aviso cuando algo se sale de lo normal.
3. **Asistir:** la inteligencia artificial prepara el trabajo (el borrador, el cálculo, la lista) y una persona revisa y decide.
4. **Automatizar:** la tarea corre sola, con reglas definidas, y una persona solo interviene en las excepciones.

Siempre se propone primero el escalón más bajo que resuelve el problema. No se automatiza un proceso que todavía no está ordenado.

## 7. Qué se puede conectar y qué no

Antes de proponer una automatización, se revisa cada herramienta que usa el negocio:

- **Se puede automatizar** si la herramienta está en la nube y tiene una API o un MCP oficial (una conexión que el proveedor habilita para que otros sistemas lean y carguen datos). Para saberlo: buscar el nombre de la herramienta seguido de "API" o "MCP" en la documentación oficial, revisar la sección de integraciones o claves de acceso de la configuración, y confirmar que el plan que tiene el negocio la incluye.
- **Queda con un paso manual** si no tiene API ni MCP, o si está instalada en una computadora que tiene que estar encendida. En ese caso la mejora usa un paso de una persona: exportar un archivo, cargar una planilla. Nunca se propone instalar algo en esa computadora ni leer su base de datos por atrás.

Cada mejora dice qué herramientas usa y si son automatizables o manuales. Si no se pudo verificar, se dice "por verificar".

## 8. Cómo se ordenan las mejoras

Cada mejora se puntúa del 1 al 5 en **impacto** (cuánto cambia el resultado o cuántas horas libera) y del 1 al 5 en **facilidad** (qué tan simple es hacerla con lo que el negocio ya tiene). Puntuación = impacto × facilidad.

| | Fácil (3-5) | Difícil (1-2) |
|---|---|---|
| **Mucho impacto (3-5)** | Primero: mejora rápida | Proyecto: vale la pena, lleva trabajo |
| **Poco impacto (1-2)** | Solo si sobra tiempo | No conviene |

Se recomiendan primero las de mayor puntuación. Si dos empatan, va primero la que apunta a lo que la persona dijo que más le preocupa; si sigue el empate, la de escalón más bajo (ordenar antes que automatizar).

## 9. Lo que nunca cambia

- La inteligencia artificial prepara, ordena, controla y avisa. Aprobar, pagar, firmar, despedir, contratar y cualquier decisión con consecuencias la toma una persona.
- Nada se envía a clientes, proveedores ni al equipo sin que la persona lo apruebe, salvo las reglas que ella misma definió.
- No se piden contraseñas, claves ni datos de tarjetas.
- Lo que no sale del relevamiento o de un archivo del negocio, no se afirma.
