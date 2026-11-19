# Entrega 1

Construcción inicial de la aplicación y pruebas automatizadas · 9 de octubre de 2026 · Release [`v1.0-entrega1`](https://github.com/AlejandroMG/inf331-equipo-3/releases/tag/v1.0-entrega1) · [Video](https://youtu.be/QrpY-6-MbvQ)

## Objetivo de la entrega

Construir la base de RentSmart (tema 1): un MVP con el CRUD de espacios, las funcionalidades prioritarias para publicar y encontrar un espacio, pruebas automatizadas en cada nivel y una forma de trabajo definida (backlog, GitFlow, CI y revisión de código).

## Alcance implementado

### CRUD de espacios

| Caso de uso | Cómo se hace en la app | Estado |
|---|---|---|
| Listar | Catálogo paginado de espacios activos (`/`) | ✅ |
| Buscar | Texto libre más filtros por tipo, precio, comuna y capacidad, y orden por precio o fecha. Los filtros quedan en la URL | ✅ |
| Ver el detalle | Galería de fotos, descripción, precios, reglas, equipamiento y mapa con la zona aproximada | ✅ |
| Agregar | "Publicar espacio": formulario por pasos con fotos y horario semanal; se guarda como borrador en cada paso y se publica cuando tiene los 7 datos obligatorios | ✅ |
| Editar | "Editar" desde Mis espacios; activar y desactivar la publicación | ✅ |
| Eliminar | "Eliminar" desde Mis espacios, con confirmación. Un espacio con reservas no se elimina: hay que desactivarlo | ✅ |

### Además

- Registro, inicio de sesión y roles (usuario y administrador).
- Panel del propietario: mis espacios, reservas de mis espacios y métricas del mes.
- Favoritos e historial de búsquedas recientes.
- Administración: despublicar un espacio con motivo y administrar los tipos de espacio.
- Diseño responsive, revisado a 375 px y con una revisión automática de accesibilidad.

Detalle por requisito en [Requisitos y trazabilidad](Proyecto-Requisitos-y-trazabilidad) y lista de cambios en las [release notes](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/CHANGELOG.md).

## Cómo ejecutar el sistema (local)

Requisitos: Node.js 24.9 o superior, npm 11 y Docker.

```bash
git clone https://github.com/AlejandroMG/inf331-equipo-3.git
cd inf331-equipo-3
cp .env.example rentsmart-back/.env
cp .env.example rentsmart-front/.env
docker compose up -d

cd rentsmart-back
npm install
npx prisma migrate dev
npx prisma generate
npm run seed
npm run start:dev          # API en http://localhost:3000 · Swagger en http://localhost:3000/docs

cd ../rentsmart-front      # en otra terminal
npm install
npm run dev                # app en http://localhost:5173
```

Usuarios de prueba (contraseña `Password123`): `admin@rentsmart.test`, `propietario@rentsmart.test` y `arrendatario@rentsmart.test`.

## Pruebas

**Qué se probó:** la lógica de negocio de cada servicio (unitarias con Jest), cada endpoint contra una base PostgreSQL real (integración con Jest + Supertest), cada pantalla con lógica tal como la usa una persona (Vitest + React Testing Library + MSW) y la accesibilidad de las pantallas (axe-core).

**Cómo ejecutarlas:** ver [Estrategia de pruebas](Proyecto-Estrategia-de-pruebas#cómo-ejecutar-las-pruebas). En resumen: `npm test` y `npm run test:e2e` en `rentsmart-back`, y `npm test` en `rentsmart-front`.

**Resultados:** 1438 pruebas automatizadas en verde en el CI: 343 unitarias y 454 de integración del back, y 641 del front. Cobertura de líneas de las unitarias del back: 45,6 %.

## Evidencia

- CI: [última ejecución en la rama de release](https://github.com/AlejandroMG/inf331-equipo-3/actions/runs/37988185115), con lint, pruebas y build en verde.
- Pull requests, ejemplos de código de pruebas y capturas: [Evidencias](Proyecto-Evidencias).
- Release y tag: [`v1.0-entrega1`](https://github.com/AlejandroMG/inf331-equipo-3/releases/tag/v1.0-entrega1).
- Gestión del trabajo: backlog en GitHub (issues con criterios de aceptación, prioridad y estimación, milestones por sprint) y avisos de GitHub en Discord. Capturas en [Evidencias](Proyecto-Evidencias#gestión-del-proyecto).

## Problemas encontrados y pendientes

| Problema | Qué hicimos |
|---|---|
| NestJS 12 se publica solo como ES Modules y Jest no lo carga con Node 22 | Fijamos Node 24.9+ para todo el equipo y el CI (decisión T-03) |
| Pruebas que pasaban en local con Node 22 y fallaban en el CI con Node 24 (subida de archivos con MSW) | Corremos las pruebas con Node 24 antes de subir, igual que el CI |
| PRs paralelos chocaban en el mismo archivo de bitácora | Las entradas de la bitácora de varios PRs se agrupan en uno solo |
| Pruebas de integración que fallaban a veces en el CI: dos suites corrían en paralelo sobre la misma base y una cambiaba el total que la otra esperaba | Filtramos por datos propios de cada suite y usamos pares de estados que no se pueden encadenar en la prueba de concurrencia |
| Guardar un favorito con peticiones simultáneas respondía 500 (lo descubrió una prueba de concurrencia) | Se corrigió con una inserción que ignora duplicados (#122) |

**Pendiente para la Entrega 2:** reservar y pagar (Stripe en modo test), horario semanal y disponibilidad, panel del arrendatario, descripción de espacios con IA, administración de usuarios y despliegue.

## Supuestos y dependencias de esta entrega

- Los espacios publicados y las reservas que se ven en los paneles vienen de los datos de prueba (seed), porque reservar llega en la Entrega 2.
- Las fotos se guardan en disco local por defecto (`STORAGE_DRIVER=local`) y en Supabase Storage con `STORAGE_DRIVER=supabase`.
- Supuestos y dependencias generales: [Supuestos y dependencias](Proyecto-Supuestos-y-dependencias).
