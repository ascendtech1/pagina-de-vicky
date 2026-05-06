Quiero crear una landing page / web interactiva profesional para una marca gastronómica llamada TEQUE HOUSE.

CONTEXTO DE MARCA:
Teque House vende comida venezolana y argentina en Buenos Aires. El producto principal son tequeños artesanales, pero también vende pizzas, promociones y postres. La web debe permitir que el usuario vea la carta, agregue productos al pedido y envíe el pedido armado directamente por WhatsApp.

La marca tiene una identidad alegre venezolana-argentina, pero la web NO debe parecer un flyer barato ni una app de delivery tipo Rappi. Debe sentirse premium, artesanal, moderna, cálida, cinematográfica y muy apetecible.

OBJETIVO DE LA WEB:
1. Posicionar Teque House como una marca artesanal de comida venezolana en Buenos Aires.
2. Mostrar el proceso y el deseo del tequeño con un scroll cinematográfico tipo Apple.
3. Mostrar de forma clara todos los productos: tequeños, pizzas, promos y postres.
4. Permitir agregar productos al pedido.
5. Armar automáticamente un mensaje de WhatsApp con el pedido.
6. Incluir encargos para eventos como sección secundaria, no como foco principal.

IMPORTANTE:
La web debe ser mobile-first. La mayoría de usuarios entrarán desde celular. En desktop debe verse premium también.

ASSETS DISPONIBLES:
- Logo Teque House.
- Flyer/menú de referencia visual.
- Carpeta frames_scroll/ con frames JPG del video principal:
  TOTAL_FRAMES = 463
  NATIVE_W = 720
  NATIVE_H = 1296
  FPS = 24
  Formato = 9:16 vertical
- Carpeta frames_final_products/ con frames JPG del cierre de productos:
  TOTAL_FRAMES = 121
  NATIVE_W = 960
  NATIVE_H = 960
  FPS = 24
  Formato = 1:1 square
- Imágenes:
  pizza_muzza.png
  pizza_fugazzeta.png
  pizza_napolitana.png
  postre_tres_leches.png
  postre_chocotorta.png
  teque_house_all_products_final.png

DIRECCIÓN VISUAL:
Crear una web premium, cálida y artesanal.
Usar fondos crema cálidos y fondos oscuros gourmet.
Los colores patrios de Venezuela/Argentina pueden aparecer como acentos, líneas, sellos o detalles, pero NO saturar toda la web con rojo/azul/amarillo.
La comida debe ser protagonista.
No usar estética cartoon como estilo principal.
No hacer que la web parezca un flyer.
No hacer que parezca una plantilla genérica de restaurante.

TIPOGRAFÍAS:
- Títulos grandes: Fraunces.
- Texto, menú, precios, botones: Inter.
- Acentos pequeños opcionales: Baloo 2, solo para detalles alegres o etiquetas, no para párrafos.

PALETA:
- Fondo crema: #FFF4DE
- Fondo oscuro gourmet: #160D08
- Marrón madera: #2A160D
- Dorado tequeño: #F5B13D
- Queso cálido: #FFE3A3
- Rojo acento: #C62828
- Azul acento: #123C7C
- Verde guasacaca: #3E8F4F
- Blanco cálido: #FFFDF7
- Texto oscuro: #1B120C

ESTILO DE COMPONENTES:
- Bordes redondeados grandes: 20px a 28px.
- Cards premium con sombras suaves.
- Navbar sticky con glassmorphism cálido.
- Botones grandes, táctiles y modernos.
- Carrito flotante visible, pero elegante.
- Microinteracciones en hover/tap.
- Motion graphics suaves y modernos.
- Animaciones con entrada stagger, parallax leve, brillos cálidos, vapor sutil, partículas de harina y líneas orgánicas.

ESTRUCTURA DE LA PÁGINA:

1. NAVBAR
Contenido:
- Logo Teque House.
- Links: Inicio, Tequeños, Carta, Postres, Eventos, Pedir.
- Botón principal: “Pedir por WhatsApp”.
Estilo:
- Sticky.
- Fondo translúcido tipo glass.
- En mobile, menú compacto.

2. HERO
Crear una primera sección impactante.
Título:
“El sabor de Venezuela, hecho a mano en Buenos Aires.”

Subtítulo:
“Tequeños artesanales, pizzas, postres y promos para disfrutar en casa, compartir o encargar para una juntada.”

Botones:
- “Ver carta”
- “Armar pedido”

Visual:
Usar logo y una imagen/vista premium de producto.
Agregar detalles sutiles: vapor, líneas curvas, acentos rojo/azul/amarillo muy controlados.
No saturar.

3. KICKER ANTES DEL SCROLL
Texto corto:
“Primero se antoja. Después se comparte.”

Subtexto:
“Deslizá y descubrí el viaje del tequeño: masa, fuego, queso y ese primer mordisco.”

4. SCROLL CINEMATOGRÁFICO PRINCIPAL
Implementar una sección tipo Apple con canvas sticky, usando los frames de frames_scroll/.

Requisitos técnicos:
- NO usar <video>.
- Usar <canvas>.
- Preload de frames antes de reproducir.
- Mostrar loader con porcentaje mientras cargan los frames.
- Sección de aproximadamente 600vh.
- Canvas sticky: top 0, width 100vw, height 100vh.
- Renderizar en modo cover, sin barras negras, sin deformar.
- Sincronizar frame con progreso del scroll.
- Usar requestAnimationFrame.
- No repintar si el frame no cambió.
- Usar devicePixelRatio para nitidez retina.
- TOTAL_FRAMES = 463
- NATIVE_W = 720
- NATIVE_H = 1296
- FRAMES_DIR = "./frames_scroll/"

Overlay de textos por capítulos encima del scroll:
0%–20%:
“Artesanal desde el primer gesto.”
Subtexto: “Masa suave, queso abundante y preparación hecha a mano.”

20%–45%:
“El fuego hace lo suyo.”
Subtexto: “Dorado claro, crujiente por fuera, cremoso por dentro.”

45%–70%:
“El momento que todos esperan.”
Subtexto: “Queso caliente, salsa verde y textura irresistible.”

70%–100%:
“Un mordisco y ya entendés.”
Subtexto: “Teque House no se explica. Se prueba.”

Los overlays deben aparecer con fade, blur suave, desplazamiento vertical y sensación premium.

5. SECCIÓN TEQUEÑOS
Título:
“Los tequeños que empezaron todo.”

Texto:
“Crujientes por fuera, suaves por dentro y con queso derretido en cada mordisco.”

Productos:
- Media docena — 6 tequeños — $4.500
- Docena completa — 12 tequeños — $8.500

Cada producto debe tener:
- Card premium.
- Botón “Agregar”.
- Selector de cantidad.
- Badge “Más pedido” para la docena.

6. SECCIÓN PIZZAS
Título:
“También hay pizza para compartir.”

Subtexto:
“Clásicas argentinas con el mismo espíritu casero: simples, abundantes y listas para sumar a tu pedido.”

Mostrar 3 cards con imágenes:
- Muzza — $9.000 — imagen pizza_muzza.png
- Fugazzeta — $9.500 — imagen pizza_fugazzeta.png
- Napolitana — $10.000 — imagen pizza_napolitana.png

Motion graphics:
- Las cards deben entrar con stagger al hacer scroll.
- Imagen con zoom suave.
- Etiquetas de precio flotantes.
- Pequeño vapor sutil.
- Hover/tap con elevación y brillo cálido.

7. SECCIÓN PROMOS
Título:
“Promos para resolver la juntada.”

Productos:
- 3 muzza — $25.000
- 1 muzza + 1 napolitana — $18.000
- 1 muzza + 6 tequeños — $13.000

Estilo:
- Cards horizontales o grid.
- Resaltar la promo “1 muzza + 6 tequeños” como combinación estrella.
- Botón “Agregar promo”.

8. SECCIÓN POSTRES
Título principal:
“¿Se te antojó algo dulce?”

Subtexto:
“Cerrá el pedido con un clásico venezolano o argentino.”

Cards:
- Tres leches — $4.500 — imagen postre_tres_leches.png
- Chocotorta — $4.500 — imagen postre_chocotorta.png

Motion graphics:
- El título aparece con signo de pregunta animado.
- Las dos cards aparecen con efecto suave.
- Pequeños brillos cálidos.
- No hacerlo infantil, mantenerlo premium.

9. SECCIÓN EVENTOS / ENCARGOS GRANDES
Importante: esta sección es secundaria. No debe robarle foco a la venta normal.

Título:
“¿Querés pedir para una juntada o evento?”

Texto:
“Cumpleaños, reuniones, fiestas familiares o pedidos grandes. Contanos fecha, cantidad de personas y qué te gustaría pedir.”

Crear mini formulario:
- Tipo de evento
- Fecha
- Cantidad de personas
- Productos de interés
- Comentario extra

Botón:
“Consultar por WhatsApp”

Este formulario debe generar un mensaje de WhatsApp diferente al carrito normal.

10. CIERRE FINAL / TODOS LOS PRODUCTOS
Usar frames_final_products/ para un cierre animado sutil.

Requisitos:
- Puede ser una sección más corta, 220vh–300vh.
- Usar canvas o secuencia animada con frames.
- TOTAL_FRAMES = 121
- NATIVE_W = 960
- NATIVE_H = 960
- FRAMES_DIR = "./frames_final_products/"
- Mantener composición centrada.
- Mostrar mesa final con tequeños, pizzas y postres.
- Overlay:
  “Todo listo para compartir.”
  “Elegí, armá tu pedido y mandalo directo por WhatsApp.”

Botón final:
“Armar mi pedido”

11. FOOTER
Contenido:
- Logo Teque House.
- WhatsApp.
- Instagram @TequeHouse.
- Buenos Aires.
- Texto pequeño:
“Comida venezolana y argentina por pedido. Hecho con cariño, queso y mucho sabor.”

FUNCIONALIDAD DE CARRITO:
Crear un carrito flotante que:
- Permita agregar productos.
- Permita aumentar/disminuir cantidad.
- Muestre total estimado.
- Permita borrar productos.
- Tenga botón “Enviar por WhatsApp”.

Número de WhatsApp:
Usar variable WHATSAPP_NUMBER = "5491125266315" y dejar fácil de editar.

Mensaje de WhatsApp:
Debe armarse automáticamente así:

Hola Teque House! Quiero hacer este pedido:

- [cantidad] x [producto] — $[precio]
- [cantidad] x [producto] — $[precio]

Total estimado: $[total]

Nombre:
Dirección o zona:
Horario deseado:
Comentarios:

Gracias!

Si no hay productos en el carrito, el botón debe decir “Agregá productos para pedir”.

FUNCIONALIDAD EVENTOS:
El formulario de eventos debe armar este mensaje:

Hola Teque House! Quiero consultar por un pedido para evento:

Tipo de evento:
Fecha:
Cantidad de personas:
Productos de interés:
Comentario:

Gracias!

MOTION GRAPHICS:
Usar Anime.js si está disponible. Si no, usar CSS/JS moderno equivalente.

Aplicar:
- Stagger en cards de pizzas, promos y postres.
- Parallax leve en imágenes.
- Mouse/touch hover con profundidad.
- Botones con microinteracción.
- Pequeñas partículas de harina en la zona artesanal.
- Vapor sutil como overlay visual.
- Líneas curvas o strokes animados inspirados en queso/humo.
- Badges flotantes: “Artesanal”, “Queso derretido”, “Hecho en Buenos Aires”, “Pedido por WhatsApp”.
- Cursor/hover moderno en desktop.
- En mobile, microinteracciones táctiles sin saturar.

REGLAS DE CALIDAD:
- Mobile-first real.
- Nada de texto amontonado.
- Mucho aire visual.
- No saturar con colores patrios.
- No usar imágenes pequeñas si pueden verse grandes.
- No romper la estética premium.
- No meter delivery al inicio.
- No abrir con moto.
- No parecer Rappi.
- Eventos va después de carta/postres.
- La carta debe ser clara y fácil de comprar.
- El scroll cinematográfico debe sentirse como el corazón de la web.

ENTREGABLE:
Crear una landing/prototipo web completo, visualmente premium y funcional, con estructura HTML/CSS/JS exportable si es posible.

Quiero que primero construyas la versión completa de la página y luego podamos iterar sección por sección.