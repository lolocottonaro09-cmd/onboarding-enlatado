# Onboarding Meta Ads — Sellink Group

Landing de onboarding para el servicio enlatado de Meta Ads. Muestra los **videos
tutoriales** + el **manual escrito** (los 6 módulos) en una sola página que le pasás
al cliente como link.

- **Editás una sola cosa:** el bloque `<script>` al final de `index.html`
  (IDs de videos de YouTube y número de WhatsApp).
- El resto ya está armado y brandeado.

---

## 1) Subir los videos (hacé esto primero)

Los videos pesan mucho (154 / 190 / 560 MB) y **no pueden ir al repo**
(GitHub rechaza archivos de más de 100 MB). Se suben aparte a YouTube.

1. Entrá a **studio.youtube.com** con la cuenta de Sellink.
2. Subí `Parte 1.mp4`, `Parte 2.mp4` y `Parte 3.mp4`.
3. En visibilidad elegí **"Oculto / No listado"** (no aparece en búsquedas; solo
   se ve con el link o incrustado en la página).
4. De cada video copiá el **ID**: en el link `https://youtu.be/AbC123xyz`
   el ID es `AbC123xyz`.
5. Pegá cada ID en `index.html`, en el bloque `VIDEOS`, campo `youtubeId`.

```js
const VIDEOS = [
  { titulo: "Parte 1 — Fan Page y accesos", descripcion: "...", youtubeId: "AbC123xyz", archivo: "" },
  { titulo: "Parte 2 — Cuenta publicitaria", descripcion: "...", youtubeId: "DeF456uvw", archivo: "" },
  { titulo: "Parte 3 — Portfolio Comercial", descripcion: "...", youtubeId: "GhI789rst", archivo: "" },
];
```

> **Alternativa (no recomendada):** servir los .mp4 vos mismo. Poné los archivos
> en una carpeta `videos/` y en vez de `youtubeId` completá
> `archivo: "videos/Parte 1.mp4"`. Solo funciona en Railway (no en GitHub Pages),
> carga lento y consume ancho de banda en cada visita. Para esto quitá `videos/`
> del `.gitignore` — pero conviene YouTube.

Editá también el número en `const WHATSAPP = "5493541376830";` (formato
internacional sin +, sin espacios).

---

## 2) Publicar la página

### Opción A — GitHub Pages (recomendado: gratis y permanente)

```bash
cd "sellink-base/onboarding-enlatado"
git init
git add .
git commit -m "Onboarding Meta Ads enlatado"
git branch -M main
git remote add origin https://github.com/USUARIO/onboarding-enlatado.git
git push -u origin main
```

Después, en el repo de GitHub: **Settings › Pages › Source: `main` / root › Save**.
En 1–2 minutos queda online en:
`https://USUARIO.github.io/onboarding-enlatado/`

Ese es el link que le pasás al cliente. Cada vez que hagas `git push`, se actualiza solo.

### Opción B — Railway

1. En Railway: **New Project › Deploy from GitHub repo** → elegí este repo.
2. Railway detecta Node y corre `npm start` (usa `serve` para servir la página).
3. En **Settings › Networking › Generate Domain** obtenés el link público.

Ya está incluido el `package.json` con el script `start`. No hay que configurar nada más.

---

## 3) Actualizar más adelante

Cambiás lo que quieras en `index.html`, guardás y:

```bash
git add .
git commit -m "Actualización"
git push
```

GitHub Pages / Railway se actualizan solos. El link nunca cambia.

---

## Estructura

```
onboarding-enlatado/
├── index.html      ← la página (contenido + config de videos abajo)
├── package.json    ← para que Railway la sirva
├── .gitignore      ← evita subir videos pesados por accidente
└── README.md       ← esto
```
