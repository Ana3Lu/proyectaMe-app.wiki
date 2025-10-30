## ⚙️ Modelo Cliente-Servidor

El sistema sigue una arquitectura robusta de **Cliente-Servidor** donde **Supabase** actúa como el *backend-as-a-service* centralizado, facilitando la comunicación entre la app, la base de datos y los servicios de terceros.


### Diagrama Arquitectónico

La siguiente figura ilustra las interacciones de los componentes principales de **SkillQuest**, mostrando las direcciones de las Solicitudes y Respuestas junto con sus respectivos protocolos.

<img width="785" height="600" alt="Diagrama del Modelo Cliente Servidor de SkillQuest" src="https://github.com/user-attachments/assets/e2164cf8-fbb9-4081-91c0-e3bfc03bfd9b" />

### Componentes y Protocolos

| Componente | Servicio | Función | Comunicación |
| :--- | :--- | :--- | :--- |
| **Frontend** | Expo (React Native) | Interfaz móvil y flujo de misiones. | **→ HTTP/REST** (Servidor) |
| **Backend** | Supabase | Gestión de Auth, usuarios, progreso y comunidad. | **← HTTP/REST** (Cliente) / **→ SQL/REST** (DB) / **→ HTTP/REST** (APIs Externas) |
| **Base de Datos** | PostgreSQL | Almacenamiento cifrado de datos. | **← SQL/REST** (Servidor) |
| **IA (Robby)** | Gemini / Ollama / HuggingFace | Procesamiento de texto y análisis personalizado. | **← HTTP/REST** (Servidor) |
| **API externa** | Coursera / Khan / Google books | Recomendaciones educativas. | **← HTTP/REST** (Servidor) |