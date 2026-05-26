# Curiosa v3 — Sin API Key, funciona con claude.ai

## Cómo funciona

1. Abre Curiosa (instalada en el móvil) y **claude.ai** en otra pestaña
2. En Curiosa pulsa el botón dorado → **copia el prompt automáticamente**
3. Ve al chat de Claude y **pégalo** → Claude responde
4. **Copia la respuesta** de Claude
5. Vuelve a Curiosa → pulsa "Pegar respuesta" → se muestra el dato

Todo el estado (XP, guardados) persiste aunque cierres la app.

---

## Instalar como PWA

### Opción A — Netlify Drop (30 segundos, sin registro)
1. Ve a https://app.netlify.com/drop
2. Arrastra la carpeta entera
3. Copia la URL https que te da

### Opción B — GitHub Pages (gratis, permanente)
1. Crea repo en github.com
2. Sube los 5 archivos
3. Settings → Pages → Deploy from branch → main
4. URL: https://TU_USUARIO.github.io/REPO

### Instalar en el móvil
- **Android Chrome**: menú ⋮ → "Añadir a pantalla de inicio"
- **iPhone Safari**: botón compartir □↑ → "Añadir a pantalla de inicio"

---

## Archivos
- `index.html` — app completa
- `sw.js` — service worker (necesario para PWA)
- `manifest.json` — metadatos de la app
- `icon-192.png` / `icon-512.png` — iconos
