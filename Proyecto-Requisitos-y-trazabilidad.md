# Proyecto: Requisitos y trazabilidad

Cada requisito del enunciado (tema 1) con las historias que lo cubren, su estado en la Entrega 1 y dónde están sus pruebas. Los IDs enlazan a los issues del backlog.

Estado: ✅ cumplido · 🟡 parcial · ⏳ planificado para la Entrega 2 o 3.

## CRUD de la Entrega 1 (espacios)

| Caso de uso | Historias | Estado | Pruebas |
|---|---|---|---|
| Listar espacios | [BU-01](https://github.com/AlejandroMG/inf331-equipo-3/issues/27) | ✅ | `catalog.e2e-spec.ts`, `CatalogPage.test.tsx` |
| Buscar un espacio | [BU-03](https://github.com/AlejandroMG/inf331-equipo-3/issues/29), [BU-04](https://github.com/AlejandroMG/inf331-equipo-3/issues/30) | ✅ | `catalog-filters.e2e-spec.ts`, `catalog-sort.e2e-spec.ts` |
| Ver el detalle (con imagen) | [BU-02](https://github.com/AlejandroMG/inf331-equipo-3/issues/28) | ✅ | `catalog.e2e-spec.ts`, `SpaceDetailPage.test.tsx` |
| Agregar un espacio | [ES-02](https://github.com/AlejandroMG/inf331-equipo-3/issues/21), [ES-03](https://github.com/AlejandroMG/inf331-equipo-3/issues/22), [ES-04](https://github.com/AlejandroMG/inf331-equipo-3/issues/23) | ✅ Se crea como borrador y se publica cuando tiene los 7 datos obligatorios, incluido el horario semanal ([DI-01](https://github.com/AlejandroMG/inf331-equipo-3/issues/35)) | `spaces.e2e-spec.ts`, `photos.e2e-spec.ts`, `publication.e2e-spec.ts`, `PublishSpacePage.test.tsx` |
| Editar un espacio | [ES-05](https://github.com/AlejandroMG/inf331-equipo-3/issues/24), [ES-06](https://github.com/AlejandroMG/inf331-equipo-3/issues/25) | ✅ | `space-edit-bookings.e2e-spec.ts`, `my-spaces.e2e-spec.ts` |
| Eliminar un espacio | [ES-08](https://github.com/AlejandroMG/inf331-equipo-3/issues/116) | ✅ | `space-delete.e2e-spec.ts`, `space-removal.service.spec.ts`, `OwnerSpacesPage.test.tsx` |

## Requisitos del sistema

| Requisito | Historias | Estado |
|---|---|---|
| Registro e inicio de sesión | CU-01, CU-02 | ✅ |
| Distinguir quien publica de quien reserva | CU-03, CU-04 | ✅ Roles `USER` y `ADMIN`; la cuenta se marca como propietaria al publicar |
| Publicar espacios con nombre, descripción, tipo, fotos, precios, ubicación y reglas | ES-01 a ES-03 | ✅ |
| Editar, activar y desactivar publicaciones | ES-05, ES-06 | ✅ |
| Catálogo | BU-01 | ✅ |
| Búsqueda, orden y filtros por tipo, precio, ubicación y capacidad | BU-03, BU-04 | ✅ |
| Filtro por disponibilidad | BU-05 | ⏳ |
| Detalle del espacio | BU-02, ES-07 (mapa) | ✅ |
| Gestión de disponibilidad | DI-01, DI-02 | 🟡 Horario semanal del espacio (DI-01) ✅; el servicio que calcula la disponibilidad (DI-02) ⏳ |
| Creación y gestión de reservas | RE-01 a RE-04 | ⏳ El modelo y la restricción contra reservas cruzadas existen en la BD |
| Pago con Stripe o simulado | PA-01, PA-02 | ⏳ |
| Estados de la reserva | RE-01 | ✅ Pendiente, Pagada, Confirmada, Finalizada, Cancelada y Expirada, con sus transiciones permitidas y su registro de cambios |
| Panel del propietario | PN-01, PN-02, PN-04 | ✅ Mis espacios, reservas y métricas |
| Panel del arrendatario | PN-03, BU-07, BU-08 | 🟡 Historial de búsquedas y favoritos; faltan sus reservas y pagos |
| IA en al menos una funcionalidad | IA-01, IA-02 | ⏳ |
| Validaciones de negocio | ES-04, P-18, P-20, RE-03 | ✅ Publicaciones incompletas, espacios con reservas; 🟡 conflictos de agenda en la BD |
| Diseño responsive | QA-02 | ✅ Revisado a 375 px y en escritorio |
| Persistencia en base de datos | F-03, F-04 | ✅ PostgreSQL + Prisma |
| Administración básica | AD-01, AD-02 | 🟡 Moderación de espacios y tipos; falta la de usuarios |
