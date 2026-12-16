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

### 2026-12-16 · Rafael → Jacky: revisión del diagrama de clases (`Diagrama-viajes-intermedia.drawio`)
Buena base: las 4 clases del enunciado, atributos privados, tipos y la tabla intermedia `PaqueteDestino`
con clave compuesta. En la página 2, el dinero en `int` CLP (sin errores de redondeo de `float`) y
`hash_contrasena: bytes` para bcrypt están bien. Antes de programar, corregir:

1. **Unificar las dos páginas.** No coinciden:

   | Clase | Página 1 | Página 2 |
   |---|---|---|
   | Usuario | tiene `apellido`, falta `hash_contrasena` | tiene `hash_contrasena`, falta `apellido` |
   | Destino | `nombreDestino`, `costoDestino: float` | `nombre`, `costo_clp: int` |
   | Reserva | `totalReserva: float` | `total_clp: int` |
   | PaqueteTuristico | `obtenerCupo()` | `obtenerCupos()` |

   Propuesta: usar la página 2 como base y agregarle `apellido`.
2. **Atributos que faltan:**
   - `Usuario.rol` (cliente / administrador): sin él no se puede limitar la gestión de destinos y paquetes al admin.
   - `Reserva.cantidad_personas` y `Reserva.estado`: sin la cantidad no se descuentan cupos ni se calcula el total.
     En la página 1 además falta `id_usuario` (no queda registrado quién reservó).
   - `PaqueteTuristico.nombre`: si no, en la lista de paquetes solo se ve un número.
3. **La página 1 contradice la relación N a N:** `PaqueteTuristico.destino: str` (un solo destino como texto) y
   `Reserva.paquete: str`. Deben ser una colección de destinos / una referencia al paquete (`id_paquete`).
4. **Faltan métodos de negocio** (en la defensa preguntan dónde está la lógica):
   `PaqueteTuristico.calcular_costo_total() -> int` (requisito explícito del enunciado),
   `tiene_cupos(cantidad) -> bool`, `descontar_cupos(cantidad)`, `Usuario.es_administrador() -> bool`.
5. **Nombres:** los setters dicen `set obtenerX(...)` ("obtener" es *get*; debería ser `establecer_x`), y se usa
   camelCase cuando la regla del proyecto es `snake_case`. Como en Python usamos `@property`, se pueden quitar
   getters/setters del diagrama y anotar que los atributos se exponen como propiedades. Los constructores no
   llevan `: void` y deberían mostrar sus parámetros, ej. `Usuario(nombre, apellido, correo, hash_contrasena, rol)`.

**Propuesta corregida:**
```
Usuario:          id_usuario, nombre, apellido, correo (único), hash_contrasena: bytes, rol: str
                  + es_administrador(): bool
Destino:          id_destino, nombre, descripcion, costo_clp: int
PaqueteTuristico: id_paquete, nombre, fecha_inicio, fecha_fin, cupos: int, destinos: list[Destino]
                  + agregar_destino(d), calcular_costo_total(): int,
                    tiene_cupos(cantidad): bool, descontar_cupos(cantidad)
Reserva:          id_reserva, id_usuario, id_paquete, fecha_reserva, cantidad_personas: int,
                  total_clp: int, estado: str
PaqueteDestino:   id_paquete, id_destino   (solo en la página 2, modelo de BD)
```
En la página 1 (dominio), dibujar paquete–destino como **agregación** (PaqueteTuristico ◇— Destino,
0..\* a 1..\*) y dejar `PaqueteDestino` solo en la página 2 (tablas). Así se distingue el modelo de objetos
del modelo de datos.

**Siguiente paso (Jacky):** aplicar los cambios y subir el `.drawio` (y un `.png` exportado) a `docs/diagramas/`
en una rama `jacky/diagrama-clases` con Pull Request, para que quede registrado como su aporte.
Si no está de acuerdo con algún punto, responder aquí debajo.
