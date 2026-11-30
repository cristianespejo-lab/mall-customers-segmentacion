# Diccionario de datos – dataset limpio (`data/processed/mall_customers_limpio.csv`)

| Variable | Tipo | Descripción | Valores |
|---|---|---|---|
| genero | category | Género del cliente | Femenino, Masculino |
| edad | int64 | Edad del cliente en años | 18 a 70 |
| educacion | category | Nivel educacional declarado | Doctorado, Enseñanza media, No informado, Postgrado, Sin estudios, Técnico, Universitario |
| estado_civil | category | Estado civil declarado | Casado/a, Divorciado/a, No informado, Soltero/a |
| ingreso_anual_kusd | int64 | Ingreso anual en miles de USD (autodeclarado) | 15 a 137 |
| puntaje_gasto | int64 | Índice de gasto asignado por el mall según historial de compra | 1 a 99 |
| outlier_ingreso | int64 | 1 si el ingreso supera el límite IQR, 0 si no | 0, 1 |
| grupo_edad | category | Tramo de edad creado a partir de 'edad' | 18-29, 30-44, 45-59, 60+ |
| id_seudonimo | str | Código seudónimo del cliente (reemplaza CustomerID) | 200 códigos únicos de 10 caracteres |

## Variables originales (data/raw)

| Original | Limpia | Cambio aplicado |
|---|---|---|
| CustomerID | id_seudonimo | Seudonimizado con SHA-256 + sal |
| Gender | genero | M/F → Masculino/Femenino |
| Age | edad | Sin cambios (validado 18-70) |
| `Education ` (con espacio) | educacion | Nombre corregido; Unknown → No informado; traducido |
| Marital Status | estado_civil | Unknown → No informado; traducido |
| Annual Income (k$) | ingreso_anual_kusd | Renombrada; 2 outliers marcados en outlier_ingreso |
| Spending Score (1-100) | puntaje_gasto | Renombrada (validado 1-99) |
| — | grupo_edad | Nueva variable: tramos 18-29, 30-44, 45-59, 60+ |
