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

## Capturas
```
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/c36e13da-6260-41ad-9583-da248b24906e" />
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/51973e60-0c27-4aed-a9cf-7b80ff655ea1" />
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/fb3b2507-e259-40c3-b004-74347c4fb2e8" />
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/79749796-13eb-457e-9870-f5b7607421db" />





```


