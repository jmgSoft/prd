# PRD-001: TurnoApp — App mobile para gestionar reservas en negocios de servicios

## Contexto y Problema

Los pequeños negocios (peluquerías, estudios de yoga, entrenadores personales) coordinan turnos por WhatsApp o teléfono. Eso genera falta de visibilidad del calendario, cancelaciones sin aviso que dejan huecos y tiempo del prestador dedicado a responder mensajes en lugar de trabajar.

**Persona 1 — Prestador de servicio**
*"Quiero saber qué tengo para mañana sin revisar tres conversaciones de WhatsApp."*
Peluquero, instructora de yoga, masajista o entrenador personal. 30–50 años, trabaja solo o con una persona más. Necesita ver su agenda clara y no perder tiempo coordinando.

**Persona 2 — Cliente final**
*"Quiero sacar turno sin tener que esperar que me respondan."*
Usuario de los servicios de la Persona 1. Prefiere autogestión sobre llamar o esperar respuesta. Necesita ver disponibilidad real y confirmar en el momento.

## Objetivos

- Que el prestador reemplace WhatsApp por la app para gestionar turnos: ≥ 80% de las reservas nuevas a través de la app al mes 2.
- Que el cliente pueda reservar sin intervención del prestador: flujo completo sin ningún intercambio de mensajes.
- Reducir cancelaciones sin aviso: tasa de cancelación con aviso previo ≥ 70% al mes 3.

## Requerimientos Funcionales

- RF-01: El sistema debe permitir al prestador crear un perfil con nombre del negocio, rubro y foto.
- RF-02: El sistema debe permitir al prestador agregar servicios con nombre, duración en minutos y precio opcional.
- RF-03: El sistema debe permitir al prestador editar y eliminar servicios existentes.
- RF-04: El sistema debe permitir al prestador configurar su disponibilidad semanal indicando días y rangos horarios.
- RF-05: El sistema debe permitir al prestador bloquear fechas u horarios específicos como no disponibles.
- RF-06: El sistema debe mostrar al cliente los horarios disponibles del prestador en tiempo real.
- RF-07: El sistema debe permitir al cliente seleccionar un servicio, una fecha y un horario disponible.
- RF-08: El sistema debe solicitar al cliente nombre y número de teléfono para completar la reserva.
- RF-09: El sistema debe enviar una confirmación al cliente una vez registrada la reserva.
- RF-10: El sistema debe permitir al cliente cancelar un turno hasta 2 horas antes del horario reservado.
- RF-11: El sistema debe mostrar al prestador una vista de calendario con todos los turnos del día y la semana.
- RF-12: El sistema debe notificar al prestador cuando se registre una nueva reserva.
- RF-13: El sistema debe permitir al prestador cancelar un turno existente.
- RF-14: El sistema debe permitir al prestador marcar un turno como completado.

## Requerimientos No Funcionales

- RNF-01: La pantalla de horarios disponibles debe cargar en < 2 s p95 con conexión 4G.
- RNF-02: El sistema debe tener uptime ≥ 99.5% mensual.
- RNF-03: La app debe verse bien en Android e iOS .
- RNF-04: El cliente debe poder completar una reserva en ≤ 4 pasos desde el link del negocio.

## Criterios de Aceptación

- AC-01 (RF-04): Dado que el prestador configuró disponibilidad de lunes a viernes de 9:00 a 18:00, cuando un cliente accede al link el martes a las 10:00, entonces ve slots disponibles en ese rango y ninguno fuera de él.
- AC-02 (RF-05): Dado que el prestador bloqueó el jueves 10/07 completo, cuando un cliente intenta reservar ese día, entonces no aparece ningún horario disponible para esa fecha.
- AC-03 (RF-06): Dado que un turno de las 14:00 ya está reservado, cuando otro cliente accede al link, entonces ese horario no aparece como disponible.
- AC-04 (RF-09): Dado que un cliente completó una reserva, cuando el sistema la registra, entonces el cliente recibe una confirmación con fecha, hora y nombre del servicio en menos de 30 segundos.
- AC-05 (RF-10): Dado que faltan menos de 2 horas para el turno, cuando el cliente intenta cancelarlo desde la app, entonces el sistema rechaza la cancelación y muestra un mensaje indicando que el plazo venció.
- AC-06 (RF-12): Dado que un cliente reservó un turno, cuando la reserva queda confirmada, entonces el prestador recibe una notificación push en menos de 60 segundos.
- AC-07 (RF-15): Dado que el prestador comparte su link público, cuando un usuario anónimo lo abre, entonces ve el perfil del negocio y los servicios disponibles sin necesidad de registrarse.
- AC-08 (RNF-01): Dado que el cliente accede al link con conexión 4G, cuando solicita ver disponibilidad, entonces la pantalla carga completamente en menos de 2 segundos en el percentil 95 de las mediciones.

## Fuera de Alcance

- Pagos online.
- Múltiples prestadores o empleados por negocio.
- Recordatorios automáticos por WhatsApp o SMS.
- Reportes o estadísticas.
- Integración con calendarios externos.

## Riesgos y Dependencias

- Riesgo: los prestadores no adoptan la app por inercia al WhatsApp → mitigación: onboarding en < 5 minutos y link para compartir.
- Riesgo: competidores con más recursos atacan el mismo segmento → mitigación: foco en simplicidad extrema y soporte.
