# Requerimientos del sistema

## Funcionales
- **RF01:** El sistema debe permitir a los usuarios registrarse e iniciar sesión (Supabase Auth).
- **RF02:** El usuario podrá crear, editar o eliminar alertas con geolocalización.
- **RF03:** El sistema debe enviar notificaciones push en tiempo real.
- **RF04:** El mapa debe mostrar alertas activas y filtrarlas por tipo o zona.
- **RF05:** La IA debe clasificar automáticamente las alertas por categoría.
- **RF07:** Los usuarios pueden validar o comentar las alertas cercanas.

## No funcionales
- **RNF01:** El tiempo máximo de carga del mapa debe ser **< 5 segundos**. 
- **RNF02:** La app debe ser compatible con **iOS y Android**.
- **RNF03:** El backend debe garantizar **disponibilidad mínima del 99%**
- **RNF04:** Los datos deben estar protegidos y autenticados con **JWT**.
- **RNF05:** La interfaz debe ser **intuitiva y accesible** en pantallas pequeñas.
