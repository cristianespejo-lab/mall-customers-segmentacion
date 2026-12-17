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
| 2026-12-03 | v0.9 | EDA / Data Preparation | Correcciones según retroalimentación docente: (1) interpretación de la correlación corregida: r ≈ 0 indica ausencia de asociación lineal, no independencia; (2) se distinguen 41 valores 'Unknown' de 39 clientes afectados; (3) se agrega correlación de Spearman junto a Pearson; (4) análisis de sensibilidad StandardScaler vs RobustScaler con K-Means (K = 2 a 10) | Fortalecer la justificación metodológica antes de validar los segmentos |
| 2026-12-11 | v1.0 | Evaluation / Deployment | Notebook S8_visualizacion_estrategica: ajuste menor del gráfico ingreso vs. gasto para Data Storytelling (destaca 37 clientes 'Activar' y 37 'Retener'); informe de evaluación de resultados, riesgos e impacto (Semana 8) | Comunicar los resultados a la Gerencia de Marketing y apoyar la decisión de un piloto de campañas segmentadas |
| 2026-12-17 | v1.1 | Modeling / Evaluation | EFT: notebook S9_consolidacion_segmentacion (K = 6 final, perfiles Activar y Retener, estabilidad por remuestreo bootstrap con 200 muestras: ARI medio 0,924 con K = 6 vs 0,798 con K = 5) y 3 figuras nuevas; se delimita la recomendación sobre distribución de tiendas | Integrar la retroalimentación de la Sumativa 3 y consolidar el proyecto para la defensa final |

## Hallazgo del dataset
El archivo del AVA trae 7 variables (incluye `Education` y `Marital Status`), dos más que las 5 consideradas en la
propuesta de la Semana 3. Se decidió usarlas solo para describir los segmentos, no para formarlos.

## Resultado del análisis de sensibilidad (v0.9)
Con StandardScaler y RobustScaler el mejor K es el mismo (K = 6, silueta 0,428) y los segmentos coinciden casi por completo
(ARI = 0,977; solo 2 de 200 clientes cambian de segmento). Por lo tanto, mantener los 2 outliers de ingreso no altera la segmentación.
