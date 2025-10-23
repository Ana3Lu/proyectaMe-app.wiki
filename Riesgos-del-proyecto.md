## ⚠️ Riesgos del Proyecto

Los siguientes son posibles eventos o condiciones que podrían afectar negativamente el éxito de **Alerta360**, junto con sus planes de mitigación.

| Riesgo | Descripción | Mitigación Técnica / Plan |
|:---|:---|:---|
| **R1: Falsas Alertas (Ruido)** | Usuarios que suben información incorrecta o maliciosa, dañando la credibilidad. | Implementar un **Sistema de Reputación** (karma) y un umbral de **Validación Comunitaria (RF06)**. La IA puede ayudar a descartar spam. |
| **R2: Dependencia de Servicios** | Fallo en la infraestructura de Supabase, Mapbox o la API de IA. | Usar **Cache de Datos** en el cliente para el modo *offline* limitado y tener un plan de migración a otra DB *cloud* (p. ej., Firebase) en caso de fallo crítico de Supabase. |
| **R3: Retraso en el MVP** | El alcance actual supera el límite de **6 meses** del proyecto. | Priorizar estrictamente solo los **RF01, RF02, RF03 y RF04** (Autenticación, CRUD, Mapa, Clasificación IA) para el primer lanzamiento. |
| **R4: Integración de IA Costosa** | El uso de APIs de IA (OpenAI/HuggingFace) supera el límite gratuito. | **Limitar** el análisis de IA solo a las alertas recién creadas (no al historial) y usar modelos de lenguaje **más ligeros y económicos** (o auto-alojados). |
| **R5: Inexactitud del GPS** | Los reportes tienen un margen de error de ubicación alto. | Forzar la obtención del GPS al momento del reporte y permitir al usuario **arrastrar el marcador** en el mapa para corregir manualmente la ubicación (como *fallback*). |