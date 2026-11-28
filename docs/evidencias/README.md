# Evidencias de respaldo

Salidas obtenidas al ejecutar el proyecto (MySQL 8.0.46, Python 3.12, Streamlit 1.67) sobre la base construida con `sql/00_integral.sql`. Las capturas de MySQL Workbench, del PMV y de Docker están incluidas en el informe (`docs/Informe_Fase2.docx`).

| Archivo | Qué demuestra |
|---|---|
| `evidencia_01_script_integral.txt` | Reconstrucción desde cero: 24 tablas, 6 vistas, 6 procedimientos, 8 triggers, 28 FK, 12 UNIQUE y 35 CHECK |
| `evidencia_02_generacion_datos.txt` | Conteos del generador y regeneración idéntica (datos reproducibles) |
| `evidencia_04_pruebas_sql.txt` | `sql/05_pruebas.sql` completo: conteos, 11 pruebas negativas con su error y R1–R12 |
| `evidencia_05_pytest.txt` | 13/13 pruebas automáticas del PMV |
| `codespace_pruebas_sql.txt`, `codespace_pytest.txt` | Las mismas pruebas ejecutadas en el Codespace |
| `salidas_referencia_R1_R12.md` | Salida completa de cada requerimiento |
