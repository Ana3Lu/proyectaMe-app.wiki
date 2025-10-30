# 🧭 Descripción General del Proyecto 

**ProyectaMe** es un ecosistema digital de orientación vocacional basado en experiencias inmersivas. Su propósito es que los usuarios vivan el trabajo, no solo lo imaginen.
  

### 🌟 Funcionalidades principales

Funcionalidad | Descripción
-- | --
Simulaciones Vocacionales | Escenarios interactivos basados en profesiones reales.
Mapa de Ámbitos Vocacionales | Visualización dinámica del progreso por áreas.
Perfil de Afinidades | Resumen gráfico y textual de fortalezas y sectores más afines.
Recomendaciones Formativas | Cursos, talleres o lecturas sugeridas según perfil.
Comunidad Educativa | Publicaciones, reacciones y retos semanales.
Sistema de Logros | Insignias por constancia, exploración y participación.
Modo reflexión | Conversaciones breves con Robby.


#### 🎮 Enfoque Central: Simulaciones Vocacionales

Cada Simulación es una experiencia inmersiva (5–7 minutos) donde el usuario asume un rol profesional y debe tomar decisiones en situaciones cotidianas de esa área. 

A partir de estas, se revelan patrones y afinidades hacia distintos ámbitos vocacionales, permitiendo que Robby genere un perfil de afinidad:

| Ámbito                         | Descripción                            | Ejemplo de Simulación                                   |
| ------------------------------ | -------------------------------------- | ------------------------------------------------------- |
| Ciencias y Salud            | Servicio, empatía, decisiones éticas.  | Atiende una emergencia médica bajo presión.             |
| Arte y Creatividad          | Innovación, sensibilidad estética.     | Diseña una campaña visual con propósito social.         |
| Tecnología e Innovación     | Análisis, lógica, pensamiento crítico. | Corrige un fallo crítico en una app en tiempo real.     |
| Educación y Comunicación | Escucha, liderazgo, enseñanza.         | Maneja una clase con conflicto entre estudiantes.       |
| Ambiente y Sostenibilidad   | Responsabilidad y acción ecológica.    | Propón soluciones sostenibles para una comunidad rural. |
| Gestión y Liderazgo         | Estrategia, trabajo colaborativo.      | Coordina un proyecto con recursos limitados.            |

Cada simulación fortalece entre 2–3 ámbitos y se refleja en el mapa visual de progreso, que evoluciona conforme el usuario explora más áreas.


#### 🤖 Robby – La IA que Te Acompaña

Robby es el mentor virtual y analista vocacional del sistema. No busca reemplazar la reflexión humana, sino potenciarla con empatía y propósito.

1. **En las simulaciones:**
   - Presenta el contexto y las decisiones posibles.
   - Evalúa las decisiones del usuario y genera retroalimentación narrativa.
   - Devuelve un resumen de afinidades y fortalezas.
2. **En el perfil global:**
   - Sintetiza las áreas con mayor afinidad.
   - Sugiere próximos retos o profesiones para explorar.
3. **En modo orientación/reflexión:**
   - Mantiene conversaciones breves (3–5 mensajes diarios en versión Free).
   - Ayuda al usuario a identificar metas o resolver dudas sobre sus intereses.

#### 💬 Comunidad Viva y Sostenible

La comunidad es clave para que los usuarios mantengan el hábito y el interés.
No es solo un “foro”, sino un espacio de intercambio de experiencias vocacionales.

**Funciones clave:**
- Publicar reflexiones después de cada simulación (“Lo que aprendí siendo chef por un día…”).
- Comentar o reaccionar empáticamente a publicaciones de otros (sin juicios ni calificaciones).
- Participar en retos semanales por ámbito vocacional, como:
  - “Semana de la Creatividad: diseña una solución innovadora para un problema cotidiano.”
- Recibir contenidos sugeridos automáticamente por la app (API externa):
  - “¿Sabías que…?”
  - Historias reales de profesionales.
  - Mini lecturas o videos inspiradores.

Esto mantiene viva la comunidad, incentivando la exploración continua y la conexión con otros usuarios.


#### 🌐 Integración con API Externa 

Para el MVP se usará Google Books API, ya que:
- Es gratuita y de amplio acceso.
- Permite enriquecer la experiencia con lecturas, biografías y recursos formativos sobre cada ámbito vocacional.
- Los resultados pueden mostrarse en el feed o en las recomendaciones personalizadas.


### 💰 Modelo de Negocio y Monetización

| Estrategia de Ingreso | Descripción | Valor |
|--------------------|-----------|---------|
| **Freemium** | Simulaciones básicas y Robby limitado. | Democratiza acceso. |
| **Premium (B2C)** | IA avanzada (Robby Pro), perfil detallado, simulaciones exclusivas. | Valor individual y formativo. |
| **Institucional (B2B)** | Licencias educativas y dashboards vocacionales. | Escalabilidad ética. |
| **Marketplace (Futuro)** | Cursos y mentorías por ámbito vocacional. | Comunidad sostenible. |
