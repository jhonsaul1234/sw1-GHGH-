# Comparativa de Modelos de Proceso — Equipo 4Bytes

**Proyecto:** Sistema de Gestión para el Acopio de Leche  
**Curso:** Ingeniería de Software I — Semestre 2026-II  
**Responsable:** jhonfredy77

---

## Modelos analizados

### 1. Modelo en Cascada

El modelo en cascada organiza el desarrollo en fases secuenciales: requisitos → diseño → implementación → pruebas → mantenimiento. Cada fase debe completarse antes de pasar a la siguiente.

**Ventajas:**
- Simple de entender y gestionar.
- Documentación completa en cada fase.
- Adecuado cuando los requisitos son muy estables.

**Desventajas:**
- No permite volver atrás fácilmente.
- Los errores detectados tarde son costosos de corregir.
- El cliente no ve resultados hasta el final.

**Adecuación al proyecto:** Baja. Los requisitos del sistema de acopio pueden cambiar al interactuar con los usuarios reales.

---

### 2. Modelo Incremental

El modelo incremental divide el sistema en incrementos funcionales que se desarrollan y entregan de forma progresiva.

**Ventajas:**
- Se entrega valor al cliente desde etapas tempranas.
- Permite incorporar cambios entre incrementos.
- Reduce el riesgo de fracaso total del proyecto.

**Desventajas:**
- Puede ser difícil definir bien cada incremento desde el inicio.
- Requiere buena arquitectura para que los incrementos se integren correctamente.

**Adecuación al proyecto:** Media. Es válido, pero no ofrece la estructura de roles y eventos que Scrum proporciona.

---

### 3. Modelo Ágil — Scrum ✓ ELEGIDO

Scrum organiza el desarrollo en sprints cortos (1-4 semanas), con roles definidos (Product Owner, Scrum Master, equipo de desarrollo), eventos formales (planning, daily, review, retrospectiva) y artefactos (product backlog, sprint backlog, incremento).

**Ventajas:**
- Alta adaptabilidad a cambios en los requisitos.
- Entregas frecuentes de software funcional.
- Transparencia y visibilidad continua del avance.
- Fomenta la colaboración y la mejora continua.

**Desventajas:**
- Requiere disciplina del equipo para cumplir los eventos.
- El alcance final puede ser incierto al inicio.

**Adecuación al proyecto:** Alta. Permite entregar módulos funcionales sprint a sprint y ajustar según retroalimentación.

---

## Resumen comparativo

| Criterio | Cascada | Incremental | Ágil (Scrum) |
|---------|---------|-------------|--------------|
| Adaptación a cambios | Baja | Media | Alta |
| Entregas tempranas | No | Sí | Sí |
| Visibilidad del avance | Baja | Media | Alta |
| Gestión de riesgos | Reactiva | Parcial | Proactiva |
| Adecuación al proyecto | Baja | Media | **Alta** |

---

**Decisión:** El equipo 4Bytes adopta **Scrum** como modelo de proceso para el desarrollo del Sistema de Gestión para el Acopio de Leche.
