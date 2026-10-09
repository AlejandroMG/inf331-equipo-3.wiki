# Proyecto: Evidencias

## Pruebas automatizadas

- Último CI de la rama de release de la Entrega 1, con todo en verde: [GitHub Actions](https://github.com/AlejandroMG/inf331-equipo-3/actions/runs/37988185115). Incluye 343 pruebas unitarias del back, 454 de integración de la API y 641 del front.
- Historial del CI: [Actions](https://github.com/AlejandroMG/inf331-equipo-3/actions/workflows/ci.yml).
- Resultados y cobertura por suite: [Estrategia de pruebas](Proyecto-Estrategia-de-pruebas#resultados-entrega-1).

Ejemplo de prueba de integración (ES-08, `rentsmart-back/test/space-delete.e2e-spec.ts`):

```ts
it('no elimina un espacio con reservas, aunque estén canceladas, y sugiere desactivarlo', async () => {
  const id = await publishedSpace();
  await addBooking(id, 'CANCELLED');

  const res = await del(id).expect(409);

  expect((res.body as { message: string }).message).toMatch(/desactívalo/);
  expect(await prisma.space.findUnique({ where: { id } })).not.toBeNull();
});
```

Ejemplo de prueba del front con React Testing Library y MSW (`rentsmart-front/src/features/owner/OwnerSpacesPage.test.tsx`):

```tsx
it('al confirmar lo quita de la lista, actualiza los contadores y avisa', async () => {
  const deleted = serveDeletes()
  await openPanel([summary(), summary({ id: 's2', name: 'Estudio Luz' })])

  await userEvent.click(screen.getByRole('button', { name: 'Eliminar Sala Alameda' }))
  await userEvent.click(within(screen.getByRole('dialog')).getByRole('button', { name: 'Eliminar' }))

  await waitFor(() => expect(screen.queryByRole('heading', { level: 3, name: 'Sala Alameda' })).not.toBeInTheDocument())
  expect(deleted).toEqual(['s1'])
  expect(await screen.findByText('«Sala Alameda» se eliminó.')).toBeInTheDocument()
})
```

## Pull requests de la Entrega 1

| Área | PRs |
|---|---|
| Base del proyecto, CI y convenciones | [#85](https://github.com/AlejandroMG/inf331-equipo-3/pull/85), [#86](https://github.com/AlejandroMG/inf331-equipo-3/pull/86), [#87](https://github.com/AlejandroMG/inf331-equipo-3/pull/87), [#89](https://github.com/AlejandroMG/inf331-equipo-3/pull/89), [#90](https://github.com/AlejandroMG/inf331-equipo-3/pull/90), [#91](https://github.com/AlejandroMG/inf331-equipo-3/pull/91), [#92](https://github.com/AlejandroMG/inf331-equipo-3/pull/92) |
| Cuentas y roles | [#93](https://github.com/AlejandroMG/inf331-equipo-3/pull/93), [#94](https://github.com/AlejandroMG/inf331-equipo-3/pull/94), [#104](https://github.com/AlejandroMG/inf331-equipo-3/pull/104) |
| CRUD de espacios | [#97](https://github.com/AlejandroMG/inf331-equipo-3/pull/97), [#98](https://github.com/AlejandroMG/inf331-equipo-3/pull/98), [#99](https://github.com/AlejandroMG/inf331-equipo-3/pull/99), [#105](https://github.com/AlejandroMG/inf331-equipo-3/pull/105), [#106](https://github.com/AlejandroMG/inf331-equipo-3/pull/106), [#107](https://github.com/AlejandroMG/inf331-equipo-3/pull/107), [#118](https://github.com/AlejandroMG/inf331-equipo-3/pull/118) (ES-08) |
| Catálogo y búsqueda | [#96](https://github.com/AlejandroMG/inf331-equipo-3/pull/96), [#100](https://github.com/AlejandroMG/inf331-equipo-3/pull/100), [#101](https://github.com/AlejandroMG/inf331-equipo-3/pull/101), [#102](https://github.com/AlejandroMG/inf331-equipo-3/pull/102), [#108](https://github.com/AlejandroMG/inf331-equipo-3/pull/108), [#109](https://github.com/AlejandroMG/inf331-equipo-3/pull/109), [#110](https://github.com/AlejandroMG/inf331-equipo-3/pull/110) |
| Paneles y administración | [#111](https://github.com/AlejandroMG/inf331-equipo-3/pull/111), [#112](https://github.com/AlejandroMG/inf331-equipo-3/pull/112), [#113](https://github.com/AlejandroMG/inf331-equipo-3/pull/113), [#114](https://github.com/AlejandroMG/inf331-equipo-3/pull/114) |
| Accesibilidad | [#103](https://github.com/AlejandroMG/inf331-equipo-3/pull/103) |

## Gestión del proyecto

- Backlog con historias, criterios de aceptación, prioridad y estimación: [issues](https://github.com/AlejandroMG/inf331-equipo-3/issues) y [milestones](https://github.com/AlejandroMG/inf331-equipo-3/milestones).
- Bitácora de cada sesión de trabajo con el porqué de las decisiones: [`docs/memory.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/docs/memory.md).
- Herramientas: GitHub (código, issues, milestones, etiquetas y pull requests) y Discord para la comunicación. **Usamos GitHub en lugar de JIRA** para el tablero, y Discord en lugar de Slack, que el enunciado permite. Así el backlog queda junto al código y cada pull request cierra su historia.

### Backlog en GitHub

Cada historia es un issue con su épica, responsable, sprint, prioridad (`debe`, `debería`, `podría`), estimación en puntos, criterios de aceptación y definición de terminado. Las etiquetas indican responsable, épica y prioridad, y los milestones agrupan los sprints.

**Historias de un integrante, con etiquetas y sprint**

![Backlog en GitHub](images/11-github-backlog-historias.png)

**Una historia con sus criterios de aceptación, definición de terminado, estimación y el pull request que la cierra**

![Historia con criterios de aceptación](images/12-github-historia-criterios.png)

### Integración de GitHub con Discord

El repositorio avisa en Discord cada pull request, revisión y push a las ramas principales.

![Avisos de GitHub en Discord: revisión y cierre del PR 124](images/13-discord-pr-124.png)

![Avisos de GitHub en Discord: merge del PR 123](images/14-discord-merge-pr-123.png)

![Avisos de GitHub en Discord: PR 117 y 118 en develop](images/15-discord-pr-117-118.png)

## Capturas de la aplicación

Capturas tomadas el 9 de octubre de 2026 sobre la aplicación corriendo en local, con los datos de prueba (seed).

### Escritorio

**Catálogo con todos los espacios, tipos y filtros**

![Catálogo](images/01-catalogo.png)

**Búsqueda por texto y orden por precio**

![Búsqueda y orden](images/02-catalogo-busqueda-orden.png)

**Detalle con foto, reglas, horario y mapa con la zona aproximada**

![Detalle del espacio](images/03-detalle-galeria-mapa.png)

**Publicar un espacio: formulario por pasos y lista de lo necesario para publicar**

![Publicar un espacio](images/04-publicar-espacio.png)

**Panel «Mis espacios» del propietario**

![Mis espacios](images/05-mis-espacios.png)

**Eliminar un espacio, con confirmación**

![Confirmar eliminar](images/06-mis-espacios-eliminar.png)

**Administración de espacios (bloquear con motivo)**

![Administración](images/07-admin-espacios.png)

### Móvil (375 px)

| Catálogo | Detalle |
|---|---|
| ![Catálogo en móvil](images/08-movil-catalogo.png) | ![Detalle en móvil](images/09-movil-detalle.png) |
