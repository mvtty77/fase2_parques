# MySQL Workbench en el PC

Cómo crear la base y reproducir las capturas del informe (secciones 5, 6 y 7) en **MySQL Workbench**. Todo lo necesario está en este repositorio.

## 1. Instalar (una vez)

1. Descargar **MySQL Installer** desde <https://dev.mysql.com/downloads/installer/> (Windows).
2. Elegir *Custom* e instalar **MySQL Server 8.x** y **MySQL Workbench 8.x**.
3. Al configurar el servidor: puerto **3306**, autenticación recomendada, y crear la contraseña de **root**. Anotarla.

## 2. Bajar el repositorio al PC

En GitHub: botón verde **Code → Download ZIP** y descomprimir (por ejemplo en el Escritorio).

## 3. Crear la base en Workbench

1. Abrir Workbench y entrar a la conexión **Local instance MySQL80** (127.0.0.1, puerto 3306, usuario root).
2. `File > Open SQL Script…` → `sql/00_integral.sql` → botón del rayo ⚡ (ejecutar todo).
3. En el panel *Schemas* pulsar el botón de refrescar: debe aparecer **parques_db** con 24 tablas, 6 vistas y 6 procedimientos (*Stored Procedures*).
4. (Solo si va a correr la app en el PC) abrir y ejecutar `sql/07_usuario_app_local.sql`: crea el usuario `parques_app` con la contraseña de `.env.example`.

## 4. Modelo relacional

El diagrama del informe (`docs/workbench/modelo_relacional_fase2.png`) se generó desde `sql/01_estructura.sql` y se verificó contra la base en Workbench: 24 tablas y 28 claves foráneas. En versiones de Workbench que incluyen `Database > Reverse Engineer…`, el mismo diagrama se obtiene marcando el esquema **parques_db** y sus 24 tablas.

## 5. Capturas R1–R12

1. Doble clic en **parques_db** (queda en negrita).
2. Abrir `sql/06_requerimientos_R1_R12.sql`: tiene una sentencia por requerimiento, en orden.
3. Cursor sobre la sentencia → **Ctrl+Enter** (ejecuta solo esa). La sentencia y la grilla *Result Grid* son lo que aparece en las capturas del informe.
4. Los resultados coinciden con `docs/evidencias/salidas_referencia_R1_R12.md`.

Capturas de la sección 6 del informe, desde `sql/05_pruebas.sql`:

| Captura | Qué ejecutar |
|---|---|
| Conteo por tabla | Bloque A, primer `SELECT` |
| Restricciones activas | Bloque B, pruebas B1, B3 y B4 (deben dar error; se ve en *Output*) |

## 6. Correr la aplicación en el PC (opcional)

Requiere Python 3.12 (marcar *Add python.exe to PATH* al instalar). En la carpeta del repositorio, con PowerShell:

```powershell
copy .env.example .env
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app/main.py
```

La app lee `.env` sola. Si en el paso 3.4 no se creó `parques_app`, edite `.env` y ponga `DB_USER=root` y su contraseña de root.

## Errores típicos

| Mensaje | Causa y solución |
|---|---|
| `No database selected` | Falta el doble clic en parques_db o `USE parques_db;` |
| `Access denied` | Contraseña o puerto equivocados (en el PC es 3306) |
| `Error Code: 1644 Período inválido` | Fecha inicio posterior a fecha término: el procedimiento lo valida a propósito |
| Resultado vacío | No hay excursiones en ese rango; los datos van de enero 2024 a diciembre 2026 |
| `Error Code: 2013 Lost connection` al ejecutar 00_integral | `Edit > Preferences > SQL Editor` → subir *DBMS connection read timeout* a 600 y repetir |
