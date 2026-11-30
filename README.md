# 🌎 Vida 360° — Portal (app web / PWA)

App de un solo origen para controles diarios, nutrición, rutinas (con ejercicios de pádel adaptados) y hábitos. Funciona offline y se instala en el celular.

## 📱 Usarla en el celular (GitHub Pages — gratis)

1. **Crear el repositorio** en GitHub (ej. nombre `vida360`) y subir **todos** estos archivos:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-180.png`.
2. En el repo: **Settings → Pages → Branch: `main` / carpeta `/root` → Save**.
3. Esperá 1–2 minutos. Te da una URL del tipo `https://TU-USUARIO.github.io/vida360/`.
4. Abrí esa URL en el **celular** (Chrome o Safari) → menú → **"Agregar a pantalla de inicio"**.
   Queda con ícono como una app, a pantalla completa y funciona sin internet.

## 🔄 Actualizar la app

- Cambiás los archivos y hacés **push** a GitHub (o se los paso yo).
- GitHub Pages republica solo; al abrir la app (con internet) se actualiza.
- Si cambiás mucho, subí la versión del caché en `sw.js` (`vida360-v1` → `v2`).

## 💾 Tus datos (importante)

- Se guardan en **cada dispositivo** (en el navegador), **no se sincronizan** solos entre el celular y la PC.
- Usá los botones **⬇️ Exportar copia** / **⬆️ Importar** (abajo de todo) para **respaldar** y **mover** datos de un dispositivo a otro.
- Hacé una copia cada tanto (así nunca más perdés nada).

## 💻 Usarla en la PC

Doble clic en `index.html` → se abre en el navegador. (El service worker solo se activa cuando está publicada en `https`, pero la app funciona igual de forma local.)
