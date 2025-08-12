# 📊 Análisis de Churn en Clientes de TelecomX  

## 📌 Descripción del Proyecto  
Este proyecto realiza un **proceso ETL (Extracción, Transformación y Carga)** y un análisis exploratorio de datos (EDA) para estudiar el fenómeno de **churn** (abandono del servicio) en una empresa ficticia de telecomunicaciones llamada *TelecomX*.  
El objetivo es identificar patrones y factores que influyen en la decisión de un cliente de permanecer o abandonar el servicio.  

El flujo del proyecto incluye:  
1. **Extracción** de datos desde una fuente en línea en formato JSON.  
2. **Transformación** y limpieza de datos para asegurar su calidad.  
3. **Carga y análisis** con visualizaciones interactivas y gráficas descriptivas.  
4. **Obtención de insights clave** para la toma de decisiones.  

---

## 🛠 Tecnologías y Librerías Utilizadas  
- **Python 3.x**  
- **Pandas** → Manipulación y limpieza de datos.  
- **Requests** → Descarga de datos desde una URL.  
- **Matplotlib** y **Seaborn** → Visualización estática de datos.  
- **Plotly Express** → Visualizaciones interactivas.  

---

## 📂 Fuente de Datos  
Los datos provienen del siguiente enlace:  
https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json

El dataset original contiene **7,267 registros** con información de clientes, servicios contratados, métodos de pago y cargos asociados.

---

## 🔍 Proceso ETL  

### 1️⃣ Extracción  
- Lectura directa desde un archivo JSON alojado en GitHub.  
- Normalización de datos con `pandas.json_normalize()`.  
- Renombrado de columnas reemplazando puntos (`.`) por guiones bajos (`_`).  

### 2️⃣ Transformación  
- **Inspección inicial** del tipo de datos y conteo de valores únicos.  
- **Limpieza de datos**:  
  - Eliminación de registros con `Churn` vacío (224 registros eliminados).  
  - Conversión de variables categóricas binarias (`Yes`/`No`) a valores numéricos (1/0).  
  - Conversión de `account_Charges_Total` a tipo numérico.  
- **Creación de nueva variable**:  
  - `Cuentas_Diarias` = `account_Charges_Monthly` / 30.  

### 3️⃣ Carga y Análisis  
- Dataset final con **7,043 registros** y **22 columnas**.  
- Variables numéricas listas para análisis estadístico y modelado.  

---

## 📈 Principales Resultados  

### Distribución de Churn  
- **No Churn**: 73.5%  
- **Churn**: 26.5%  
- La distribución por género es equilibrada y no hay diferencias significativas de churn entre hombres y mujeres.

### Factores Asociados al Churn  
- **Tipo de contrato**: Mes a mes → Mayor probabilidad de abandono.  
- **Método de pago**: Cheque electrónico → Mayor tasa de churn.  
- **Antigüedad (tenure)**: Menor tiempo como cliente → Mayor riesgo de churn.  
- **Cargos mensuales**: Montos más altos → Mayor probabilidad de churn.  

### Datos Demográficos  
- 16% son adultos mayores (`SeniorCitizen`).  
- 48% tienen pareja (`Partner`).  
- 30% tienen dependientes (`Dependents`).  

---

## 📊 Visualizaciones Clave Generadas  
- **Histograma** de distribución de género por churn.  
- **Gráfico de pastel** de proporción Churn / No Churn.  
- **Gráficos de barras** de churn según:  
  - Tipo de contrato  
  - Método de pago  
  - Senior Citizen  
  - Antigüedad  
- **Diagrama de dispersión**: Antigüedad vs Cargos Mensuales (coloreado por churn).  

---

## 📦 Estructura del Dataset Final  

| Columna | Descripción |
|---------|-------------|
| customerID | ID único del cliente |
| Churn | 1 = Abandona, 0 = Permanece |
| customer_gender | Género |
| customer_SeniorCitizen | 1 = Adulto mayor |
| customer_Partner | 1 = Tiene pareja |
| customer_Dependents | 1 = Tiene dependientes |
| customer_tenure | Meses como cliente |
| phone_PhoneService | 1 = Tiene servicio telefónico |
| phone_MultipleLines | Estado de líneas múltiples |
| internet_InternetService | Tipo de internet contratado |
| internet_OnlineSecurity | Seguridad en línea |
| internet_OnlineBackup | Respaldo en línea |
| internet_DeviceProtection | Protección de dispositivos |
| internet_TechSupport | Soporte técnico |
| internet_StreamingTV | Streaming de TV |
| internet_StreamingMovies | Streaming de películas |
| account_Contract | Tipo de contrato |
| account_PaperlessBilling | 1 = Facturación sin papel |
| account_PaymentMethod | Método de pago |
| account_Charges_Monthly | Cargos mensuales |
| account_Charges_Total | Total facturado |
| Cuentas_Diarias | Costo promedio diario |

---

## 📄 Licencia  
Este proyecto se distribuye bajo la licencia **MIT**.  
