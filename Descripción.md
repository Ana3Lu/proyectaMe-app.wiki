# Descripción General del Proyecto

**Alerta360** busca crear una red ciudadana confiable y colaborativa, permitiendo que los usuarios reporten incidentes urbanos en tiempo real y reciban notificaciones relevantes según su ubicación.

### 🌍 Funcionalidades principales (MVP)
- Enviar y recibir alertas en tiempo real (robos, huecos, cortes de energía, inundaciones, etc.).
- Visualizar alertas en un mapa (Mapbox).
- Autenticación segura con correo o redes sociales (Supabase Auth).
- Perfil básico de usuario (nombre, zona, contacto opcional).
- IA que clasifica la alerta y genera un "Resumen de Riesgo" (texto corto y preventivo) a partir de la alerta (ej: "Riesgo alto, proceda con precaución") para darle valor inmediato al usuario.
- Notificaciones push locales para alertas cercanas.
- Panel de comunidad por barrio (feed de alertas junto con comentarios).

### 💰 Modelo de Sostenibilidad (Monetización)
El modelo de negocio se basa en la estrategia **Freemium**, donde el uso básico de la red ciudadana es gratuito para maximizar la participación y la recolección de datos (el activo principal).
| Estrategia de Ingreso | Descripción |
|---------------|------------------------|
| **Freemium Básico** | Gratuito para usuarios individuales (reporte, visualización, notificaciones). |
| **Planes B2B (Proyección)** | **Suscripciones pagadas** dirigidas a conjuntos residenciales o empresas que requieran: 1. Paneles de gestión de alertas internas y privadas. 2. Acceso a analítica de riesgos geolocalizada para su zona de interés. |
| **Patrocinios Selectos** | Integración de patrocinios no intrusivos (banners geolocalizados o menciones de "Zona Protegida") de servicios relevantes (seguridad, seguros, etc.). |


### ⚙️ Tecnologías propuestas
| Componente | Herramienta / Servicio | Función |
|-------------|------------------------|----------|
| Frontend | **Expo (React Native)** | Interfaz móvil multiplataforma |
| Backend | **Supabase** | Autenticación, base de datos y API REST |
| Base de datos | **PostgreSQL (en Supabase)** | Almacenamiento estructurado |
| Mapas | **Mapbox API (Free Tier)** | Visualización y geolocalización |
| IA | **API ligera (HuggingFace o OpenAI)** | Clasificación automática de alertas y generación de resumen de riesgo. |
| Notificaciones | **Expo Notifications** | Envío de alertas en tiempo real |
