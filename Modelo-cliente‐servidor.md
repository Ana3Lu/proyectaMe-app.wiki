## ⚙️ Modelo Cliente-Servidor

El sistema sigue una arquitectura robusta de **Cliente-Servidor** donde **Supabase** actúa como el *backend-as-a-service* centralizado, facilitando la comunicación entre la app, la base de datos y los servicios de terceros.


### Diagrama Arquitectónico

La siguiente figura ilustra las interacciones de los componentes principales de **ProyectaMe**, mostrando las direcciones de las Solicitudes y Respuestas junto con sus respectivos protocolos.

<img width="785" height="600" alt="Diagrama del Modelo Cliente Servidor de ProyectaMe" src="https://github.com/user-attachments/assets/e2164cf8-fbb9-4081-91c0-e3bfc03bfd9b" />


### Componentes y Protocolos

Componente | Servicio | Función | Comunicación
-- | -- | -- | --
Frontend | Expo (React Native) | Interfaz móvil y simulaciones. | → HTTP/REST
Backend | Supabase | Autenticación, progreso y comunidad. | ↔ REST / SQL
Base de Datos | PostgreSQL | Almacenamiento cifrado y seguro. | ← SQL
IA (Robby) | Gemini / Ollama | Procesamiento de texto y afinidades. | ← HTTP/REST
API Externa | Google Books | Recomendaciones, lecturas y recursos. | ← HTTP/REST


#### Flujo técnico del MVP:
1. Registro e inicio de sesión.
2. Selección de simulación.
3. Envío de decisiones a Robby (IA).
4. Robby devuelve análisis JSON con afinidades.
5. Supabase almacena progreso.
6. El mapa vocacional se actualiza y muestra recomendaciones.
7. El usuario puede compartir reflexiones o logros.