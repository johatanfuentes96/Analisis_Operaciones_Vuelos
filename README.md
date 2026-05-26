# Análisis de Operaciones de Vuelo - Practica 2

**Carnet:** 201801356 
**Curso:** Seminario de Sistemas 2 

## 1. Descripción del Dataset 

El conjunto de datos utilizado consiste en un registro de 10,000 operaciones de vuelo. Este dataset fue diseñado originalmente con datos "crudos" que requerían un proceso de normalización. Contiene información detallada sobre: 

- **Operaciones:** Aerolíneas, números de vuelo, tipos de aeronave y estados (On Time, Delayed, Cancelled). 

- **Logística:** Aeropuertos de origen y destino, tiempos de salida, llegada y duración de vuelos. 

- **Finanzas:** Precios de tickets, moneda y una estimación estandarizada en USD. 

- **Pasajeros:** Datos demográficos como edad, género y nacionalidad.  

### 1.1 Vista del modelo: 

![VistaModelo](Img/VistaModelo.png) 

Tabla de Hechos (Fact_Vuelos): Es el núcleo del modelo y almacena las métricas cuantitativas como el precio del ticket, minutos de retraso y duración. Contiene las llaves foráneas que conectan con las dimensiones.

**Dimensiones:**

- **Dim_Aerolinea:** Permite segmentar el análisis por proveedor de servicio.

- **Dim_Pasajero:** Proporciona el contexto demográfico (género, edad, nacionalidad).

- **Dim_Tiempo:** Facilita el análisis de estacionalidad por año y mes.

- **Dim_Reserva:** Detalla las preferencias de compra (clase de cabina, método de pago).

- **Dim_Aeropuerto:** Utilizada para identificar flujos entre orígenes y destinos.


## 2. Transformaciones Realizadas 

Para garantizar la integridad del análisis, se llevaron a cabo las siguientes fases de transformación: 

- **Fase de SQL Server (ETL)**
Se aplicó un modelo de Esquema de Estrella para optimizar las consultas y el modelado: 

- **Creación de Dimensiones:** Se separaron los datos en tablas maestras: Dim_Aerolinea, Dim_Aeropuerto, Dim_Pasajero, Dim_Tiempo y Dim_Reserva. 

- **Normalización:** Se eliminó la redundancia de datos y se asignaron llaves primarias y foráneas. 

- **Limpieza:** Los datos fueron estandarizados antes de la carga a la tabla de hechos Fact_Vuelos. 

**Transformacion en Power-BI:** 

Al exportar los datos al Power BI, se efectuó una supervisión de transformación, antes de cargar los datos, verificando que no haya datos nulos, que los valores estén como decimales y las fechas como calendario.  

- Cambio de tipos de datos (Fechas y Moneda). 

- Sustitución de valores nulos en RetrasoMinutos por 0. 

- Normalización de textos (mayúsculas en aeropuertos). 

- **Discretización de Edades:** Se crearon contenedores (bins) de 10 años para la columna EdadPasajero, permitiendo un análisis demográfico por etapas de vida.

* Conexion de la base de datos SQL server: 

![1](Img/1.png) 

* Elegimos las tablas de datos para trabajar el análisis de dashboard, seguido de clic en Transformar datos: 

![2](Img/2.png) 

* Verificamos la consistencia de los datos, antes de efectuar la carga: 

Verificamos que los valores esten como decimales, fechas como calendario, valores nulos, texto en formato string. 

![3](Img/3.png) 

* Una vez revisado, efectuamos la carga: 

![3.1](Img/3.1.png) 

**Fase de Power BI (Power Query & DAX)** 

**Tipado de Datos:** Se aseguraron los formatos de fecha/hora para permitir el análisis temporal.

**Medidas DAX:** Se crearon indicadores calculados para obtener métricas precisas:

- **Total Vuelos:** Conteo de registros para establecer la base del análisis. 

```text
Total Vuelos = COUNT(Fact_Vuelos[VueloID])
``` 

**Lógica:** Utiliza COUNT para contabilizar cada fila única en la tabla de hechos. 

- **Ingresos Totales:** Suma de las ventas proyectadas en USD. 

```text 
Ingresos Totales = SUM(Fact_Vuelos[PrecioTicketUSD])
``` 

**Lógica:** Suma de forma simple la columna de precios para obtener el flujo de caja

- **% Retrasos:** Cálculo porcentual de vuelos con RetrasoMinutos > 0.  

```text 
% Retrasos = 
VAR VuelosConRetraso = CALCULATE([Total Vuelos], Fact_Vuelos[RetrasoMinutos] > 0)
RETURN
DIVIDE(VuelosConRetraso, [Total Vuelos], 0)
``` 

**Lógica:** Usa una variable (VAR) con CALCULATE para filtrar solo vuelos con retraso y luego DIVIDE, para evitar errores de división por cero si no hubiera datos.

- **Ticket Promedio:** entabilidad por operación individual. 

```text 
Ticket Promedio = DIVIDE([Ingresos Totales], [Total Vuelos], 0)
``` 

**Lógica:** Divide el ingreso entre el volumen de vuelos. Es un indicador clave de eficiencia comercial.

- **Ranking Aerolíneas:** Lógica de clasificación para identificar líderes de mercado. 

```text 
Ranking Aerolineas = 
RANKX(
    ALL(Dim_Aerolinea[NombreAerolinea]), 
    [Ingresos Totales], 
    , 
    DESC
)
``` 

**Lógica:** La función RANKX evalúa los ingresos de cada aerolínea ignorando filtros externos (ALL) para mantener una posición relativa correcta en la tabla.

- **Tasa de Puntualidad:** KPI operativo con formato condicional (semáforo) para medir la eficiencia (Crítico < 70%, Regular < 90%, Excelente > 90%). 

```text 
Tasa de Puntualidad = DIVIDE([Vuelos a Tiempo], [Total Vuelos], 0)
``` 

**Lógica:** Proporción de vuelos sin demora respecto al total. Un valor > 90% se considera excelencia operativa.

## 3. Capturas del Dashboard 

- **Dashboard de Operaciones** 

![p1](Img/p1.jpg) 

- **Dashboard de demografia de Pasajeros** 

![p2](Img/p2.jpg) 

## 4. Interpretación de los KPIs e Indicadores 

### 1. Interpretación de la Vista: Operaciones 

### Indicadores Clave (KPIs de Tarjeta)
- **Total de Vuelos (10 mil):** Establece el volumen total de la muestra analizada. Representa una operación robusta de 10,000 registros procesados exitosamente desde la base de datos SQL Server, asegurando una base estadística sólida para el análisis. 

- **Ingresos Totales ($770.02 mil):** Es la métrica financiera principal. Indica el valor bruto generado por la venta de boletos en el periodo analizado, permitiendo medir la magnitud económica de las operaciones aéreas. 

- **Ticket Promedio ($77.00):** Este indicador de "Unit Economics" revela cuánto gasta, en promedio, un pasajero por vuelo. Es vital para la planeación financiera, ya que cualquier ajuste en las tarifas impactará directamente este valor y, por ende, el ingreso total. 

### KPI de Eficiencia (Medidor/Semáforo) 

- **Tasa de Puntualidad (72.78%):** Es el indicador crítico de calidad. Con una meta establecida del 90%, el resultado actual (72.78%) se sitúa en un rango preventivo (Amarillo/Rojo). Esto señala una oportunidad de mejora significativa en los tiempos de respuesta en tierra o gestión de itinerarios para alcanzar los estándares de la industria. 

- **% Retrasos de Vuelos (19.70%):** Complementa la tasa de puntualidad. Indica que aproximadamente 1 de cada 5 vuelos sufre algún tipo de demora, lo cual afecta directamente la satisfacción del cliente y la logística de los aeropuertos. 

### Ranking de Aerolíneas (Top 5) 

- El ranking muestra que Copa Airlines lidera en generación de ingresos con $69,528.66, seguida de cerca por Ryanair y JetBlue. Este análisis permite identificar a los "Market Leaders" dentro del dataset y observar que la competencia en la cima está muy reñida, con diferencias menores al 5% entre los primeros tres lugares. 

### Análisis de Tendencias (Gráfico Combinado) 

- **Total Vuelos e Ingresos por Mes:** Permite identificar la estacionalidad. Al observar las barras (vuelos) contra la línea (ingresos), se puede validar si los meses con mayor flujo de pasajeros corresponden a los meses de mayores ingresos, o si existen periodos donde se venden menos boletos pero a un precio más alto. 

### 2. Interpretación de la Vista: Demografía de Pasajeros 

### Distribución por Nacionalidad (Treemap) 

- Esta visualización identifica los mercados geográficos más importantes. Al observar el tamaño de los rectángulos por país, se detecta de dónde proviene el mayor flujo de clientes, lo cual es fundamental para dirigir campañas de marketing específicas y servicios de atención según el idioma o la región. 

### Perfil de Género (Gráfico de Anillo) 

- Muestra la paridad o tendencia de viaje según el género de los pasajeros. Si la distribución es equilibrada, indica un mercado generalista; si existe una inclinación marcada, permite a las aerolíneas ajustar sus servicios adicionales y publicidad. 

### Distribución de Edades (Histograma por grup de 10 años) 

- Análisis por Rangos: Al agrupar las edades en décadas, se identifica el "Target Group" o público objetivo. Por ejemplo, si el pico de la gráfica está en el rango de 30-40 años, el análisis sugiere una mayoría de viajeros por motivos laborales o familiares en etapa de crecimiento, mientras que picos en edades mayores o menores sugerirían viajes de jubilación o estudiantiles respectivamente. 

### 3. Valor de la Interactividad (Slicers y Navegación) 

- **Impacto de la Clase de Cabina:** Al usar el segmentador sincronizado para filtrar por "Business" o "First Class", el dashboard revela cómo cambia el Ticket Promedio drásticamente. Esto permite concluir qué segmento de pasajeros es el más rentable por unidad de vuelo, a pesar de tener un volumen menor que "Economy". 

- **Filtros Cruzados:** La capacidad de hacer clic en una aerolínea del ranking y ver instantáneamente la demografía de sus pasajeros específicos (ej. "¿Qué edades prefieren volar con Ryanair?") convierte el reporte en una herramienta de Business Intelligence de nivel ejecutivo.  

## 5. Relevancia Estratégica de los Indicadores 

- **Optimización de Ingresos (Ticket Promedio):** No basta con saber cuánto se vendió en total. La relevancia de este KPI es identificar si la estrategia de precios es efectiva o si se debe incentivar la venta de ciertas clases (como Business) que tienen un margen mayor. 

- **Calidad del Servicio (Semáforo de Puntualidad):** Este indicador tiene relevancia estratégica porque impacta directamente en la lealtad del cliente. Un color rojo en el medidor es una alerta inmediata para que la gerencia investigue fallos operativos en aeropuertos específicos. 

- **Segmentación de Mercado (Bins de Edad y Nacionalidad):** Estos datos permiten tomar decisiones de marketing. Por ejemplo, si los datos muestran que el grupo de 30-40 años es el más frecuente, la publicidad debería enfocarse en servicios de conveniencia y viajes de negocios. 

## 6.Justificación de Decisiones de Diseño 

- **Arquitectura de Datos (Esquema de Estrella):** Se decidió utilizar un modelo de estrella (Fact_Vuelos conectado a dimensiones) para garantizar que los filtros sean rápidos y que el modelo sea escalable, evitando la redundancia de una tabla plana. 

- **Jerarquía de Información (División por Páginas):** Se separó "Operaciones" de "Demografía" para evitar la sobrecarga cognitiva. Esto permite que un gerente de operaciones se enfoque en la puntualidad sin distraerse con datos demográficos, y viceversa para el equipo de marketing. 

- **Coherencia Visual (Sincronización de Filtros):** La decisión de sincronizar los segmentadores asegura que el análisis sea coherente. Si filtras por una aerolínea en una página, los datos demográficos en la siguiente mantienen ese contexto, permitiendo un análisis fluido. 

- **Codificación por Colores (Semáforo):** El uso de formato condicional (Rojo, Amarillo, Verde) no es estético, es funcional. Reduce el tiempo de interpretación, permitiendo que el usuario identifique problemas sin tener que leer el número exacto. 
 
## 7. Conclusiones: 

- **Eficiencia Operativa:** A pesar de tener un volumen alto de vuelos, la tasa de puntualidad general se sitúa en un 72.78%, lo que indica que la operación requiere ajustes logísticos para alcanzar la meta del 90%.

- **Rentabilidad por Segmento:** El análisis mediante segmentadores demuestra que, aunque la clase Economy genera el mayor volumen de vuelos, la clase Business eleva significativamente el Ticket Promedio, siendo el segmento más rentable por unidad.

## fin

