# Borrador: Modelo de Proceso — Equipo 4Bytes

**Curso:** Ingeniería de Software I — Semestre 2026-II  
**Guía:** Aprendizaje Autónomo N.º 01  
**Proyecto:** Sistema de Gestión para el Acopio de Leche  
**Integrantes:** jhonsaul1234, jhonfredy77, alexbrayangutirrezhuanca, JaysonSmit

---

## Parte 1 — Comparativa de modelos de proceso
> Responsable: **jhonfredy77**

Antes de elegir el modelo, el equipo analizó tres enfoques:

| Modelo       | Características principales | Adecuación al proyecto |
|-------------|----------------------------|------------------------|
| **Cascada**  | Fases secuenciales y rígidas. Todos los requisitos deben definirse al inicio. Difícil adaptarse a cambios. | Baja — el proyecto tiene requisitos que pueden evolucionar al interactuar con los usuarios del acopio. |
| **Incremental** | Se entrega el sistema por partes funcionales. Permite incorporar cambios entre incrementos. | Media — válida, pero no ofrece la visibilidad ni el control de proceso que Scrum brinda. |
| **Ágil (Scrum)** | Sprints cortos, entregas frecuentes, roles definidos, revisión continua. Altamente adaptable. | Alta — permite entregar módulos funcionales de forma iterativa y ajustar según retroalimentación. |

---

## Parte 2 — Modelo elegido y justificación
> Responsable: **alexbrayangutirrezhuanca**

### Modelo elegido: Ágil (Scrum)

El Sistema de Gestión para el Acopio de Leche involucra múltiples módulos interdependientes: gestión de productores, registro de entregas, control de calidad, pagos y reportes. Los usuarios tienen necesidades que se irán precisando a medida que interactúen con el sistema.

El modelo ágil con Scrum es el más adecuado porque:

- **Entregas incrementales por módulo:** Cada sprint puede entregar un módulo funcional. Por ejemplo: Sprint 1 → gestión de productores; Sprint 2 → registro de entregas; Sprint 3 → control de calidad y pagos.
- **Retroalimentación temprana:** Al mostrar avances reales en cada sprint, es posible corregir el rumbo antes de invertir esfuerzo en funcionalidades incorrectas.
- **Gestión de cambios:** Si los criterios de calidad de la leche o los cálculos de pago cambian, Scrum permite incorporarlo al siguiente sprint sin afectar lo ya entregado.
- **Visibilidad del avance:** El tablero de tareas y las revisiones de sprint permiten verificar el progreso real frente al planificado, alineándose con las áreas de **Proceso** y **Gestión de la ingeniería de software** del SWEBOK V4.0.
- **Equipo pequeño:** Con 4 integrantes, los roles de Scrum se adaptan perfectamente a la dinámica del equipo.

---

## Parte 3 — Riesgos y limitaciones
> Responsable: **JaysonSmit**

1. **Alcance difícil de estimar al inicio:** Al no definir todos los requisitos desde el principio, puede ser complicado estimar el esfuerzo total dentro del semestre. Si no se prioriza bien el backlog, el sistema podría quedar incompleto en los módulos más complejos (pagos, reportes).

2. **Dependencia de la disponibilidad del equipo:** Scrum asume reuniones frecuentes (planning, review, retrospectiva). Con cuatro integrantes que tienen otras materias y compromisos académicos, coordinar estos eventos puede reducir la efectividad del proceso si no se realizan de manera consistente.

---

## Referencias

- Washizaki, H. (Ed.). (2024). *Guide to the Software Engineering Body of Knowledge (SWEBOK), Version 4.0*. IEEE Computer Society.
- Sommerville, I. (2016). *Ingeniería de software* (10.ª ed., cap. 2). Pearson.
- Schwaber, K., & Sutherland, J. *La Guía de Scrum* (versión vigente).
