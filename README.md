# Lista_Juegos

Página para ver, agregar y tachar juegos pendientes, compartida con un amigo.
Un solo archivo (`index.html`) sin instalar nada: Firebase (base de datos + login con Google) se carga desde su CDN oficial, versión fija 11.0.2.

## Probarla ya (modo local)
Doble clic en `index.html`. Sin configurar Firebase funciona en **modo local**: los cambios se guardan solo en ese navegador.

## Hacerla compartida (una sola vez, ~15 min)
1. **Firebase** — https://console.firebase.google.com → *Agregar proyecto* (sin Analytics).
2. *Compilación → Firestore Database → Crear base de datos* (modo producción, región `nam5` o la más cercana).
3. *Firestore → Reglas*: pega `firestore.rules` **con tu correo y el de tu amigo** en lugar de los ejemplos → *Publicar*.
4. *Compilación → Authentication → Comenzar → Google* → habilitar.
5. *Configuración del proyecto (engrane) → Tus apps → Web (`</>`)* → registrar app (sin Hosting) → copia el objeto `firebaseConfig`.
6. En `index.html`, cambia `const firebaseConfig = null;` por ese objeto. (No es secreto: Firebase lo diseña para ir en la página; lo que protege los datos son las reglas.)
7. **GitHub Pages** — crea un repo en GitHub, sube la carpeta y en *Settings → Pages* elige la rama `main` / raíz. Te da un link `https://TU_USUARIO.github.io/Lista_Juegos/`.
8. En Firebase: *Authentication → Configuración → Dominios autorizados* → agrega `TU_USUARIO.github.io`.
9. Abre el link, *Entrar con Google* y pulsa **Cargar la lista inicial** (solo la primera vez). Pásale el link a tu amigo.

## Qué puede hacer cada quien
- Cualquiera con el link: ver.
- Tú y tu amigo (tras entrar con Google): agregar, editar, tachar/destachar, quitar (con Deshacer).

## Costo
Plan gratuito de Firebase (Spark) y GitHub Pages: 0 pesos para este uso.
