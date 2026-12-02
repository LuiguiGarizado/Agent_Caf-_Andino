# Glosario — Café Andino

1. **RBAC (Role-Based Access Control):** Control de acceso basado en roles (`R_INGENIERIA`, `R_ANALISIS`, `R_GERENCIA`) jerarquizados bajo `SYSADMIN`.
2. **Dynamic Data Masking (`MASKING POLICY`):** Política de columna que oculta o transforma datos sensibles en consulta según el rol (ej. `MASCARA_CORREO`).
3. **Row Access Policy (`ROW ACCESS POLICY`):** Política de fila que restringe qué registros ve cada rol según una columna como `CIUDAD` (ej. `POLITICA_CIUDAD`).
4. **VARIANT:** Tipo de dato nativo de Snowflake para almacenar estructuras semiestructuradas como `JSON`.
5. **Virtual Warehouse:** Motor de cómputo en Snowflake (`WH_CARGA`, `WH_CONSULTA`) para ejecutar cargas y consultas.
6. **Clustering Key:** Agrupación física de microparticiones por columnas clave para mejorar el filtrado y reducir escaneo.
7. **Query Profile:** Vista detallada en Snowflake del plan de ejecución, particiones escaneadas y cuellos de botella de una consulta.
8. **Future Grants:** Reglas de permisos que aplican automáticamente a objetos futuros creados dentro de un esquema.
9. **Canal Omnicanal:** Integración de ventas físicas en CSV (Bogotá, Medellín, Cali) con pedidos digitales en JSON.
10. **Principio de Mínimo Privilegio:** Asignar solo los permisos estrictamente necesarios a cada rol y evitar `ACCOUNTADMIN` en el día a día.
11. **DATA_MASKING:** Técnica o mecanismo en Snowflake (implementado mediante `MASKING POLICY` / Dynamic Data Masking) para ocultar o transformar datos sensibles en consulta según el rol del usuario (por ejemplo, `MASCARA_CORREO` sobre `STAGING.CLIENTES.CORREO`).