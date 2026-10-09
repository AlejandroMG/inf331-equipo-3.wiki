# Proyecto: Supuestos y dependencias

## Supuestos

El enunciado deja abiertos varios aspectos del producto. Estos son los supuestos con los que trabajamos; cada uno está registrado como decisión en [`docs/decisiones.md`](https://github.com/AlejandroMG/inf331-equipo-3/blob/main/docs/decisiones.md).

| Tema | Supuesto | Decisión |
|---|---|---|
| Cuentas | Una misma cuenta puede reservar y publicar; se vuelve propietaria al publicar su primer espacio. El administrador es un rol aparte | P-02 |
| Tipos de espacio | Lista cerrada de 8 tipos que el administrador puede ampliar: sala de reuniones, oficina o cowork, estudio fotográfico o audiovisual, sala de ensayo, cocina equipada, cancha, salón de eventos y taller. Sin alojamiento | P-08 |
| Publicación | Solo se publica un espacio con tipo, descripción, capacidad, comuna, precio, al menos una foto y horario semanal. Si no, queda como borrador | P-18 |
| Ubicación | Región y comuna de una lista cerrada; dirección pública; el detalle (depto, oficina) es privado hasta tener una reserva confirmada. El mapa muestra una zona aproximada | P-09, P-19 |
| Eliminar | Un espacio con reservas no se elimina, se desactiva, para conservar el historial | P-20 |
| Reserva | Inmediata, sin aprobación del propietario: Pendiente (retiene el horario 30 min mientras se paga) → Pagada → Confirmada → Finalizada | P-05, P-06 |
| Unidad de arriendo | Por hora y/o por día según el espacio, en bloques de 1 hora con un mínimo de 1 hora | P-07 |
| Moneda y zona horaria | Pesos chilenos (CLP) sin decimales; fechas en UTC, mostradas en hora de Santiago | — |
| Alcance geográfico | Chile (regiones y comunas chilenas) | P-09 |
| Plataforma | Web responsive (escritorio y móvil); sin app nativa | — |
| Confianza | Sin verificación de identidad en la Entrega 1 | — |
| Pago | Stripe en modo test o simulación coherente del flujo de pago; sin pagos reales | P-12 (abierta) |

## Dependencias externas

| Dependencia | Uso | Riesgo y mitigación |
|---|---|---|
| Supabase Storage | Guardar las fotos | Si no está disponible, no se suben fotos. Está detrás de `StorageService`, con una implementación en disco local para desarrollo y pruebas |
| OpenStreetMap (teselas públicas) | Mapa del detalle y del formulario | Política de uso razonable, suficiente para el MVP; con tráfico real hay que cambiar a un proveedor propio |
| Stripe (modo test) | Pago de reservas (Entrega 2) | Sin dinero real; las pruebas simulan el webhook |
| Proveedor de IA | Descripción de espacios (Entrega 2) | Por definir ([P-15](https://github.com/AlejandroMG/inf331-equipo-3/issues/82)); queda detrás de una interfaz con un simulador para las pruebas |
| GitHub Actions | CI | Minutos gratuitos limitados |
| GitHub (issues y milestones) y Discord | Tablero del proyecto y comunicación del equipo, en lugar de JIRA y Slack | El tablero depende de las etiquetas y los milestones del repositorio; los avisos de Discord se configuran con la integración de GitHub |
| Docker | PostgreSQL de desarrollo y de test | Requisito para correr las pruebas de integración en local |

## Limitaciones técnicas

- **Node.js 24.9 o superior.** NestJS 12 se publica solo como ES Modules y Jest necesita Node 24.9+ para cargarlo. Con Node 22 el back compila, pero las pruebas no corren.
- **Base de datos para la integración.** Las pruebas de integración necesitan PostgreSQL (Docker en local, un servicio en el CI). Sin Docker solo corren las unitarias y las del front.
- **jsdom no calcula estilos.** Las pruebas del front no verifican contraste de color ni tamaños táctiles; esos se revisan a mano en un navegador.
- **Dependencia entre dominios.** Publicar un espacio exige el horario semanal (DI-01), que pertenece al dominio de reservas. Ya está integrado; cualquier cambio en el modelo del horario afecta el formulario de publicar y las reglas de publicación.
