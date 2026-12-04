# F.E. Servicios Generales — Presupuestos

Aplicación web privada de presupuestos, conectada a Firebase Authentication y Cloud Firestore.

## Arquitectura

- Frontend estático: `index.html`.
- Inicio de sesión: Firebase Authentication (correo y contraseña).
- Persistencia: `users/{uid}/appData/main` en Cloud Firestore.
- La aplicación solo permite el UID autorizado configurado en el frontend y las reglas de Firestore.
- No utiliza Google Apps Script ni Gemini.

## Publicación

En GitHub: **Settings → Pages → Deploy from a branch → main → /(root)**.

Luego habilitar el dominio generado en Firebase Authentication → Settings → Authorized domains si no aparece automáticamente.

## Seguridad

La configuración web de Firebase incluida en el frontend identifica el proyecto, pero no es una contraseña. La protección real de los datos depende de Authentication y de las reglas de Firestore. Mantener las reglas limitadas al UID autorizado.

Reglas utilizadas:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/appData/{document} {
      allow read, write: if request.auth != null
        && request.auth.uid == "6PzCNXzDeDevVn9hj67IYgkwKNj1";
    }
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

## Datos

La primera apertura de la nueva app crea un documento vacío si todavía no existe. Los datos de la versión anterior de Apps Script no se copian automáticamente. Antes de importar un respaldo, descargar y conservar una copia JSON.
