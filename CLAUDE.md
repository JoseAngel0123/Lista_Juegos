# Lista_Juegos

## Propósito
Página web compartida (Jose + un amigo) para ver, agregar y tachar juegos pendientes. Estilo "estante nocturno".

## Comandos
- Ver: abrir `index.html` en el navegador (sin Firebase = modo local con localStorage).
- Captura de prueba: Edge headless `--screenshot` (ver bitácora del proyecto en Cerebro).
- Publicar: GitHub Pages (pasos en `README.md`). Push y cambios en Firebase solo con "sí" de Jose.

## Convenciones
- Todo en `index.html` (CSS + JS módulo inline); sin build ni npm.
- Firebase JS SDK desde gstatic, versión fija 11.0.2. Colección `juegos`: {titulo, seccion, nota, estado, orden, creado, pasado?, lista? ("jose"|"amigo"; sin él es de Jose), portada? (link https)}.
- Secciones fijas: pendientes, online, platinos, probar (si se agrega una, actualizar también `firestore.rules`).
- "Juegos Platinados" es un bloque solo visual (`BLOQUES`, `bloqueDe()`): platinos con `estado:"completado"`. No es sección de la base.
- `orden`: orden manual dentro de cada bloque (arrastrar en PC, flechas en celular); al mover se renumera la sección 1..N con `store.ordenar()`.
- Datos de usuarios siempre con `esc()` antes de entrar al HTML.
- No guardar correos reales en el repo: `firestore.rules` lleva marcadores; los correos reales van solo en la consola de Firebase.

## Diseño ("estante nocturno")
Los valores viven en `:root` de `index.html`; si cambian ahí, actualizar aquí.
- Estética: oscuro, estante de juegos, portadas 2:3 como protagonistas, acentos vivos, poco texto.
- Colores: fondo `--bg #0c0a11` y `--bg2 #16131d`; texto `--ink #f4f1f8` y `--mute #aaa1b8`; `--hot #ff5b4a` para la acción principal; `--done #3fd9c2` solo para "pasado" y ruleta.
- Tipografía: Bricolage Grotesque en títulos y botones; Inter en el resto.
- Formas y movimiento: radios de 10-16 px; transiciones con `--out`.
- Siempre: botones de 44 px en las acciones principales, foco visible, `prefers-reduced-motion`, funciona en celular y sin hover, textos en español.
- Nunca: tema claro, degradados de texto, tarjetas dentro de tarjetas, librerías nuevas.
- Cambios grandes de diseño: brief en `Cerebro\90_Plantillas\plantilla-brief-diseno.md` y revisión en 375×812 y escritorio.

## Memoria
Nota: `C:\Users\Jose Salto\Documents\Central\Cerebro\10_Memoria\proyectos\lista-juegos\lista-juegos.md`
Consúltala y actualízala cuando cambie algo del proyecto (reglas en `Cerebro\CLAUDE.md`).
