## 🌐 Modelo Cliente-Servidor de Alerta360

El sistema sigue una arquitectura robusta de **Cliente-Servidor** donde **Supabase** actúa como el *backend-as-a-service* centralizado, facilitando la comunicación entre la app, la base de datos y los servicios de terceros.

### Diagrama Arquitectónico
La siguiente figura ilustra las interacciones de los componentes principales de **Alerta360**, mostrando las direcciones de las Solicitudes y Respuestas junto con sus respectivos protocolos.

<img width="799" height="711" alt="Diagrama del Modelo Cliente Servidor de Alerta360" src="https://github.com/user-attachments/assets/6a170be5-234e-4648-9f8c-56d839f6fbd0" />

### Componentes y Protocolos
| Componente | Función Principal | Comunicación |
| :--- | :--- | :--- |
| **Cliente (App móvil - Expo Go)** | Interfaz de usuario para reportar y visualizar alertas. | **→ HTTP/REST** (Servidor) |
| **Servidor (Supabase API)** | **API Gateway** y *middleware*. Gestión de Auth, CRUD y orquestación de servicios externos. | **← HTTP/REST** (Cliente) / **→ SQL/REST** (DB) / **→ HTTP/REST** (APIs Externas) |
| **Base de Datos (PostgreSQL)** | Almacenamiento estructurado de alertas, usuarios, y data de clasificación de IA. | **← SQL/REST** (Servidor) |
| **Servicios Externos (IA API + Mapbox)** | Lógica especializada: Clasificación automática de alertas (IA) y geolocalización/visualización (Mapbox). | **← HTTP/REST** (Servidor) |

---

### 🔄 Flujo Típico: Reporte de Alerta
1.  **Solicitud de Alerta:** El **Cliente (App Expo)** envía una **Solicitud** (datos de la alerta) al **Servidor (Supabase)** a través de **HTTP/REST**.
2.  **Proceso de Servidor:** El **Servidor** valida la solicitud, la registra en la **Base de Datos** (usando **SQL/REST**), y luego inicia la lógica de negocio.
3.  **Llamada a Servicios Externos:** El **Servidor** invoca a la **IA API** y **Mapbox** (usando **HTTP/REST**) para obtener la clasificación de riesgo y la información geográfica precisa, antes de actualizar la alerta en la DB.
4.  **Respuesta y Difusión:** El **Servidor** envía la **Respuesta** de confirmación al **Cliente** que la originó y, en paralelo, utiliza **Expo Notifications** para enviar alertas push a los usuarios cercanos.