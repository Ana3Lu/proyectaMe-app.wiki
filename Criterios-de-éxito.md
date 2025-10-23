# Criterios de éxito - Alerta360

Los siguientes criterios de éxito definen cuándo una parte del proyecto cumple su propósito técnico y funcional.

| Objetivo | Criterio de éxito | Indicador |
|-----------|------------------|------------|
| Envío y recepción de alertas | Una alerta debe recibirse en menos de **4 segundos** el 90% del tiempo. | Latencia medida en Supabase y cliente. |
| Precisión de ubicación | Margen de error de máximo **40 metros** en la ubicación. | Validación GPS. |
| Verificación de alertas | Al menos **80%** de las alertas deben tener validación por usuarios o IA. | Tasa de verificación cruzada. |
| Estabilidad del sistema | La app debe tener una disponibilidad de **99%** en Supabase. | Logs de uptime. |
| Usabilidad | **80%** de usuarios califican la app ≥4/5 en encuestas internas. | Feedback del usuario. |