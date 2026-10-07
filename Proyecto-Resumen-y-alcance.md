# Proyecto: Resumen y alcance

## Problema

Arrendar un espacio por horas o por días entre particulares (una sala de reuniones, una cancha, un estudio, una cocina) hoy se resuelve con redes sociales, WhatsApp y transferencias fuera de cualquier plataforma. No se ve bien qué hay disponible, cuesta comparar precios y condiciones, los horarios se coordinan a mano y hay poca confianza entre las partes. Quien tiene un espacio tampoco cuenta con una vitrina simple para publicarlo y recibir reservas.

## Objetivo

RentSmart es una aplicación web que centraliza la publicación, la búsqueda, la reserva y el pago de espacios entre particulares, de forma simple, trazable y responsive.

## Usuarios

| Perfil | Qué hace |
|---|---|
| Arrendatario | Busca espacios, los filtra, revisa el detalle, reserva y paga |
| Propietario | Publica espacios con fotos, precios, ubicación y reglas; los edita, activa, desactiva o elimina; revisa sus reservas y métricas |
| Administrador | Modera publicaciones (las despublica con un motivo) y administra los tipos de espacio |

Una misma cuenta puede reservar y publicar: se vuelve propietaria al publicar su primer espacio.

## Alcance

| Entrega | Foco | Estado |
|---|---|---|
| [Entrega 1](Entrega-1) | MVP con el CRUD de espacios, catálogo con búsqueda y filtros, cuentas y roles, paneles, y pruebas automatizadas | Entregada (`v1.0-entrega1`) |
| [Entrega 2](Entrega-2) | Reserva con pago, IA para describir espacios, panel del arrendatario y CI/CD | Planificada |
| [Entrega 3](Entrega-3) | Pruebas E2E en el pipeline y lo que quede del backlog | Planificada |

El backlog completo está en los [issues del repositorio](https://github.com/AlejandroMG/inf331-equipo-3/issues), con un milestone por sprint. Las reglas de negocio detalladas están en [`docs/producto.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/docs/producto.md).

## Metodología

- Tres integrantes con dominios verticales: cada uno es dueño de la base de datos, la API, las pantallas y las pruebas de su dominio (ver [Arquitectura y tecnologías](Proyecto-Arquitectura-y-tecnologias)).
- Sprints de una semana, historias de usuario con criterios de aceptación, prioridad (MoSCoW) y estimación en story points.
- GitFlow: `feature/*` hacia `develop`, `release/*` hacia `main`, un tag por entrega ([`CONTRIBUTING.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/CONTRIBUTING.md)).
- Pull requests con CI verde y la revisión de un compañero.
- Decisiones registradas en [`docs/decisiones.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/docs/decisiones.md) y bitácora de cada sesión en [`docs/memory.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/docs/memory.md).
