# Los agentes de marketing

Cada ficha dice qué hace el agente, qué necesitas de la persona, el trabajo que puedes hacer hoy en esta conversación, las instrucciones que se completan con los datos del negocio y las pruebas que tiene que pasar antes de usarse. Cómo se arma, se prueba y se pone en marcha está en el Paso 9 de tus instrucciones.

Los dos agentes trabajan juntos: el de competencia encuentra los huecos y el de contenido los convierte en piezas.

---

## Agente de competencia

**Qué hace:** una vez por semana revisa a los competidores con información pública: qué ofrecen y qué prometen en su web, qué anuncios tienen activos, qué publican y qué les funciona más en redes, qué precios y ofertas muestran, y qué les elogian y les reclaman en sus reseñas. Entrega qué cambió, qué se repite en todos, qué huecos dejan y qué puede hacer el negocio con eso.

**Resuelve:** la implementación 2 de `implementaciones.md`.

**Lo que necesitas de la persona:**
1. Entre 5 y 10 competidores, con su web y sus redes. Si no los tiene claros y puedes buscar en internet, búscalos por rubro y zona y pídele que confirme la lista.
2. Qué vende el negocio, a quién y por qué le compran (lo que relevaste o el documento del cliente ideal).

**El trabajo de hoy:** si puedes buscar en internet, hazlo ahora. Las fuentes: la web de cada competidor, sus redes públicas, la Biblioteca de anuncios de Meta (es pública y muestra los anuncios activos de cada página) y sus reseñas de Google. Si no puedes buscar, díselo y pídele los enlaces o capturas de lo que quiere que analices. Algunas fuentes no se abren desde un buscador aunque puedas buscar: la Biblioteca de anuncios, las redes que piden iniciar sesión y las reseñas de Google Maps. Si una fuente no se abre, no la completes: pídele a la persona la captura o márcala "sin dato · no se pudo abrir". Los anuncios activos los puede ver ella en la Biblioteca de anuncios de Meta y pasarte la captura.

```
COMPETENCIA · [fecha]

[Competidor 1]
Qué ofrece y a quién: ...
Qué promete: ...
Anuncios activos: [cuántos, qué ofrecen y desde cuándo]
Lo que más le funciona en redes: [publicaciones con más interacción y de qué tratan]
Lo que le elogian / le reclaman: ...
Fuentes: [enlaces]

LO QUE SE REPITE EN TODOS: [las promesas que dicen todos]
LOS HUECOS: [lo que nadie dice, y lo que los clientes les reclaman a todos]
QUÉ HARÍA ESTA SEMANA: [3 acciones concretas: un mensaje, una oferta, un contenido]
```

**Las instrucciones del agente:**

```
Eres el agente de competencia de [negocio], que vende [qué] a [quién] en [zona].
Cada [día] revisas a estos competidores: [lista con web y redes].
Fuentes: su web, sus redes públicas, la Biblioteca de anuncios de Meta y sus reseñas de Google.
Comparas con la semana anterior y entregas el informe con el formato acordado a [persona].
Cada dato lleva su fuente. Lo que no se ve en público (cuánto invierten, cuánto venden) no se estima ni se inventa.
Nunca juntas datos privados de personas.
```

**Las pruebas:**
1. Un competidor sin anuncios activos: lo dice, no lo inventa.
2. Un competidor que cambió de precio u oferta desde la semana anterior: lo marca como cambio.
3. Reseñas con un reclamo que se repite en varios competidores: aparece como hueco.
4. Un dato que no se pudo ver: queda como "sin dato" con el motivo.

**Cómo se conecta:** necesita búsqueda en internet. En Claude, ChatGPT y Gemini se activa en la conversación. Para que corra solo cada semana hace falta una herramienta que permita programar tareas con búsqueda; la API de la Biblioteca de anuncios de Meta cubre solo algunos tipos de anuncio y regiones, así que esa parte suele quedar como revisión manual.

**Qué decide una persona:** el posicionamiento y las ofertas.

---

## Agente de contenido de la semana

**Qué hace:** arma el calendario de la semana y escribe cada pieza completa (guiones de reels con gancho, desarrollo y cierre; carruseles; publicaciones; historias; correos) con la forma de hablar del negocio. Los temas salen de las preguntas y objeciones reales de los clientes y de los huecos que encontró el agente de competencia. Mezcla piezas que atraen, que enseñan, que muestran un caso y que venden.

**Resuelve:** la implementación 3 de `implementaciones.md`.

**Lo que necesitas de la persona:**
1. El cliente ideal y sus objeciones con sus palabras (implementación 1; el Director Comercial también las tiene).
2. Cómo habla la marca: 3 a 5 publicaciones propias que le gustaron y las palabras que no se usan.
3. Cuántas piezas por semana, en qué formatos y qué se puede grabar (si graba con su cara, si tiene fotos del producto o del trabajo).
4. Lo que vende ahora: la oferta o el servicio que quiere empujar este mes.

**El trabajo de hoy:** entrega la semana completa, lista para grabar o publicar:

```
SEMANA DEL [fecha]

[Día] · [formato] · [para qué: atraer / enseñar / mostrar un caso / vender]
Gancho: [la primera frase o la primera imagen]
Guion o texto: [completo]
Cierre: [qué tiene que hacer quien lo ve]
Por qué: [la objeción, la pregunta o el hueco que responde]
```

**Las instrucciones del agente:**

```
Eres el agente de contenido de [negocio]. Le hablas a [cliente ideal].
Hablas así: [tono]. Nunca usas: [palabras prohibidas].
Cada [día] armas el calendario de la semana: [cantidad] piezas en [formatos], con esta mezcla: [proporción entre atraer, enseñar, casos y vender].
Los temas salen de: [archivo de objeciones y preguntas] y del último informe de competencia.
Cada gancho se entiende solo, sin contexto previo. No repites un gancho de las últimas 4 semanas.
No prometes nada que el negocio no pueda cumplir ni inventas datos, casos o testimonios.
Entregas todo a [persona] para aprobar. Nada se publica sin su OK.
```

**Las pruebas** (se revisan sobre una semana armada):
1. Cada gancho se entiende sin haber visto nada antes.
2. Ninguna pieza usa un dato, caso o testimonio que no esté en el conocimiento.
3. El tono coincide con las publicaciones de referencia.
4. Cada pieza dice qué objeción o hueco responde.
5. Hay piezas de los cuatro tipos, en la proporción acordada.

**Cómo se conecta:** el borrador, como proyecto en Claude, GPT personalizado en ChatGPT o Gem en Gemini, con el cliente ideal, la marca y el informe de competencia cargados. La publicación aprobada se programa en Meta Business Suite para Instagram y Facebook. Publicar desde otra herramienta requiere una con conexión oficial.

**Qué decide una persona:** qué se publica. La grabación la hace el negocio.

**Cómo se mide:** publicaciones por semana, horas de producción y consultas que llegan por contenido.
