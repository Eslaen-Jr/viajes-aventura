# CLAUDE.md — Reglas del proyecto Viajes Aventura

Este archivo lo leen los agentes de IA (Claude Code) de los integrantes del equipo (3 personas).
Varios agentes trabajan sobre este mismo repositorio desde computadores distintos: este archivo,
`TAREAS.md` y el historial de git son la única forma que tienen de coordinarse.

Una integrante usa ChatGPT, que no lee este archivo: sus reglas están en `INSTRUCCIONES_IA.md`.
**Si se cambia una regla aquí, actualizar también `INSTRUCCIONES_IA.md`** para que ambas IAs sigan lo mismo.

## Contexto
- Evaluación: ES3, Unidad 4, Programación Orientada a Objeto Seguro (INACAP). Enunciado: `docs/TI3V21_U4_ES.pdf`.
- Se evalúa: requerimientos, UML/BPMN, planificación ágil, código Python con persistencia, acceso seguro
  y **uso crítico de IA**. Cada integrante defiende individualmente su aporte, así que debe entender
  todo el código de su módulo.

## Reglas para los agentes
1. **Al iniciar una sesión:** ejecutar `git pull` y leer `TAREAS.md` para ver qué tiene asignado cada persona.
2. **Solo modificar archivos del módulo asignado** a la persona con la que trabajas. Si hace falta cambiar
   algo compartido (modelos base, `app/datos/conexion.py`, esquema de BD), anotarlo en la sección
   *Avisos entre integrantes* de `TAREAS.md` en lugar de cambiarlo directamente.
3. **Ramas:** trabajar en una rama propia (`rafael/<tema>` o `<nombre>/<tema>`), nunca directo en `main`.
   Los cambios entran a `main` mediante Pull Request revisado por la otra integrante.
4. **Commits pequeños** y con mensaje en español que diga qué se hizo (ej. `Agrega CRUD de destinos`).
5. **Bitácora de IA:** cuando la IA proponga código o una decisión técnica relevante, registrar en
   `BITACORA_IA.md` qué se sugirió, qué se aceptó/modificó/descartó y por qué.
6. **Explicar, no solo generar:** el código debe ser entendible por la estudiante. Preferir soluciones
   simples y comentadas en las partes no obvias por sobre trucos avanzados.
7. Al terminar una tarea, actualizar su estado en `TAREAS.md`.

## Convenciones técnicas
- **Python 3.12**, solo librería estándar + `bcrypt` (ver `requirements.txt`). Nuevas dependencias:
  solo desde PyPI oficial y acordadas por el equipo.
- **Persistencia:** SQLite con el módulo estándar `sqlite3`. Archivo `viajes_aventura.db` (no se sube a git).
- **Consultas SQL siempre parametrizadas** (`?`), nunca con f-strings ni concatenación (prevención de SQL injection).
- **Contraseñas:** hash con `bcrypt` (`hashpw` / `checkpw`). Nunca guardar ni imprimir contraseñas en texto plano.
- **Validar toda entrada del usuario** (tipos, rangos, fechas, campos vacíos) antes de usarla.
- **Nombres en español**, estilo PEP 8: clases `PascalCase` (`PaqueteTuristico`), métodos y variables
  `snake_case` (`calcular_costo_total`), constantes `MAYUSCULAS`.
- Atributos encapsulados (prefijo `_`) con `@property` cuando corresponda.
- Type hints en firmas de métodos y docstring breve en cada clase.

## Arquitectura (capas)
| Carpeta | Responsabilidad |
|---|---|
| `app/modelos/` | Clases del dominio, sin SQL ni `input()`/`print()` |
| `app/datos/` | Conexión a BD y repositorios (CRUD), una clase repositorio por entidad |
| `app/servicios/` | Reglas de negocio: cálculo de costos, autenticación, reservas |
| `app/ui/` | Menús de consola; solo llama a servicios |
| `main.py` | Inicializa la BD y lanza el menú |

El diagrama de clases UML (`docs/diagramas/`) es la referencia: si el código cambia una clase, actualizar el diagrama.
