# Cómo instalar la app en tu Android — Guía paso a paso

## Archivos incluidos en esta carpeta
```
gym-tracker-pwa/
├── index.html       ← La app completa
├── manifest.json    ← Configuración de la PWA
├── sw.js            ← Service worker (funciona offline)
├── icons/
│   ├── icon-192.png ← Icono para el móvil
│   └── icon-512.png ← Icono grande
└── INSTRUCCIONES.md ← Este archivo
```

---

## OPCIÓN A — GitHub Pages (gratis, recomendado, 5 min)

### 1. Crear cuenta en GitHub
- Ve a https://github.com y crea una cuenta gratuita (si no tienes)

### 2. Crear repositorio
- Pulsa el botón verde "New" o "+" → "New repository"
- Nombre: `gym-tracker` (o el que quieras)
- Marca "Public"
- Pulsa "Create repository"

### 3. Subir los archivos
- En la página del repositorio pulsa "uploading an existing file"
- Arrastra TODOS los archivos de la carpeta `gym-tracker-pwa`:
  - index.html
  - manifest.json
  - sw.js
  - la carpeta icons/ con sus dos imágenes
- Pulsa "Commit changes"

### 4. Activar GitHub Pages
- En el repositorio ve a Settings → Pages (menú lateral izquierdo)
- En "Source" selecciona "Deploy from a branch"
- Branch: main / (root)
- Pulsa Save
- Espera 1-2 minutos

### 5. Tu URL
La app estará en: `https://TU_USUARIO.github.io/gym-tracker`

---

## OPCIÓN B — Netlify (aún más fácil, drag & drop)

1. Ve a https://netlify.com y crea cuenta gratuita
2. En el panel principal verás una zona de "drag and drop"
3. Arrastra TODA la carpeta `gym-tracker-pwa` ahí
4. En segundos te da una URL del tipo `https://nombre-aleatorio.netlify.app`
5. Puedes renombrarla en Site settings → Change site name

---

## Instalar en el móvil Android

1. Abre Chrome en tu Android
2. Ve a la URL de tu app (GitHub Pages o Netlify)
3. Espera que cargue completamente
4. Pulsa el menú ⋮ (tres puntos arriba a la derecha)
5. Selecciona "Añadir a pantalla de inicio" o "Instalar app"
6. Confirma — aparecerá el icono en tu pantalla de inicio

A partir de aquí se abre como app nativa: sin barras de navegador,
pantalla completa, funciona sin internet.

---

## Backup de datos

Los datos se guardan en el almacenamiento local de Chrome en tu móvil.
Para no perderlos si cambias de móvil o reinstalaas Chrome:
- Abre la app → Stats → "Exportar JSON (backup completo)"
- Guarda ese archivo en Drive
- En el nuevo dispositivo no hay importación automática — los datos
  del JSON son legibles y puedes consultarlos en cualquier momento.

---

## Notas técnicas
- La app funciona 100% offline una vez cargada la primera vez
- Los datos se almacenan en localStorage del navegador Chrome
- No se envía ningún dato a ningún servidor — todo es local
- Compatibilidad: Chrome para Android 76+
