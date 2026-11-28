# Uso de inteligencia artificial y validación

## Cómo se usó la IA

Usamos IA principalmente al comienzo del proyecto y en el modelamiento:

- **Punto de partida.** Con Claude (Anthropic) armamos el primer borrador del repositorio a partir del enunciado y del informe de Fase 1: estructura de carpetas, script SQL, generador de datos y una primera versión del PMV.
- **Modelamiento.** La usamos para revisar el MERE de Fase 1 contra los requerimientos. De ahí salió la necesidad de la relación EJERCE_EN para responder R8, y la discutimos antes de incorporarla. También nos ayudó a pasar el modelo a tablas y a decidir qué reglas controlar con CHECK, triggers o claves compuestas.
- **SQL y datos.** Pedimos propuestas para algunas consultas de R1–R12 y para el generador de datos, y las ajustamos al ejecutarlas.
- **Revisión con OpenCode.** Durante el desarrollo usamos OpenCode para revisar código, explicar consultas que no entendíamos del todo y encontrar errores.

Todo lo que propuso la IA se ejecutó y se comprobó antes de quedar en el proyecto.

## Cómo lo validamos

| Parte | Qué hicimos | Resultado |
|---|---|---|
| Base de datos | Ejecutar `sql/00_integral.sql` desde cero | 24 tablas, 28 FK, 12 UNIQUE, 35 CHECK y 8 triggers |
| Restricciones | 11 pruebas que deben fallar (`sql/05_pruebas.sql`) | Las 11 fallan con el error esperado |
| Datos | Conteos por tabla y revisión de fechas, FK y distribuciones | Dentro de los rangos del enunciado |
| R1–R12 | Ejecutar cada vista y procedimiento y revisar la interpretación con los datos | Resultados coherentes con las salidas |
| PMV | 13 pruebas automáticas y prueba manual con los tres roles | 13/13; cada rol ve solo lo que le corresponde |

## Errores de la IA que corregimos

1. Un CHECK sobre `rut_supervisor` daba el error 3823 de MySQL (columna con acción referencial); la regla se pasó a un trigger.
2. El primer poblamiento generaba 1.652 inscripciones, por sobre el rango del enunciado; se ajustó la tasa de llenado (quedaron 1.363).
3. Faker generaba nombres con género mezclado y un visitante con 38 excursiones; se corrigió la generación y la recurrencia.
4. Algunos proyectos de investigación tenían títulos sin sentido; se separaron los temas biológicos de los geológicos.
5. Una consulta con JOIN duplicaba filas al cruzar inscripciones y evaluaciones; se resolvió con subconsultas separadas.
6. Una interpretación de R1 no coincidía con la salida real; se reescribió con las cifras correctas.
