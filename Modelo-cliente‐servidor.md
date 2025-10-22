# Modelo cliente-servidor

**Modelo general:**
- **Cliente (App Expo):** interfaz móvil (React Native + Expo).  
- **Servidor (Supabase):** gestiona autenticación, almacenamiento y base de datos (PostgreSQL).  
- **IA (API externa):** analiza alertas y genera predicciones.  
- **Mapas (API Mapbox o Google Maps):** muestra ubicaciones en tiempo real.

(Diagrama modelo)

## Flujo básico:
1. El usuario crea o visualiza una alerta desde su app.  
2. La app envía datos al backend (Supabase).  
3. Supabase almacena y distribuye la información a los demás usuarios conectados.  
4. La IA analiza el historial y genera recomendaciones predictivas.  
5. El mapa se actualiza en tiempo real.
