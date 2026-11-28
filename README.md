<p align="center">
  <img src="assets/logo-banner.png" alt="GTA CAT">
</p>

<p align="center"><em>GTA Cat · landing con menú de dos paneles, scroll apilado y vídeo al scroll</em></p>

<p align="center">
  <a href="https://www.gtacat.meme/">
    <img src="https://img.shields.io/static/v1?label=Sitio&message=gtacat.meme&logo=vercel&logoColor=white&labelColor=111111&color=ec4899" alt="Sitio en vivo"/>
  </a>
  <a href="https://github.com/sponsors/christianalberto?frequency=one-time&sponsor=christianalberto">
    <img src="https://img.shields.io/static/v1?label=Código%20fuente&message=%2450%20único&logo=GitHub&color=ec4899" alt="Código fuente $50"/>
  </a>
</p>

<p align="center">
  <strong>Ver el sitio →</strong>
  <a href="https://www.gtacat.meme/">https://www.gtacat.meme/</a>
</p>

> **Este repo público es una vitrina** — README, capturas y docs.  
> **No incluye el código de la app.** El fuente completo se desbloquea con un sponsor único de **$50** (abajo).

Sitio de **GTA Cat**: home a pantalla completa, menú de escritorio en dos paneles, elenco en Gatilandia, galería y tienda. Idiomas **es**, **en** y **pt**.

> No es consejo financiero. Texto legal: [DISCLAIMER.md](DISCLAIMER.md).

<p align="center">
  <a href="DISCLAIMER.md"><img src="https://img.shields.io/static/v1?label=Disclaimer&message=Léelo%20antes&labelColor=555555&color=dc2626" alt="Disclaimer"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/static/v1?label=Licencia&message=MIT&logo=opensourceinitiative&logoColor=white&labelColor=555555&color=ec4899" alt="Licencia MIT"/></a>
  <a href="https://nextjs.org/"><img src="https://img.shields.io/static/v1?label=%E2%80%8B&message=Next.js&logo=next.js&logoColor=white&labelColor=555555&color=ec4899" alt="Next.js"/></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/static/v1?label=%E2%80%8B&message=React&logo=react&logoColor=white&labelColor=555555&color=ec4899" alt="React"/></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/static/v1?label=%E2%80%8B&message=TypeScript&logo=typescript&logoColor=white&labelColor=555555&color=ec4899" alt="TypeScript"/></a>
  <a href="https://gsap.com/"><img src="https://img.shields.io/static/v1?label=%E2%80%8B&message=GSAP&logo=greensock&logoColor=white&labelColor=555555&color=ec4899" alt="GSAP"/></a>
</p>

---

## Menú de escritorio

En viewport ancho el menú no es una lista móvil: es un **panel a pantalla completa en dos columnas**. A la izquierda, la ilustración (el crest VI, y al pasar el mouse el arte del ítem). A la derecha, la navegación. Entra en 650 ms: la ilustración desde la izquierda, la columna de opciones desde la derecha. Cada fila aparece con un pequeño retraso. `Escape` cierra, o vuelve un nivel si estás dentro de Personajes. El scroll de la página se bloquea y el foco queda atrapado en el panel.

Se abre con el botón de hamburguesa del header (`Abrir menú de navegación`).

<p align="center">
  <img src="assets/screens/menu-desktop.png" alt="Menú de escritorio de GTA Cat abierto" width="720">
</p>

<p align="center"><em>Menú de escritorio, nivel raíz.</em></p>

### Opciones del nivel raíz

| Opción | Qué hace |
|--------|----------|
| **Inicio** | Va a `/`. Queda marcado si ya estás en home. |
| **Personajes ›** | Abre el subnivel. No navega todavía. |
| **El token** | Va a `/the-token`. `/the-coin` redirige ahí. |
| **La tienda** | Va a `/store`. |
| **Galería** | Va a `/media`. |

En el pie del mismo panel, dos controles que sustituyen la lista mientras están abiertos:

| Control | Opciones |
|---------|----------|
| **Idioma** | Español, English, Português |
| **Movimiento** | Fidelidad alta (animaciones, parallax, velos) o fidelidad baja (las apaga para rendir mejor) |

### Subnivel Personajes

Atrás vuelve al raíz. Cada nombre hace scroll a ese personaje en `/only-in-catland` (la misma página larga; el slug solo elige la sección). Al pasar el mouse, la columna izquierda cambia al arte de ese gato.

| Nombre | Sección |
|--------|---------|
| Gatson | `jason` |
| Miaucía | `lucia` |
| Calgato | `cal` |
| Bubbie | `boobie` |
| Dre'Purr | `drequan` |
| Real Meowz | `dimez` |
| Miaul | `raul` |
| Purran | `brian` |
| **Explorarlo todo** | `/only-in-catland` desde arriba |

<p align="center">
  <img src="assets/screens/menu-desktop-personajes.png" alt="Submenú Personajes en escritorio" width="720">
</p>

<p align="center"><em>Personajes, en el mismo panel de escritorio.</em></p>

Por debajo de 900 px el panel izquierdo se oculta y el menú pasa a pantalla completa. Las opciones son las mismas.

La galería no tiene submenú: `/media` trae sus propias pestañas — **Destacados**, **Clips**, **Capturas**, **Arte**.

---

## Efectos

### Cartel de entrada

El hero es un mosaico de esquirlas, no una sola imagen. Arrancan en opacidad 0 y un poco escaladas; el logo también. GSAP no anima hasta que todas las imágenes hicieron `decode()` (con un tope de 8 s, para no quedarse en negro). Luego: esquirlas, logo, barra y chevron, en ese orden. Al hacer scroll, cada esquirla tiene su propio parallax (`y` y `scale`) según su profundidad, atado a un `ScrollTrigger` con `scrub`.

### Franja superior

El banner fijo se desvanece en cuanto bajas unos píxeles y el header ocupa su lugar. Si vuelves arriba del todo, reaparece.

### Capas apiladas

Home no es un scroll largo normal. `StackedSections` pone cada bloque a **100vh**, `position: sticky`, con `z-index` creciente. Un velo oscuro sube de opacidad 0 a 0.72 mientras entra la capa siguiente (`scrub`). La última capa no lleva velo. En fidelidad baja no se registran esos `ScrollTrigger`; el sticky del navegador se queda.

Ahí viven, en orden: cartel, cierre, tienda, clip destacado, fila de tráilers, escena del auto y la banda de historia.

### Vídeo al scroll

La escena del auto no es un `<img>`. `ScrollmationPlayer` decodifica el mp4 con **WebCodecs + mp4box** en un worker (Comlink) y pinta en un canvas según el progreso del scroll. Si el navegador no tiene WebCodecs, cae a un `<video>`. El scrub es el scroll: no hay que darle a play.

### Parallax suelto

Fuera del motor de vídeo, `useParallax()` lee `data-speed` y `data-scale` (fondo y tarjetas de la banda de historia) y los mueve más lento que el scroll.

### Scroll suave

Lenis corre sobre el ticker de GSAP, así el smooth scroll y los `ScrollTrigger` comparten el mismo reloj. El menú abierto marca `data-lenis-prevent` para que la rueda no mueva la página de atrás.

### Menú

Además del slide de los dos paneles: las filas entran en cascada, el subnivel de Personajes desliza adelante/atrás, y el arte izquierdo hace un fundido (con un balanceo lento) al previsualizar un personaje. Fidelidad baja y `prefers-reduced-motion` cortan esas transiciones.

---

## Tecnología

| Pieza | Uso |
|-------|-----|
| **Next.js 16** | App Router, rutas y build |
| **React 19** | UI |
| **TypeScript** | Tipos de contenido, menú y escenas |
| **CSS Modules** | Estilos por componente. No hay Tailwind |
| **GSAP** + `@gsap/react` | Timelines del hero, velos, parallax, ScrollTrigger |
| **Lenis** | Scroll suave enganchado al ticker de GSAP |
| **WebCodecs, mp4box, Comlink** | Motor de vídeo en un worker, con fallback a `<video>` |
| **wagmi, viem, Reown AppKit** | Wallet en el checkout de la tienda |
| **pnpm** | Gestor de paquetes |

El dev server y el `start` escuchan en el puerto **3010**.

---

## Páginas

| Ruta | Página |
|------|--------|
| `/` | Home |
| `/only-in-catland` | Elenco y lugares. Los slugs de personaje hacen scroll a esa sección |
| `/the-token` | Página enlazada desde el menú. `/the-coin` redirige aquí |
| `/store`, `/store/checkout` | Tienda y checkout |
| `/media`, `/media/videos`, `/media/screenshots`, `/media/artwork-wallpapers` | Galería y pestañas |
| `/an-extended-look`, `/trailer-1`, `/trailer-2` | Páginas de vídeo |

<p align="center">
  <img src="assets/screens/home.png" alt="Home de GTA Cat" width="720">
</p>

<p align="center"><em>Home.</em></p>

<p align="center">
  <img src="assets/screens/only-in-catland.png" alt="Solo en Gatilandia" width="720">
</p>

<p align="center"><em>Solo en Gatilandia.</em></p>

<p align="center">
  <img src="assets/screens/media.png" alt="Galería" width="720">
</p>

<p align="center"><em>Galería, pestaña Destacados.</em></p>

---

## Variables de entorno

Van en `.env`. Las que empiezan por `NEXT_PUBLIC_` llegan al cliente. `GOOGLE_SHEETS_SECRET` no: solo la usa la ruta de pedidos en el servidor.

```env
NEXT_PUBLIC_SITE_URL=https://www.gtacat.meme
NEXT_PUBLIC_CHAIN_ID=56
NEXT_PUBLIC_TOKEN_CONTRACT=
NEXT_PUBLIC_MERCH_WALLET=
NEXT_PUBLIC_GTACAT_USD=
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=
NEXT_PUBLIC_VIDEO_CACHE_KEY=

GOOGLE_SHEETS_WEBHOOK=
GOOGLE_SHEETS_SECRET=
```

| Variable | Para qué sirve |
|----------|----------------|
| `NEXT_PUBLIC_SITE_URL` | URL canónica. También la usa el cliente de wallet. |
| `NEXT_PUBLIC_CHAIN_ID` | Cadena del checkout. `56` es BNB Chain. |
| `NEXT_PUBLIC_TOKEN_CONTRACT` | Contrato que leen los enlaces y el cobro de la tienda. |
| `NEXT_PUBLIC_MERCH_WALLET` | Dirección que recibe el pago del merch. |
| `NEXT_PUBLIC_GTACAT_USD` | Precio de respaldo, en USD, si la cotización en vivo no responde. |
| `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` | Project ID de Reown. Sin esto el botón de wallet no conecta. Hay que autorizar `localhost` y el dominio de producción. |
| `NEXT_PUBLIC_VIDEO_CACHE_KEY` | Cache API de los mp4. Vacío, `off`, `0` o `false` la deja apagada. Cualquier otro string es la versión: súbela cuando reemplaces clips. |
| `GOOGLE_SHEETS_WEBHOOK` | Web app de Apps Script (`…/exec`) donde caen los pedidos. El script de referencia vive en el repo privado. |
| `GOOGLE_SHEETS_SECRET` | Secreto compartido con ese script. No lo subas a git. |

---

## Código fuente

Este repo **no** trae la app Next.js, los locales, el motor de vídeo ni el menú.

El fuente privado se desbloquea con un sponsor **único de $50** (sin suscripción):

1. Abre [github.com/sponsors/christianalberto](https://github.com/sponsors/christianalberto?frequency=one-time&sponsor=christianalberto)
2. Elige el tier de **$50** una sola vez
3. Después del pago recibes la URL del repo privado

```bash
git clone <url-del-repo-privado>
cd gta_cat
pnpm install
```

```bash
# desarrollo
pnpm dev

# build de producción
pnpm build
pnpm start
```

Abre [http://localhost:3010](http://localhost:3010).

---

## Autor

**Christian Alberto** — [github.com/christianalberto](https://github.com/christianalberto)

- Sitio: [gtacat.meme](https://www.gtacat.meme/)
- Esta vitrina: [github.com/christianalberto/gta_cat_public](https://github.com/christianalberto/gta_cat_public)
- Sponsor ($50, código fuente): [github.com/sponsors/christianalberto](https://github.com/sponsors/christianalberto?frequency=one-time&sponsor=christianalberto)

---

## Licencia

MIT cubre **este** repo público (README, docs y assets de aquí).  
El fuente de la app solo se comparte después del sponsor, con las condiciones que vengan en ese acceso.

Texto legal del sitio: [DISCLAIMER.md](DISCLAIMER.md).
