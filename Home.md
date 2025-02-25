
# Documentación de Queries para Oracle EPM

Este documento proporciona las consultas SQL necesarias para extraer datos de las bases de datos en entornos de desarrollo (dev) y calidad (qa) en Google Cloud SQL con PostgreSQL. Estamos utilizando el esquema `epm`.

## Bases de Datos

| Nombre                    | ID                        |
|---------------------------|---------------------------|
| acpe-dev-uc-oracle-epm    | acpe-dev-uc-oracle-epm    |
| acpe-qa-uc-oracle-epm     | acpe-qa-uc-oracle-epm     |

## Esquema

Antes de ejecutar cualquier consulta, asegúrese de establecer el esquema a `epm`:

```sql
SET search_path TO epm;
```

## Integración: Jerarquia de Gestion

### Consulta Completa

Para obtener todos los registros de la tabla `jerarquia_gestion`:

```sql
SELECT * FROM jerarquia_gestion;
```

#### Resultado Ejemplo de la Consulta

| nom_vicepresidencia_gestion | des_direccion_gestion | cod_ceco_s4 | cod_cuenta_operativa_s4 | fec_proceso |
|-----------------------------|-----------------------|-------------|-------------------------|-------------|
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0627101010              |             |

### Consulta para la integración

Para obtener data de las columnas específicas `nom_vicepresidencia_gestion`, `des_direccion_gestion`, `cod_ceco_s4` y `cod_cuenta_operativa_s4`:

```sql
SET search_path TO epm;
SELECT 
    nom_vicepresidencia_gestion,
    des_direccion_gestion,
    cod_ceco_s4,
    cod_cuenta_operativa_s4
FROM jerarquia_gestion;
```

#### Resultado Ejemplo de la Consulta

| nom_vicepresidencia_gestion | des_direccion_gestion | cod_ceco_s4 | cod_cuenta_operativa_s4 |
|-----------------------------|-----------------------|-------------|-------------------------|
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0627101010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0631400040              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0621501010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0631120010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0659300040              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0625001010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0629101010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0659300100              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0631120020              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0627301010              |