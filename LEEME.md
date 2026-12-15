# El Putas de Aguadas — cómo subirlo a GitHub y a Google Play

Esta carpeta es el juego completo, listo para internet:

- funciona sin conexión después de abrirlo una vez;
- se instala en el celular como una app;
- no depende de claude.ai.

Las letras, Three.js y los 65 modelos van incluidos.

## Paso 1. Publicarlo gratis con GitHub Pages

1. Entre a github.com con su cuenta y toque **New repository**.
2. Póngale de nombre `el-putas-de-aguadas`, márquelo como **Public** y créelo.
3. Toque **uploading an existing file**.
4. Arrastre **todo lo que hay dentro de esta carpeta** (no la carpeta misma). Eso es: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll` y las carpetas `models`, `lib`, `fonts` e `icons`. Luego toque **Commit changes**.
   - Desde el celular es más fácil hacerlo en un computador. Si el archivo `.nojekyll` no se deja subir, créelo con **Add file → Create new file**, póngale ese nombre y déjelo vacío.
5. Vaya a **Settings → Pages**. En *Branch* escoja `main` y la carpeta `/ (root)`, y toque **Save**.
6. En uno o dos minutos el juego queda en:
   `https://SU-USUARIO.github.io/el-putas-de-aguadas/`
7. Ábralo en Chrome del celular. Desde el menú ⋮ escoja **Instalar app** o **Agregar a pantalla principal**.

## Paso 2. Volverlo app de Android con PWABuilder

1. Entre a **pwabuilder.com** y pegue la dirección del paso 1.
2. Toque **Package for stores → Android → Generate**.
   - Package ID: algo como `co.rhdistri.elputas` (no se puede cambiar después).
   - Deje que PWABuilder cree la llave de firma. **Guarde el ZIP que descarga, con la llave y la contraseña, en un lugar seguro.** Sin esa llave no podrá actualizar nunca la app.
3. El ZIP trae un archivo `.aab`, que es el que se sube a Google Play, y un archivo `assetlinks.json`.
4. En su repositorio cree la carpeta `.well-known` y suba ahí ese `assetlinks.json`. Sin él, la app muestra una barra de navegador arriba.
   - **Ojo:** GitHub Pages solo sirve `.well-known` desde la raíz del dominio. Con la dirección `SU-USUARIO.github.io/el-putas-de-aguadas` esto no funciona bien.
   - Tiene dos salidas:
     - **(a)** Crear un repositorio llamado exactamente `SU-USUARIO.github.io` y poner ahí el juego.
     - **(b)** Usar un dominio propio, por ejemplo `juego.rhdistri.com.co`, en Settings → Pages → Custom domain.

## Paso 3. Google Play

1. Cree la cuenta de desarrollador en play.google.com/console. Es un pago único de 25 dólares, más la verificación de identidad.
2. Cree la app y llene la ficha:
   - descripción;
   - capturas (puede usar el modo foto del juego);
   - política de privacidad;
   - clasificación de contenido. El juego tiene combate y espantos: no es para menores de 13.
3. Suba el `.aab` a **Prueba cerrada**. Una cuenta personal nueva necesita **12 probadores inscritos durante 14 días seguidos** antes de poder publicar para todo el mundo.
4. Pasados los 14 días, pida acceso a producción.

## Cómo actualizar el juego

Suba de nuevo el `index.html` (o lo que cambie) a GitHub. Luego, en `sw.js`, cambie `putas-v1` por `putas-v2`, `putas-v3`, y así cada vez, para que los celulares descarguen la versión nueva.

La app de Google Play no hay que volver a subirla cuando cambia el juego, porque lee la página.
