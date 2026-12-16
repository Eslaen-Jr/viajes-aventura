# TAREAS — Planificación ágil (Scrum)

## Equipo y roles
Tablero Trello (seguimiento diario): https://trello.com/b/GhqvBFoJ/viajes-aventura-es3-poo-seguro

| Integrante | Rol | Módulo asignado |
|---|---|---|
| Rafael (Eslaen-Jr) | **Líder de Proyecto** / Scrum Master + Developer | A · Destinos y Paquetes + conexión a BD + integración (menú) |
| Muñoz (munozfran289-boop) | Developer | B · Usuarios, autenticación y seguridad |
| Jacky (jackybep) | Developer | C · Reservas e historial |

> El Líder de Proyecto coordina, gestiona reuniones de seguimiento, supervisa tareas y mantiene comunicación con el docente.

**Partes compartidas (todo el equipo):** requerimientos, esquema de BD, diagrama de clases, casos de uso (lidera Muñoz),
BPMN (paquetes: Rafael; reservas: Jacky), pruebas e informe.

## Product Backlog
Prioridad: Alta / Media / Baja. Estado: Pendiente / En curso / Hecho.

| ID | Historia de usuario | Prioridad | Responsable | Estado |
|---|---|---|---|---|
| HU-01 | Como administrador quiero registrar destinos para ofrecerlos en paquetes | Alta | Rafael | Pendiente |
| HU-02 | Como administrador quiero modificar y eliminar destinos | Alta | Rafael | Pendiente |
| HU-03 | Como usuario quiero listar los destinos disponibles | Alta | Rafael | Pendiente |
| HU-04 | Como administrador quiero crear paquetes combinando varios destinos con fechas y costos | Alta | Rafael | Pendiente |
| HU-05 | Como usuario quiero consultar la disponibilidad de paquetes | Media | Rafael | Pendiente |
| HU-06 | Como sistema quiero calcular el costo de un paquete según sus destinos | Alta | Rafael | Pendiente |
| HU-07 | Como cliente quiero registrarme en el sistema | Alta | Muñoz | Pendiente |
| HU-08 | Como cliente quiero iniciar sesión de forma segura | Alta | Muñoz | Pendiente |
| HU-09 | Como cliente quiero reservar un paquete turístico | Alta | Jacky | Pendiente |
| HU-10 | Como cliente quiero consultar mi historial de reservas | Media | Jacky | Pendiente |
| HU-11 | Como sistema quiero validar todos los datos ingresados | Alta | Muñoz | Pendiente |
| HU-12 | Como sistema quiero proteger credenciales y datos sensibles | Alta | Muñoz | Pendiente |

## Sprints
### Sprint 0 — Diseño (fechas: ____ a ____)
- [ ] Requerimientos funcionales y no funcionales (priorizados)
- [ ] Diagrama de casos de uso
- [ ] Diagrama de clases UML
- [ ] BPMN: flujo de reservas y gestión de paquetes
- [ ] Esquema de base de datos acordado
- [ ] Definir roles

### Sprint 1 — Núcleo (fechas: ____ a ____)
- [ ] Conexión SQLite y creación de tablas
- [ ] CRUD destinos y paquetes
- [ ] Registro y login de usuarios

### Sprint 2 — Reservas, seguridad e informe (fechas: ____ a ____)
- [ ] Reservas e historial
- [ ] Validaciones y revisión de seguridad
- [ ] Pruebas
- [ ] Informe técnico final y preparación de la defensa

## Avisos entre integrantes
Notas para coordinar cambios en partes compartidas (más reciente arriba).

- _(vacío)_
