# Decisiones Tomadas — Café Andino

| Parte / Tema | Decisión | Por qué y Para qué |
| :--- | :--- | :--- |
| **Ingesta CSV + JSON** | Cargar CSV y JSON (`VARIANT`) en `RAW`, transformar en `STAGING` y consolidar en `ANALYTICS`. | **Por qué:** Mezclan datos tabulares y semiestructurados. **Para qué:** Evitar pérdidas de datos y unificar la consulta del gerente en Snowflake. |
| **Roles (Parte 1)** | Crear `R_INGENIERIA`, `R_ANALISIS` y `R_GERENCIA` bajo `SYSADMIN`. | **Por qué:** Separar responsabilidades sin usar `ACCOUNTADMIN` a diario. **Para qué:** Aplicar mínimo privilegio por perfil. |
| **Permisos y Future Grants (Parte 2)** | Asignar accesos por esquema y warehouse (`WH_CARGA` / `WH_CONSULTA`) más `FUTURE GRANTS`. | **Por qué:** Los objetos nuevos se crean con el tiempo. **Para qué:** Mantener el control de acceso sin reconfigurar cada tabla. |
| **Pruebas de Roles (Parte 3)** | Clonar `RAW.CLIENTES` en `STAGING.CLIENTES` y registrar pruebas válidas/denegadas en `ANALYTICS.PRUEBAS_ROLES`. | **Por qué:** Hay que comprobar la teoría contra el motor. **Para qué:** Validar permisos efectivos y denegaciones reales. |
| **Enmascaramiento (Parte 4)** | Aplicar `MASCARA_CORREO` en `STAGING.CLIENTES.CORREO`. | **Por qué:** El correo es dato sensible. **Para qué:** Mostrar completo a ingeniería, dominio a análisis y asteriscos a otros roles. |
| **Filtro por Ciudad (Parte 5)** | Aplicar `POLITICA_CIUDAD` en `STAGING.CLIENTES` y `STAGING.PEDIDOS_DETALLE` (`Bogotá` para `R_ANALISIS`). | **Por qué:** Restringir visibilidad regional. **Para qué:** Evitar fugas de datos de otras ciudades en consultas analíticas. |
| **Auditoría y Límites (Partes 6–9)** | Auditar con `SHOW GRANTS` y `POLICY_REFERENCES`; prohibir SQL directo y cambios de seguridad sin aprobación humana. | **Por qué:** Las recomendaciones de IA pueden fallar o excederse. **Para qué:** Garantizar seguridad, trazabilidad y verificación real en Snowflake. |