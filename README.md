# Análisis de Comportamiento de Clientes – ConnectaTel

## 📋 Descripción del proyecto

Análisis de datos como parte de un proyecto de bootcamp de Data Analytics. ConnectaTel es una empresa ficticia de telecomunicaciones con operaciones en México y Colombia. El objetivo fue entender el comportamiento real de uso de los clientes (llamadas y mensajes), detectar valores atípicos y construir segmentos de clientes accionables para optimizar la oferta comercial.

## 💡 Preguntas de negocio

- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?
- ¿Qué patrones pueden ayudar a diseñar mejores planes y mejorar la satisfacción del cliente?

## 🗂️ Datasets utilizados

| Archivo | Descripción |
|---|---|
| `plans.csv` | Catálogo de planes (precio, minutos y GB incluidos, costo por extra) |
| `users_latam.csv` | Datos demográficos de clientes (edad, ciudad, fecha de registro, plan, churn) |
| `usage.csv` | Detalle de uso real: llamadas (duración) y mensajes (longitud) |

## 🛠️ Herramientas

- Python
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## 🔄 Metodología

1. **Carga y exploración**: revisión de estructura, tipos de dato y dimensiones de los tres datasets.
2. **Identificación de problemas de calidad**: conteo de nulos, detección de sentinels y de fechas fuera de rango.
3. **Limpieza de datos**:
   - Sentinel `-999` en `age` → reemplazado con la mediana.
   - Sentinel `"?"` en `city` → reemplazado por valores nulos.
   - Fechas de registro con año futuro (2026) → marcadas como inválidas.
   - Nulos estructurales en `duration` y `length` (dependientes del tipo de registro: llamada vs. mensaje) → conservados como faltantes, sin imputar.
4. **Agregación por usuario**: construcción de un perfil de cliente (`user_profile`) combinando datos demográficos con métricas de uso: cantidad de llamadas, mensajes y minutos totales.
5. **Estadística descriptiva**: medidas de tendencia central, dispersión y distribución por variable y por categoría (ciudad, tipo de plan).
6. **Detección de outliers**: histogramas, boxplots y método IQR sobre `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`.
7. **Segmentación de clientes**:
   - Por nivel de uso: *Bajo uso*, *Uso medio*, *Alto uso*.
   - Por edad: *Joven* (<30), *Adulto* (30-59), *Adulto Mayor* (60+).
8. **Insights y recomendaciones de negocio**.

## 📊 Principales hallazgos

- **Calidad de datos**: los problemas detectados fueron puntuales (sentinel `-999` en edad, sentinel `"?"` en ciudad, 40 fechas de registro futuras) y se corrigieron sin pérdida relevante de información. Los altos porcentajes de nulos en `churn_date`, `duration` y `length` resultaron ser estructurales (no errores), por lo que se conservaron como faltantes.
- **Segmentación por uso**: el 73.6% de los clientes se ubica en "Uso medio", 19.5% en "Bajo uso" y 7% en "Alto uso".
- **Segmentación por edad**: ~50.5% de los clientes son "Adulto", ~30.5% "Adulto Mayor" y ~19% "Joven".
- **Outliers**: se identificaron clientes con consumo notablemente más alto en mensajes, llamadas y, sobre todo, minutos de llamada (la variable con mayor sesgo). No se encontró evidencia de que sean errores de captura, por lo que se interpretan como un segmento real de clientes de alto consumo.

## 💡 Recomendaciones

- Diseñar un plan o add-on específico para el segmento de "Alto uso" y los clientes con consumo atípico de minutos de llamada.
- Evaluar una oferta diferenciada para el segmento "Joven", el más pequeño de la base.
- Cruzar los segmentos de uso y edad con el tipo de plan contratado (Básico/Premium) para identificar oportunidades de upsell o migración de plan.

## 📁 Contenido del repositorio

- `Proyecto_ConnectaTel.ipynb` — Notebook con el análisis completo, paso a paso.
- `README.md` — Este documento.

## ✍️ Autor

Proyecto desarrollado como parte de un bootcamp de Data Analytics.
