<img width="2170" height="1291" alt="image" src="https://github.com/user-attachments/assets/b524cad9-fb2c-4ed6-a4e4-0deacb6d90a3" /># Segmentación de clientes de un centro comercial

Proyecto de la asignatura **Diseño y Gestión de Proyectos de Datos** (Duoc UC).
Autor: Cristian Espejo Quezada.

Repositorio: https://github.com/cristianespejo-lab/mall-customers-segmentacion

Abrir en Colab: https://colab.research.google.com/github/cristianespejo-lab/mall-customers-segmentacion/blob/main/notebooks/S9_consolidacion_segmentacion.ipynb

## Problema de negocio
El área de Marketing de un centro comercial no conoce los grupos naturales de clientes que existen
según su perfil y su comportamiento de gasto. Por eso sus campañas son masivas e iguales para todos.
El proyecto busca identificar segmentos de clientes para personalizar campañas (metodología CRISP-DM).

## Fuente de datos
- `Mall Customers.xlsx`: 200 clientes y 7 variables (encuesta voluntaria y tarjeta de fidelización).
- Origen: AVA de la asignatura y Kaggle (simtoor/mall-customers).
- La copia original se guarda sin cambios en `data/raw`.

## Estructura del repositorio
```
data/raw/          datos originales (no se modifican)
data/processed/    datos limpios generados por el notebook
notebooks/         notebooks de preparación y EDA (S6), visualización estratégica (S8) y consolidación final (S9)
docs/              diccionario de datos
reports/figures/   gráficos usados en el informe
BITACORA.md        registro de cambios del proyecto
```

## Cómo reproducir
1. Abrir `notebooks/S9_consolidacion_segmentacion.ipynb` en Google Colab o Jupyter.
2. Ejecutar todas las celdas en orden (la primera celda clona el repositorio si se usa Colab).
3. Se generan los archivos de `data/processed`, `docs` y `reports/figures`.

## Buenas prácticas aplicadas
- Datos crudos y procesados separados; el original nunca se sobrescribe.
- Identificador del cliente seudonimizado; no se suben credenciales (`.gitignore`).
- Cambios registrados con commits de Git y en `BITACORA.md`.
- Análisis de sensibilidad del escalamiento (StandardScaler vs RobustScaler) en la sección 8b del notebook.

## Semana 8: evaluación y comunicación de resultados
`notebooks/S8_visualizacion_estrategica.ipynb` reutiliza el dataset limpio (sin análisis nuevos) y genera `reports/figures/fig5_storytelling_oportunidad.png`, la visualización principal del informe de la Semana 8.

## Semana 9 (EFT): consolidación
`notebooks/S9_consolidacion_segmentacion.ipynb` define el modelo final (K-Means, K = 6), los perfiles **Activar** (33 clientes) y **Retener** (39 clientes) y mide la estabilidad por remuestreo bootstrap (200 muestras). La estabilidad frente a poblaciones nuevas no está probada y se validará con los datos del piloto.
