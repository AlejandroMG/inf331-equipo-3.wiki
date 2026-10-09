# Proyecto: Estrategia de pruebas

## Enfoque

- **Pruebas en cada historia.** Una historia no está terminada sin sus pruebas: unitarias para la lógica de negocio, de integración para cada endpoint nuevo y de componentes para las pantallas con lógica ([definición de terminado](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/CONTRIBUTING.md#definición-de-terminado)).
- **Cada criterio de aceptación es al menos un caso de prueba.** Los nombres de los tests están en español y describen la regla de negocio, por ejemplo *"no elimina un espacio con reservas, aunque estén canceladas, y sugiere desactivarlo"*.
- **Automatizadas y en el CI.** Todas corren en GitHub Actions en cada pull request; un PR no se mergea con el CI en rojo.
- **Pirámide de pruebas.** Muchas unitarias rápidas, integración contra una base de datos real para lo que toca la BD, y E2E con navegador solo para los flujos críticos (Entrega 3).

**Herramientas de testing declaradas:** Jest + Supertest (unitarias e integración del back), Playwright (E2E del flujo publicar → buscar → reservar, en la Entrega 3) y la cobertura integrada de Jest (`--coverage`). Para el front sumamos Vitest + React Testing Library, que son compatibles con Vite.

## Niveles y herramientas

| Nivel | Herramienta | Qué prueba | Dónde |
|---|---|---|---|
| Unitarias del back | **Jest** + `@nestjs/testing` | Servicios con Prisma simulado: reglas de publicación, permisos (403/404), conflictos (409), validaciones, almacenamiento de fotos | `rentsmart-back/src/**/*.spec.ts` |
| Integración de la API | **Jest** + **Supertest** + PostgreSQL de test | Endpoints reales con la app Nest completa (validación, guards de JWT y roles, Swagger) contra una base de datos real migrada | `rentsmart-back/test/*.e2e-spec.ts` |
| Front: componentes y lógica | **Vitest** + **React Testing Library** + **user-event** + **MSW** | Pantallas como las ve el usuario: se buscan elementos por su rol y nombre accesible, se interactúa con el teclado y el mouse, y la API se simula con MSW | `rentsmart-front/src/**/*.test.ts(x)` |
| Accesibilidad | **axe-core** sobre las pantallas reales | Nombres, etiquetas, roles, encabezados y ARIA (WCAG 2.2 AA) | `rentsmart-front/src/test/a11y.test.tsx` |
| Calidad estática | oxlint (con tipos) y ESLint, compilación de TypeScript | Errores de tipos y malas prácticas antes de correr las pruebas | CI |
| E2E con navegador | **Playwright** | Flujo completo registro → publicar → buscar → reservar → pagar | Entrega 3 ([QA-01](https://github.com/AlejandroMG/inf331-equipo-3/issues/64)) |

### Por qué estas herramientas

- **Jest** viene integrado con NestJS y su `TestingModule` permite reemplazar Prisma o el almacenamiento por dobles de prueba sin tocar el código.
- **Supertest** levanta la API en memoria y hace peticiones HTTP reales: prueba juntos el controlador, la validación de DTOs, los guards y la base de datos.
- **Vitest** comparte la configuración de Vite del front y tiene la misma API que Jest (`describe`, `it`, `expect`).
- **React Testing Library** prueba lo que ve y hace el usuario, no la implementación. Que busque por rol y nombre accesible obliga a que la interfaz sea accesible.
- **MSW** intercepta las peticiones `fetch` a nivel de red: el front se prueba con respuestas realistas (incluidos errores 403, 409 y 500) sin levantar el back.

## Datos de prueba

- **Integración:** cada archivo crea sus propios usuarios, tipos y regiones con un sufijo único (`e2e-<tema>-<timestamp>`) y los borra al terminar. No dependen del seed y no chocan entre sí.
- **Base de test separada:** los tests de integración solo corren contra `DATABASE_TEST_URL` (puerto 5433); si falta, se niegan a correr para no tocar la base de desarrollo. Las fotos se guardan en una carpeta temporal.
- **Front:** los handlers de MSW en `src/mocks/` dan respuestas por defecto; cada test sobreescribe las que necesita.

## Cómo ejecutar las pruebas

Requisitos: Node.js 24.9 o superior y Docker.

```bash
# Back: unitarias
cd rentsmart-back
npm install
npm test               # o npm run test:cov para la cobertura

# Back: integración (necesita la BD de test)
docker compose up -d db-test           # desde la raíz del repo
DATABASE_URL=postgresql://testuser:testpassword@localhost:5433/testdb npx prisma migrate deploy
npm run test:e2e

# Front
cd rentsmart-front
npm install
npm test
```

## Resultados (Entrega 1)

Último CI de la rama de release ([ejecución](https://github.com/AlejandroMG/inf331-equipo-3/actions/runs/37988185115)):

| Suite | Pruebas | Resultado |
|---|---|---|
| Unitarias del back (Jest) | 343 | ✅ todas pasan |
| Integración de la API (Jest + Supertest) | 454 | ✅ todas pasan |
| Front (Vitest + RTL + MSW, 48 archivos) | 641 | ✅ todas pasan |
| **Total** | **1438** | |

ES-08 (eliminar un espacio) suma 8 unitarias, 7 de integración y 5 del front.

**Cobertura de las unitarias del back:** 45,6 % de líneas y 39,2 % de ramas. Es baja a propósito en controladores y DTOs: esos los ejercitan las pruebas de integración, que hoy no suman a la cobertura. En los módulos con más lógica de las unitarias: `spaces` 56 %, `storage` 82 %, `auth/guards` 100 %, `config` 100 %. Unir ambos niveles en un solo informe es parte de la Entrega 2.

## Cómo evoluciona

| Entrega | Qué se agrega |
|---|---|
| Entrega 1 | Unitarias, integración con BD real, componentes con RTL y MSW, accesibilidad con axe, CI en cada PR |
| Entrega 2 | Cobertura combinada (unitarias + integración) con una meta acordada con el profesor ([P-11](https://github.com/AlejandroMG/inf331-equipo-3/issues/78)); pruebas del flujo de reserva y del webhook de pago; CI/CD con despliegue |
| Entrega 3 | E2E con navegador del flujo completo dentro del pipeline |
