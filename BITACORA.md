# Bitácora de cambios del proyecto

Registro de las decisiones y cambios realizados. Complementa el historial de commits de Git (`git log`).

| Fecha | Versión | Etapa CRISP-DM | Cambio realizado | Motivo |
|---|---|---|---|---|
| 2026-11-09 | v0.1 | Business Understanding | Informe de propuesta (Semana 3): problema, objetivos SMART, alcance, factibilidad y riesgos | Definir el proyecto antes de trabajar los datos |
| 2026-11-30 | v0.2 | Data Understanding | Estructura de carpetas, README, `.gitignore` y `requirements.txt` | Organizar el proyecto y evitar subir credenciales |
| 2026-11-30 | v0.3 | Data Understanding | Se versiona `Mall Customers.xlsx` sin cambios en `data/raw` | Conservar el dato original para reproducir el análisis |
| 2026-11-30 | v0.4 | Data Understanding | Diagnóstico: 0 nulos, 41 "Unknown", 0 duplicados, columna `Education ` con espacio, 2 outliers de ingreso | Medir la calidad antes de limpiar |
| 2026-11-30 | v0.5 | Data Preparation | Normalización de nombres y textos, Unknown → "No informado", seudonimización del ID, `grupo_edad`, marca de outliers, codificación y escalamiento | Dejar un dataset consistente y apto para K-Means |
| 2026-11-30 | v0.6 | Data Preparation | 8 validaciones automáticas (`assert`) y exportación a `data/processed` | Asegurar la consistencia final |
| 2026-11-30 | v0.7 | EDA | Correlaciones, tablas por grupo, 4 gráficos y diccionario de datos | Encontrar patrones para segmentar clientes |
| 2026-11-30 | v0.8 | Gestión | Se publica el repositorio en GitHub y se actualiza su URL en el notebook y el README | Permitir abrir el notebook en Colab y reproducir el análisis |

## Hallazgo del dataset
El archivo del AVA trae 7 variables (incluye `Education` y `Marital Status`), dos más que las 5 consideradas en la
propuesta de la Semana 3. Se decidió usarlas solo para describir los segmentos, no para formarlos.
