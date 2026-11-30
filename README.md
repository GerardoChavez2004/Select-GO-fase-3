# SelectGO — Fase 3: Modelado Semántico, Inteligencia de Negocios en Power BI y Control de Versiones

Repositorio oficial del proyecto **SelectGO (Fase 3)**, enfocado en el diseño de un modelo dimensional en esquema estrella sobre **Microsoft Fabric / Azure Databricks**, la centralización de lógica de negocio mediante **DAX** y el desarrollo colaborativo de tableros ejecutivos bajo el formato **Power BI Project (`.pbip`)** con control de versiones en Git.

## 1. Arquitectura y Modelo de Datos

El ecosistema analítico opera bajo un **Modelo Semántico Unificado en Microsoft Fabric** (`SelectGO fase 3`) conectado al Lakehouse de Databricks, garantizando una única fuente de verdad (*Single Source of Truth*) para todos los reportes del equipo mediante conexiones en vivo (*Live Connection*).

### Esquema Estrella Centralizado

* **Tablas de Hechos (`Fact`):**

  * `fact_ventas`: Registro transaccional a nivel de línea de detalle de venta (cantidades, precios unitarios, descuentos aplicados, subtotales, impuestos y fechas).

  * `inventario_actual`: Fotografía operativa de existencias por producto y sucursal (stock base, neto de movimientos, stock actual, umbrales mínimos/máximos y banderas de inconsistencia).

* **Tablas de Dimensiones (`Dim`):**

  * `dim_producto`: Catálogo maestro de SKUs, categorías, marcas, precios unitarios de referencia y estado del producto.

  * `dim_tienda`: Jerarquía geográfica y operativa de sucursales (departamento, ciudad, dirección y nombre de supermercado).

  * `dim_canal`: Canales de comercialización (*POS Tienda Física, App Móvil, E-Commerce Web, Click & Collect*).

  * `dim_fecha`: Calendario analítico para inteligencia de tiempo (año, mes, día, día de la semana).

* **Tabla Dedicada de Métricas (`_Medidas`):**

  * Centraliza las **20 medidas DAX** del equipo organizadas por dominio funcional, manteniendo ocultas todas las llaves técnicas primarias y foráneas (`id_*`) en la vista de reporte.

## 2. Estructura del Repositorio

El proyecto sigue una arquitectura modular donde cada integrante gestiona su propio proyecto `.pbip` conectado al modelo semántico compartido:

```
Select-GO-fase-3/
├── 01_Inventario_Gerardo/            # Módulo 1: Control de Inventario y Riesgo de Quiebre (Gerardo Chávez)
│   ├── SelectGO fase 3.pbip
│   ├── SelectGO fase 3.Report/
│   └── SelectGO fase 3.SemanticModel/  # Modelo Semántico Maestro publicado en Fabric
├── 02_Canales_[Nombre_Integrante]/   # Módulo 2: Rendimiento Omnicanal y Ticket Promedio
├── 03_Retencion_[Nombre_Integrante]/ # Módulo 3: Riesgo, Fuga y Recuperación de Clientes
├── 04_Inventario_Mario/              # Módulo 4: Rentabilidad, Descuentos y Erosión de Márgenes (Mario)
│   ├── SelectGO3F.pbip
│   └── SelectGO3F.Report/
├── Notebooks/                        # Scripts de exploración y validación en Databricks
├── .gitignore                        # Exclusión de cachés locales (.pbi/localSettings, etc.)
└── README.md                         # Documentación técnica y ejecutiva integral del proyecto

```

## 3. Catálogo de Métricas DAX (`_Medidas`)

Todas las métricas del proyecto residen en la tabla dedicada `_Medidas` para evitar duplicidad de cálculos entre los cuatro reportes:

### 3.1. Inventario y Reabastecimiento

| Medida | Propósito de Negocio | Fórmula DAX | 
| ----- | ----- | ----- | 
| **Stock Actual** | Existencias físicas totales disponibles en tiendas. | `SUM('inventario_actual'[stock_actual])` | 
| **Stock Mínimo** | Umbral de seguridad requerido para evitar quiebres. | `SUM('inventario_actual'[stock_minimo])` | 
| **Stock Crítico** | Conteo de registros (SKU/tienda) por debajo del stock mínimo. | `CALCULATE(COUNTROWS('inventario_actual'), FILTER('inventario_actual', 'inventario_actual'[stock_actual] < 'inventario_actual'[stock_minimo]))` | 
| **Déficit de Stock** | Unidades faltantes únicamente en productos bajo umbral mínimo. | `SUMX(FILTER('inventario_actual', 'inventario_actual'[stock_actual] < 'inventario_actual'[stock_minimo]), 'inventario_actual'[stock_minimo] - 'inventario_actual'[stock_actual])` | 
| **Unidades por Surtir** | Volumen total a reabastecer respecto al mínimo operativo. | `MAX(0, [Stock Mínimo] - [Stock Actual])` | 
| **Inconsistencias de Inventario** | Registros donde el stock físico difiere del teórico calculado. | `CALCULATE(COUNTROWS('inventario_actual'), 'inventario_actual'[flag_inconsistencia_stock] = "Inconsistente")` | 

### 3.2. Ventas, Canales y Rentabilidad

| Medida | Propósito de Negocio | Fórmula DAX | 
| ----- | ----- | ----- | 
| **Ventas Totales** | Ingreso neto total facturado. | `SUM('fact_ventas'[total_venta])` | 
| **Unidades Vendidas** | Volumen total de artículos comercializados. | `SUM('fact_ventas'[cantidad])` | 
| **Ticket Promedio** | Gasto promedio por transacción única (`id_venta`). | `DIVIDE([Ventas Totales], DISTINCTCOUNT('fact_ventas'[id_venta]), 0)` | 
| **% Participación Canal** | Peso porcentual de cada canal sobre las ventas globales. | `DIVIDE([Ventas Totales], CALCULATE([Ventas Totales], ALL('dim_canal')), 0)` | 
| **Porcentaje Descuento** | Tasa efectiva de descuento cedido respecto al subtotal bruto. | `DIVIDE(SUM('fact_ventas'[descuento_venta]), SUM('fact_ventas'[subtotal_linea]), 0)` | 
| **Clientes Compradores** | Total de clientes únicos con al menos una compra registrada. | `DISTINCTCOUNT('fact_ventas'[id_cliente])` | 
| **Ventas por Cliente** | Facturación promedio generada por cliente comprador. | `DIVIDE([Ventas Totales], [Clientes Compradores], 0)` | 

### 3.3. Retención y Fuga de Clientes (Análisis RFM / Recencia)

| Medida | Propósito de Negocio | Fórmula DAX | 
| ----- | ----- | ----- | 
| **Fecha de corte de análisis** | Última fecha transaccional global del modelo como referencia de recencia. | `CALCULATE(MAX('fact_ventas'[fecha]), REMOVEFILTERS('fact_ventas'[id_cliente]))` | 
| **Última compra por cliente** | Fecha de la transacción más reciente efectuada por cada cliente. | `MAX('fact_ventas'[fecha])` | 
| **Días sin comprar** | Antigüedad en días transcurridos desde la última compra del cliente. | `VAR UltimaCompra = [Última compra por cliente] VAR FechaCorte = [Fecha de corte de análisis] RETURN IF(ISBLANK(UltimaCompra), BLANK(), DATEDIFF(UltimaCompra, FechaCorte, DAY))` | 
| **Clientes analizados** | Universo total de clientes evaluados en el período. | `DISTINCTCOUNT('fact_ventas'[id_cliente])` | 
| **Clientes activos (0-30 días)** | Clientes con compras recientes en los últimos 30 días. | `COUNTROWS(FILTER(VALUES('fact_ventas'[id_cliente]), [Días sin comprar] >= 0 && [Días sin comprar] <= 30))` | 
| **Clientes en riesgo (31-60 días)** | Clientes con señales tempranas de inactividad (1 a 2 meses). | `COUNTROWS(FILTER(VALUES('fact_ventas'[id_cliente]), [Días sin comprar] >= 31 && [Días sin comprar] <= 60))` | 
| **Clientes con posible fuga (61+ días)** | Clientes inactivos por más de 60 días prioritarios para reactivación. | `COUNTROWS(FILTER(VALUES('fact_ventas'[id_cliente]), [Días sin comprar] >= 61))` | 

## 4. Tableros Ejecutivos y Hallazgos Clave

| Módulo | Responsable | Pregunta Directiva | Hallazgos Principales en los Datos | 
| ----- | ----- | ----- | ----- | 
| **01. Control de Inventario** | Gerardo Chávez | *¿Dónde tenemos riesgo de quiebre de stock o inconsistencias?* | Se registran **16K unidades** en stock actual frente a un mínimo de **4K**, con **83 alertas de stock crítico** y **57 inconsistencias** de inventario. La evolución muestra un valle crítico de cobertura en **marzo**, mientras que el árbol de descomposición prioriza el reabastecimiento hacia **SelectGo San Miguel** (370 unidades) y **SelectGo Santa Ana** (224 unidades). | 
| **02. Rendimiento por Canales** | Ricardo Ramírez | *¿Qué canales impulsan las ventas y el ticket promedio?* | **POS Tienda Física** lidera en volumen de ingresos y participación (**42.2%**), seguido por **App Móvil** (**31.46%**), mientras que **Click & Collect** destaca por capturar el **ticket promedio más alto** (\~\$380–$400) a pesar de tener menor volumen transaccional. | 
| **03. Riesgo y Fuga de Clientes** | Fabricio Abrego | *¿A quién debemos recuperar primero?* | Sobre un universo de **143 clientes analizados** (corte al `30/08/2026`), solo **37 están activos** (`0-30d`), **24 están en riesgo** (`31-60d`) y **82 presentan posible fuga** (`61+d`). La concentración de fuga se acentúa en **La Libertad** y **San Salvador**, permitiendo priorizar campañas directas sobre los clientes con más de 250 días de inactividad. | 
| **04. Rentabilidad y Márgenes** | Mario Urquiza | *¿Estamos generando crecimiento rentable o sacrificando margen?* | Sobre **\$367.25K** de venta neta facturada, se ceden **\$6.37K en descuentos** (**1.74%** tasa promedio). El análisis de dispersión revela que categorías como **Jugos** (>2.1% descuento) y **Frutas Frescas** absorben descuentos altos sin liderar en volumen, y **SelectGo San Miguel Plaza** presenta la mayor dependencia promocional (\~9% de margen cedido). | 

## 5. Flujo de Trabajo Colaborativo (Git & Power BI `.pbip`)

1. **Desarrollo en Ramas:** Ningún cambio se realiza directamente sobre `main`. Cada integrante trabaja en ramas dedicadas (`feature/...` o `fix/...`) e integra sus avances mediante **Pull Requests** revisados.

2. **Separación de Metadatos:** Gracias al formato `.pbip` (TMDL y JSON), Git rastrea exclusivamente las definiciones de visuales, relaciones y fórmulas DAX, evitando conflictos binarios y excluyendo archivos temporales de usuario mediante `.gitignore`.

3. **Sincronización en la Nube:** Las actualizaciones estructurales al modelo semántico se publican en Microsoft Fabric y se propagan automáticamente a los reportes conectados en vivo.