# 👥 Equipo y acuerdos de trabajo

> Resumen del contrato de equipo firmado en la reunión de la semana 1. Texto completo en el **[Acta de la semana 1](Acta-Semana-1)**.

## Integrantes y roles

| Integrante | Correo | GitHub | Responsabilidad en Inception |
| :--- | :--- | :--- | :--- |
| Diego Alejandro Buitrago Quintero | d.buitragoq@uniandes.edu.co | [@diegobuit](https://github.com/diegobuit) | `<por definir>` |
| Guerel García Quispe | g.garciaq@uniandes.edu.co | [@guerelgq](https://github.com/guerelgq) | `<por definir>` |
| Juan Diego Bolaños Peña | jd.bolanosp1@uniandes.edu.co | [@juandiego-uniandes](https://github.com/juandiego-uniandes) | Diseño UX/UI y prototipo navegable |
| William Hamer Patarroyo | w.patarroyo@uniandes.edu.co | [@willihamer](https://github.com/willihamer) | `<por definir>` |

Todos los integrantes implementan historias de usuario.

---

## ⏰ Reuniones

| Reunión | Cuándo | Medio | Propósito |
| :--- | :--- | :--- | :--- |
| **Sincronización semanal (obligatoria)** | Lunes, 8:30 p. m. – 9:30 p. m. (GMT-5) | Google Meet | Revisar alcance de la semana, asignar responsabilidades en el tablero y resolver dudas |
| Cierre e integración | Jueves o viernes, 8:00 p. m. – 9:00 p. m. | Google Meet | Consolidar avances, pruebas conjuntas y revisión de la rúbrica |

Al final de cada sesión se publica la minuta en Slack (tareas, responsables y fechas) y el acta en esta wiki. Las actas y grabaciones de cada semana están en la [bitácora del inicio](Home#-bitácora-semanal).

---

## 📜 Acuerdos

| # | Acuerdo | En resumen |
| :---: | :--- | :--- |
| 1 | Puntualidad y asistencia | Conectarse 5 min antes. Ausencias por fuerza mayor se avisan con 4 h de anticipación; quien falta revisa la grabación y se pone al día en 24 h. |
| 2 | Comunicación | Slack para coordinación, GitHub para la gestión técnica. Respuesta en máx. 12 h en días hábiles y 4 h en fines de semana o antes de entregas. |
| 3 | Revisión por pares | Nada se integra ni se entrega sin aprobación de al menos un compañero. Todo PR describe su alcance y verifica los criterios de aceptación. |
| 4 | Entrega anticipada y bloqueos | Cada parte individual queda en el repositorio 24 h antes del plazo oficial. Los bloqueos se reportan de inmediato. |
| 5 | Ética y honestidad académica | Se citan fuentes, librerías y herramientas de asistencia. La autoría y la calidad son responsabilidad de todos. |

**Decisiones:** consenso → votación por mayoría simple (3 a 1) → mediación del equipo docente.

**Retrospectiva:** los últimos 15 minutos de la reunión de cierre de cada iteración; el contrato se ajusta si hace falta.

---

## 🌿 Flujo de trabajo con Git (GitFlow)

| Rama | Uso |
| :--- | :--- |
| `main` | Versiones liberadas (una por sprint). Sin commits directos. |
| `release` | Preparación de cada entrega: pruebas en varios dispositivos y versiones de API. |
| `develop` | Integración. Solo recibe Pull Requests. |
| `feature/HUxx-descripcion` | Una rama por HU o tarea, creada desde `develop`. |
| `bugfix/descripcion` | Corrección de defectos encontrados en pruebas. |

- Toda `feature/*` se integra a `develop` mediante PR con **Squash and merge**.
- El PR lo aprueba **otro integrante**, después de revisar el código y correr las pruebas localmente.
- El PR referencia su issue (`Closes #<n>`).
- Para pasar a `main` se ejecutan **todas** las pruebas en diferentes dispositivos y versiones de API de Android.

---

## ✅ Definición de terminado (DoD)

Según el contrato, una tarea está terminada cuando:
1. Cumple los requerimientos técnicos y funcionales solicitados.
2. Superó la revisión por pares (*code review* o lectura crítica del documento).
3. Está integrada y verificada en el artefacto final a entregar.

Para tareas de código además se verifica que:
- Respeta MVVM: la vista no tiene lógica de negocio, el ViewModel no guarda `Context` y el acceso a datos pasa por el Repository.
- No hay operaciones de red ni de disco en el hilo principal.
- La HU tiene sus pruebas E2E en Espresso registradas en el inventario de pruebas.
