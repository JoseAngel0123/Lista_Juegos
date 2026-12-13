# Spec: Perfil del amigo y portada por link
Estado: terminada (2026-12-12)
Proyecto: Lista_Juegos

## 1. Qué podrá hacer el usuario
- Cambiar entre dos listas, "Josexo" y "FimosisDeOrtiz", cada una con sus 4 secciones, su contador y su ruleta.
- Al agregar o editar un juego, pegar un link de Steam o de una imagen para que salga su portada.

## 2. Condiciones de partida y permisos
- Firestore, colección `juegos`. Campos nuevos opcionales:
  - `lista`: `"jose"` o `"amigo"`. Si falta, el juego es de Jose; así los 26 juegos actuales no se migran.
  - `portada`: texto de hasta 300 caracteres que empieza con `https://`.
- `firestore.rules` debe aceptar esos dos campos. Jose publica las reglas en la consola de Firebase antes del push.
- Permisos: los dos correos editan ambas listas (decisión de Jose).

## 3. Criterios de aceptación
- [ ] En la barra superior hay un selector con "Josexo" y "FimosisDeOrtiz". El título dice "Lista de juegos para {nombre}".
- [ ] La elección queda en el link: `#amigo` abre la lista del amigo y sirve de marcador. También se recuerda en el navegador.
- [ ] Contador, secciones, pestañas, "Sigue", fondo y ruleta usan solo la lista elegida.
- [ ] Un juego agregado con la lista del amigo abierta se guarda con `lista:"amigo"`.
- [ ] La lista del amigo empieza vacía y muestra cómo agregar el primer juego, sin el botón de la lista inicial.
- [ ] El formulario tiene el campo opcional "Link de Steam o de la imagen":
  - Un link `store.steampowered.com/app/ID` usa la portada de Steam de ese ID.
  - Otro link `https://` se usa como imagen.
  - Un link vacío deja la portada con iniciales.
  - Un link que no empieza con `https://` muestra un aviso y no guarda.
- [ ] Si la imagen falla, sale la portada con iniciales.

## 4. Lo que no se debe romper
- Los 26 juegos de Jose (sin `lista`) siguen en su lista con portadas, fecha al pasar, deshacer y ruleta.
- Los ids de las secciones y los datos de usuario siempre pasan por `esc()`.

## 5. Cómo se demuestra
- Prueba: copia en modo local con Edge headless. Se carga la lista, se cambia a `#amigo`, se agrega un juego con link y se vuelve a Jose.
- Evidencia esperada:
  - Jose ve 26 juegos y el amigo 0 (1 tras agregar uno).
  - El juego nuevo tiene `lista=amigo` y su `<img>` usa el ID de Steam.
  - Un link `http://` se rechaza.
  - Capturas de las dos listas.
- Evidencia obtenida (2026-12-12, modo local, Edge headless):
  - jose 26 tarjetas; amigo 0, con aviso de lista vacía y sin botón de lista inicial; hash `#amigo`.
  - Link `http://` rechazado por la validación del formulario (diálogo sigue abierto, no se guarda).
  - Hades con link de Steam: `lista=amigo`, img `.../1145360/library_600x900.jpg`; juego sin link sin campo `portada`.
  - Contador del amigo "0 de 2"; al volver a jose: 26 tarjetas, "4 de 26", hash vacío.
  - Captura de la lista del amigo con portada por link (Hollow Knight) y portada con iniciales.
  - Página real (2026-12-12): Jose publicó las reglas y confirmó que funciona.

## 6. Decisiones abiertas para Jose
- Ninguna.

## 7. Decisiones tomadas
- 2026-12-12: los dos editan ambas listas; el amigo se llama "FimosisDeOrtiz"; mismas 4 secciones, vacía; portada por link opcional. Buscar la portada automáticamente no se puede: la API de Steam no permite llamadas desde otros sitios (CORS).

## 8. Revisión
- Autocomprobación: hecha (prueba local arriba). Encontrado y corregido: el aviso de https quedaba detrás del formulario → validación nativa con `pattern`.
