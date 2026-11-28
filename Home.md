# 📱 Vinilos - Aplicación Móvil (Grupo 12)

Wiki del proyecto **Vinilos móvil**, desarrollado en el curso *MISW4203 - Ingeniería de Software para Aplicaciones Móviles* (Maestría en Ingeniería de Software, Universidad de los Andes).

**The Software Design Company (TSDC)** nos contrató para construir la versión móvil de Vinilos, una app de catálogo de álbumes, artistas y coleccionistas de música. Ya existe una versión web; nuestro reto es replicar su funcionalidad en una **app Android nativa en Kotlin**, respetando las restricciones de hardware y el modelo de programación de Android.

| | |
| :--- | :--- |
| **Repositorio** | [willihamer/MISW4203-MOBILE-GRUPO-12](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12) |
| **Tablero y backlog del equipo** | [GitHub Projects](https://github.com/users/willihamer/projects/5) · [Backlog en la wiki](Backlog-de-Producto) |
| **Prototipo (Figma)** | [Vinilos APP en Figma](https://www.figma.com/design/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?node-id=0-1) · Prototipo navegable: [flujo visitante](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-2&starting-point-node-id=1%3A2) · [flujo coleccionista](https://www.figma.com/proto/catkjQFyU8dTXPvyGDPYbF/Vinilos-APP?page-id=0%3A1&node-id=1-228&starting-point-node-id=1%3A228) · [detalle del prototipo](Prototipo-UX-UI) |
| **Backend (API REST)** | [BackVynils - TheSoftwareDesignLab](https://github.com/TheSoftwareDesignLab/BackVynils) |
| **Arquitectura** | [MVVM · Repository · Service Adapter · Android Jetpack](Dise%C3%B1o-de-Arquitectura) |

---

## 👥 Equipo

| Integrante | Correo | GitHub |
| :--- | :--- | :--- |
| Diego Alejandro Buitrago Quintero | d.buitragoq@uniandes.edu.co | [@diegobuit](https://github.com/diegobuit) |
| Guerel García Quispe | g.garciaq@uniandes.edu.co | [@guerelgq](https://github.com/guerelgq) |
| Juan Diego Bolaños Peña | jd.bolanosp1@uniandes.edu.co | [@juandiego-uniandes](https://github.com/juandiego-uniandes) |
| William Hamer Patarroyo | w.patarroyo@uniandes.edu.co | [@willihamer](https://github.com/willihamer) |

Reunión obligatoria: **lunes, 8:30 p. m. - 9:30 p. m. (GMT-5), Google Meet**. Roles, reglas y GitFlow: **[Equipo y acuerdos](Equipo-y-Acuerdos)**.

---

## 🗺️ Secciones por sprint

| Sprint | Semanas | Alcance | Estado |
| :--- | :---: | :--- | :---: |
| 📌 **[Inception](Inception)** | 1-2 | Backlog, planeación, tablero, prototipo UX/UI | ✅ Completo |
| 🚀 **[Sprint 1](Sprint-1)** | 3-4 | HU01, HU02 + arquitectura base | ✅ Completo |
| 🚀 **[Sprint 2](Sprint-2)** | 5-6 | HU05 a HU08 + análisis de desempeño | ✅ Completo |
| 🚀 **[Sprint 3](Sprint-3)** | 7-8 | HU09 a HU12 + análisis de desempeño, accesibilidad y pruebas de reconocimiento | 🟡 [Release v3.0.0](https://github.com/willihamer/MISW4203-MOBILE-GRUPO-12/releases/tag/v3.0.0) publicado; falta la retrospectiva |

---

## 📅 Bitácora semanal

Evidencia de las reuniones y documentos producidos cada semana.

| Semana | Sprint | Evidencia de reunión | Documentos de la semana |
| :---: | :--- | :--- | :--- |
| 1 | Inception | [Acta semana 1](Acta-Semana-1) | [Contrato de equipo](Acta-Semana-1#2-acuerdos-y-compromisos-del-equipo) · [Backlog](Backlog-de-Producto) · [Tablero, milestones y labels](Tablero-Milestones-y-Labels) |
| 2 | Inception | [Acta semana 2](Acta-Semana-2) | [Prototipo UX/UI](Prototipo-UX-UI) · Retrospectiva de [Inception](Inception#-retrospectiva-de-inception) |
| 3 | Sprint 1 | [Acta semana 3](Acta-Semana-3) | [Planeación del Sprint 1](Acta-Semana-3#planeacion-sprint-1) · [Backlog](Backlog-de-Producto) |
| 4 | Sprint 1 | [Acta semana 4](Acta-Semana-4) | [Diseño de arquitectura](Dise%C3%B1o-de-Arquitectura) · [Resultados de integración](Resultados-de-Pruebas-2026-10-31) |
| 5 | Sprint 2 | [Acta semana 5](Acta-Semana-5) | [Asignación de HU05 a HU08](Acta-Semana-5#4-asignación-de-historias-de-usuario) · [Pruebas de HU05](Pruebas-HU05) · [Resultados de pruebas](Resultados-de-Pruebas-2026-11-08) |
| 6 | Sprint 2 | [Acta semana 6](Acta-Semana-6) | [Revisión de la nota del Sprint 1](Acta-Semana-6#3-revisión-de-la-nota-del-sprint-1) · [Estrategia de pruebas](Estrategia-de-Pruebas-Sprint-2) |
| 7 | Sprint 3 | [Acta semana 7](Acta-Semana-7) | [Asignación de HU09 a HU12](Acta-Semana-7#4-asignación-de-historias-del-sprint-3) · [Accesibilidad del Sprint 3](Accesibilidad-Sprint-3) |
| 8 | Sprint 3 | [Acta semana 8](Acta-Semana-8) | [Tareas transversales de la entrega final](Acta-Semana-8#4-tareas-transversales-para-la-entrega-final) · [Reportes de defectos del Sprint 3](Reportes-de-Defectos-Sprint-3) |

---

## 📋 Alcance del proyecto

| ID | Historia de usuario | Rol | Puntos | Sprint |
| :---: | :--- | :--- | :---: | :---: |
| HU01 | Consultar catálogo de álbumes | Visitante | 5 | 1 |
| HU02 | Consultar detalle de un álbum | Visitante | 5 | 1 |
| HU03 | Consultar listado de artistas | Visitante | 3 | 2 |
| HU04 | Consultar detalle de un artista | Visitante | 5 | 2 |
| HU05 | Consultar listado de coleccionistas | Visitante | 3 | 2 |
| HU06 | Consultar detalle de un coleccionista | Visitante | 5 | 2 |
| HU07 | Crear un álbum | Coleccionista | 8 | 2 |
| HU08 | Asociar tracks a un álbum | Coleccionista | 5 | 2 |
| HU09 | Comentar un álbum | Coleccionista | 5 | 3 |
| HU10 | Agregar artistas favoritos | Coleccionista | 3 | 3 |
| HU11 | Agregar álbum a coleccionista | Coleccionista | 5 | 3 |
| HU12 | Agregar músicos a una banda | Coleccionista | 3 | 3 |

Detalle, criterios de aceptación y tareas: **[Backlog de producto](Backlog-de-Producto)**. Pantallas y recorridos: **[Diseño por historia](Diseno-por-Historia)**.
