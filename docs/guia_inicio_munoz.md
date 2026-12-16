# Guía de inicio — Muñoz (Módulo B: Usuarios, autenticación y seguridad)

Hola. Aquí tienes todo lo necesario para empezar a trabajar en tu parte por tu cuenta, con Claude Code.

- **Repositorio:** https://github.com/Eslaen-Jr/viajes-aventura
- **Tablero Trello:** https://trello.com/b/GhqvBFoJ/viajes-aventura-es3-poo-seguro (tus tarjetas tienen la etiqueta amarilla *Módulo B*)
- **Líder de Proyecto:** Rafael. Cualquier duda o bloqueo, avísale a él.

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

4. Prepara Python e instala bcrypt:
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
Mi módulo es el B: Usuarios, autenticación y seguridad (HU-07, HU-08, HU-11, HU-12)
y además lidero el diagrama de casos de uso.
Antes de escribir código, explícame qué clases y archivos vamos a crear y por qué,
para que yo pueda defenderlo después. Trabaja en una rama propia, no en main.
```

---

## Parte 3 — Tus tareas (en orden sugerido)

| # | Tarea | Archivo(s) | Tarjeta Trello |
|---|---|---|---|
| 1 | Diagrama de casos de uso (actores Cliente y Administrador) | `docs/diagramas/` | Sprint 0 |
| 2 | Clase `Usuario` (nombre, email, hash de contraseña, rol cliente/administrador) | `app/modelos/usuario.py` | HU-07 |
| 3 | Funciones de validación reutilizables (texto, email, números, fechas, opciones) | `app/servicios/validaciones.py` | HU-11 |
| 4 | Registro de usuarios (email único, contraseña con largo mínimo, hash bcrypt) | `app/datos/repositorio_usuarios.py` | HU-07 |
| 5 | Inicio de sesión seguro (`bcrypt.checkpw`, `getpass`, mensaje de error genérico) | `app/servicios/servicio_autenticacion.py` | HU-08 |
| 6 | Revisión de seguridad de todo el proyecto (SQL parametrizado, roles, datos sensibles) | todo el repo (solo revisar y reportar) | HU-12 |

**Puedes empezar YA con las tareas 1, 2, 3 y 5** sin esperar a nadie.
La tarea 4 necesita la conexión a la BD (`app/datos/conexion.py`), que hace Rafael en el Sprint 1.
Mientras tanto, acuerden en el equipo las columnas de la tabla `usuarios`.

**Lo que otros necesitan de ti:**
- Jacky (Reservas) necesita saber **qué usuario inició sesión** para guardar sus reservas: tu servicio de
  autenticación debe devolver el objeto `Usuario` autenticado.
- Rafael y Jacky usarán tus funciones de `validaciones.py`: cuando estén listas, avísalo en
  *Avisos entre integrantes* de `TAREAS.md`.

---

## Parte 4 — Rutina de cada sesión de trabajo

1. En Trello, mueve tu tarjeta a **En curso**.
2. Pídele a Claude (o hazlo tú):
   ```powershell
   git checkout main
   git pull
   git checkout -b munoz/nombre-de-la-tarea
   ```
3. Trabaja **solo en tus archivos**. Si necesitas cambiar algo compartido (conexión, esquema de BD,
   modelos de otros), no lo cambies: escríbelo en *Avisos entre integrantes* de `TAREAS.md` y avisa a Rafael.
4. Al terminar, sube tu rama y abre un **Pull Request** en GitHub:
   ```powershell
   git push -u origin munoz/nombre-de-la-tarea
   ```
5. Mueve la tarjeta a **En revisión**. Otra integrante revisa y fusiona; luego pasa a **Hecho**.
6. Anota en `BITACORA_IA.md` lo importante que te sugirió Claude: qué aceptaste, qué cambiaste o descartaste y por qué.

---

## Para tu defensa individual

Vas a tener que explicar sin ayuda:
- Por qué las contraseñas se guardan con **bcrypt** (hash con sal, lento a propósito) y no en texto plano.
- Por qué el mensaje de login es genérico ("usuario o contraseña incorrectos").
- Por qué las consultas SQL van con `?` (prevención de SQL injection).
- Qué validaciones hiciste y qué pasa si el usuario ingresa datos inválidos.
- Qué te propuso la IA y qué decidiste tú (eso está en tu bitácora).

Pídele a Claude que te explique cada parte hasta que la entiendas; esa es tu nota individual (50%).
