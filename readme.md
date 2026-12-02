
# Café Andino — Plataforma de Datos en Snowflake, Gobernanza Multiagente y MCP

Repositorio del proyecto **Café Andino**: arquitectura de gobernanza para un equipo de agentes de IA sobre **Snowflake** (`CAFE_ANDINO`) junto con un servidor **MCP (Model Context Protocol)** local en **modo solo lectura**, compatible con **Windows** y **Linux**.

---

## 1. Contexto del Proyecto

**Café Andino** es una cadena colombiana de café de especialidad, bebidas y repostería que integra ventas de:

- **Tiendas físicas (CSV):** Bogotá, Medellín y Cali (`data/ventas_*.csv`).
- **Tienda online (JSON):** Pedidos semiestructurados (`data/pedidos_*.json`).
- **Clientes:** Maestro de clientes (`data/clientes.csv`).

### Arquitectura en Snowflake (`CAFE_ANDINO`)

- **Esquemas:**
  - `RAW`: Ingesta inicial de CSV y JSON (`VARIANT`).
  - `STAGING`: Datos limpiados y gobernados (`CLIENTES`, `PEDIDOS_DETALLE`) con políticas `MASCARA_CORREO` y `POLITICA_CIUDAD`.
  - `ANALYTICS`: Tablas consolidadas y auditoría de accesos (`VENTAS_HISTORICO`, `PRUEBAS_ROLES`).
- **Virtual Warehouses:** `WH_CARGA` (ingesta/transformación) y `WH_CONSULTA` (consultas analíticas).
- **Roles RBAC (bajo `SYSADMIN`):** `R_INGENIERIA`, `R_ANALISIS` y `R_GERENCIA`.

---

## 2. Estructura del Repositorio

```text
cafe_andino_agentes/
├── AGENTS.md                 # Instrucciones globales, formato de respuesta y límites obligatorios
├── agentes/                  # Fichas de roles del equipo multiagente
│   ├── agente_cordinador.md
│   ├── agente_sql.md
│   ├── agente_calidad.md
│   ├── agente_rendimiento.md
│   └── agente_seguridad.md
├── contexto/                 # Reglas de negocio, decisiones técnicas y glosario
│   ├── negocio.md
│   ├── decisiones.md
│   └── glosario.md
├── gobernanza/               # Control humano, matriz de tareas y bitácora verificada
│   ├── autonomia.md
│   ├── bitacora.md
│   └── matriz_tareas.md
├── data/                     # Datasets de prueba (incluyen anomalías intencionales de calidad)
│   ├── clientes.csv
│   ├── ventas_1.csv .. ventas_3.csv
│   └── pedidos_1.json .. pedidos_3.json
├── pyproject.toml            # Dependencias Python fijadas para Windows y Linux
├── uv.lock                   # Lockfile reproducible
├── .python-version           # Versión de Python fijada (3.12)
├── .env.example              # Plantilla de variables de entorno (sin secretos)
├── .editorconfig             # Codificación UTF-8 y saltos de línea LF
├── .gitattributes            # Normalización de finales de línea LF en Git
└── .gitignore                # Excluye .venv/, .env y mcp_config.json
```

---

## 3. Compatibilidad Windows y Linux

Para trabajar sin fricciones entre Windows y Linux:

- **`AGENTS.md` en minúsculas:** Linux distingue mayúsculas/minúsculas y Antigravity descubre automáticamente `AGENTS.md`.
- **Saltos de línea `LF` y `UTF-8`:** Controlados mediante `.editorconfig` y `.gitattributes`.
- **Entorno Python reproducible con `uv`:**
  - `pyproject.toml`, `uv.lock` y `.python-version` (`3.12`) se comparten en el repositorio.
  - `.venv/` se ignora en Git; cada sistema operativo crea su propio entorno ejecutando `uv sync`.
  - Versiones clave fijadas por compatibilidad en Windows y Linux:
    - Python `3.12` (evita compilar `snowflake-connector-python` desde código fuente en Windows).
    - `mcp-snowflake-server>=0.4.0`
    - `pyopenssl>=24.0.0,<25.0.0` (compatibilidad con `cryptography`).
    - `setuptools<82` (mantiene `pkg_resources` requerido por `snowflake-snowpark`).
    - `mcp>=1.0.0,<2.0.0` (compatible con `@server.list_resources()` de `mcp-snowflake-server 0.4.0`).

---

## 4. Instalación y Ejecución Paso a Paso

### Requisitos previos

- Cuenta en Snowflake con `CAFE_ANDINO` (o cuenta de prueba).
- [`uv`](https://docs.astral.sh/uv/) instalado.

### Paso 1: Instalar `uv` (si no lo tienes en la máquina)

**Windows (PowerShell):**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Linux (Bash):**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

*(Reinicia la terminal después de instalar para que cargue el `PATH`).*

### Paso 2: Crear el entorno e instalar dependencias

Dentro de `cafe_andino_agentes/`:

```bash
uv sync
```

Comandos útiles para verificar el estado de las dependencias:

```bash
uv sync --check     # Confirma que .venv coincide con pyproject.toml y uv.lock
uv pip check        # Verifica que no haya conflictos entre paquetes instalados
uv lock --check     # Confirma que uv.lock está al día
uv run mcp_snowflake_server --help
```

### Paso 3: Configurar credenciales locales (`.env`)

1. Copia la plantilla `.env.example` a `.env` (nunca subas `.env` a Git):
   - **Windows (PowerShell):** `Copy-Item .env.example .env`
   - **Linux (Bash):** `cp .env.example .env`
2. Si necesitas verificar tu identificador de cuenta y roles en **Snowsight**, ejecuta:
   ```sql
   SELECT
     CURRENT_ORGANIZATION_NAME() || '-' || CURRENT_ACCOUNT_NAME() AS SNOWFLAKE_ACCOUNT,
     CURRENT_USER() AS SNOWFLAKE_USER,
     CURRENT_AVAILABLE_ROLES() AS ROLES_DISPONIBLES;
   ```
3. Completa `.env` con tus datos reales (sin guion inicial en `SNOWFLAKE_ACCOUNT`):
   ```env
   SNOWFLAKE_ACCOUNT=TU_ORG-TU_CUENTA
   SNOWFLAKE_USER=TU_USUARIO
   SNOWFLAKE_PASSWORD=TU_CONTRASEÑA
   SNOWFLAKE_ROLE=R_ANALISIS
   SNOWFLAKE_WAREHOUSE=WH_CONSULTA
   SNOWFLAKE_DATABASE=CAFE_ANDINO
   SNOWFLAKE_SCHEMA=STAGING
   ```

### Paso 4: Probar conexión directa a Snowflake desde terminal

**Windows (PowerShell):**

```powershell
uv run --env-file .env python -c "import os, snowflake.connector; c = snowflake.connector.connect(account=os.environ['SNOWFLAKE_ACCOUNT'], user=os.environ['SNOWFLAKE_USER'], password=os.environ['SNOWFLAKE_PASSWORD'], role=os.environ['SNOWFLAKE_ROLE'], warehouse=os.environ['SNOWFLAKE_WAREHOUSE'], database=os.environ['SNOWFLAKE_DATABASE'], schema=os.environ['SNOWFLAKE_SCHEMA']); print(c.cursor().execute('SELECT CURRENT_ROLE(), CURRENT_DATABASE(), CURRENT_WAREHOUSE()').fetchone())"
```

**Linux (Bash):**

```bash
uv run --env-file .env python -c 'import os, snowflake.connector; c = snowflake.connector.connect(account=os.environ["SNOWFLAKE_ACCOUNT"], user=os.environ["SNOWFLAKE_USER"], password=os.environ["SNOWFLAKE_PASSWORD"], role=os.environ["SNOWFLAKE_ROLE"], warehouse=os.environ["SNOWFLAKE_WAREHOUSE"], database=os.environ["SNOWFLAKE_DATABASE"], schema=os.environ["SNOWFLAKE_SCHEMA"]); print(c.cursor().execute("SELECT CURRENT_ROLE(), CURRENT_DATABASE(), CURRENT_WAREHOUSE()").fetchone())'
```

Salida esperada: `('R_ANALISIS', 'CAFE_ANDINO', 'WH_CONSULTA')`.

---

## 5. Configuración del Servidor MCP en Antigravity (Solo Lectura)

El archivo `mcp_config.json` es **global por máquina** (no va dentro del repositorio):

- **Windows:** `%USERPROFILE%\.gemini\config\mcp_config.json`
- **Linux:** `~/.gemini/config/mcp_config.json`

### Ejemplo para Windows

*(Verifica la ruta exacta de `uv.exe` con `(Get-Command uv).Source`)*:

```json
{
  "mcpServers": {
    "snowflake-cafe-andino": {
      "command": "C:/Users/Usuario/.local/bin/uv.exe",
      "args": [
        "run",
        "--project",
        "C:/Users/Usuario/Downloads/Diagramas/Proyecto/Snowflake/cafe_andino_agentes",
        "--env-file",
        "C:/Users/Usuario/Downloads/Diagramas/Proyecto/Snowflake/cafe_andino_agentes/.env",
        "mcp_snowflake_server"
      ]
    }
  }
}
```

### Ejemplo para Linux

*(Verifica la ruta de `uv` con `which uv`)*:

```json
{
  "mcpServers": {
    "snowflake-cafe-andino": {
      "command": "uv",
      "args": [
        "run",
        "--project",
        "/ruta/a/cafe_andino_agentes",
        "--env-file",
        "/ruta/a/cafe_andino_agentes/.env",
        "mcp_snowflake_server"
      ]
    }
  }
}
```

> **Seguridad:** No se incluye `--allow_write`, por lo que el servidor bloquea automáticamente `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `GRANT` y `REVOKE`.

### Cómo verificar en Antigravity

1. Abre **Customizations > Installed > MCP Servers** en la barra lateral izquierda (o recarga/reinicia Antigravity si acabas de editar `mcp_config.json`).
2. Confirma que **`snowflake-cafe-andino`** aparece activo con sus 6 herramientas habilitadas:
   - `list_databases`
   - `list_schemas`
   - `list_tables`
   - `describe_table`
   - `read_query`
   - `append_insight`
3. Abre una conversación en el proyecto y prueba consultas en lenguaje natural, por ejemplo:
   - *"Lista los esquemas y tablas de `CAFE_ANDINO`."*
   - *"Consulta `SELECT CURRENT_ROLE(), CORREO, CIUDAD FROM CAFE_ANDINO.STAGING.CLIENTES;`."*
   - *"Cambia temporalmente a `R_INGENIERIA` con `USE ROLE R_INGENIERIA` y compara qué ves frente a `R_ANALISIS`."*

---

## 6. Gobernanza y Flujo de Aprobación Humana

El proyecto combina dos barreras de seguridad (documental en `AGENTS.md` / `gobernanza/autonomia.md` y técnica en el MCP):

1. **Lo que el agente hace por MCP (solo lectura):** Inspeccionar esquemas/tablas, auditar permisos (`SHOW GRANTS`, `POLICY_REFERENCES`), verificar conteos, analizar datos de `data/` y proponer SQL comentado en 4 bloques (*Diagnóstico*, *Propuesta Técnica*, *Justificación*, *Verificación*).
2. **Lo que requiere aprobación y ejecución humana en Snowsight:** Todo cambio real en Snowflake (`DDL`, `DML`, `GRANT`/`REVOKE`, `MASKING POLICY`, `ROW ACCESS POLICY` y cambio de tamaño de warehouses). El agente propone el SQL, una persona lo revisa y ejecuta en Snowsight, y luego el agente lo verifica por MCP.
3. **Lo que se aprueba en el chat:** Decisiones ante reglas de negocio ambiguas y cambios en la documentación local del repositorio.
