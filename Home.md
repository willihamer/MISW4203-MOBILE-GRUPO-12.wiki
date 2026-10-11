# 📱 Proyecto Vinilos - Aplicación Móvil

Bienvenido a la Wiki oficial del proyecto **Vinilos (Mobile App)**, desarrollado en el marco del curso *Ingeniería de Software para Aplicaciones Móviles* (MISW - Universidad de los Andes).

---

## 📖 Descripción del Proyecto

**Vinilos** es una aplicación móvil diseñada para coleccionistas y entusiastas de la música que desean explorar, descubrir y gestionar su catálogo de discos de vinilo, consultar información detallada de sus artistas favoritos y conectar con otros coleccionistas.

El objetivo de este proyecto es construir un **Producto Mínimo Viable (MVP)** nativo y robusto en un ciclo de 8 semanas, basado en una arquitectura cliente-servidor consumiendo el backend oficial provisto por The Software Design Lab.

* **Repositorio Backend de Referencia:** [BackVynils (TheSoftwareDesignLab)](https://github.com/TheSoftwareDesignLab/BackVynils)
* **Alcance del MVP:** 8 Historias de Usuario seleccionadas e implementadas a lo largo de 3 iteraciones de desarrollo.

---

## 👥 Equipo de Trabajo y Acuerdos

### Integrantes (Equipo de 4 personas)
| Nombre Completo | Correo Institucional | Rol Principal | Usuario de GitHub |
| :--- | :--- | :--- | :--- |
| [Nombre Integrante 1] | `correo1@uniandes.edu.co` | Desarrollador / UX Lead | `@usuario1` |
| [Nombre Integrante 2] | `correo2@uniandes.edu.co` | Desarrollador / Scrum Lead | `@usuario2` |
| [Nombre Integrante 3] | `correo3@uniandes.edu.co` | Desarrollador / QA Lead | `@usuario3` |
| [Nombre Integrante 4] | `correo4@uniandes.edu.co` | Desarrollador / DevOps Lead | `@usuario4` |

---

### ⏰ Franja de Reunión Semanal Obligatoria
* **Día:** Lunes *(obligatorio según lineamientos)*
* **Horario:** 19:00 - 20:30 (GMT-5) *(Mínimo 1 hora con asistencia total del equipo)*
* **Canal / Enlace:** [Google Meet / Microsoft Teams / Zoom - Enlace a la sala]
* **Objetivo de la sesión:** Sincronización semanal, revisión del sprint backlog, resolución de bloqueos y refinamiento de tareas.

---

### 📜 Reglas de Trabajo en Equipo y Contrato
1. **Puntualidad y Asistencia:** Asistencia puntual obligatoria a la sesión de los lunes. Cualquier ausencia debe notificarse con al menos 24 horas de antelación.
2. **Definición de "Done" (DoD):** Una tarea/issue se considera terminada cuando:
   * El código cumple con los lineamientos de arquitectura y estilo.
   * Cuenta con pruebas unitarias/UI pertinentes.
   * Se ha realizado un Pull Request (PR) revisado y aprobado por al menos un compañero.
   * No rompe la integración continua (CI).
3. **Flujo de Trabajo Git:**
   * La rama `main` contiene únicamente versiones estables.
   * Se trabajará con branches descriptivos: `feature/HU01-catalogo-albumes`, `bugfix/nombre-arreglo`.
   * Todo merge se hace a través de Pull Request con plantilla de descripción.
4. **Comunicación:** El canal oficial y diario para dudas y bloqueos es [Slack / Discord / WhatsApp del equipo]. Respuestas esperadas en un plazo máximo de 12 horas.
5. **Compromiso con el Tablero:** Cada miembro debe mover el estado de sus *issues* en el GitHub Project en tiempo real (de `TO-DO` hasta `Done`).

---

## 🗺️ Estructura de la Wiki (Navegación)

Para consultar el avance y la documentación detallada por fase, visita las secciones correspondientes:

* 📌 **[Sprint 0: Inception (Semanas 1 y 2)](wiki/Inception)**  
  *(Planeación, Backlog inicial, Estimaciones, Actas de reunión y Prototipo UX/UI)*
* 🚀 **[Sprint 1 (Iteración 1)](wiki/Sprint-1)**  
  *(Implementación de HU01 y HU02 - Visualización de Álbumes)*
* 🚀 **[Sprint 2 (Iteración 2)](wiki/Sprint-2)**  
  *(Implementación de HU03, HU04 y HU05 - Artistas y Coleccionistas)*
* 🚀 **[Sprint 3 (Iteración 3)](wiki/Sprint-3)**  
  *(Implementación de HU06, HU07 y HU08 - Detalle coleccionista y Gestión de Álbum/Tracks)*

---

## 📋 Resumen del Backlog de Producto (Alcance del MVP)

El MVP comprende las siguientes 8 Historias de Usuario base distribuidas para las iteraciones de desarrollo[cite: 1]:

| ID | Historia de Usuario | Resumen[cite: 1] | Estimación (Puntos) | Iteración Planeada |
| :---: | :--- | :--- | :---: | :---: |
| **HU01** | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan[cite: 1] | 5 | Sprint 1 |
| **HU02** | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él[cite: 1] | 5 | Sprint 1 |
| **HU03** | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan[cite: 1] | 3 | Sprint 2 |
| **HU04** | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él[cite: 1] | 5 | Sprint 2 |
| **HU05** | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese[cite: 1] | 3 | Sprint 2 |
| **HU06** | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales[cite: 1] | 5 | Sprint 3 |
| **HU07** | Crear un álbum | Como coleccionista quiero agregar un álbum al listado[cite: 1] | 8 | Sprint 3 |
| **HU08** | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo[cite: 1] | 5 | Sprint 3 |

> **Nota:** El desglose completo de tareas técnicas por historia, dependencias y asignaciones se encuentra documentado en la sección **[Inception](wiki/Inception)** y mapeado en el [Tablero GitHub Projects del repositorio](https://github.com/).

---

## 🎨 Prototipo Digital UX/UI (Media Fidelidad)

* **Herramienta:** Figma / Adobe XD
* **Enlace al prototipo interactivo/navegable:** [Ver Wireframe Navegable en Figma](https://www.figma.com/)
* **Alcance del diseño:** Abarca los flujos, pantallas, componentes de interfaz y transiciones para las 8 HUs del MVP (Catálogo de álbumes, detalles, artistas, coleccionistas y formularios de creación/asociación).

---

## 📝 Bitácora de Reuniones

* **Semana 1:** [Acta de Reunión W1 / Enlace a grabación](wiki/Inception#acta-reunión-semana-1) *(Kick-off, acuerdos de equipo y distribución de tareas)*.
* **Semana 2:** [Acta de Reunión W2 / Enlace a grabación](wiki/Inception#acta-reunión-semana-2) *(Revisión preliminar de feedback Uniandes y cierre de Inception)*.