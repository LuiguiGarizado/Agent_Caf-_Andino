# Contexto de Negocio — Café Andino

## Qué es Café Andino
**Café Andino** es una cadena colombiana dedicada a la comercialización de café de especialidad, bebidas preparadas y productos complementarios.

## Tiendas, Canales y Productos
- **Tiendas físicas (3 sedes):** **Bogotá**, **Medellín** y **Cali**. Cada tienda reporta sus ventas en archivos **CSV**.
- **Tienda online:** Canal digital de pedidos que envía la información en archivos **JSON**.
- **Productos:** Café de especialidad (grano/molido), bebidas calientes y frías, y repostería/complementos asociados a cada pedido.

## Objetivo Analítico del Gerente
El gerente necesita consultar de forma consolidada en **Snowflake** las ventas de las 3 tiendas físicas (CSV) y los pedidos de la tienda online (JSON), aplicando control de acceso por rol, protección de datos sensibles y segmentación por ciudad.

## Estructura en Snowflake (`CAFE_ANDINO`)
- **Base de datos:** `CAFE_ANDINO`
- **Esquemas:**
  - `RAW`: Ingesta inicial de CSV de tiendas y JSON (`VARIANT`) de la tienda online.
  - `STAGING`: Datos limpiados, tipados y gobernados (`CLIENTES`, `PEDIDOS_DETALLE`) con políticas de seguridad.
  - `ANALYTICS`: Tablas consolidadas y analíticas (`VENTAS_HISTORICO`, `PRUEBAS_ROLES`).
- **Warehouses:** `WH_CARGA` (ingesta y transformación) y `WH_CONSULTA` (consultas analíticas).