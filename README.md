# 🎼 Sonificador de Imágenes

Convierte cualquier imagen en música. La app recorre la imagen con uno o varios barridos
simultáneos, lee los píxeles y los traduce a notas de una escala musical: **el color define la
nota, el brillo define el volumen y los píxeles oscuros quedan en silencio**, que es de donde
sale el ritmo.

Todo vive en un solo archivo `index.html`, sin build, sin servidor y sin dependencias:
lo abres en el navegador y funciona.

![Estado](https://img.shields.io/badge/estado-funcional-1a7a2e)
![Sin dependencias](https://img.shields.io/badge/dependencias-ninguna-1b1a13)
![Licencia](https://img.shields.io/badge/licencia-MIT-1b1a13)

---

## Uso

1. Abre `index.html` en el navegador (doble clic basta).
2. Arrastra una imagen al plano oscuro, o haz clic para elegir un archivo.
3. Ajusta la escala, las voces y el umbral a gusto.
4. **Reproducir**. Para guardar el resultado, **Exportar MP3**.

Con la reproducción detenida, pasa el cursor sobre la imagen: el inspector muestra
píxel por píxel qué está leyendo la pista seleccionada, con su color, su RGB y la nota
que produciría. Es la forma más rápida de entender qué hace cada parámetro.

---

## Cómo suena una imagen

| Elemento de la imagen | Se convierte en |
|---|---|
| Posición a lo largo del barrido | Tiempo |
| Posición a lo ancho del barrido | Voces simultáneas (acorde) |
| Color del píxel | Altura de la nota, cuantizada a la escala |
| Brillo del píxel | Volumen de esa nota |
| Píxel bajo el umbral | Silencio → ritmo |

El parámetro que define la nota es configurable: luminancia, matiz (hue) o cualquiera de
los canales R, G o B. Con **matiz** una foto colorida se vuelve melódica; con **luminancia**
manda la forma y el contraste.

---

## Pistas

Una pista es un barrido independiente. Puedes agregar hasta 6 y todas suenan a la vez,
cada una con:

- **Dirección** — horizontal `→`, horizontal reversa `←`, vertical `↓` o vertical reversa `↑`.
- **Bandas** — parten la imagen en franjas que se leen una tras otra. Con 2 bandas y
  dirección horizontal se recorre primero la mitad de arriba y después la de abajo.
- **Instrumento** — desde osciladores crudos hasta timbres sintetizados. Es lo que separa
  tímbricamente las pistas que suenan juntas.

Cada pista muestrea la imagen en su propia rejilla según hacia dónde barre, y **da la vuelta
en su propio ciclo**: una pista de 2 bandas contra una de 3 produce polirritmia en vez de
quedar cuadrada. El ciclo que se muestra y se exporta es el de la pista más larga.

En el plano, cada pista dibuja su barrido en su color y marca los límites de la banda que
está sonando.

---

## Instrumentos

No hay samples ni librerías: cada instrumento es una receta para un pequeño sintetizador
que se arma nota por nota con nodos de Web Audio. Al elegir uno suena una audición corta
para que lo escuches sin tener que reproducir toda la imagen.

| Familia | Instrumento | Cómo está hecho |
|---|---|---|
| Básicos | Senoidal, Triangular, Cuadrada, Sierra | Un oscilador con envolvente percusiva |
| Instrumentos | **Arpa** | Sierra + paso bajo que se cierra rápido |
| | **P. eléctrico** | FM con relación 2:1 y algo de sustain |
| | **Campana** | FM con relación inarmónica 3.5:1 y caída larga |
| | **Marimba** | Seno con un parcial agudo, ataque muy corto |
| | **Órgano** | Cuatro parciales armónicos sostenidos, estilo drawbar |
| | **Cuerdas** | Tres sierras desafinadas entre sí, ataque lento |
| | **Flauta** | Seno casi puro con vibrato de 5.2 Hz |
| | **Bajo** | Cuadrada con sub-octava y paso bajo resonante |

Cada receta define parciales, envolvente ADSR, filtro con envolvente propia, FM y vibrato.
Los parciales se normalizan para que ningún instrumento pegue más fuerte que otro.

> Ojo con la carga: un instrumento de tres parciales con FM crea hasta seis osciladores por
> nota. Con 6 pistas × 8 voces a 24 pasos/seg eso es mucho para el hilo de audio; si escuchas
> cortes, baja las voces o la velocidad.

---

## Parámetros

| Control | Qué hace |
|---|---|
| **Parámetro que define la nota** | De dónde sale la altura: luminancia, matiz o canal R/G/B |
| **Escala** | Mayor, menor natural, pentatónicas, blues, dórico, tonos enteros, cromática |
| **Nota raíz** | Transporta toda la pieza |
| **Octava base / Rango de octavas** | Registro y amplitud del mapeo |
| **Voces por pista** | Polifonía: cuántas notas simultáneas lee cada paso (1–8) |
| **Resolución · pasos** | En cuántos pasos se divide el barrido (8–160) |
| **Velocidad** | Pasos por segundo (2–24) |
| **Umbral de silencio** | Bajo qué luminancia un píxel no suena. **El control más expresivo** |
| **Volumen maestro** | Ganancia antes del limitador |

---

## Exportar audio

**Exportar MP3** renderiza un ciclo completo con `OfflineAudioContext` (más rápido que en
tiempo real) reconstruyendo la misma cadena maestra de la escucha en vivo, así que el
archivo suena idéntico a lo que oyes, limitador incluido. Sale en MP3 mono a 192 kbps.

> **Nota:** el navegador no codifica MP3 por sí solo. La página carga el codificador
> [`lamejs`](https://github.com/zhuker/lamejs) desde CDN **solo al momento de exportar**.
> Si no hay internet, cae automáticamente a **WAV**, que se genera sin dependencias.
> Es la única cosa que la app pide a la red, junto con las tipografías.

---

## Cómo funciona por dentro

Vale la pena mirar el código si te interesa audio en el navegador; está comentado en español.

- **Muestreo** — cada pista dibuja la imagen reducida en un canvas fuera de pantalla del
  tamaño exacto de su rejilla y lee el `ImageData`. El navegador hace el remuestreo por
  nosotros; un índice generalizado (`indicePx`) resuelve paso, voz y banda para las cuatro
  direcciones, incluida la reversa.
- **Mapeo a notas** — el valor 0–1 del píxel se cuantiza a un grado de la escala, se
  convierte a nota MIDI y de ahí a Hz con la fórmula estándar de A440.
- **Planificación** — el timing NO usa `setTimeout` para disparar notas. Un `setInterval`
  de 25 ms con lookahead de 120 ms agenda los eventos contra el reloj del `AudioContext`,
  que es la manera correcta de evitar el jitter del temporizador de JavaScript.
- **Síntesis** — un único constructor (`dispararVoz`) interpreta la receta del instrumento y
  arma los nodos de esa nota; se destruyen solos al terminar. Los nodos de Web Audio son
  desechables y así no hay estado que administrar.
- **Salida** — todas las voces pasan por una ganancia maestra y un `DynamicsCompressor`
  configurado como limitador duro (threshold −3 dB, ratio 20, knee 0). El volumen por voz
  se divide entre `√(voces × pistas)` para que sumar pistas no sature.
- **Playhead** — un bucle `requestAnimationFrame` redibuja la imagen y superpone el barrido
  de cada pista, leyendo la posición del reloj de audio, no de un contador propio.

---

## Requisitos

Cualquier navegador moderno de escritorio con Web Audio API: Chrome, Edge, Firefox o Safari.
No necesita instalación, servidor ni conexión (salvo para exportar en MP3).

---

## Diseño

La interfaz sigue el sistema visual **retro-industrial / manual técnico** de
[Insta3D](https://insta3d.cl): papel cartulina con grano, tinta, bordes rectos de 2 px,
verde de marca y un panel blueprint con grilla para la muestra. Tipografías Barlow Condensed,
Space Mono y Barlow. Incluye modo oscuro automático según la preferencia del sistema.

---

## Licencia

MIT — haz lo que quieras con esto.

---

## Ficha para el Taller de Diseño de Interfaces

**Unidad 1 · Interfaces Sonoras · Entrega 4.2 (sonificación de imagen)** · Taller de Diseño de Interfaces, Universidad Adolfo Ibáñez · 2026 · Ficha en el portafolio: [https://portafolio.insta3d.cl/sonificacion/](https://portafolio.insta3d.cl/sonificacion/)

### Objetivos
- Traducir una imagen a sonido con reglas claras y audibles.
- Permitir escuchar y exportar el resultado sin instalar nada.

### Público y contexto de uso
Estudiantes y público general que quieren «oír» una imagen; también como recurso de accesibilidad para describir imágenes con sonido.

### Proceso e iteraciones
Primera versión: barrido multipista con exportación a MP3. Segunda: instrumentos sintetizados por pista en vez de solo forma de onda.

| Dimensión de la imagen | Parámetro sonoro |
|---|---|
| Posición X | Tiempo |
| Posición Y | Voces (polifonía) |
| Color | Altura de la nota |
| Brillo | Volumen (oscuro = silencio) |

La sonificación de datos (Entrega 4.1) está en el repositorio [sonificacion-datos](https://github.com/pipebenitezpb1/sonificacion-datos).

> 📌 **Por aportar:** capturas de la interfaz e imágenes de prueba con su resultado.

### Video demostrativo
> 📌 **Por aportar:** video sonificando una imagen, subido a YouTube y enlazado aquí.
