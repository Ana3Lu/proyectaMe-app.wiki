## ✅ Criterios de Éxito - Alerta360

Estos estándares definen cuándo una parte del proyecto ha alcanzado un objetivo propuesto, manteniendo la viabilidad con un stack MVP (Expo/Supabase).

| Objetivo | Criterio de Éxito | Comportamiento Deseado |
|:---|:---|:---|
| **Latencia de Alerta** | Una alerta debe enviarse y reflejarse en el mapa en menos de **5 segundos** el 90% del tiempo. | Uso de las capacidades **Realtime** de Supabase para una propagación rápida de la información. |
| **IA para Clasificación** | La IA debe clasificar correctamente el **85%** de las alertas en las categorías predefinidas (Seguridad, Infraestructura, Clima). | Usar un modelo pre-entrenado para el *zero-shot classification* (clasificación sin entrenamiento). |
| **IA para Resumen de Riesgo** | El resumen generado por la IA debe ser **relevante y accionable** según la alerta en el **90%** de los casos. | Prueba humana rápida (*smoke test*) para validar la calidad del *prompt* de generación de texto. |
| **Usabilidad (MVP)** | Los usuarios deben poder completar el flujo de "Reportar una Alerta" en menos de **4 pasos** desde el inicio. | Interfaz de usuario intuitiva y de mínima fricción. |
| **Disponibilidad** | La aplicación debe tener un *uptime* (tiempo de actividad) del **99%** en los servicios críticos (Auth y API). | Monitoreo básico de Supabase. |