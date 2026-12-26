# Taller 2G: cómo ponerla en marcha

GitHub muestra la página. Los datos se guardan en Firebase (de Google), protegidos con la cuenta de tu papá.
El plan gratuito (Spark) alcanza para un taller. No hace falta cargar tarjeta.

## En Firebase (https://console.firebase.google.com)
1. **Crear un proyecto**, por ejemplo `taller-2g`.
2. **Authentication > Comenzar > Correo electrónico/contraseña**: activarlo.
   - En **Users > Agregar usuario**, cargá el correo y la contraseña de tu papá. Copiá su **UID de usuario**.
   - En **Settings > User actions**, desactivá **Enable create (sign-up)** para que nadie más se registre.
3. **Firestore Database > Crear base de datos** (modo producción).
   - En la pestaña **Reglas**, pegá el contenido de `firestore.rules`, poné el UID de tu papá y tocá **Publicar**.
4. **Configuración del proyecto > Tus apps > Web (</>)**: registrá la app y copiá `apiKey`, `authDomain`, `projectId` y `appId` en `config.js`.

## En GitHub
5. Creá un repositorio y subí `index.html`, `config.js`, `manifest.json`, `icono-192.png` e `icono-512.png`.
6. **Settings > Pages > Deploy from a branch > main / (root)**. En unos minutos aparece el enlace.
7. En Firebase, **Authentication > Settings > Authorized domains**, agregá `TU-USUARIO.github.io`.

## Probar
- Entrá con la cuenta de tu papá, anotá algo y abrí el enlace en otro celular con la misma cuenta. Tiene que aparecer.
- Para tenerla como app: abrí el enlace y elegí **Agregar a pantalla principal** (o **Agregar a inicio** en iPhone).

## Importante
- El enlace y el código de la página son visibles para cualquiera. Los datos no: sin la cuenta de tu papá no se pueden leer.
- `config.js` no es secreto. La protección está en las reglas del paso 3, no las saltees.
- La contraseña no se escribe en ningún archivo. Usá una larga.
