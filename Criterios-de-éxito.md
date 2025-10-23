## ✅ Criterios de Éxito - Alerta360

Estos estándares definen cuándo una parte del proyecto ha alcanzado un objetivo propuesto, manteniendo la viabilidad con un stack MVP (Expo/Supabase).

| Objetivo | Criterio de Éxito | Comportamiento Deseado |
|:---|:---|:---|
| **Latencia de Alerta** | Una alerta debe enviarse y reflejarse en el mapa en menos de **5 segundos** el 90% del tiempo. | Uso de las capacidades **Realtime** de Supabase para una propagación rápida de la información. |
| **IA Funcional** | La IA debe clasificar correctamente el **85%** de las alertas en las categorías predefinidas (Seguridad, Infraestructura, Clima). | Usar un modelo pre-entrenado para el *zero-shot classification* (clasificación sin entrenamiento). |
| **Fiabilidad del Reporte** | El **75%** de las alertas reportadas deben ser validadas por la IA o por al menos 2 usuarios cercanos. | Fomenta la participación comunitaria y reduce las alertas falsas. |
| **Usabilidad (MVP)** | Los usuarios deben poder completar el flujo de "Reportar una Alerta" en menos de **4 pasos** desde el inicio. | Interfaz de usuario intuitiva y de mínima fricción. |
| **Disponibilidad** | La aplicación debe tener un *uptime* (tiempo de actividad) del **99%** en los servicios críticos (Auth y API). | Monitoreo básico de Supabase. |