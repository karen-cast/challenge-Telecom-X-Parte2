# challenge-Telecom-X-Parte2
Challenge Telecom X Parte 2. Prediciendo la evasión de clientes. Ahora se van a construir modelos predictivos que ayudarán a la empresa Telecom X a anticiparse a la evasión de clientes.

# 🚀 Telecom X: Predicción de cancelacion Churn

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/pandas-1.3+-brightgreen.svg)](https://pandas.pydata.org/)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.5%2B-orange)

Este repositorio contiene el desarrollo completo de un modelo predictivo para la reducción de la evasión de clientes (*churn*) en la empresa Telecom X. El proyecto abarca desde la limpieza de datos (EDA/ETL) hasta el entrenamiento de modelos de clasificación avanzada, con un enfoque en la interpretabilidad y la aplicación estratégica de los resultados.

## 📌 Objetivo del Proyecto
Desarrollar modelos predictivos capaces de prever qué clientes tienen mayor probabilidad de cancelar sus servicios.

## 🛠️ Tecnologías Utilizadas
- **Python 3.8+**
- **Pandas / NumPy:** Manipulación y limpieza de datos.
- **Scikit-Learn:** Construcción de pipelines, preprocesamiento (One-Hot Encoding), modelado predictivo (Logistic Regression, Random Forest) y evaluación (métricas, matrices de confusión).
- **Matplotlib / Seaborn:** Visualización de análisis exploratorio y resultados de modelos.
- **Jupyter Notebook:** Entorno de desarrollo interactivo.

## 📉 Resumen
1.  **Ingeniería de Datos:** Tratamiento de valores nulos, estandarización de categorías (ej. unificar 'No internet service' como 'No') y eliminación de identificadores únicos (`id`).
2.  **Análisis Estadístico:** Selección de variables relevantes mediante **prueba Chi-cuadrado** y análisis de correlación para identificar redundancias.
3.  **Codificación:** Aplicación de **One-Hot Encoding** a variables categóricas nominales para evitar la creación de órdenes artificiales.
4.  **Manejo de Desbalance:** Uso de `class_weight='balanced'` en los algoritmos para compensar la clase minoritaria (26.58% de churn).
5.  **Modelado:** Entrenamiento y evaluación de dos modelos: **Regresión Logística** (con pipeline de escalado) y **Random Forest** (sin escalado).
6.  **Evaluación:** Análisis de métricas clave: **Recall, Precisión, F1-Score y Matriz de Confusión**, priorizando el recall de la clase de churn como métrica de negocio principal.

## 🏆 Resultados Principales
- El modelo de **Regresión Logística** alcanzó un **Recall del 80%** para la clase de churn, permitiendo identificar a la gran mayoría de clientes en riesgo. Es el modelo recomendado para campañas de retención masivas.
- El modelo de **Random Forest** logró una mayor precisión (65%) pero un recall significativamente menor (51%), siendo más conservador.
- Las variables con mayor impacto predictivo fueron:
    - **Tipo de contrato** (mensual vs. anual/bienal).
    - **Antigüedad del cliente** (especialmente < 12 meses).
    - **Servicios contratados** (ausencia de seguridad online y soporte técnico).
    - **Método de pago** (cheque electrónico como factor de riesgo).

## 📂 Contenido del Repositorio
- `Challenge-Telecom-X-2.ipynb`: Notebook principal con el proceso completo paso a paso (preprocesamiento, modelado, evaluación e interpretación).
- `data/Data_Limpio.csv`: Contiene los datasets utilizados (limpios y procesados).
- `README.md`: Este archivo.

## 🚀 Cómo Ejecutar el Proyecto
1.  Clonar el repositorio:
    ```bash
    git clone https://github.com/tu-usuario/challenge-Telecom-X--Parte2churn.git
