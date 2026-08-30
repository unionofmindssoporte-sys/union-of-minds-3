# Union of Minds

Plataforma completa de **Union of Minds** — panel operativo semi-manual para trading
con Union Risk Radar. Software propietario de **Genagy Quantum** (Panamá).

> ⚠️ Este repositorio no es software libre. Ver [`LICENSE.txt`](./LICENSE.txt).

## Qué contiene

| Parte | Ruta | Tecnología |
|-------|------|------------|
| **Sitio web** | raíz (`src/`) | Next.js 16, TypeScript, Tailwind 4, shadcn/ui, Supabase, Lemon Squeezy |
| **App Windows** | `apps/desktop/` | Electron 34 + React 19 + Vite |
| **App móvil** | `apps/mobile/` | Expo + React Native + Expo Router |
| **Base de datos** | `supabase/schema.sql` | PostgreSQL con Row Level Security |

## Arrancar el sitio web

```bash
npm install
npm run dev
```

Abre http://localhost:43123

## Arrancar la app de Windows

```bash
cd apps/desktop
npm install
npm run dev          # interfaz en el puerto 43171
npx electron .       # en otra terminal
```

Generar instalador `.exe`:

```bash
npm run dist:win
```

Detalles en [`apps/desktop/README.md`](./apps/desktop/README.md).

## Arrancar la app móvil

```bash
cd apps/mobile
npm install
npx expo start
```

Detalles en [`apps/mobile/README.md`](./apps/mobile/README.md).

## Páginas del sitio

| Ruta | Contenido |
|------|-----------|
| `/` | Inicio con panel real arrastrable, funciones, radar, precios, FAQ |
| `/como-funciona` | FUSION, FUTURE, gestión de posiciones y radar explicados |
| `/precios` | Activación + membresía mensual/anual + código de creador |
| `/descargar` | Apps Windows y móvil con activación de licencia |
| `/seguridad` | Medidas técnicas, mapa de datos, subprocesadores |
| `/soporte` | FAQ completa y contacto |
| `/privacidad`, `/terminos`, `/plan-brechas` | Documentos legales (ES/EN) |
| `/login`, `/registro`, `/cuenta` | Autenticación y panel de usuario con clave de licencia |
| `/admin` | Panel de administración (requiere `ADMIN_EMAILS`) |
| `/gracias` | Confirmación post-pago |

## Variables de entorno

Copia `.env.example` a `.env.local` y rellena:

```bash
cp .env.example .env.local
```

Las imprescindibles para producción:

| Variable | Para qué |
|----------|----------|
| `NEXT_PUBLIC_SUPABASE_URL` | Autenticación y base de datos |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Cliente Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Webhooks y operaciones de servidor |
| `LEMONSQUEEZY_API_KEY` | Cobros |
| `LEMONSQUEEZY_WEBHOOK_SECRET` | Verificación de webhooks |
| `LICENSE_SIGNING_SECRET` | Claves de licencia de las apps |
| `ADMIN_EMAILS` | Acceso al panel `/admin` |
| `CREATOR_CODE_SECRET` | Hash de códigos de creador |

Genera secretos con:

```bash
openssl rand -hex 32
```

## Base de datos

Ejecuta `supabase/schema.sql` en el editor SQL de Supabase. Crea tablas con RLS
para perfiles, suscripciones, pagos, códigos de creador, solicitudes de datos,
contadores y cola de trabajos.

## Comprobaciones

```bash
npm run build          # build de producción
npm run lint           # ESLint
npm run check-setup    # valida variables de entorno
```

Para las apps:

```bash
cd apps/desktop && npm run typecheck && npm run build
cd apps/mobile && npx tsc --noEmit
```

## Documentación

- [`docs/TU_CHECKLIST.md`](./docs/TU_CHECKLIST.md) — pasos pendientes del titular
- [`docs/LANZAMIENTO.md`](./docs/LANZAMIENTO.md) — guía de lanzamiento completa
- [`docs/PANEL-ADMIN.md`](./docs/PANEL-ADMIN.md) — cómo controlar el sitio
- [`docs/CLOUDFLARE-VERCEL.md`](./docs/CLOUDFLARE-VERCEL.md) — dominio y DNS
- [`docs/COMO-SUBIR-SIN-ERRORES.md`](./docs/COMO-SUBIR-SIN-ERRORES.md) — subida a GitHub y Vercel
- [`apps/desktop/SECURITY.md`](./apps/desktop/SECURITY.md) — seguridad del escritorio
- [`apps/mobile/SECURITY.md`](./apps/mobile/SECURITY.md) — seguridad del móvil

## Aviso legal

Union of Minds es una herramienta de apoyo operativo semi-manual. No constituye
asesoría financiera, no gestiona carteras y no garantiza resultados. El trading
con apalancamiento implica riesgo de pérdida total del capital.

Los textos legales incluidos son completos y reforzados, pero conviene que un
abogado en Panamá los revise antes del lanzamiento comercial.
