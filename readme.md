# Teffy's Beauty Lab — Catálogo y pedidos por WhatsApp

Catálogo digital de **Teffy's Beauty Lab**, una marca de skincare y cuidado personal. Es una single-page app hecha con **React**, **Vite**, **Tailwind CSS** y **Framer Motion**. Los clientes exploran los productos, arman un carrito y envían su pedido por **WhatsApp** con un mensaje ya redactado.

**Sitio en producción:** [https://beauty.soyzs.com](https://beauty.soyzs.com)

---

## Funcionalidades

- Catálogo de productos con tarjetas y vista de detalle en modal.
- Carrito con drawer lateral, botón flotante y notificaciones (toasts).
- El carrito se guarda en `localStorage` (clave `teffy-cart`), así que sobrevive a recargas.
- Envío del pedido por WhatsApp: se abre `wa.me` con el resumen del carrito.
- Secciones de portada ("Hero") y "Quiénes somos".
- SEO y Open Graph configurados en `index.html`.

## Stack

| Capa | Tecnología |
| --- | --- |
| UI | React 18 |
| Build / dev server | Vite 5 con `@vitejs/plugin-react-swc` |
| Estilos | Tailwind CSS 3 + PostCSS + Autoprefixer |
| Animaciones | Framer Motion 11 |
| Hosting | Vercel (despliegue continuo desde `main`) |
| Dominio / DNS | `beauty.soyzs.com` (Cloudflare) |

## Estructura del proyecto

```text
teffy-beauty-lab/
├── img/                  # Imágenes de productos (prod1–prod9) y banners
├── public/               # Estáticos servidos tal cual (fototeffy.jpg para og:image)
├── src/
│   ├── components/       # Header, HeroSection, ProductGrid/Card/Modal,
│   │                     # CartDrawer, FloatingCart, Toast, QuienesSomos, Footer
│   ├── data/products.js  # Catálogo que usa la app
│   ├── utils/assets.js   # Resuelve las URLs de las imágenes de /img
│   ├── App.jsx           # Estado del carrito y envío por WhatsApp
│   ├── main.jsx          # Punto de entrada
│   └── index.css         # Estilos globales (Tailwind)
├── productos.json        # Copia del catálogo en JSON (no la importa la app)
├── index.html            # Metadatos SEO / Open Graph
├── tailwind.config.js    # Tema (colores de marca)
├── postcss.config.js
└── vite.config.js
```

## Desarrollo local

**Requisitos:** Node.js 20.19+ o 22.x y npm.

```bash
npm install        # instala dependencias
npm run dev        # servidor de desarrollo
npm run build      # build de producción en dist/
npm run preview    # sirve el build localmente
```

## Cómo editar el contenido

- **Productos:** edita `src/data/products.js`. Cada producto tiene `id`, `nombre`, `precio`, `imagen`, `categoria`, `marca` y `descripcion`. Las imágenes se referencian con `assetUrl('img/nombre.jpg')`.
- **Número de WhatsApp:** constante `whatsappNumber` en `src/App.jsx`, en formato internacional sin `+` ni espacios.
- **Colores de marca:** sección `brand` de `tailwind.config.js`.

> `productos.json` no se usa en tiempo de ejecución. Si cambias precios o productos, hazlo en `src/data/products.js` (y mantén el JSON sincronizado, o elimínalo para evitar duplicados).

## Despliegue en Vercel

Configuración del proyecto:

| Ajuste | Valor |
| --- | --- |
| Framework Preset | Vite |
| Install Command | `npm install` (por defecto) |
| Build Command | `npm run build` |
| Output Directory | `dist` |

Cada `push` a `main` genera un nuevo despliegue de producción.

### Notas importantes

- **Gestor de paquetes: npm.** El repo usa `package-lock.json`. No agregues `pnpm-lock.yaml` ni `yarn.lock`, porque Vercel elegiría ese gestor.
- **Versión de Vite: 5.x.** `@vitejs/plugin-react-swc@3` solo soporta Vite 4 a 7. No subas a Vite 8 sin actualizar antes el plugin.
- **No uses `npm audit fix --force`.** Sube Vite a una versión incompatible y rompe la instalación. Los avisos de `esbuild`/`vite` afectan solo al servidor de desarrollo, no al sitio desplegado.
- Si cambias de máquina o sistema operativo, no configures `pnpm.supportedArchitectures` en `package.json`: impide instalar los binarios nativos de Linux (Rollup, SWC, esbuild) que necesita Vercel.

## Licencia

Proyecto privado de Teffy's Beauty Lab. Todos los derechos reservados.