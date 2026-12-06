GOAL:    la madre/padre que desliza se reconoce en la rutina del bebé y se queda con el nombre de la tienda.
OUTPUT:  HyperFrames, 1080 x 1920 (Reel 9:16), 30 fps
TIME:    16 s x 30 = 480 frames. Sin música por ahora (no hay sesión de HeyGen): se entrega muda.
LOOK:    un fondo pastel liso por momento del día, sin degradados ni grano:
           mañana #CFE7F5 · paseo #CDEFD9 · juego #FFE7A3 · noche #C3B0E6 · final #FF8F7E
         tinta única #2B3350 en todas las escenas (blanco solo en la tarjeta final);
         acento coral #FF8F7E solo en la tarjeta final.
         Display: Nunito 900, hora 150 px, tracking -2%; línea: Nunito 800, 56 px, interlineado 1.08.
         Medio: ilustración plana de tela — rellenos lisos, borde 10 px más oscuro, costura punteada.
         Sombra de las prendas: 0 18px 0 rgba(43,51,80,0.12) (sombra dura, sin desenfoque).
OBJECTS: body con cuello y mangas cortas; gorro de punto con pompón; overol de jean con tirantes y botones;
         pijama enterizo con pies y cierre. Son marcadores: se reemplazan por fotos reales (variable `foto`).
MOTION:  entrada de prenda back.out(1.6) 18 f; texto power4.out 10 f; barrido power2.in 14 f;
         cámara sine.inOut durante toda la escena, escala 1 → 1.05.
SHOTS:   f0–90     mañana: todo ya en pantalla (miniatura). La prenda "se esponja" (f5–25), la cámara se acerca.
                    Lee "7:00 / Primer cambio del día". Sale: círculo menta crece desde la prenda (f82–90).
         f90–186   paseo: el gorro gira y aparece; el sol sube (secundario). "10:30 / Paseo al parque". Sale: círculo amarillo.
         f186–282  juego: el overol cae y rebota (squash); bloques aparecen. "15:00 / Hora de jugar". Sale: círculo lila.
         f282–378  noche: el pijama entra deslizándose desde la derecha; luna y estrellas. "20:00 / Dulces sueños". Sale: círculo coral.
         f378–480  final: la marca cae, el nombre se revela línea a línea, "Pide el tuyo" + subrayado que se dibuja, usuario. Se mantiene ≥2 s.
BANNED:  fondo oscuro con cosas flotando; brillos, partículas; degradados violeta/azul; papel crema + serif;
         todo apareciendo con fade + subida; logo en una esquina; tres tarjetas en fila; texto moviéndose mientras se lee.
QA:      f0 (miniatura: prenda + hora + línea), f45, f88 (barrido), f130, f230, f330, f420, f470 (tarjeta final completa).
         Todo texto y prenda dentro de la zona segura de Reels (y 288–1248, x 120–888 / 780 bajo y 840).
