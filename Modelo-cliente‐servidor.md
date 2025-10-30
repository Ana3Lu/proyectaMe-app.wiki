## ⚙️ Modelo Cliente-Servidor

El sistema sigue una arquitectura robusta de **Cliente-Servidor** donde **Supabase** actúa como el *backend-as-a-service* centralizado, facilitando la comunicación entre la app, la base de datos y los servicios de terceros.


### Diagrama Arquitectónico

La siguiente figura ilustra las interacciones de los componentes principales de **ProyectaMe**, mostrando las direcciones de las Solicitudes y Respuestas junto con sus respectivos protocolos.

<img width="785" height="600" alt="Diagrama del Modelo Cliente Servidor de ProyectaMe" src="https://github.com/user-attachments/assets/e2164cf8-fbb9-4081-91c0-e3bfc03bfd9b" />


### Componentes y Protocolos

Componente | Servicio | Función | Comunicación
-- | -- | -- | --
Frontend | Expo (React Native) | Interfaz móvil y simulaciones | → HTTP/REST
Backend | Supabase | Auth, progreso, comunidad | ↔ REST / SQL
Base de Datos | PostgreSQL | Almacenamiento cifrado | ← SQL
IA (Robby) | Gemini / Ollama / HuggingFace | Procesamiento de texto y análisis | ← HTTP/REST
API externa | Google Books | Recursos y lecturas sugeridas | ← HTTP/REST


#### ⚙️ Flujo Técnico del MVP
1. Registro e inicio de sesión (Google Auth vía Supabase).
2. Selección de simulación inicial.
3. Envío de decisiones del usuario a Robby (API IA).
4. Robby devuelve análisis JSON con afinidades.
5. Supabase almacena progreso y afinidades.
6. Se actualiza mapa vocacional y se generan sugerencias (libros, retos, comunidad).
7. El usuario puede compartir logros o reflexiones.