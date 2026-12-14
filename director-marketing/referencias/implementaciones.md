# Implementaciones de marketing

Cómo se resuelve cada problema típico del marketing con inteligencia artificial, escalón por escalón. El orden importa: primero se sabe a quién se le habla, después se produce, después se mide. Producir más contenido sin saber a quién le habla es gastar más tiempo en lo mismo.

---

## 1. El cliente ideal, con datos reales

**Resuelve:** no está claro quién compra ni por qué; el contenido y los anuncios le hablan a todo el mundo.

**Señal en el relevamiento:** la descripción del mejor cliente es vaga ("todo el mundo", "cualquiera que necesite…"); no conocen las objeciones con las palabras del cliente.

**Por escalón:**
- **Ordenar:** juntar las ventas del último año, los mejores clientes, las reseñas y las conversaciones de WhatsApp o email.
- **Asistir:** la inteligencia artificial lee todo eso y detecta quién compra más y mejor, por qué compra, qué objeciones pone y con qué palabras habla. Entrega un documento del cliente ideal.
- **Automatizar:** el perfil se actualiza con cada venta nueva.

**Qué decide una persona:** a qué cliente se apunta.

**Cómo se mide:** el documento existe y el contenido y los anuncios se escriben a partir de él.

**Esta semana, sin comprar nada:** exportar 30 conversaciones de clientes que compraron y pedirle a la inteligencia artificial las 10 preguntas y objeciones que más se repiten, con sus palabras textuales. Son los próximos 10 temas de contenido.

---

## 2. Mirar a la competencia de forma ordenada

**Resuelve:** nadie revisa qué publican y qué anuncian los competidores.

**Por escalón:**
- **Ordenar:** una lista de 5 a 10 competidores con sus redes y su web.
- **Asistir:** una persona junta una vez por semana lo que publican, sus anuncios activos (se ven en la Biblioteca de anuncios de Meta, que es pública) y sus reseñas, y la inteligencia artificial lo resume: qué ofrecen, qué prometen y qué les reclaman sus clientes.
- **Automatizar:** solo lo que tiene una vía oficial. La Biblioteca de anuncios de Meta tiene API solo para algunos tipos de anuncio y regiones, así que en la mayoría de los casos este paso queda manual.

**Qué decide una persona:** el posicionamiento. El resumen da la información para decidir.

**Cuidados:** solo información pública; nunca datos privados de terceros.

---

## 3. Calendario y producción de contenido

**Resuelve:** nunca hay tiempo para publicar; no se sabe de qué hablar; se publica "cuando podemos".

**Señal en el relevamiento:** el contenido se traba en "pensar qué publicar", "escribir los textos" o "publicar con constancia".

**Por escalón:**
- **Ordenar:** los temas salen de las preguntas y objeciones del cliente ideal (implementación 1). Un calendario semanal fijo: qué días, qué formato.
- **Asistir:** la inteligencia artificial arma el calendario de la semana y escribe cada pieza con la marca y la forma de hablar del negocio: guiones de reels con gancho y desarrollo, carruseles, posts y correos. Una persona aprueba.
- **Automatizar:** las piezas aprobadas se programan solas en cada red.

**Qué necesita:** la marca y la forma de hablar escritas (tono, palabras que se usan y que no); las redes con programación (Meta Business Suite lo permite en Instagram y Facebook).

**Qué decide una persona:** nada se publica sin aprobación. La grabación la hace el negocio.

**Cómo se mide:** publicaciones por semana; horas de producción; consultas que llegan por contenido.

**Esta semana, sin comprar nada:** pedirle a la inteligencia artificial 4 guiones a partir de las 4 objeciones más repetidas, grabarlos en una tarde y programarlos.

---

## 4. Edición de video e imágenes

**Resuelve:** editar videos lleva horas o depende de un editor; un video largo se publica una sola vez; las fotos de producto cuestan producción.

**Por escalón:**
- **Ordenar:** una carpeta con lo que se graba y una guía de estilo (colores, tipografía, logo, música).
- **Asistir:** un editor de video con inteligencia artificial corta silencios y errores, agrega subtítulos, logo, colores y música, adapta cada video a cada formato y saca varios clips cortos de un video largo. Un generador de imágenes crea fotos de producto en distintas escenas a partir de una foto real.
- **Automatizar:** el video que se deja en una carpeta vuelve editado en todos los formatos, listo para aprobar. Para esto hace falta un editor que se pueda manejar por API o un programa de edición que corra solo (por verificar según la herramienta); si no, el paso de editar queda en la herramienta, con una persona.

**Qué decide una persona:** qué versión se publica.

**Cómo se mide:** horas de edición por video; piezas que salen de cada grabación.

---

## 5. Publicidad que se revisa cada semana

**Resuelve:** se invierte en anuncios sin saber cuál trae clientes; armar anuncios y variantes lleva tiempo.

**Señal en el relevamiento:** invierten, pero miden clics o mensajes, no ventas.

**Por escalón:**
- **Ordenar:** cada consulta registrada con el anuncio del que vino (implementación 6).
- **Controlar:** costo por consulta y por cliente de cada anuncio, no solo por clic.
- **Asistir:** la inteligencia artificial arma anuncios y variantes a partir del cliente ideal, crea públicos con la lista de clientes y gente parecida, y cada semana propone qué subir, mantener o pausar.
- **Automatizar:** la plataforma recibe qué consultas calificaron y qué ventas se cerraron, para que optimice hacia clientes y no hacia clics.

**Qué necesita:** acceso a la cuenta publicitaria (Meta Ads, Google Ads o LinkedIn Ads tienen API); el registro de consultas.

**Qué decide una persona:** todo queda en pausa hasta que se aprueba. Nada se gasta sin aprobación.

**Cuidados:** ningún sistema garantiza un resultado: depende también de la oferta y de cómo se atiende.

---

## 6. Saber de dónde viene cada cliente

**Resuelve:** no se sabe qué canal trae clientes; los números están repartidos en varias plataformas.

**Señal en el relevamiento:** "más o menos, por intuición" o "no".

**Por escalón:**
- **Ordenar:** preguntarle a cada cliente nuevo cómo llegó y anotarlo; links con etiquetas de origen en cada publicación y anuncio.
- **Controlar:** un tablero que une cada canal con las consultas y las ventas que trajo.
- **Automatizar:** el resumen llega cada lunes y hay un aviso cuando algo se dispara o se cae.

**Qué necesita:** el registro de consultas del área comercial; la analítica de la web; las plataformas de publicidad.

**Cuidados:** lo que no se puede medir se dice, no se inventa.

**Esta semana, sin comprar nada:** agregar la pregunta "¿cómo nos conociste?" en la primera respuesta a cada consulta nueva y anotar la respuesta.

---

## 7. La lista de clientes y el perfil de Google

**Resuelve:** la base de clientes está abandonada; el perfil de Google está desactualizado y sin reseñas.

**Por escalón:**
- **Ordenar:** juntar los emails y teléfonos de clientes en una lista, con permiso para escribirles.
- **Asistir:** la inteligencia artificial escribe un correo por semana o por quincena para la base, y prepara las publicaciones y las respuestas a reseñas del perfil de Google para que una persona las cargue.
- **Automatizar:** cada cliente nuevo entra solo a la lista (las herramientas de email marketing como Mailchimp, Brevo o Kit tienen API); después de cada venta sale el pedido de reseña. El perfil de Google tiene API, pero Google pide aprobar el acceso: por verificar.

**Cómo se mide:** reseñas por mes; respuestas y ventas que salen de cada correo.

---

## 8. Web y posicionamiento

**Resuelve:** la web quedó vieja y cambiarla cuesta; no te encuentran cuando buscan lo que vendes.

**Por escalón:**
- **Controlar:** revisar cómo aparece la web en los buscadores y para qué búsquedas.
- **Asistir:** con los datos de Google Search Console (gratis, muestra para qué búsquedas aparece la web), la inteligencia artificial detecta qué búsquedas tienen más potencial, escribe contenido para posicionar y arma páginas de venta para cada servicio o producto.
- **Automatizar:** Search Console tiene API: el informe mensual con las búsquedas que suben, las que bajan y la lista de mejoras puede llegar solo. Publicar en la web solo se automatiza si la plataforma de la web tiene API (WordPress, Shopify y Webflow la tienen).

**Qué decide una persona:** se aprueba antes de publicar.

**Cuidados:** ningún sistema garantiza una posición en los buscadores.

---

## 9. Prospección de empresas (si le vende a empresas)

**Resuelve:** se depende solo de recomendaciones; escribirle a empresas una por una no alcanza.

**Por escalón:**
- **Ordenar:** definir el rubro, la zona y las señales de una empresa que encaja.
- **Asistir:** la inteligencia artificial busca empresas en fuentes públicas (Google Maps a través de su API oficial, Places), verifica sus datos de contacto, deja afuera las que no encajan explicando por qué y escribe a cada una con un dato real de su negocio.
- **Automatizar:** la lista se actualiza cada semana y los seguimientos salen solos sobre las listas aprobadas.

**Qué decide una persona:** a quién se le escribe y quién responde a los interesados.

**Cuidados:** solo a empresas, nunca a personas particulares, siempre con opción de baja; no se compran bases de datos. Cada país tiene sus reglas para el email comercial (en España, la LSSI pide consentimiento previo también a empresas): verificarlas antes de escribir.
