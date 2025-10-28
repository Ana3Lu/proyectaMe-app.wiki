## Modelo Cliente-Servidor de Alerta360

El sistema sigue una arquitectura robusta de **Cliente-Servidor** donde **Supabase** actúa como el *backend-as-a-service* centralizado, facilitando la comunicación entre la app, la base de datos y los servicios de terceros.

### Diagrama Arquitectónico
La siguiente figura ilustra las interacciones de los componentes principales de **ReflexIA**, mostrando las direcciones de las Solicitudes y Respuestas junto con sus respectivos protocolos.

<img width="785" height="600" alt="Diagrama del Modelo Cliente Servidor de ReflexIA" src="https://github.com/user-attachments/assets/e2164cf8-fbb9-4081-91c0-e3bfc03bfd9b" />

### Componentes y Protocolos
| Componente | Servicio | Función | Comunicación |
| :--- | :--- | :--- | :--- |
| **Frontend** | Expo (React Native) | Interfaz móvil multiplataforma y con recordatorios (Expo Notifications). | **→ HTTP/REST** (Servidor) |
| **Backend** | Supabase | **API Gateway** y *middleware*. Gestión de Auth, CRUD, cálculo de progreso y métricas (Supabase Edge Functions) y orquestación de servicios externos. | **← HTTP/REST** (Cliente) / **→ SQL/REST** (DB) / **→ HTTP/REST** (APIs Externas) |
| **Base de Datos** | PostgreSQL | Almacenamiento cifrado de reflexiones. | **← SQL/REST** (Servidor) |
| **IA (NLP)** | Gemini / Ollama / HuggingFace | Procesamiento emocional del texto. | **← HTTP/REST** (Servidor) |
| **API externa** | Spotify API | Recomendaciones musicales automáticas. | **← HTTP/REST** (Servidor) |