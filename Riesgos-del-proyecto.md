# Riesgos del proyecto

| Riesgo | Descripción | Mitigación |
|--------|--------------|-------------|
| Falsas alertas | Usuarios que generen información incorrecta. | Moderación junto a un sistema de reputación. |
| Problemas de localización | GPS con errores o zonas sin señal. | Permitir corrección manual de ubicación. |
| Carga del mapa lenta | API Mapbox en zonas de alta densidad. | Uso de markers agrupados (cluster). |
| Dependencia de servicios externos | Supabase o Mapbox podrían fallar. | Modo offline o fallback local. |
| Privacidad de datos | Ubicación sensible del usuario. | Encriptación y consentimiento previo. |
