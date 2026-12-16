# TAREAS — Planificación ágil (Scrum)

## Equipo y roles
Tablero Trello (seguimiento diario): https://trello.com/b/GhqvBFoJ/viajes-aventura-es3-poo-seguro

| Integrante | Rol | Responsabilidad |
|---|---|---|
| Rafael (Eslaen-Jr) | **Líder de Proyecto** / Scrum Master + Developer | Módulo B · Usuarios, autenticación y Reservas (+ integración del menú y entrega) |
| Muñoz (munozfran289-boop) | Developer | Módulo A · Destinos y Paquetes turísticos |
| Jacky (jackybep) | Developer | Capa de base de datos (conexión y esquema), diagrama de clases y estructura base |

> El Líder de Proyecto coordina, gestiona reuniones de seguimiento, supervisa tareas y mantiene comunicación con el docente.

**Archivos de cada integrante:**
- **Muñoz:** `app/modelos/destino.py`, `app/modelos/paquete_turistico.py`, `app/datos/repositorio_destinos.py`,
  `app/datos/repositorio_paquetes.py`, `app/servicios/servicio_paquetes.py`
- **Rafael:** `app/modelos/usuario.py`, `app/modelos/reserva.py`, `app/datos/repositorio_usuarios.py`,
  `app/datos/repositorio_reservas.py`, `app/servicios/servicio_autenticacion.py`, `app/servicios/servicio_reservas.py`,
  `app/servicios/validaciones.py`, `app/ui/`
- **Jacky:** `app/datos/conexion.py` (esquema de tablas), esqueleto inicial de `app/modelos/`, `main.py`,
  diagrama de clases en `docs/diagramas/`

**Orden de trabajo:** Jacky entrega primero el diagrama de clases, el esquema de BD y la estructura base;
Muñoz y Rafael construyen su módulo encima. Si alguien necesita cambiar el esquema o una clase base, lo pide
en *Avisos entre integrantes* y Jacky lo aplica.

**Partes compartidas (todo el equipo):** requerimientos, casos de uso, BPMN (paquetes: Muñoz; reservas: Rafael),
pruebas e informe.

## Product Backlog
Prioridad: Alta / Media / Baja. Estado: Pendiente / En curso / Hecho.

| ID | Historia de usuario | Prioridad | Responsable | Estado |
|---|---|---|---|---|
| HU-01 | Como administrador quiero registrar destinos para ofrecerlos en paquetes | Alta | Muñoz | Pendiente |
| HU-02 | Como administrador quiero modificar y eliminar destinos | Alta | Muñoz | Pendiente |
| HU-03 | Como usuario quiero listar los destinos disponibles | Alta | Muñoz | Pendiente |
| HU-04 | Como administrador quiero crear paquetes combinando varios destinos con fechas y costos | Alta | Muñoz | Pendiente |
| HU-05 | Como usuario quiero consultar la disponibilidad de paquetes | Media | Muñoz | Pendiente |
| HU-06 | Como sistema quiero calcular el costo de un paquete según sus destinos | Alta | Muñoz | Pendiente |
| HU-07 | Como cliente quiero registrarme en el sistema | Alta | Rafael | Pendiente |
| HU-08 | Como cliente quiero iniciar sesión de forma segura | Alta | Rafael | Pendiente |
| HU-09 | Como cliente quiero reservar un paquete turístico | Alta | Rafael | Pendiente |
| HU-10 | Como cliente quiero consultar mi historial de reservas | Media | Rafael | Pendiente |
| HU-11 | Como sistema quiero validar todos los datos ingresados | Alta | Rafael | Pendiente |
| HU-12 | Como sistema quiero proteger credenciales y datos sensibles | Alta | Rafael | Pendiente |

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

- **2026-12-16 — Muñoz (Módulo A) → Jacky (esquema de BD): propuesta de tablas para destinos y paquetes**
  - `destinos` (id, nombre, pais, descripcion, costo INTEGER en pesos)
  - `paquetes` (id, nombre, fecha_inicio, fecha_fin, cupos_disponibles)
  - `paquete_destino` (id_paquete → paquetes.id, id_destino → destinos.id): tabla intermedia muchos a muchos
  - **→ Rafael (Reservas):** los cupos quedan en `paquetes.cupos_disponibles`; reservar debería descontarlos. ¿Te sirve así?
  - No se podrá eliminar un destino que esté en algún paquete (claves foráneas).
  - Jacky: si estás de acuerdo, ¿las agregas en `app/datos/conexion.py`? Si prefieres otros nombres o columnas, avísame y adapto mi módulo.
