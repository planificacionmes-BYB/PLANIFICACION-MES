# Control Mensual – Máquinas Rotativas

Un solo archivo (`index.html`). Funciona con usuarios y datos compartidos en tiempo real usando Firebase.

## 1. Crear el proyecto en Firebase (gratis)
1. Entra a https://console.firebase.google.com → **Agregar proyecto**.
2. **Compilación → Authentication → Comenzar → Correo/contraseña → Habilitar**.
3. **Compilación → Firestore Database → Crear base de datos** (modo producción).
4. En **Firestore → Reglas**, pega esto y publica:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    function signedIn() { return request.auth != null; }
    function isAdmin() {
      return signedIn() && get(/databases/$(db)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    match /ots/{id} {
      allow read, create, update: if signedIn();
      allow delete: if isAdmin();
    }
    match /config/{id} {
      allow read: if signedIn();
      allow write: if isAdmin();
    }
    match /users/{uid} {
      allow read: if signedIn();
      allow create: if request.auth.uid == uid && request.resource.data.role == 'user';
      allow update, delete: if isAdmin();
    }
  }
}
```

5. **Configuración del proyecto (engranaje) → Tus apps → Web (`</>`)** → registra la app y copia el objeto `firebaseConfig`.
6. Abre `index.html`, busca `PEGAR_AQUI` y reemplaza los valores por los tuyos.

## 2. Hacer administrador a un usuario
1. Regístrate en la página con tu correo.
2. En Firestore, colección **users**, abre tu documento y cambia `role` de `user` a `admin`.
3. Los administradores pueden **eliminar OTs** y **cambiar los pesos (%)**. Todos los usuarios pueden crear/editar OTs, marcar checks y agregar observaciones.

## 3. Subir a GitHub Pages
1. Crea un repositorio en GitHub y sube `index.html` (y este README).
2. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
3. Tu página queda en `https://TU-USUARIO.github.io/NOMBRE-REPO/`.
4. En Firebase → **Authentication → Settings → Dominios autorizados**, agrega `TU-USUARIO.github.io`.

> Mientras `firebaseConfig` tenga `PEGAR_AQUI`, la página funciona en modo local (sin usuarios), solo en ese navegador.
