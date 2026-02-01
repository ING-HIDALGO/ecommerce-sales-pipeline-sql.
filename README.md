# ecommerce-sales-pipeline-sql.
# CODIGO PARA CREAR MI TABLA 
CREATE OR REPLACE TABLE `tu_proyecto.tu_dataset.ventas_raw` AS
SELECT 1 AS id_pedido, DATE('2025-01-01') AS fecha, 'Laptop' AS producto, 1 AS cantidad, 1200.0 AS precio_unitario, 15.0 AS costo_envio UNION ALL
SELECT 2, DATE('2025-01-02'), 'Mouse', 2, 25.0, 5.0 UNION ALL
SELECT 3, DATE('2025-01-03'), 'Monitor', 1, 300.0, 10.0;
-- (Aquí podrías seguir agregando filas para practicar)

#APLICAMOS LOGICA EMPRESARIAL, CREAMOS VISTA

CREATE OR REPLACE VIEW `tu_proyecto.tu_dataset.v_ventas_dashboard` AS
SELECT 
    id_pedido,
    fecha,
    -- Normalización de texto (Buena práctica de limpieza)
    UPPER(producto) AS producto_clean,
    
    -- Cálculos métricos
    cantidad,
    precio_unitario,
    (cantidad * precio_unitario) AS ingreso_total,
    
    -- Cálculo de rentabilidad: (Ingreso - Envío)
    ((cantidad * precio_unitario) - costo_envio) AS utilidad_neta,

    -- Extracción de tiempo para análisis (Ingeniería de atributos)
    EXTRACT(MONTH FROM fecha) AS mes_numero,
    FORMAT_DATE('%B', fecha) AS mes_nombre,
    EXTRACT(DAYOFWEEK FROM fecha) AS dia_semana

FROM `tu_proyecto.tu_dataset.ventas_raw`
WHERE precio_unitario > 0; -- Limpieza: ignoramos errores de precio cero

# PASARE A LOOKER STUDIO

📝 Project Title: E-commerce Data Pipeline & Dashboard
🔹 Description (Spanish / English)
Español: Desarrollé un flujo de datos dinámico utilizando SQL en BigQuery para procesar métricas de ventas y visualizarlas en Looker Studio. El proyecto se enfoca en la eficiencia de la nube para el análisis de KPIs de negocio. English: I developed a dynamic data pipeline using SQL in BigQuery to process sales metrics and visualize them in Looker Studio. The project focuses on cloud efficiency for business KPI analysis.

🔹 Key Skills Demonstrated:
SQL (BigQuery): Data transformation, CTEs, and View creation.

Data Engineering: Implementation of a cloud-based ETL flow.

Data Visualization: Building interactive dashboards in Looker Studio.

Business Intelligence: Calculation of Revenue, Net Profit, and Product Performance.

# DEJO ENLACE DE LOOKER STUDIO

https://lookerstudio.google.com/reporting/1cf70f0d-fdd1-4234-a7db-3af6f3010ef3
