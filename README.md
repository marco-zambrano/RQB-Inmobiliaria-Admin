# RQB 593: panel de administración

![Portada del panel de RQB-593 con la lista de propiedades](docs/portada.webp)

Panel privado desde el que el agente de RQB 593 publica y edita las propiedades que se ven en el [sitio público](https://github.com/marco-zambrano/RQB-Inmobiliaria).

**En línea:** [rqb-593-admin.vercel.app](https://rqb-593-admin.vercel.app) (requiere cuenta)

## Qué hace

- Acceso con Supabase Auth.
- Alta, edición y borrado de propiedades, con búsqueda y filtros en la lista.
- Subida de fotos (JPG, PNG, WebP, AVIF) y videos (MP4, WebM, OGG, MOV) a Supabase Storage.
- Vista previa del mapa a partir de un enlace de Google Maps: una ruta del servidor lo convierte en el mapa incrustado.
- Al borrar una propiedad se borran también sus archivos.

## Stack

| Capa | Tecnología |
| --- | --- |
| Framework | Next.js 16 (App Router) y React 19 |
| Lenguaje | TypeScript |
| Estilos | Tailwind CSS 4 y componentes Radix UI |
| Formularios | React Hook Form y Zod |
| Datos, archivos y acceso | Supabase: PostgreSQL, Storage y Auth |

## Ejecutar en local

Requiere [Bun](https://bun.sh), Node.js 20.9 o superior y un proyecto de Supabase.

```bash
git clone https://github.com/marco-zambrano/RQB-Inmobiliaria-Admin.git
cd RQB-Inmobiliaria-Admin
cp .env.example .env.local   # completa las dos variables de Supabase
bun install
bun run dev                  # http://localhost:3000
```

Para producción:

```bash
bun run build
bun run start
```

| Variable | Uso |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | URL del proyecto de Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Clave pública (`anon`) |

### Configurar Supabase

1. Crea las tablas `properties`, `property_images` y `property_videos`. Las dos últimas se relacionan con la primera por `property_id`.
2. Crea un bucket de Storage llamado `rqb-bucket`. Puede ser privado: los archivos se sirven con enlaces firmados que duran un año.
3. Activa Row Level Security y permite escribir solo a usuarios con sesión.
4. Crea en Auth la cuenta del administrador.

## Estructura

```
app/
├── api/maps-embed/   convierte un enlace de Google Maps en mapa incrustado
├── login/            inicio de sesión
└── page.tsx          gestión de propiedades
components/           tabla, filtros, formulario, diálogos y protección de acceso
components/ui/        componentes base sobre Radix UI
hooks/                carga, acciones y filtros de propiedades
lib/                  cliente de Supabase, subida de archivos y tipos
```

## Si algo falla

- **Las fotos no cargan o no se suben:** revisa que exista el bucket `rqb-bucket`, sus políticas de acceso y que el enlace firmado no haya vencido.
- **No conecta con Supabase:** revisa las dos variables de `.env.local` y reinicia el servidor.
