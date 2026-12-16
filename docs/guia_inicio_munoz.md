# Guía de inicio — Muñoz (Módulo A: Destinos y Paquetes turísticos)

Hola. Aquí tienes todo lo necesario para empezar a trabajar en tu parte por tu cuenta, con Claude Code.

- **Repositorio:** https://github.com/Eslaen-Jr/viajes-aventura
- **Tablero Trello:** https://trello.com/b/GhqvBFoJ/viajes-aventura-es3-poo-seguro (tus tarjetas tienen la etiqueta verde *Módulo A*)
- **Líder de Proyecto:** Rafael (Usuarios, autenticación y Reservas). Cualquier duda o bloqueo, avísale a él.
- **Jacky:** base de datos, diagrama de clases y estructura base. Tu módulo se construye sobre lo que ella entrega.

---

## Parte 1 — Preparar tu computador (solo la primera vez)

Abre **PowerShell** y ejecuta los comandos uno por uno.

1. Verifica que tengas Git y Python 3.12:
   ```powershell
   git --version
   python --version
   ```
   Si falta alguno: https://git-scm.com y https://www.python.org (en Python marca **"Add Python to PATH"**).

2. Configura tu nombre y correo en Git (usa el correo de tu cuenta de GitHub):
   ```powershell
   git config --global user.name "Tu Nombre"
   git config --global user.email "tu-correo-de-github@ejemplo.com"
   ```

3. Ve a la carpeta donde quieres el proyecto y clónalo **copiando la dirección exacta**:
   ```powershell
   cd $HOME\Documents
   git clone https://github.com/Eslaen-Jr/viajes-aventura.git
   cd viajes-aventura
   ```
   Si te pide iniciar sesión en GitHub, usa la cuenta **munozfran289-boop**.
   Comprueba con `dir` que ves `CLAUDE.md`, `TAREAS.md`, `app`, `docs`… Si la carpeta está vacía, clonaste otra dirección.

4. Prepara Python e instala las dependencias:
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
   Si `Activate.ps1` da error de "ejecución de scripts deshabilitada":
   `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y repite la activación.

5. Abre **Claude Code** y elige como carpeta de trabajo `viajes-aventura`.
   Claude lee `CLAUDE.md` automáticamente y ya conoce las reglas del equipo.

---

## Parte 2 — Primer mensaje para Claude Code

Copia y pega esto como primer mensaje en tu sesión de Claude Code:

```text
Soy Muñoz, integrante del equipo. Lee CLAUDE.md, TAREAS.md y docs/guia_inicio_munoz.md.
Mi módulo es el A: Destinos y Paquetes turísticos (HU-01 a HU-06) y el BPMN de gestión de paquetes.
Solo puedo modificar los archivos que TAREAS.md me asigna; la conexión a la BD, el esquema
y la estructura base son de Jacky.
Antes de escribir código, explícame qué clases y métodos vamos a crear y por qué,
para que yo pueda defenderlo después. Trabaja en una rama propia, no en main.
```

---

## Parte 3 — Tus tareas (en orden sugerido)

| # | Tarea | Archivo(s) | Tarjeta Trello |
|---|---|---|---|
| 1 | BPMN de gestión de paquetes y destinos (carriles Administrador / Sistema) | `docs/diagramas/` | Sprint 0 |
| 2 | Revisar con Jacky las clases `Destino` y `PaqueteTuristico` del diagrama y las tablas `destinos`, `paquetes`, `paquete_destino` | — (reunión) | Sprint 0 |
| 3 | CRUD de destinos: registrar, modificar, eliminar y listar | `app/modelos/destino.py`, `app/datos/repositorio_destinos.py` | HU-01/02/03 |
| 4 | Paquetes que combinan varios destinos, con fechas, cupos y costo | `app/modelos/paquete_turistico.py`, `app/datos/repositorio_paquetes.py` | HU-04 |
| 5 | Cálculo del costo del paquete según sus destinos (`calcular_costo_total`) | `app/servicios/servicio_paquetes.py` | HU-06 |
| 6 | Consultar disponibilidad (paquetes con cupos y fecha futura) | `app/servicios/servicio_paquetes.py` | HU-05 |

**Qué puedes hacer ya mismo:** la tarea 1 (BPMN), la 2, y diseñar/explicar con Claude la lógica del cálculo
de costos y de la disponibilidad.
Las tareas 3 a 6 se programan sobre la **conexión a la BD y la estructura base de Jacky**: cuando ella avise
que están en `main`, haz `git pull` y empieza.

**Reglas importantes de tu módulo:**
- Todas las consultas SQL con `?` (nunca f-strings ni concatenación).
- Validar: nombre de destino no vacío, costos > 0, fecha de fin posterior a la de inicio, al menos un destino
  por paquete, cupos >= 0. Usa las funciones de `app/servicios/validaciones.py` (las hace Rafael); si te falta
  alguna, pídesela en *Avisos entre integrantes* de `TAREAS.md`.
- Solo el **administrador** gestiona destinos y paquetes (el control de rol lo integra Rafael en el menú).

**Lo que otros necesitan de ti:**
- Rafael (Reservas) usará tu **método de disponibilidad** y tu **cálculo de costo** para crear reservas.
  Acuerden con él el nombre y los parámetros de esos métodos antes de programarlos.
- Si necesitas cambiar una tabla o una clase base, no lo hagas tú: pídeselo a Jacky en *Avisos entre integrantes*.

---

## Parte 4 — Rutina de cada sesión de trabajo

1. En Trello, mueve tu tarjeta a **En curso**.
2. Pídele a Claude (o hazlo tú):
   ```powershell
   git checkout main
   git pull
   git checkout -b munoz/nombre-de-la-tarea
   ```
3. Trabaja **solo en tus archivos**.
4. Al terminar, sube tu rama y abre un **Pull Request** en GitHub:
   ```powershell
   git push -u origin munoz/nombre-de-la-tarea
   ```
5. Mueve la tarjeta a **En revisión**. Otra persona del equipo revisa y fusiona; luego pasa a **Hecho**.
6. Anota en `BITACORA_IA.md` lo importante que te sugirió Claude: qué aceptaste, qué cambiaste o descartaste y por qué.

---

## Para tu defensa individual

Vas a tener que explicar sin ayuda:
- Cómo se relacionan `PaqueteTuristico` y `Destino` (un paquete agrupa varios destinos) y cómo se guarda esa
  relación en la BD (tabla intermedia `paquete_destino`).
- Cómo se calcula el costo de un paquete y por qué lo hiciste así.
- Cómo funciona cada operación del CRUD y qué pasa si se ingresan datos inválidos.
- Por qué las consultas SQL van con `?` (prevención de SQL injection).
- Qué te propuso la IA y qué decidiste tú (eso está en tu bitácora).

Pídele a Claude que te explique cada parte hasta que la entiendas; esa es tu nota individual (50%).
