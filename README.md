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

### 📋 Reporte General de Inventario
<p align="center">
  <img src="./reporte_Gral_inventario.png" alt="Reporte General de Inventario" width="100%">
</p>

### 🚚 Reporte Logístico
<p align="center">
  <img src="./reporte_logistico.png" alt="Reporte Logístico" width="100%">
</p>

### 🔍 Análisis de Causa Raíz (Diagrama de Ishikawa)
<p align="center">
  <img src="./diagrama_Ishikawa.png" alt="Diagrama de Ishikawa" width="100%">
</p>

### 🗄️ Modelo de Base de Datos (Diagrama EER)
<p align="center">
  <img src="./diagrama_EER.png" alt="Diagrama EER" width="100%">
</p>

### 🔄 Diagrama del Flujo de Proceso por Capas
<p align="center">
  <img src="./Diagrama del flujo de proceso.drawio.png" alt="Diagrama del Flujo de Proceso" width="100%">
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

## ⚙️ Cómo Abrir y Ejecutar el Proyecto (Guía Paso a Paso)

Sigue detalladamente estos pasos si deseas descargar y levantar el entorno completo del proyecto en tu computadora:

### 1. Clonar o Descargar el Repositorio
1. Dirígete a la parte superior principal de este repositorio en GitHub.
2. Haz clic en el botón verde **"Code"** (Código).
3. Selecciona **"Download ZIP"** para descargar todos los archivos comprimidos o copia la URL del repositorio para clonarlo mediante la terminal de Git (`git clone <url>`).
4. Descomprime el archivo ZIP en una carpeta de tu preferencia en tu computadora.

### 2. Configurar y Restaurar la Base de Datos en MySQL
1. Asegúrate de tener instalado un entorno de MySQL (como *MySQL Server* junto con *MySQL Workbench* o las herramientas de gestión integradas en *Visual Studio Code*).
2. Abre tu gestor de base de datos preferido e inicia sesión en tu servidor local.
3. Localiza la carpeta `database/` dentro de los archivos del proyecto descargado.
4. Ejecuta el archivo de script `.sql` provisto para crear de forma automática la estructura relacional (Modelo EER), las tablas transaccionales y la carga de datos inicial correspondiente a las dos sucursales de la red (*Insurgentes* y *Allende*).

### 3. Explorar las Consultas y el Procesamiento
1. Abre tu entorno de desarrollo, preferentemente **Visual Studio Code**.
2. Selecciona la opción de abrir carpeta (*Open Folder*) y busca la carpeta `queries/` del proyecto.
3. Aquí encontrarás las 20 consultas estructuradas de análisis logístico e inventario, de las cuales se seleccionaron y optimizaron **14 consultas clave** que alimentan directamente los reportes ejecutivos y los cuadros de mando.

### 4. Visualizar el Cuadro de Mando Interactivo (Power BI)
1. Asegúrate de tener instalado **Power BI Desktop** en tu equipo.
2. Entra a la carpeta `dashboard/` de los archivos descargados.
3. Haz doble clic sobre el archivo con extensión `.pbix` del proyecto.
4. Una vez abierto en Power BI Desktop, podrás interactuar con los filtros de sucursal, métricas de inventario (65 modelos, 981 pares totales, valorización de $863.90 mil MXN) y el rendimiento logístico de las rutas de transporte.

### 5. Revisar la Documentación y los Diagramas
* Dirígete a la carpeta `docs/` para leer a detalle el reporte ejecutivo en PDF y la documentación técnica del ciclo operativo.
* Consulta las imágenes de soporte y los diagramas estructurales (Modelo EER, Diagrama de Flujo por Capas y Diagrama de Ishikawa) integrados tanto en el repositorio como en este manual.e inventario, costos, distribución de SKUs y el rendimiento logístico de las rutas.

### 5. Consultar la Documentación y Reportes
* Dirígete a la carpeta `docs/` para revisar el reporte ejecutivo en PDF, la documentación técnica del ciclo operativo y los diagramas detallados.
