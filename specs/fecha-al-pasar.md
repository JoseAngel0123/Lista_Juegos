# Spec: Fecha al pasar un juego
Estado: terminada (2026-12-12)
Proyecto: Lista_Juegos (`index.html`, `firestore.rules`)

## 1. Qué podrá hacer el usuario
Al marcar un juego como pasado, la página guarda el día en que se pasó y lo muestra en la tarjeta ("Pasado el 12 dic 2026"). Así Jose y su amigo saben cuándo terminó cada uno.

## 2. Condiciones de partida y permisos
- Colección `juegos` con los campos {titulo, seccion, nota, estado, orden, creado}. El cambio de estado se hace en `index.html:478-484` con `store.upd(g.id,{estado})`.
- Hay dos almacenes con la misma interfaz:
  - `storeLocal()` (`index.html:281-299`) guarda en localStorage y se usa cuando `firebaseConfig` es `null` (`index.html:502`).
  - `storeFirebase()` (`index.html:301-322`) es la lista compartida.
- `serverTimestamp` solo se importa dentro de `storeFirebase()` (`index.html:302`), y `deleteField` no se importa. El código del clic no puede usarlos directamente.
- `firestore.rules` usa `hasOnly([...])`: si no se agrega el campo nuevo, **toda escritura que lo lleve da 403**. Jose publica las reglas nuevas en la consola de Firebase **antes** del push de `index.html`.
- Campo nuevo: `pasado`, opcional.
  - En Firebase es un timestamp guardado con `serverTimestamp()`.
  - En modo local es un número (`Date.now()`).
- Solo las dos cuentas permitidas pueden escribirlo; la lectura sigue siendo pública.

## 3. Criterios de aceptación
- [ ] **Método nuevo `store.marcar(id, hecho)` en los dos almacenes.** El clic (`index.html:483`) y su "Deshacer" llaman a `store.marcar` y ya no a `store.upd` para cambiar el estado.
  - Firebase: `updateDoc` con `{estado:"completado", pasado: serverTimestamp()}` o con `{estado:"pendiente", pasado: deleteField()}`. Hay que agregar `deleteField` al import de la línea 302.
  - Local: `{estado:"completado", pasado: Date.now()}`, o `estado:"pendiente"` borrando la propiedad `pasado` con `delete`. Nunca se guardan marcadores de Firestore en localStorage.
- [ ] Al desmarcar o al pulsar "Deshacer", el campo `pasado` desaparece del documento (o del objeto local).
- [ ] **Lectura con fecha estimada:** `sub()` en Firebase lee con `d.data({serverTimestamps:"estimate"})` (`index.html:315`). Así `pasado` y `creado` nunca llegan como `null` mientras el servidor confirma la escritura.
- [ ] Ayudante `fechaDe(p)`:
  - acepta un Timestamp de Firestore (`p.toDate()`) o un número (`new Date(p)`);
  - devuelve `null` si `p` falta o no es válido.
- [ ] La tarjeta de un juego pasado con fecha muestra "Pasado el …" debajo de la nota, pasando por `esc()`. El formato se arma con `toLocaleDateString("es-MX", {day:"numeric", month:"short", year:"numeric"})`. Sin esas opciones sale "12/12/2026". Se acepta "dic" o "dic." según el navegador.
- [ ] Un juego completado sin `pasado` (los 4 que ya existen) se ve igual que hoy, sin fecha ni texto "undefined".
- [ ] Reglas: `pasado` entra en `hasOnly` y se valida `(!('pasado' in d) || d.pasado is timestamp)`.
- [ ] Caso borde, deshacer un borrado: `store.restore(g)` reescribe el documento completo. Con la lectura estimada, `g.pasado` y `g.creado` ya son Timestamps válidos, así que las reglas no los rechazan. Esto también corrige el 403 que hoy daría restaurar un juego recién agregado con `creado: null`.
- [ ] Caso borde, editar título, nota o sección no toca `pasado` (`updateDoc` solo cambia los campos que recibe, `index.html:452`).

## 4. Lo que no se debe romper
- El confeti, el aviso "¡… pasado!" con su "Deshacer", el sello PASADO y los contadores "X de Y pasados".
- El orden (`orden`), los filtros por sección, por estado y por texto, y el atajo "siguiente juego".
- El modo local sigue funcionando sin Firebase.
- Lectura pública sin sesión (200) y escritura sin sesión rechazada (403).
- La auditoría del 2026-12-12: sin caída a modo local cuando Firebase falla, `esc()` en todo dato de usuario y SDK fijo en 11.0.2.

## 5. Cómo se demuestra
Las pruebas van en este orden, porque la 2 necesita lo que deja la 1.
- Prueba 1 (reglas y escritura): con las reglas publicadas, marcar un juego con la cuenta de Jose. En la consola de Firestore aparece `pasado`; al desmarcar, desaparece. Volver a marcarlo para que la prueba 2 tenga un juego con fecha.
- Prueba 2 (vista): captura con Edge headless de una tarjeta con fecha y de una de las 4 antiguas sin fecha. Edge headless entra sin sesión y no puede marcar nada, por eso depende de la prueba 1.
- Prueba 3 (modo local): abrir `index.html` con `firebaseConfig = null`, marcar y desmarcar. La fecha aparece y desaparece, y en localStorage `pasado` es un número o no existe.
- Prueba 4 (seguridad): repetir lectura pública 200 / escritura sin sesión 403 con el mismo método de la auditoría.
- Prueba 5 (fecha pendiente): con DevTools en "Offline", marcar un juego. La tarjeta muestra la fecha estimada al instante y no "undefined". Después borrarlo, deshacer el borrado y volver a "Online": el juego vuelve sin 403. Sin el modo Offline, el servidor confirma antes de que termine el diálogo de borrar, y esta prueba solo cubriría el camino normal.
- Evidencia esperada: capturas y salidas de comando en la bitácora del proyecto.
- Evidencia obtenida (2026-12-12, Claude):
  - Prueba 3 (modo local), en Edge headless sobre una copia forzada a modo local:
    - Al marcar: `estado=completado`, `pasado` es número en memoria y en localStorage, y la tarjeta dice "Pasado el 12 dic 2026".
    - Al desmarcar: `estado=pendiente`, sin `pasado` y sin fecha en la tarjeta.
    - Los 4 juegos viejos se ven sin fecha y no aparece "undefined".
    - **PASA.**
  - SDK 11.0.2: su lista de exportaciones incluye `deleteField`, `serverTimestamp`, `updateDoc` y `onSnapshot`, y el código acepta la opción `"estimate"`.
  - Firebase desde Edge headless: no carga la lista ni con `file://` ni con `127.0.0.1`. La versión anterior (HEAD) se comporta igual, así que es una limitación del entorno de prueba y no del cambio.
  - Página real (2026-12-12, Jose): con las reglas publicadas y tras el push, al marcar un juego aparece la fecha en la tarjeta. **PASA.** No se registró aparte la revisión del campo en la consola, el desmarcar ni el modo Offline.

## 6. Decisiones abiertas para Jose
Ninguna (las 3 se resolvieron el 2026-12-12, ver sección 7).

## 7. Decisiones tomadas
- 2026-12-12 (Jose): los 4 juegos que ya estaban pasados se quedan sin fecha.
- 2026-12-12 (Jose): la fecha no se edita a mano por ahora.
- 2026-12-12 (Jose): formato corto ("12 dic 2026"), porque no cambia con el tiempo.
- 2026-12-12: se usa `serverTimestamp()` y no la hora del teléfono, para que la fecha no dependa del reloj de cada quien (en modo local no hay servidor y se usa `Date.now()`).
- 2026-12-12: se lee con `serverTimestamps:"estimate"` en vez de quitar los `null` a mano antes de `restore`. Es más simple y corrige también `creado`.
- 2026-12-12: la prueba de EGM sobre esta spec no llegó a correr (ver `Agentes\estado\bitacoras\2026-11-15_portero_egm.md`). La spec se revisó sin EGM.

## 8. Revisión
- Autocomprobación: hecha (el campo se cruzó con `firestore.rules` y con `index.html:281-322, 396-414, 452, 478-484, 502`).
- Revisión con sesión limpia (2026-12-12, sin EGM), por gravedad:
  1. Alta: `serverTimestamp` y `deleteField` no se pueden usar desde el clic → método `store.marcar`.
  2. Alta: faltaba el modo local → `Date.now()` y `fechaDe()`.
  3. Media: el formato de fecha no salía como se pedía → opciones de `toLocaleDateString`.
  4. Media: `null` pendiente → lectura con `serverTimestamps:"estimate"`.
  5. Baja: la prueba de borrar no cubría el caso `null`, y las pruebas dependían unas de otras → modo Offline y orden de pruebas.
  - Las cinco se aplicaron en esta versión. Quedan como opcionales, sin aplicar: regla `pasado` solo si `estado == 'completado'`, y aviso de zona horaria.
