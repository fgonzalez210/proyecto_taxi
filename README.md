# Análisis de viajes de taxi - Proyecto de Análisis de Datos

Este proyecto analiza un dataset real de viajes de taxi con el objetivo de identificar patrones de demanda, diferencias entre días laborales y fines de semana, y detectar horarios pico.  
Se trabajó con un archivo de gran tamaño (≈ 1.8 GB), lo que requirió técnicas de optimización y depuración de datos.

---

## 📊 Objetivos del análisis
- Optimizar la carga y procesamiento de un dataset pesado.
- Extraer patrones temporales (hora y día de la semana).
- Detectar diferencias de comportamiento entre días laborales y fines de semana.
- Visualizar la demanda de viajes en un heatmap.

---

## 📂 Fuente de datos
- **Nombre:** `train.csv`
- **Descripción:** Registro de viajes de taxi con información de fecha, hora, coordenadas GPS y estado de los datos.
- **Disponibilidad:** Dataset privado sin enlace público.
- Debido a su tamaño, no se incluye el archivo original en este repositorio.
- Se proporciona un archivo procesado `.parquet` optimizado para ejecución rápida y como muestra del análisis realizado.

---

## 🛠️ Tecnologías y librerías utilizadas
- **Python** (3.10+)
- **pandas**: limpieza y manipulación de datos.
- **pyarrow**: optimización de tipos de datos y reducción de uso de memoria.
- **seaborn** y **matplotlib**: visualizaciones.
- **ast**: conversión segura de datos en formato texto a estructuras Python.

---

## 📁 Estructura del repositorio

.
├── data/ # Datos procesados (.parquet) y muestras reducidas
├── images/ # Visualizaciones exportadas (heatmap, gráficos adicionales)
├── notebooks/ # Código Jupyter/Colab del análisis
├── README.md # Documentación del proyecto
└── requirements.txt # Librerías necesarias para ejecutar el proyecto


---

## 🔍 Proceso de análisis

1. **Carga optimizada de datos**
   - Uso de `dtype_backend="pyarrow"` para reducir el uso de memoria.
   - Carga desde Google Drive para evitar subida manual en cada sesión.

2. **Procesamiento de fechas**
   - Conversión de `TIMESTAMP` a formato `datetime`.
   - Extracción de hora (`HORA`) y día de la semana (`DIA_SEMANA`).

3. **Depuración**
   - Eliminación de columnas irrelevantes.
   - Detección y eliminación de outliers en la duración de viajes.
   - Guardado del DataFrame limpio en formato `.parquet` para uso posterior sin reprocesar.

4. **Análisis exploratorio**
   - Conteo de viajes por hora y día.
   - Identificación de patrones en días laborales vs fines de semana.

5. **Visualizaciones**
   - Gráficos de barras y líneas.
   - **Heatmap** para visualizar la densidad de viajes por día y hora.

---

## 📈 Resultados destacados

- **Días laborales:** Picos de viajes entre 7:00–9:00 y 17:00–19:00.
- **Fines de semana:** Alta actividad en la madrugada (0:00–5:00), relacionada con ocio nocturno.
- **Domingo:** Mayor concentración de viajes entre 0:00–4:00, con caída pronunciada en la mañana.

---

## 📷 Visualizaciones

**Heatmap de viajes por día y hora**  
![Heatmap viajes por día y hora](images/heatmap.png)

---

## 📝 Conclusiones

- Los patrones encontrados pueden ayudar a **optimizar rutas y asignar conductores** en función de la demanda.
- La diferenciación entre días laborales y fines de semana es clave para **estrategias de precios dinámicos**.
- El uso de formatos como `.parquet` permite manejar datasets pesados sin reprocesar cálculos costosos en cada sesión.

---

## 🚀 Próximos pasos
- Implementar análisis geoespacial para mostrar rutas y zonas de mayor actividad.
- Crear un dashboard interactivo en **Tableau** o **Plotly Dash** para visualización en tiempo real.
