# Descripción General del Proyecto

**Alerta360** busca crear una red ciudadana confiable y colaborativa, permitiendo que los usuarios reporten incidentes urbanos en tiempo real y reciban notificaciones relevantes según su ubicación.

### 🌍 Funcionalidades principales (MVP)
- Enviar y recibir alertas en tiempo real (robos, huecos, cortes de energía, inundaciones, etc.).
- Visualizar alertas en un mapa (Mapbox).
- Autenticación segura con correo o redes sociales (Supabase Auth).
- Perfil básico de usuario (nombre, zona, contacto opcional).
- IA que clasifica alertas por tipo (seguridad, infraestructura, clima) y sugiere las más relevantes por zona.
- Notificaciones push locales para alertas cercanas.
- Panel de comunidad por barrio (feed de alertas junto con comentarios).

### ⚙️ Tecnologías propuestas
| Componente | Herramienta / Servicio | Función |
|-------------|------------------------|----------|
| Frontend | **Expo (React Native)** | Interfaz móvil multiplataforma |
| Backend | **Supabase** | Autenticación, base de datos y API REST |
| Base de datos | **PostgreSQL (en Supabase)** | Almacenamiento estructurado |
| Mapas | **Mapbox API (Free Tier)** | Visualización y geolocalización |
| IA | **API ligera (HuggingFace o OpenAI)** | Clasificación automática de alertas |
| Notificaciones | **Expo Notifications** | Envío de alertas en tiempo real |

---

### 📊 Arquitectura básica
```plaintext
[ Usuario / App (Expo) ]
          ↓
 [ API Supabase (Auth + CRUD de alertas) ]
          ↓
 [ Base de datos PostgreSQL ]
          ↓
 [ API de IA externa (clasificación de alertas) ]
          ↓
 [ Mapbox API (geolocalización) ]
