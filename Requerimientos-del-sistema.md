## 📝 Requerimientos del Sistema

### Funcionales (QUÉ hace el sistema)

| ID | Requerimiento | Descripción |
|:---|:---|:---|
| **RF01** | **Autenticación Multi-método** | El sistema debe permitir a los usuarios registrarse e iniciar sesión utilizando email/contraseña y proveedores sociales (Google/Facebook). |
| **RF02** | **CRUD de Alertas** | El usuario podrá crear, editar o eliminar sus propias alertas, incluyendo ubicación GPS automática, título y descripción. |
| **RF03** | **Visualización de Mapa Interactivo** | El mapa debe mostrar todas las alertas activas con marcadores agrupados (clustering) y permitir filtrado por categoría (Seguridad, Infraestructura, Clima). |
| **RF04** | **Clasificación por IA** | La **IA debe clasificar automáticamente** la alerta (basándose en el texto de la descripción) en una de las categorías principales y asignarle un nivel de riesgo inicial. |
| **RF05** | **Notificaciones Geolocalizadas** | El sistema debe enviar notificaciones push en tiempo real solo a los usuarios dentro de un radio configurable de la alerta. |
| **RF06** | **Mecanismo de Validación** | Los usuarios deben poder **votar** (validar o marcar como falsa) una alerta para determinar su fiabilidad. |

### No Funcionales (CÓMO se comporta el sistema)

| ID | Requerimiento | Descripción |
|:---|:---|:---|
| **RNF01** | **Rendimiento (Mapa)** | El tiempo máximo de carga y renderizado del mapa debe ser **inferior a 5 segundos** en redes 4G. |
| **RNF02** | **Compatibilidad** | La app debe ser compatible con las dos últimas versiones principales de **iOS y Android**. |
| **RNF03** | **Seguridad** | Todos los datos deben ser transferidos usando **HTTPS** y la autenticación debe estar asegurada con **JWT (JSON Web Tokens)** gestionados por Supabase. |
| **RNF04** | **Escalabilidad** | El backend debe poder soportar un crecimiento de hasta **5,000 usuarios activos** diarios sin degradación del rendimiento de la API. |
| **RNF05** | **Usabilidad** | El diseño de la interfaz (UI) debe ser **intuitivo y accesible**, permitiendo el uso con una sola mano en el 80% de las funciones principales. |

---