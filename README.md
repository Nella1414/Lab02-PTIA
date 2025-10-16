
# Laboratorio 2 — PTIA

Repositorio de soporte para el Lab 2 del curso PTIA (2025-2). Contiene un cuaderno de Jupyter con el análisis y el conjunto de datos utilizado durante la práctica.

## Contenido

- `DT_PTIA_2025_2.ipynb`: Cuaderno de Jupyter con el enunciado, código y análisis realizado en el laboratorio.
- `NPHA-doctor-visits.csv`: Conjunto de datos usado en el cuaderno.

## Objetivo

Este repositorio tiene como objetivo centralizar los materiales del laboratorio: el notebook con la práctica guiada y el dataset necesario para reproducir los ejercicios.

## Requisitos

Para abrir y ejecutar el cuaderno es recomendable tener instalado lo siguiente:

- Python 3.8+ (o distribución compatible)
- Jupyter Notebook o JupyterLab
- Paquetes habituales de análisis de datos: pandas, numpy, matplotlib, seaborn, scikit-learn (según las necesidades del notebook)

Puedes instalar las dependencias mínimas con pip si lo deseas:

```powershell
python -m pip install --upgrade pip
pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn
```

Nota: Ajusta la lista de paquetes si el cuaderno requiere otras dependencias específicas.

## Cómo usar

1. Abre una terminal en la carpeta del repositorio (por ejemplo, en Windows PowerShell):

```powershell
cd "c:\Users\maria\Desktop\a\9_Semestre\PTIA\Lab2\Lab02-PTIA"
```

2. Inicia Jupyter Lab o Notebook:

```powershell
jupyter lab
# o
jupyter notebook
```

3. En el navegador, abre `DT_PTIA_2025_2.ipynb` y ejecuta las celdas en orden. El dataset `NPHA-doctor-visits.csv` ya está en el mismo directorio, por lo que el cuaderno debería poder cargarlo con una ruta relativa.

Ejemplo de cómo cargar el CSV desde el notebook con pandas:

```python
import pandas as pd
df = pd.read_csv('NPHA-doctor-visits.csv')
df.head()
```

## Estructura recomendada del notebook

El cuaderno contiene las siguientes secciones:

- Introducción y objetivo
- Carga y descripción del dataset
- Limpieza y preprocesamiento
- Análisis exploratorio de datos (visualizaciones, tablas)
- Modelado / experimentos (si aplica)
- Conclusiones y observaciones


## Autor y contacto

Repositorio preparado para la práctica de laboratorio del curso PTIA — semestre 2025-2.

By. Marianella Polo y Tomás Panqueva
