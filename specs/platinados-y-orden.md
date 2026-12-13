# Spec: Platinados y orden manual
Estado: implementada y probada en modo local (2026-12-13); falta probar en la página real
Proyecto: Lista_Juegos (`index.html`). Son sugerencias del amigo de Jose.

## 1. Qué podrá hacer el usuario
1. En "Posibles platinos" todo dice **Platinado** en vez de "Pasado": el sello, el botón, la fecha, el contador y el aviso.
2. Puede cambiar el orden de los juegos dentro de su apartado:
   - En PC arrastra la tarjeta.
   - En celular usa las flechas ◀ ▶. En PC las flechas solo salen al navegar con el teclado.
3. Al marcar un posible platino, el juego pasa solo al apartado nuevo **"Juegos Platinados"**. Si se desmarca, regresa a "Posibles platinos".
4. Puede agregar un juego que ya tenía platinado directo en "Juegos Platinados".

## 2. Decisiones (validadas por Jose)
- "Juegos Platinados" es un **bloque visual**: en la base de datos el juego sigue con `seccion:"platinos"` y `estado:"completado"`. No cambian `firestore.rules` ni Firebase.
- Los juegos que se agregan ya platinados se guardan como `completado` sin `pasado`, porque no se sabe la fecha real. Por eso no muestran "Platinado el …".
- El orden usa el campo `orden`, que ya existe. Al mover un juego, se renumera su sección (1..N) y solo se escriben los juegos que cambiaron, en un solo `writeBatch` en Firebase.
- Solo se puede mover dentro del mismo apartado visual. Mover requiere sesión, igual que editar.

## 3. Criterios de aceptación (cómo se demuestra)
- [ ] Un platino marcado muestra el sello PLATINADO, el botón "Platinado", el texto "Platinado el …" y el aviso "¡… platinado!", y aparece en el bloque "Juegos Platinados". Las demás secciones siguen diciendo "Pasado".
- [ ] El encabezado de "Posibles platinos" dice "X de Y platinados".
- [ ] La pestaña "Juegos Platinados" filtra solo esos juegos, y la pestaña "Posibles platinos" solo los que faltan.
- [ ] Al desmarcar (o pulsar "Deshacer"), el juego vuelve a "Posibles platinos".
- [ ] En el formulario, la sección "Juegos Platinados" crea el juego como completado y sin fecha. Al editarlo:
  - Si se cambia a "Juegos Platinados", queda completado.
  - Si se cambia de vuelta a "Posibles platinos", queda pendiente y se borra `pasado`.
- [ ] Arrastrar una tarjeta sobre otra del mismo apartado la deja en esa posición, y el número #N se actualiza. Soltarla en otro apartado no hace nada.
- [ ] Las flechas mueven la tarjeta un lugar entre las visibles. En el primer lugar la flecha ◀ está desactivada, y en el último lugar la flecha ▶.
- [ ] Sin sesión, ni arrastrar ni las flechas cambian nada; sale el aviso "Entra con Google…".
- [ ] El orden se conserva al recargar la página, en modo local (localStorage).
- [ ] Prueba: en modo local, con Edge headless y un script de navegador, se ejecuta cada punto anterior y se toman capturas en PC y en celular.

## 4. Lo que no se debe romper
- El confeti, "Deshacer", la ruleta, "Sigue:", el destacado, los filtros, los perfiles y el modo local.
- `esc()` en todo dato de usuario, el SDK fijo en 11.0.2 y nada de caer a modo local si Firebase falla.
