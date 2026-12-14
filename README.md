# Con el pie derecho radio

Sitio web de una emisora por internet: portal de noticias, reproductor con
programación, transmisiones en vivo, chat y un panel de administración.
Hecho con **Next.js** y **Supabase**.

## Funciones

**Para los oyentes**

- **Noticias** con categorías y página de detalle.
- **Reproductor global** que sigue la programación: todos escuchan la misma
  canción en el mismo segundo.
- **En vivo**: detecta si el canal de YouTube está transmitiendo.
- **Chat en tiempo real** eligiendo solo un apodo, sin crear una cuenta.
- **Contacto** con protección contra spam.

**Para el equipo**

- Acceso solo por invitación y con rol de administrador.
- Biblioteca de canciones y listas de reproducción.
- Programación de horarios sin traslapes.
- Editor de noticias con texto enriquecido e imágenes.
- Bandeja de mensajes de contacto.

## Tecnologías

| Área | Herramientas |
|---|---|
| Web | Next.js 16 (App Router), React 19, TypeScript |
| Estilos | Tailwind CSS 4, shadcn/ui |
| Datos | Supabase: Postgres, Auth, Storage y Realtime |
| Editor | Tiptap, con saneado del HTML en el servidor |
| Integraciones | YouTube Data API |

## Decisiones de diseño

- **Las escrituras pasan por el servidor.** Cada ruta de administración
  comprueba la sesión y el rol antes de usar la clave de servicio.
- **Archivos con URL firmada.** El audio y las imágenes se suben directo a
  Storage, sin pasar por el servidor web.
- **La hora la marca el servidor.** El reproductor calcula con ella qué canción
  y qué segundo corresponden.
- **Restricciones en la base de datos** impiden horarios traslapados.

## Estructura

```
src/
├── app/          Páginas y rutas de API (App Router)
├── components/   Componentes agrupados por función
├── context/      Estado compartido: audio y visitante
├── hooks/        Hooks propios
├── lib/          Lógica de cada módulo y clientes de Supabase
├── services/     Autenticación, usuarios y audio
└── proxy.ts      Sesión y protección de rutas
supabase/         Scripts SQL de las tablas principales
```

## Cómo ejecutarlo

Necesitas Node.js 20.9 o superior y un proyecto de Supabase.

```bash
npm install
cp .env.example .env   # completa los valores
npm run dev
```

La aplicación queda en `http://localhost:3000`.

Los scripts de [`supabase/`](supabase) crean las tablas principales; no incluyen
todavía el esquema completo (perfiles, visitantes ni los buckets de Storage).

## Comprobaciones

```bash
npx tsc --noEmit
npm run lint
npm run build
```
