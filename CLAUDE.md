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

## Memoria
Nota: `C:\Users\Jose Salto\Documents\Central\Cerebro\10_Memoria\proyectos\lista-juegos\lista-juegos.md`
Consúltala y actualízala cuando cambie algo del proyecto (reglas en `Cerebro\CLAUDE.md`).
