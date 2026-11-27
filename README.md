# OceanWatch Analytics — Entrega 2

**MINE 4213 · Sistemas Intensivos de Datos · Universidad de los Andes · 2026-20**

**Equipo:** Santiago Palacios - Jesus Ospino - Miguel Benavides

Pipeline completo del tráfico marítimo AIS de NOAA (junio de 2023): ingesta en streaming, capas
bronce → plata → oro con calidad como compuerta, orquestación, gobernanza, ML y consola de visualización.

## Entorno

- **Workspace institucional de Databricks**, catálogo `proyecto` con los esquemas `equipo7_bronze`, `equipo7_silver`, `equipo7_gold`, `equipo7_ml` y `equipo7_ops`.
- Cómputo *serverless*, o un clúster con DBR 15.4 LTS o superior con Photon (las funciones H3 lo necesitan).
- Corpus: 1–30 de junio de 2023 (incluye la semana de la Entrega 1). Se cambia con los parámetros `corpus_inicio` y `corpus_fin`.

## Estructura

- `00_config`: nombres, esquema del CSV, reglas de calidad y funciones compartidas. Todos los notebooks lo llaman con `%run`.
- `00_setup`: esquemas, volúmenes y tablas con su DDL, oro generado desde el contrato y referencias (tipos de buque, World Port Index, máscara de tierra H3).
- `01_landing`: el feed diario: descarga el día de NOAA, verifica que llegó completo y lo deja en la carpeta que vigila el stream.
- `02_bronze_stream`: Auto Loader en streaming hacia bronce, inmutable (`delta.appendOnly`).
- `03_silver_stream`: compuertas de calidad con `foreachBatch`: plata, cuarentena con la causa y métricas de calidad.
- `04_gold`: trayectorias diarias, visitas y arribos por puerto, buques en puerto, tráfico por celda H3 y hora, y anomalías del día.
- `05_validar_contrato`: verifica que oro cumple `contrato_gold.yaml` (esquema, restricciones, llave, frescura y volumen).
- `06_gobernanza`: roles y permisos, vistas públicas, etiquetas, linaje y documentación del contrato.
- `07_ml_arribos`: pronóstico de arribos por puerto y día con MLflow y modelo registrado en Unity Catalog.
- `08_demo_tolerancia_fallos`: caída a mitad de un micro-lote, archivo reenviado y corrida sin archivos nuevos.
- `09_delta_sharing_proveedor` y `10_delta_sharing_consumidor_free`: bono, no ejecutado (ver abajo).


## Evidencias

A continuación se muestran algunas imágenes como evidencia de partes del proyecto que no están directamente en los archivos adjuntos. 

-  Job con sus Runs anteriores y el grafo con las tasks
  ![Job](/media/Pipeline.jpg)
  ![Tasks1](/media/Pipeline_Tasks1.jpg)
  ![Tasks2](/media/Pipeline_Tasks2.jpg)
-  Dashboard  Además, se adjunta el link de la publicación del dashboard. [Dashboard OceanWatch Equipo7](https://dbc-b38f0852-ecf9.cloud.databricks.com/dashboardsv3/01f1e930a4ef1828a3ca183d9738dfa2/published?o=7474646467813584)
  ![Dashboard_Puertos](/media/Dashboard_Puertos.jpg)
  ![Dashboard_Trafico](/media/Dashboard_Trafico.jpg)
-  Lineage de una tabla; Trayectorias
  ![Lineaje](/media/Trayectorias_Lineaje.jpg)
-  Modelo de ML.
  ![ML](/media/Modelo.jpg)


## Cómo ejecutar

1. Correr `00_setup` **una vez**.
2. Correr el Job diario, con las tareas **en orden**: 01 -> 02 -> 03 -> 04 -> 05 -> 07. El parámetro `fecha` de `01` acepta `auto` (el día siguiente al último que llegó), `YYYY-MM-DD`, `backfill` o `pendientes`.
3. `06` se corre cuando cambian los permisos y `08` para demostrar la tolerancia a fallos, después del backfill.

## Bitácora

| clase | tema | pieza que aportó al proyecto | dónde |
|---|---|---|---|
| Semana 7 | Gobernanza de datos (retomada) | Roles con mínimo privilegio, vistas públicas, etiquetas, linaje y contrato de datos de oro | `05`, `06` |
| Semana 9 | Structured Streaming | Auto Loader con checkpoint, `availableNow`, `foreachBatch` y deduplicación por `(MMSI, BaseDateTime)` | `02`, `03` |
| Semana 10 | Kafka aplicado: offsets, deduplicación y garantías de entrega | Escrituras idempotentes (`txnAppId`, `txnVersion`), *anti-join* contra plata, demostración de fallos | `03`, `08` |
| Semana 12 | Arquitecturas, pipelines declarativos y orquestación | Medallion con calidad como compuerta y cuarentena; Job con parámetro de fecha, reintentos y programación diaria | `00_setup`, `01`–`05` |
| Semana 14 | MLOps | Características desde oro, línea base, partición temporal, MLflow, modelo en UC con alias `@champion` | `07` |

## Bono: Delta Sharing (no ejecutado)

Los notebooks `09` (proveedor, Open Sharing por token) y `10` (consumidor en Free Edition) quedaron listos, pero
no se pudieron correr: publicar un share exige los privilegios `CREATE SHARE` y `CREATE RECIPIENT` sobre el
metastore del workspace institucional, se solicitaron y no hubo respuesta. Queda la implementación la lista como el desarrollo del bono entendiendo las limitaciones.
