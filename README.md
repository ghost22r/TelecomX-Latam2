#  TelecomX Latam – Análisis de Cancelación de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Processing-150458?style=flat&logo=pandas)
![Alura Latam](https://img.shields.io/badge/Challenge-Alura_Latam-blueviolet?style=flat)
![Status](https://img.shields.io/badge/Estado-Finalizado-brightgreen?style=flat)

**Autora:** Ruth | **Fecha:** Marzo 2026

---

## 📑 Índice
1. [Historia y Misión del Desafío](#-historia-y-misión-del-desafío)
2. [Objetivos del Proyecto](#-objetivos-del-proyecto)
3. [Estructura del Dataset](#-estructura-del-dataset)
4. [Metodología y Preprocesamiento](#-metodología-y-preprocesamiento)
5. [Análisis Exploratorio (EDA) y Hallazgos](#-análisis-exploratorio-eda-y-hallazgos)
6. [Estrategias de Retención Sugeridas](#-estrategias-de-retención-sugeridas)
7. [Tecnologías Utilizadas](#-tecnologías-utilizadas)
8. [Cómo Ejecutar el Proyecto](#-cómo-ejecutar-el-proyecto)

---

## 📣 Historia y Misión del Desafío
En el marco del Challenge de Data Science para la empresa de telecomunicaciones **TelecomX**, la compañía enfrenta un desafío crítico: una tasa preocupante de abandono de clientes (Churn). 

Bajo el rol de Analista de Datos, la misión de este proyecto es procesar la base de datos de clientes, realizar un análisis exploratorio profundo (EDA) y preparar el terreno (limpieza y encoding) para identificar exactamente qué patrones de comportamiento o servicios contratados están impulsando a los usuarios a cancelar sus suscripciones.

## 🎯 Objetivos del Proyecto
* **Preparar y limpiar los datos:** Asegurar la calidad de la información eliminando variables redundantes.
* **Transformación de datos:** Aplicar técnicas de codificación para variables categóricas, dejándolas listas para modelos predictivos.
* **Análisis de correlación:** Entender la relación matemática entre las distintas variables financieras y de permanencia.
* **Generar Insights:** Traducir los datos en recomendaciones estratégicas de negocio.

## 📊 Estructura del Dataset
El análisis se realiza sobre el archivo `TelecomX_Latam_datos_tratados.csv` (producto de la Parte 1 del desafío), el cual contiene más de 7000 registros estructurados en:
* **Datos Demográficos:** `Ciudadano_mayor`, `Pareja`, `Dependientes`.
* **Servicios Contratados:** `Tipo_internet` (DSL, Fibra óptica), `Seguridad_en_linea`, `Soporte_tecnico`, `Television`, `Streaming`.
* **Datos Financieros y Contractuales:** `Contrato` (Mensual, Anual, Bianual), `Metodo_de_pago`, `Cuenta_mensual`, `Cargo_total`, `Meses_permanencia`.
* **Variable Objetivo:** `Churn` (Sí / No).

## ⚙️ Metodología y Preprocesamiento

El flujo de trabajo aplicado en el entorno de desarrollo siguió rigurosos estándares de ciencia de datos:

### 1. Análisis de Correlación y Multicolinealidad
Se generó una matriz de correlación para evaluar las variables numéricas, revelando redundancias críticas:
* 🔴 **Correlación perfecta (1.0)** entre `Cuenta_mensual` y `Cuentas_diarias`.
* 🔴 **Alta correlación (0.82)** entre `Cargo_total` y `Meses_permanencia`.
* **Acción tomada:** Se eliminaron las columnas `Cuentas_diarias` y `Cargo_total` para optimizar el dataset y evitar ruido estadístico en futuros modelos de Machine Learning.

### 2. Transformación de Variables (One-Hot Encoding)
Para que los algoritmos puedan interpretar las variables de texto (categóricas), se aplicó codificación binaria.
* Se utilizó la función `pd.get_dummies()` de Pandas.
* Se aplicó el parámetro `drop_first=True` de manera estratégica para evitar la trampa de la variable ficticia (multicolinealidad perfecta).

## 📈 Análisis Exploratorio (EDA) y Hallazgos

Al analizar la variable objetivo (`Churn`), se identificó la siguiente distribución en la base de clientes actual:
* **🟢 Clientes Retenidos (No):** 73.62%
* **🔴 Tasa de Cancelación (Sí):** 26.38%

**Principales Insights descubiertos:**
1. **El impacto del contrato:** Los clientes con modalidad de contrato "Mes a mes" representan el mayor volumen de fugas.
2. **El factor precio:** Existe un aumento notable en la cancelación a medida que la `Cuenta_mensual` es más alta.
3. **Servicios protectores:** La ausencia de servicios adicionales como `Soporte_tecnico` y `Seguridad_en_linea` eleva el riesgo de abandono.
4. **Alerta en infraestructura:** El segmento que utiliza internet por "Fibra óptica" tiene una tasa de cancelación atípicamente alta respecto a otros servicios.

## 💡 Estrategias de Retención Sugeridas

Basado en la evidencia empírica de los datos, se proponen las siguientes acciones directas a la gerencia:

1. **Incentivos para contratos a largo plazo:** Ofrecer upgrades de velocidad o descuentos a los clientes mensuales que acepten migrar a planes anuales o bianuales.
2. **Revisión de Fibra Óptica:** Iniciar de inmediato una auditoría técnica y comercial sobre el servicio de fibra óptica para descubrir si la fuga se debe a fallas de servicio o a precios no competitivos.
3. **Programa de Onboarding (Fidelización Temprana):** Ya que el riesgo es más alto en los primeros meses, se debe implementar un acompañamiento proactivo (llamadas, encuestas) en los primeros 6 a 12 meses.
4. **Bundles de Seguridad:** Ofrecer `Seguridad en línea` y `Soporte técnico` como un "paquete de bienvenida" gratuito durante los primeros 3 meses para aumentar la percepción de valor.

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python 3.x
* **Manipulación de Datos:** Pandas, NumPy
* **Visualización:** Matplotlib, Seaborn
* **Entorno:** Google Colab / Jupyter Notebook

## 🚀 Cómo Ejecutar el Proyecto

1. Clona este repositorio en tu máquina local.
2. Asegúrate de tener el archivo `TelecomX_Latam_datos_tratados.csv` en la misma ruta o ajusta el path en el código.
3. Instala las dependencias necesarias:
   ```bash
   pip install pandas matplotlib seaborn
