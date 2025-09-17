MAPA COLABORATIVO - Charalá (con Google Sign-in)

Archivos:
- index.html  -> la aplicación principal (modular Firebase v9 + Leaflet)
- README.txt  -> este archivo

INSTRUCCIONES RÁPIDAS:
1) Abre index.html en tu editor y reemplaza el bloque `firebaseConfig` con los datos de tu proyecto Firebase.
   Ejemplo:
   const firebaseConfig = {
     apiKey: "XXXX",
     authDomain: "tu-proyecto.firebaseapp.com",
     databaseURL: "https://tu-proyecto.firebaseio.com",
     projectId: "tu-proyecto",
     storageBucket: "tu-proyecto.appspot.com",
     messagingSenderId: "12345",
     appId: "1:..:web:.."
   };

2) En Firebase Console -> Authentication -> habilita 'Google' como proveedor de inicio de sesión.

3) Realtime Database:
   - Crea una Realtime Database si no la tienes.
   - Recomendación de reglas (para producción junto con auth):
     {
       "rules": {
         ".read": true,            // permite que todos vean las anotaciones
         ".write": "auth != null" // solo usuarios autenticados pueden escribir
       }
     }
   Para pruebas puedes temporalmente usar ".read": true, ".write": true

4) Storage:
   - En Storage, configura reglas (producción):
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /imagenes/{allPaths=**} {
      allow read: if true;            // cualquiera puede ver las imágenes
      allow write: if request.auth != null; // solo usuarios logueados pueden subir
    }
  }
}
   Para pruebas usa reglas abiertas si lo deseas (no recomendado en producción).

5) Abre `index.html` (doble clic). En la esquina superior izquierda encontrarás botones para iniciar sesión con Google.
   - Inicia sesión con Google.
   - Haz clic en el mapa para añadir una anotación (texto y/o imagen).
   - Solo usuarios autenticados podrán guardar anotaciones (si siguió las reglas recomendadas).

6) Publicación:
   - Puedes subir este archivo a GitHub Pages, Netlify o Vercel fácilmente.
   - Asegúrate de configurar el dominio autorizado en Firebase (Authentication -> Authorized domains) si publicas en la web.

Problemas comunes:
- Error "unauthorized" -> revisa reglas de Realtime Database o Storage.
- Error al subir imagen -> revisa reglas de Storage y que Storage esté inicializado en el proyecto correcto.
- Si usas HTTPS en tu hosting, el inicio de sesión con Google funcionará correctamente; si pruebas localmente con file://, el popup puede bloquearse por políticas de CORS/seguridad (mejor servir por localhost con un servidor simple).

Si quieres, actualizo el ZIP para dejarlo centrado en otras coordenadas o con otra funcionalidad adicional.
