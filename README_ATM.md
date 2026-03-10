# 🏧 ATM Network Analysis – Bankart API (Slovenia)

Proyecto de análisis de la red de cajeros automáticos de Eslovenia utilizando la **API real de Bankart**,
datos sintéticos de transacciones y datos de población del Instituto de Estadística de Eslovenia.

Desarrollado como proyecto final del **Bootcamp de Data Analytics — Gamma Tech School (2024)**

---

## 📋 Descripción

Este proyecto conecta con la API de Bankart para obtener datos reales de cajeros automáticos en Eslovenia,
genera transacciones sintéticas respetando patrones reales (días festivos, fines de semana, temporada turística)
y analiza el comportamiento de uso en las principales ciudades turísticas del país.

---

## 🗺️ Mapas interactivos

El proyecto genera dos mapas interactivos con **Folium**:

| Mapa | Descripción |
|---|---|
| `atm_map_with_tourist_sites.html` | Red completa de cajeros + sitios turísticos |
| `closest_atms_to_tourist_sites.html` | Cajero más cercano a cada punto turístico con distancia |

---

## 🔍 Contenido del análisis

| Sección | Descripción |
|---|---|
| 1. Conexión API | Estado y listado de cajeros vía Bankart API |
| 2. Datos sintéticos | Generación de transacciones basadas en patrones reales |
| 3. Análisis temporal | Series temporales anuales y mensuales |
| 4. Análisis geográfico | Cajeros por ciudad, distancia a sitios turísticos |
| 5. Comportamiento | Días con más retiros, picos en festivos y verano |
| 6. Visualizaciones | Mapas interactivos, gráficos de barras, series temporales |

---

## 📊 Insights principales

- 📈 **Picos de actividad** en verano (junio–agosto) en ciudades turísticas como Bled y Piran
- 📅 **Viernes y sábado** son los días con mayor número de transacciones
- 🏙️ **Ljubljana** concentra el mayor volumen de transacciones por su densidad de cajeros
- 🗺️ Todos los sitios turísticos principales tienen un cajero a menos de **3 km**

---

## 🛠️ Tecnologías

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)
![Folium](https://img.shields.io/badge/Folium-maps-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-orange)
![Requests](https://img.shields.io/badge/Requests-API-red)
![Geopy](https://img.shields.io/badge/Geopy-distance-yellow)

---

## 🚀 Cómo ejecutarlo

### 1. Clona el repositorio
```bash
git clone https://github.com/k3nray/atm-bankart-slovenia.git
cd atm-bankart-slovenia
```

### 2. Instala las dependencias
```bash
pip install -r requirements.txt
```

### 3. Configura las credenciales
Crea un archivo `.env` en la carpeta del proyecto:
```
API_KEY=tu_clave_de_bankart_aqui
```

### 4. Ejecuta el notebook
```bash
jupyter notebook nwe_api.ipynb
```

> ⚠️ La celda de generación de transacciones tarda varios minutos — es normal.

---

## 📁 Estructura del proyecto

```
atm-bankart-slovenia/
│
├── nwe_api.ipynb                        # Notebook principal
├── data.tsv                             # Población municipios Eslovenia (stat.si)
├── poblacion.csv                        # Población limpia
├── pre_datos.csv                        # Cajeros + estado API combinados
├── atm_status.csv                       # Estado cajeros en tiempo real
├── atm_map_with_tourist_sites.html      # Mapa interactivo completo
├── closest_atms_to_tourist_sites.html   # Mapa cajeros más cercanos
├── .env.example                         # Plantilla de credenciales
├── .gitignore                           # Archivos excluidos de Git
├── requirements.txt                     # Dependencias
└── README.md                            # Este archivo
```

---

## 📦 Archivos no incluidos en el repositorio

Por su tamaño, estos archivos se generan ejecutando el notebook:

- `generated_transactions.csv` — transacciones sintéticas (~100k filas)
- `combined_transactions_with_pre_datos.csv` — dataset final combinado

---

## 🌍 Fuentes de datos

- **Bankart API** — [api.bankart.si](https://api.bankart.si) — Estado y listado de cajeros en tiempo real
- **Stat.si** — [stat.si](https://www.stat.si/StatWeb/en) — Datos de población por municipio

---

## 👤 Autor

**Kenyer Villegas** – Analista de Datos  
📧 Kenyer@me.com | 📍 Madrid, España  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?logo=linkedin)](https://linkedin.com/in/k3nray)
[![GitHub](https://img.shields.io/badge/GitHub-k3nray-black?logo=github)](https://github.com/k3nray)

---

## 📜 Nota sobre los datos

Las transacciones son **datos sintéticos** generados con distribuciones estadísticas reales
(días festivos eslovenos, patrones de fin de semana, temporada turística).
Los datos de localización y estado de los cajeros provienen de la API real de Bankart.
