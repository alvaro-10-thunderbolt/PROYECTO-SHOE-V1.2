# PROYECTO-SHOE-V1.2
Sistema de gestión de inventario y logística para retail de calzado (Diagramas de procesos ,MySQL ,Power BI y análisis estadístico).

<p align="center">
  <img src="./PORTADA.png" alt="Portada Proyecto Shoe V1.2" width="100%">
</p>

---

## 📌 Descripción del Proyecto
Sistema integral de gestión de inventario y logística diseñado para optimizar el control operativo de una red minorista de calzado con dos sucursales (*Insurgentes* y *Allende*). El proyecto resuelve problemáticas de control de stock, desbalance operativo en el transporte, análisis de costos y variabilidad en la eficiencia logística mediante el uso de inteligencia de datos y Business Intelligence.

## 🛠️ Tecnologías Utilizadas
* **Base de Datos:** MySQL (Ejecución mediante script `.sql`)
* **Entorno de Desarrollo y Consultas:** Visual Studio Code
* **Visualización y BI:** Power BI (Cuadro de mando con diseño corporativo de alto contraste)
* **Modelado y Procesos:** Modelo EER, diagramas de flujo por capas y diagramas de causa raíz

## 🚀 Características Principales
* **Modelo EER:** Diseño de bases de datos relacionales para la gestión de catálogo, proveedores, sucursales y movimientos.
* **Consultas SQL y Procesamiento:** 20 consultas totales diseñadas, utilizando de forma optimizada **14 consultas clave** para alimentar los reportes ejecutivos.
* **Dashboard en Power BI:** Visualización centralizada del inventario ($863.90 mil MXN, 65 modelos, 981 pares totales) y de la logística de transporte ($5.73 mil MXN en gastos, rendimiento por tipo de transporte y rutas de 4.5 a 4.7 km).
* **Estadística Aplicada:** **3 análisis estadísticos** con tablas descriptivas (media, mediana, moda, desviación estándar de 3.35 en Insurgentes y 2.26 en Allende) por sucursal.
* **Herramientas de Calidad y Mejora Continua:** 
  * Análisis de Pareto (impacto financiero).
  * Histograma (variabilidad de tiempos de entrega).
  * Gráfico de Dispersión (correlación Costo vs. Distancia).
  * Diagrama de Ishikawa (Diagnóstico de causa raíz para la variabilidad logística).
* **Documentación Técnica y Reporte Ejecutivo:** Documentación detallada del ciclo operativo por capas.

## 📊 Capturas del Dashboard y Evidencia Gráfica
## 📊 Capturas del Dashboard y Evidencia Gráfica

### 🖥️ Cuadro de Mando (Power BI)
<p align="center">
  <img src="./assets/dashboard.png" alt="Dashboard Power BI" width="100%">
</p>

### 🔄 Diagrama de Flujo por Capas
<p align="center">
  <img src="./assets/flujo_capas.png" alt="Diagrama de Flujo" width="100%">
</p>

### 🔍 Gráfico de Ishikawa (Causa Raíz)
<p align="center">
  <img src="./assets/ishikawa.png" alt="Diagrama de Ishikawa" width="100%">
</p>

## 📁 Estructura de Carpetas del Proyecto
```text
PROYECTO-SHOE-V1.2/
│
├── database/          # Scripts SQL (.sql) y modelo EER
├── queries/           # Las 20 consultas estructuradas (14 implementadas en el dashboard)
├── dashboard/         # Archivos del cuadro de mando en Power BI (.pbix)
├── docs/              # Documentación técnica, reporte ejecutivo y diagramas
└── assets/            # Imágenes, portadas y capturas de pantalla

## ⚙️ Cómo Abrir el Proyecto

Sigue estos pasos para replicar el entorno de datos y explorar el proyecto en tu computadora:

### 1. Clonar o Descargar el Repositorio
* Clona este repositorio usando la terminal o descárgalo como archivo ZIP desde el botón verde **Code** en la parte superior y descomprímelo en tu equipo.

### 2. Configurar la Base de Datos en MySQL
1. Abre tu gestor de base de datos preferido (como *MySQL Workbench* o herramientas integradas en *Visual Studio Code*).
2. Crea una nueva conexión local e importa el archivo script `.sql` que se encuentra dentro de la carpeta `database/`.
3. Ejecuta el script para restaurar la estructura del Modelo EER, las tablas y la carga de datos inicial de las dos sucursales (*Insurgentes* y *Allende*).

### 3. Explorar las Consultas y el Procesamiento
1. Abre la carpeta `queries/` en **Visual Studio Code**.
2. Ahí encontrarás las 20 consultas estructuradas en formato de análisis y los scripts SQL correspondientes, de las cuales se seleccionaron **14 consultas clave** para alimentar de manera optimizada los tableros de control.

### 4. Visualizar el Cuadro de Mando en Power BI
1. Asegúrate de tener instalado **Power BI Desktop**.
2. Dirígete a la carpeta `dashboard/` y haz doble clic sobre el archivo `.pbix` del proyecto.
3. Explora el cuadro de mando interactivo para analizar los indicadores de inventario, costos, distribución de SKUs y el rendimiento logístico de las rutas.

### 5. Consultar la Documentación y Reportes
* Dirígete a la carpeta `docs/` para revisar el reporte ejecutivo en PDF, la documentación técnica del ciclo operativo y los diagramas detallados.
