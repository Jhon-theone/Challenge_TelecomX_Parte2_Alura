# Challenge_TelecomX_Parte2_Alura
# 📊 Predicción de Cancelación de Clientes 

## 🎯 Descripción del Proyecto

Este proyecto tiene como objetivo desarrollar modelos predictivos capaces de identificar clientes con alta probabilidad de cancelar sus servicios en una empresa de telecomunicaciones.

La cancelación de clientes (churn) representa un problema importante para las empresas, ya que la pérdida constante de clientes puede afectar directamente los ingresos y el crecimiento del negocio. A través del análisis de datos y el uso de modelos de machine learning, este proyecto busca anticipar qué clientes tienen mayor riesgo de cancelar el servicio y así aportar información útil para la toma de decisiones estratégicas.

---

## Acceso al proyecto

[![Abrir en colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13xQRNcEvnospdcJTGxI6cuehqN9u3tfE#scrollTo=oXJPTXQIgawe)

---

## 🧠 Objetivos

* Preparar y limpiar el conjunto de datos para el análisis.
* Analizar la relación entre diferentes variables y la cancelación de clientes.
* Entrenar modelos de clasificación para predecir el churn.
* Evaluar el rendimiento de los modelos mediante métricas de desempeño.
* Identificar los factores más influyentes en la cancelación.
* Proponer posibles estrategias de retención basadas en los resultados obtenidos.

---

## ⚙️ Metodología del Proyecto

El proyecto se desarrolló siguiendo las siguientes etapas:

### 🔹 Preparación de datos

* Limpieza del dataset.
* Eliminación de columnas irrelevantes (como identificadores).
* Transformación de variables categóricas a formato numérico mediante **One-Hot Encoding**.

### 🔹 Análisis exploratorio de datos

* Visualización de patrones de cancelación.
* Análisis de correlación entre variables.
* Exploración de relaciones entre variables clave y el churn.

### 🔹 Modelado predictivo

Se implementaron dos modelos de machine learning:

* **Regresión Logística**
* **Random Forest**

Estos modelos permiten identificar patrones en los datos y predecir la probabilidad de cancelación de los clientes.

### 🔹 Evaluación de modelos

El desempeño de los modelos se evaluó utilizando las siguientes métricas:

* Accuracy
* Precision
* Recall
* F1-score
* Matriz de confusión

---

## 📈 Resultados Principales

El análisis permitió identificar varios factores asociados a una mayor probabilidad de cancelación de clientes:

* Los clientes con **contratos mes a mes** presentan mayor riesgo de cancelación.
* Los clientes con **menor antigüedad en la empresa** tienden a cancelar con mayor frecuencia.
* **Cargos mensuales bajos** pueden aumentar la probabilidad de cancelación.
* La ausencia de **servicios adicionales** como soporte técnico o seguridad en línea puede influir en la decisión de abandonar el servicio.

El modelo **Regresión Logistica** mostró el mejor desempeño en términos de capacidad predictiva, mientras que la **Regresión Logística** permitió interpretar con mayor claridad la influencia de cada variable.

---

## 🛠️ Tecnologías Utilizadas

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**

---

## 💡 Conclusión

El análisis exploratorio y el proceso de modelado permitieron comprender mejor los patrones presentes en los datos de los clientes. A través de la preparación del dataset, la exploración de variables y la implementación de modelos de clasificación, fue posible identificar relaciones relevantes entre las características de los clientes y su probabilidad de cancelar el servicio.

Los resultados obtenidos muestran que variables como el tipo de contrato, la antigüedad del cliente y los cargos mensuales presentan una relación importante con la cancelación. Asimismo, el uso de modelos de machine learning permitió evaluar la capacidad predictiva de estas variables y analizar su contribución dentro del proceso de clasificación.

Este análisis constituye una base sólida para futuras etapas de investigación o desarrollo de modelos más avanzados, así como para la implementación de estrategias orientadas a comprender mejor el comportamiento de los clientes dentro del servicio.


---

## 👨‍💻 Autor

Proyecto desarrollado por **Jhon Rodríguez** como práctica de la formacion del **OracleNextEducation** por parte de **Alura.Latam y Oracle**

