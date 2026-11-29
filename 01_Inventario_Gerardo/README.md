**Autor:** Gerardo Leonel Chávez Guillén  
**Carnet:** 202401062  
**Enfoque:** Gestión de Inventarios  

# SelectGO — Dashboard Ejecutivo de Control de Inventario (Fase 3)

Diseño y desarrollo del módulo de **Gestión de Inventarios** para el tablero analítico **SelectGO** en **Microsoft Power BI**, estructurado bajo el formato de proyecto **`.pbip` (Power BI Project)** para habilitar el control de versiones, trazabilidad de cambios y trabajo colaborativo en GitHub.

## Objetivo del Proyecto

Proporcionar a la gerencia y al equipo operativo de **SelectGO** una herramienta interactiva de toma de decisiones que permita monitorear el estado del inventario, detectar inconsistencias y prevenir quiebres de stock por sucursal y categoría, utilizando exclusivamente **visuales 100 % nativos** de Power BI (sin dependencias de complementos de pago ni marcas de agua).

## Arquitectura y Modelado de Datos

El informe está construido sobre un **Esquema en Estrella (Star Schema)** optimizado para rendimiento y filtrado cruzado:

### Tablas de Hechos (*Fact Tables*)
* **`inventario_actual`**: Instantánea operativa de existencias físicas (`stock_actual`), niveles mínimos (`stock_minimo`), movimientos netos (`neto_movimiento`) e inconsistencias de inventario.
* **`fact_ventas`**: Registro transaccional de ventas conectado al modelo compartido.

### Tablas de Dimensiones (*Dimension Tables*)
* **`dim_fecha`**: Calendario maestro conectado a `inventario_actual` mediante la columna `ultimo_movimiento` (transformada a tipo `Date` en Power Query para habilitar el análisis temporal del stock por año y mes).
* **`dim_producto`**: Catálogo maestro de SKUs, categorías (`nombre_categoria`), marcas y estado comercial (`ACTIVO` / `DESCONTINUADO`).
* **`dim_tienda`**: Red de sucursales y *Dark Stores* de SelectGO (`nombre_supermercado`) junto con su ubicación geográfica (`departamento`).

## Lógica de Negocio y Medidas DAX

Se implementaron medidas DAX dinámicas dentro del modelo semántico para responder a las preguntas clave de abastecimiento:

* **`Unidades por Surtir`**: Calcula el déficit exacto de unidades necesarias para restablecer el nivel mínimo de seguridad únicamente en productos con riesgo de quiebre (`stock_actual < stock_minimo`).
  ```dax
  Unidades por Surtir = 
  SUMX(
      FILTER(
          inventario_actual,
          inventario_actual[stock_actual] < inventario_actual[stock_minimo]
      ),
      inventario_actual[stock_minimo] - inventario_actual[stock_actual]
  ) + 0
  ```
* **`Stock Actual`**: Suma total de existencias físicas disponibles en inventario según los filtros activos.
* **`Stock Mínimo`**: Umbral mínimo de seguridad configurado para evitar desabastecimiento.
* **`Stock Crítico`**: Conteo de registros o productos que operan por debajo de su nivel mínimo requerido.
* **`Inconsistencias de Inventario`**: Indicador de auditoría para detectar discrepancias en los saldos registrados.
* **`Movimientos Netos`**: Balance neto de entradas y salidas de mercancía en el período seleccionado.

## Estructura Visual del Dashboard (1280 × 900 px)

El diseño implementa una interfaz ejecutiva en **Modo Oscuro (Dark Mode)** enfocada en responder: ***¿Dónde tenemos riesgo de quiebre de stock o inconsistencias?***

### 1. Barra Superior de Segmentadores
* **Filtros interactivos:** `Año`, `Mes`, `Departamento`, `Nombre Supermercado`, `Estado Producto` (`ACTIVO` / `DESCONTINUADO`) y `Nombre Categoria`.

### 2. Indicadores Clave de Desempeño (Tarjetas KPI)
* **`Stock Actual`** (`16 mil`)
* **`Stock Mínimo`** (`4 mil`)
* **`Stock Crítico`** (`83`)
* **`Inconsistencias de Inventario`** (`57`)
* **`Movimientos Netos`** (`-4 mil`)

### 3. Visualizaciones Analíticas (100 % Nativas)
* **Evolución de Stock vs. Mínimo (Gráfico de líneas):** Comparativa mensual de enero a agosto que muestra la brecha entre existencias reales y el stock de seguridad.
* **Stock Actual vs. Mínimo por Categoría (Gráfico de barras agrupadas):** Identificación rápida de las líneas de producto (`Limpieza del Hogar`, `Yogures`, `Jugos`, `Enlatados`, etc.) con mayor respaldo o cercanía al límite mínimo.
* **Prioridad de Reabastecimiento — Unidades por Surtir (Esquema Jerárquico / Decomposition Tree):** Desglose interactivo impulsado por IA (`Valor alto`) que prioriza las órdenes de compra desde `Sucursal` $\rightarrow$ `Categoría` $\rightarrow$ `Producto` según las `Unidades por Surtir` (filtrado exclusivamente para artículos en estado `ACTIVO`).

## Estructura del Repositorio (`.pbip`) y Colaboración

Este proyecto utiliza el formato de desarrollador de Power BI para separar la capa visual de la capa de datos y permitir trabajo paralelo en equipo:

```text
├── SelectGO fase 3.pbip             # Archivo principal de apertura del proyecto
├── SelectGO fase 3.Report/          # Definiciones JSON de páginas, filtros y visuales
│   └── definition/pages/            # Carpetas independientes por cada página del reporte
├── SelectGO fase 3.SemanticModel/   # Definición TMDL del modelo estrella, relaciones y DAX
└── README.md                        # Documentación técnica del proyecto
```

### Instrucciones de Uso en GitHub
1. Clonar el repositorio completo conservando intactas las carpetas `.Report` y `.SemanticModel` junto al archivo `.pbip`.
2. Abrir **`SelectGO fase 3.pbip`** en **Microsoft Power BI Desktop**.
3. Para colaborar en equipo, cada integrante trabaja sobre su pestaña asignada sin alterar las medidas compartidas del modelo semántico antes de integrar los cambios mediante *Pull Request*.