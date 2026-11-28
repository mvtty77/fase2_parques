# Matriz de responsabilidades · Grupo 1 · Caso 1

Cada entregable tiene un responsable principal. La columna «Colabora» registra solo el apoyo que consta en las bitácoras individuales (documento *Bitácoras individuales · Fase 2*). Es la misma matriz de la sección 10 del informe.

| Etapa / actividad | Responsable principal | Colabora | Evidencia en el repositorio |
|---|---|---|---|
| Revisión y corrección del MERE y de las reglas de negocio | Carlos Vasconcellos | Matias Lagos, Gaspar Galaz, Esteban Gonzales, Francisca Perez | `docs/mere/correcciones_mere.md`, `docs/mere/MERE_corregido.png` |
| Modelo relacional final | Gaspar Galaz | — | `docs/workbench/modelo_relacional_fase2.png` |
| Implementación DDL y triggers | Gaspar Galaz | Carlos Vasconcellos (triggers) | `sql/01_estructura.sql` |
| Poblamiento y calidad de datos | Esteban Gonzales | Francisca Perez (revisión de conteos) | `scripts/generar_datos.py`, `sql/02_datos.sql`, bloque A de `sql/05_pruebas.sql` |
| Requerimientos R1–R3 | Matias Lagos | — | `sql/03_vistas.sql`, `sql/04_procedimientos.sql` |
| Requerimientos R4–R6 | Francisca Perez | — | `sql/03_vistas.sql`, `sql/04_procedimientos.sql` |
| Requerimientos R7–R9 | Carlos Vasconcellos | — | `sql/03_vistas.sql`, `sql/04_procedimientos.sql` |
| Requerimientos R10–R12 | Esteban Gonzales | — | `sql/04_procedimientos.sql` |
| PMV: formulario transaccional | Matias Lagos | — | `app/negocio.py` (`inscribir_visitante`, `registrar_asistencia`), página Inscripciones |
| PMV: CRUD de parques y especies | Gaspar Galaz | — | `app/negocio.py` (CRUD), página Parques y especies |
| PMV: usuarios y roles | Esteban Gonzales | Carlos Vasconcellos (revisión de los 3 roles) | `app/seguridad.py`, página Usuarios |
| PMV: dashboard | Francisca Perez | — | `app/negocio.py` (`dash_*`), página Indicadores |
| Repositorio y entorno Codespace | Matias Lagos | — | `.devcontainer/` |
| Integración, script integral y pruebas (pytest) | Carlos Vasconcellos | Esteban Gonzales (`sql/00_integral.sql`) | `tests/test_negocio.py`, `sql/00_integral.sql` |
| Docker y despliegue | Matias Lagos | Gaspar Galaz (puerto 3307, README) | `Dockerfile`, `docker-compose.yml`, `README.md` |
| Informe y evidencias | Francisca Perez | Matias Lagos (capturas), Esteban Gonzales (interpretaciones R10–R12) | Informe Fase 2, `docs/evidencias/` |
| Presentación y defensa | Francisca Perez | Todos | Presentación Fase 2, `docs/defensa.md` |

## Resumen por integrante

| Integrante | Responsable principal de | Colabora en | Horas |
|---|---|---|---|
| Carlos Vasconcellos | Corrección del MERE · R7–R9 · integración y pruebas | DDL (triggers), usuarios y roles | 23 |
| Matias Lagos | R1–R3 · formulario transaccional · repositorio y Codespace · Docker | MERE, informe (capturas) | 25 |
| Esteban Gonzales | Poblamiento · R10–R12 · usuarios y roles | MERE, script integral, informe | 24 |
| Gaspar Galaz | Modelo relacional · DDL · CRUD | MERE, Docker | 22 |
| Francisca Perez | R4–R6 · dashboard · informe · presentación | MERE (reglas), poblamiento (revisión) | 25 |
