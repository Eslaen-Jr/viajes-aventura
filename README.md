# Viajes Aventura — Sistema de gestión para agencia de viajes

Proyecto de la Evaluación Sumativa 3 (Unidad 4) de **Programación Orientada a Objeto Seguro (TI3V21)**, INACAP.
El enunciado completo está en [docs/TI3V21_U4_ES.pdf](docs/TI3V21_U4_ES.pdf).

## Funcionalidades
- Gestión de destinos (CRUD)
- Gestión de paquetes turísticos (varios destinos, fechas, costos, disponibilidad)
- Registro e inicio de sesión de usuarios
- Reservas de paquetes con historial
- Persistencia en base de datos SQLite
- Contraseñas protegidas con `bcrypt`

## Cómo ejecutar
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

## Estructura
```
app/
  modelos/     Clases del dominio (Destino, Paquete, Usuario, Reserva...)
  datos/       Conexión a la BD y repositorios (acceso a datos / CRUD)
  servicios/   Lógica de negocio (cálculo de costos, autenticación, reservas)
  ui/          Menús de consola
docs/
  diagramas/   UML y BPMN (imágenes / archivos fuente)
  informe/     Informe técnico grupal
tests/         Pruebas
main.py        Punto de entrada
```

## Coordinación del equipo
- **Tablero Trello:** https://trello.com/b/GhqvBFoJ/viajes-aventura-es3-poo-seguro
- **Líder de Proyecto:** Rafael
- [CLAUDE.md](CLAUDE.md): convenciones del proyecto (lo leen también los agentes de IA)
- [TAREAS.md](TAREAS.md): roles, backlog y sprints
- [BITACORA_IA.md](BITACORA_IA.md): registro del uso crítico de IA
- [INSTRUCCIONES_IA.md](INSTRUCCIONES_IA.md): prompt con las reglas del proyecto para pegar en ChatGPT
