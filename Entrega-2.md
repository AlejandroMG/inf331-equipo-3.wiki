# Entrega 2

Integración continua y mejoras de RentSmart · 2026 · [Video](https://youtu.be/YdUN9zQ58AY)

## Objetivo de la entrega

Automatizar la verificación de los cambios de RentSmart para detectar errores antes de integrar código, asociar el resultado a cada commit o pull request y avisar al equipo. Además, se incorporan mejoras funcionales y de seguridad comprometidas para la aplicación.

## Alcance implementado

### Integración continua

Se eligió **GitHub Actions**, alternativa permitida por la pauta, en lugar de instalar Jenkins. El workflow está en [`.github/workflows/ci.yml`](https://github.com/AlejandroMG/inf331-equipo-3/blob/develop/.github/workflows/ci.yml).

| Evento | Qué ocurre |
|---|---|
| Push a `main` o `develop` | Se ejecutan las verificaciones automáticas |
| Pull request hacia `main`, `develop` o `release/**` | Se ejecutan los checks antes de integrar el cambio |

El workflow tiene tres jobs:

| Job | Verificaciones |
|---|---|
| Backend (NestJS) | Levanta PostgreSQL 17 de prueba, genera el cliente Prisma, aplica migraciones, ejecuta oxlint, pruebas unitarias con cobertura, pruebas de integración de la API y build |
| Frontend (React) | Ejecuta ESLint, pruebas con Vitest y build |
| E2E (Playwright) | Instala Chromium y ejecuta el smoke test de navegación del catálogo y detalle |

Un check verde indica que todas las etapas requeridas terminaron correctamente. Si una falla, GitHub marca la ejecución en rojo y conserva sus logs para investigar. Los informes de cobertura y Playwright se suben como artefactos descargables cuando corresponde.

### Notificaciones e integración con Discord

Se configuraron notificaciones de las ejecuciones de GitHub Actions en el canal del equipo en **Discord**, como alternativa a Slack. La conexión usa un webhook guardado como secreto de GitHub; la URL no se incluye en el repositorio ni en esta documentación. GitHub conserva el detalle y los logs; Discord avisa al equipo del resultado.

### Mejoras en la aplicación

| Historia | Cambio |
|---|---|
| [CU-04 · Habilitarme como propietario](https://github.com/AlejandroMG/inf331-equipo-3/issues/15) | Permite activar el modo propietario desde el perfil mediante `POST /api/auth/host`. La activación automática al publicar el primer espacio se mantiene. |
| [CU-05 · Seguridad base de la API](https://github.com/AlejandroMG/inf331-equipo-3/issues/16) | Helmet agrega cabeceras de seguridad; CORS permite el origen del frontend configurado; el login limita los intentos a 10 por IP cada 15 minutos. Se conserva el `ValidationPipe` global con `class-validator`. |
| [CU-06 · Ver y editar mi perfil](https://github.com/AlejandroMG/inf331-equipo-3/issues/17) | Edición de nombre, teléfono, biografía y foto; perfil público del anfitrión con antigüedad y reseñas. |
| Reservas y disponibilidad | [RE-01](https://github.com/AlejandroMG/inf331-equipo-3/issues/38), [DI-01](https://github.com/AlejandroMG/inf331-equipo-3/issues/35), [RE-02](https://github.com/AlejandroMG/inf331-equipo-3/issues/39), [RE-03](https://github.com/AlejandroMG/inf331-equipo-3/issues/40), [RE-05](https://github.com/AlejandroMG/inf331-equipo-3/issues/42) y [RE-06](https://github.com/AlejandroMG/inf331-equipo-3/issues/43): estados, horario, reservas, concurrencia, cancelación y vencimientos automáticos. |
| [PA-01 · Stripe Checkout en modo test](https://github.com/AlejandroMG/inf331-equipo-3/issues/45) | Crea la sesión de pago al reservar y muestra el retorno desde Stripe. El webhook de confirmación corresponde a PA-02 y no se incluye aquí. |
| [F-10 · Plan de pruebas y smoke test](https://github.com/AlejandroMG/inf331-equipo-3/issues/10) | Se documentaron los niveles de prueba y se añadió un smoke test E2E con Playwright al CI. |

Las historias incluyen pruebas unitarias, de integración y de interfaz según corresponda. En particular, el límite de login, Helmet y CORS se verifican con pruebas de integración.

Detalle de los requisitos y de la arquitectura en [Requisitos y trazabilidad](Proyecto-Requisitos-y-trazabilidad) y [Arquitectura y tecnologías](Proyecto-Arquitectura-y-tecnologias).

## Arquitectura e infraestructura

- **Código y automatización:** GitHub aloja el repositorio y ejecuta GitHub Actions en runners de Ubuntu administrados por GitHub.
- **Aplicación:** el frontend y la API se ejecutan localmente para desarrollo y pruebas; esta entrega no configura un hosting productivo.
- **Base de datos de pruebas:** el job del backend levanta un servicio PostgreSQL 17 aislado, aplica las migraciones y corre contra esa base las pruebas de integración. El smoke test del frontend usa MSW y no depende de la API ni de PostgreSQL.
- **Notificaciones:** GitHub Actions envía avisos al canal de Discord usando el webhook protegido como secreto.
- **Jenkins y Ngrok:** no se instalaron. GitHub Actions elimina la necesidad de mantener un servidor Jenkins y de exponerlo mediante un túnel.

**Alcance de CI/CD:** el pipeline implementa **integración continua (CI)**: valida, prueba y compila el código. No despliega automáticamente la aplicación, por lo que esta entrega no incorpora CD ni un ambiente de staging.

## Cómo ejecutar las verificaciones localmente

Requisitos: Node.js 24.9 o superior y Docker. Desde la raíz del repositorio:

```bash
docker compose up -d db-test
```

En `rentsmart-back`, configurar `DATABASE_URL` y `DATABASE_TEST_URL` para la base de prueba local (`localhost:5433/testdb`) y `JWT_SECRET` para pruebas. Luego:

```bash
npm ci
npx prisma generate
npx prisma migrate deploy
npm run lint
npm run test:cov
npm run test:e2e -- --runInBand
npm run build
```

En `rentsmart-front`:

```bash
npm ci
npm run lint
npm test
npx playwright install chromium
npm run test:e2e
npm run build
```

La Estrategia de pruebas describe los niveles, herramientas, requisitos de entorno y comandos con más detalle.

## Evidencia

- [Ejecuciones de GitHub Actions](https://github.com/AlejandroMG/inf331-equipo-3/actions): historial de jobs, checks y logs.
- [Workflow de CI](https://github.com/AlejandroMG/inf331-equipo-3/blob/develop/.github/workflows/ci.yml): eventos, entorno y etapas automatizadas.
- Informes de cobertura y Playwright: artefactos descargables desde la ejecución correspondiente, con retención configurada en el workflow.
- Video autoexplicativo: enlace al inicio de esta página.

## Problemas encontrados y soluciones

| Problema | Solución |
|---|---|
| La pauta describe Jenkins, que requiere mantener un servidor accesible desde GitHub | Se utilizó GitHub Actions, alternativa indicada por la misma pauta; no se necesitó Jenkins ni Ngrok |
| Slack aparecía como herramienta de notificaciones, pero el equipo usa Discord | Se integraron las notificaciones de Actions con Discord mediante un webhook guardado como secreto |
| Las pruebas e2e necesitan una base de datos real y datos consistentes | El job de backend crea un PostgreSQL de prueba aislado, aplica las migraciones y ejecuta allí las pruebas |
| Las fallas de pruebas podían ser difíciles de diagnosticar | Los jobs conservan logs y publican informes de cobertura o Playwright como artefactos |

## Pendientes
- El despliegue automático y el ambiente de staging no forman parte de esta entrega.

## Supuestos y dependencias

- GitHub Actions necesita los secretos de repositorio configurados para publicar notificaciones en Discord. No deben copiarse a archivos versionados, capturas ni mensajes.
- Las pruebas de integración dependen de PostgreSQL y de las migraciones de Prisma; el job de CI prepara ambos.
- El rate limit se almacena en memoria por instancia de la API; si se ejecuta con varias instancias, se necesitaría almacenamiento compartido.
- Las notificaciones informan el resultado del workflow, pero el estado detallado y los logs se consultan en GitHub Actions.
