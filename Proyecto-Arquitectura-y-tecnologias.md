# Proyecto: Arquitectura y tecnologías

## Vista general

```mermaid
flowchart LR
    U[Navegador<br/>React SPA] -->|REST JSON + JWT| API[API NestJS]
    API --> DB[(PostgreSQL<br/>Prisma)]
    API -->|fotos| ST[Supabase Storage]
    U -->|mapa| OSM[OpenStreetMap]
    API -.->|Entrega 2| SP[Stripe]
    API -.->|Entrega 2| IA[Proveedor de IA]
```

El detalle (módulos, modelo de datos, flujo de reserva y pago, variables de entorno) está versionado en [`docs/arquitectura.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/docs/arquitectura.md).

## Tecnologías y su relación con las pruebas

| Capa | Tecnología | Para qué | Relación con las pruebas |
|---|---|---|---|
| Front | React 19 + TypeScript | Interfaz | Los tipos detectan errores de contrato con la API antes de probar |
| Front | Vite 8 | Build y servidor de desarrollo | Vitest reutiliza su configuración |
| Front | Tailwind CSS 4 | Estilos responsive | — |
| Front | React Router 7 | Rutas y estado en la URL (filtros) | Los tests montan el router en memoria |
| Front | Leaflet + OpenStreetMap | Mapa del espacio | Se carga de forma diferida; los tests lo simulan |
| Back | NestJS 12 + TypeScript | API REST modular | Su inyección de dependencias permite reemplazar Prisma y el almacenamiento en las unitarias |
| Back | Prisma 7 | ORM y migraciones | Las migraciones crean la BD de test idéntica a la real |
| Back | class-validator | Validación de DTOs | Las pruebas de integración verifican los 400 |
| Back | JWT (`@nestjs/jwt`) + bcrypt | Sesión, roles y contraseñas | Los tests firman tokens de prueba con `bearer()` |
| Back | Swagger | Contrato de la API en `/docs` | Sirve de referencia para los mocks de MSW |
| Datos | PostgreSQL 17 (Docker) | Base de datos de desarrollo y de test | Base de test separada en el puerto 5433 |
| Fotos | Supabase Storage | Almacenamiento de imágenes | Tras una interfaz `StorageService`; los tests usan disco local |
| CI | GitHub Actions | Lint, pruebas, cobertura y build en cada PR | Levanta su propio PostgreSQL para la integración |
| Pruebas | Jest, Supertest, Vitest, React Testing Library, MSW, axe-core, Playwright (E2E, Entrega 3) | Ver [Estrategia de pruebas](Proyecto-Estrategia-de-pruebas) | |

## Estructura del repositorio

```
inf331-equipo-3/
├── rentsmart-back/        API REST (NestJS)
│   ├── prisma/            schema, migraciones y seed
│   ├── src/<dominio>/     un módulo por dominio: controller, service, dto, *.spec.ts
│   └── test/              pruebas de integración (*.e2e-spec.ts)
├── rentsmart-front/       SPA (React)
│   └── src/
│       ├── components/    componentes base
│       ├── features/      un directorio por dominio, con sus *.test.tsx
│       ├── lib/           cliente HTTP, sesión, utilidades
│       └── mocks/         handlers de MSW
├── docs/                  producto, arquitectura, decisiones, plan, bitácora
└── .github/workflows/     CI
```

## Decisiones relevantes

| Decisión | Resumen |
|---|---|
| P-03 | PostgreSQL + Prisma; una restricción de exclusión en la BD impide reservas cruzadas |
| P-04 | Front en TypeScript |
| P-05, P-06 | Reserva inmediata: Pendiente → Pagada → Confirmada |
| P-10 | Fotos en Supabase Storage |
| P-20 | Un espacio con reservas no se elimina, se desactiva |
| T-01 | Dominios verticales por integrante |
| T-05 | GitFlow desde la Entrega 1 |

Todas, con su contexto y alternativas, en [`docs/decisiones.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/docs/decisiones.md).
