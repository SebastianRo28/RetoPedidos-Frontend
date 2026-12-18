# Pedidos — Frontend (React)

SPA en **React 19 + TypeScript** para la gestión de pedidos: inicio de sesión con **JWT**, resumen, listado con filtros/orden/paginación, creación, edición, eliminación y panel de administración. Consume la API .NET de `../RetoPedidos-Backend`.

## Stack

| Área | Tecnología |
|---|---|
| Base | React 19 · TypeScript · Vite |
| Rutas | React Router (rutas protegidas por sesión y por rol, carga diferida por pantalla) |
| Estilos | Tailwind CSS v4 · íconos lucide-react |
| Datos del servidor | TanStack Query (caché, invalidación, reintentos en fallos transitorios) · Axios |
| Formularios | React Hook Form (validaciones en cliente alineadas con la API) |
| Notificaciones | Sonner |
| Pruebas | Vitest · Testing Library |

## Requisitos

- Node.js 20.19+ (probado con Node 24)
- API en ejecución en `http://localhost:5080` (ver `RetoPedidos-Backend/README.md`)

## Puesta en marcha

```powershell
cd RetoPedidos-Frontend
npm install
npm run dev
```

Abrir `http://localhost:5173` e ingresar con un usuario de prueba (la pantalla de login tiene botones para autocompletarlos):

| Email | Contraseña | Rol |
|---|---|---|
| `admin@pedidos.com` | `Admin123*` | Admin |
| `user@email.com` | `123456` | User |

### Variables de entorno

Archivo `.env` (copiar desde `.env.example`):

```
VITE_API_URL=http://localhost:5080
```

### Scripts

| Comando | Descripción |
|---|---|
| `npm run dev` | Servidor de desarrollo (puerto 5173) |
| `npm run build` | Verificación de tipos + build de producción en `dist/` |
| `npm run preview` | Sirve el build de producción |
| `npm run typecheck` | Verificación de tipos |
| `npm test` | Pruebas unitarias |

## Pantallas

| Ruta | Pantalla | Acceso |
|---|---|---|
| `/login` | Inicio de sesión | Público |
| `/` | Resumen: KPIs, pedidos por estado y recientes | Autenticado |
| `/pedidos` | Listado con búsqueda, filtro por estado y rango de fechas, orden por columna y paginación | Autenticado |
| `/pedidos/nuevo` | Crear pedido | Autenticado |
| `/pedidos/:id/editar` | Editar pedido (muestra datos de auditoría) | Autenticado |
| `/admin` | Pedidos eliminados y restauración | Rol **Admin** |

Incluye menú de navegación lateral (colapsable en móvil), confirmación antes de eliminar, página 404 y página de acceso restringido.

## Estructura

```
src/
├── api/            # Cliente Axios (token + manejo de 401) y normalización de errores ProblemDetails
├── auth/           # AuthContext, almacenamiento de sesión, guards de rutas (RequireAuth, RequireRole)
├── components/
│   ├── layout/     # AppLayout (sidebar, cabecera, contador de sesión), PageHeader
│   └── ui/         # Button, Input/Select, Card, Modal, Spinner/Skeleton/EmptyState/ErrorState
├── features/
│   └── pedidos/    # Tipos, API, hooks de React Query, formulario, badge de estado, diálogo, paginación
├── lib/            # Formateo (moneda, fechas), utilidades, debounce
├── pages/          # Una página por ruta
├── App.tsx         # Providers y router
└── main.tsx
```

## Manejo de sesión (JWT)

- El token y su expiración (claim `exp`) se guardan en `localStorage`; las sesiones expiradas o corruptas se descartan al cargar.
- Un interceptor de Axios adjunta `Authorization: Bearer <token>` a cada petición.
- **Cierre de sesión automático** al expirar el token (temporizador) o cuando la API responde `401`, con aviso al usuario. La cabecera muestra la cuenta regresiva de la sesión y se resalta en los últimos 5 minutos.
- La sesión se sincroniza entre pestañas (cerrar sesión en una la cierra en todas).
- Tras iniciar sesión se vuelve a la ruta solicitada originalmente.
- Las rutas se protegen por autenticación y por rol; el menú oculta "Administración" a usuarios sin rol Admin y la API igualmente lo rechaza con `403`.

> Nota de seguridad: `localStorage` es simple y adecuado para el alcance del reto. En producción se recomienda un refresh token en cookie `HttpOnly` + `SameSite` y un access token de vida corta en memoria, para reducir el impacto de un posible XSS.

## Integración con la API y UX

- Errores **ProblemDetails** normalizados: los errores de validación (`400`) y el número duplicado (`409`) se muestran **en el campo correspondiente** del formulario; `429` informa el tiempo de espera; `503`/sin conexión muestran un estado de error con botón "Reintentar".
- Validación en cliente con las mismas reglas que la API (total > 0, máximo 2 decimales, formato y longitud del número, campos obligatorios).
- **Sugerencia automática del número de pedido** (`PED-###`) y botón para regenerarlo.
- Filtros, orden y página **sincronizados con la URL** (se pueden compartir, recargar y navegar con atrás/adelante); búsqueda con *debounce* e insensible a tildes.
- *Skeletons* de carga, estados vacíos con acción sugerida, notificaciones de éxito/error y caché con invalidación tras cada operación.
- Diseño responsivo: tabla ordenable en escritorio y tarjetas en móvil.
- Accesibilidad: etiquetas asociadas a campos, `aria-invalid`/`aria-describedby` en errores, `aria-sort` en columnas ordenables, diálogo modal con foco y cierre con Escape.
- Reintentos automáticos solo ante fallos transitorios (red caída o `5xx`), nunca ante errores `4xx`.
- *Code-splitting*: cada pantalla se descarga solo al visitarla.

## Pruebas

```powershell
npm test
```

12 pruebas: formateo de fechas/moneda, normalización de errores de la API (validación, `429`, sin conexión), almacenamiento de sesión (expiración desde el JWT, sesiones expiradas o corruptas) y la pantalla de login (validaciones y autocompletado de usuarios de prueba).
