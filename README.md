# 🚀 Framework 'Lean AI 2.0' para PyMEs: Ciclo de Vida & Refinamiento de Casos de Uso

Bienvenido al repositorio de documentación del proceso **Lean AI 2.0** para la priorización, refinamiento, desarrollo y despliegue de soluciones de Inteligencia Artificial en Pequeñas y Medianas Empresas.

Esta versión 2.0 incluye el paso crítico de **Refinamiento Técnico y Data Handoff** previo a la Prueba de Concepto (PoC), evitando que los equipos técnicos pierdan tiempo persiguiendo accesos o muestras de datos sin estructurar.

---

## 👥 1. Consolidación de Roles

Para mantener la agilidad operativa sin crear comités pesados, las responsabilidades se concentran en tres figuras:

| Rol Simplificado | Equivalente Corporativo | Responsabilidades |
| :--- | :--- | :--- |
| **Product & Business Owner** | Sponsor, Negocio, Finanzas | Redacta la Ficha Única, entrega la muestra de datos reales (DoR) y aprueba el ROI/presupuesto. |
| **Líder Técnico de IA** | Arquitecto, Data Scientist, SecOps | Filtra en la Matriz de Priorización, valida la *Definition of Ready* (DoR) y calcula el TCO mensual. |
| **Desarrollador / DevOps** | Dev, QA, MLOps, IT Ops | Ejecuta el refinamiento técnico, la PoC *timeboxed* (7-10 días), el despliegue y genera el *Runbook*. |

---

## 🎯 2. Matriz de Priorización de Casos de Uso

En la Fase 1, cada idea (Ficha Única) se evalúa en una sesión de 30 minutos cruzando **Impacto/Valor** contra **Esfuerzo/Dificultad**:

* 🟢 **Cuadrante 1: Ganancias Rápidas (Quick Wins)** — *[Alto Impacto / Bajo Esfuerzo]*: Avanzan de inmediato a la Fase de Refinamiento Técnico.
* 🔵 **Cuadrante 2: Proyectos Estratégicos** — *[Alto Impacto / Alto Esfuerzo]*: Requieren planificación de arquitectura y datos. Se agendan para sprints futuros.
* 🟡 **Cuadrante 3: Tareas Menores** — *[Bajo Impacto / Bajo Esfuerzo]*: Se ejecutan solo si hay capacidad ociosa en el equipo.
* 🔴 **Cuadrante 4: Zona de Descarte** — *[Bajo Impacto / Alto Esfuerzo]*: Se archivan inmediatamente.

---

## 🔄 3. El Flujo End-to-End (4 Fases Ajustadas)

### Fase 1: Entrada y Filtro Express (1-2 días)
1. **Ideación:** El Product Owner redacta la *Ficha Única* (One-Pager) con la necesidad, el KPI a impactar y la fuente de datos.
2. **Priorización:** Sesión de 30 min con el Líder Técnico para ubicar la iniciativa en la Matriz de Priorización.

### Fase 2: Refinamiento Técnico & Data Handoff (2-3 días) ⚠️ *Paso clave Lean AI 2.0*
3. **Muestra de Datos Reales:** El Product Owner entrega entre 5 y 10 ejemplos reales y anonimizados (ej. 10 PDFs de facturas o 5 transcripciones de llamadas).
4. **Contrato I/O:** Definición exacta de la entrada (PDF, audio, JSON) y salida esperada (campos extraídos, texto redactado, tabla).
5. **Cumplimiento de DoR (*Definition of Ready*):** Habilitación de accesos (API Keys, permisos en Google Drive/Cloud Storage). Si no hay datos ni accesos, el caso se pausa en **`Bloqueado: Pendiente por Negocio`**.

### Fase 3: PoC Timeboxed y Aprobación Financiera (1-2 semanas)
6. **Prueba de Concepto (PoC):** El Desarrollador ejecuta una prueba de 7 a 10 días usando modelos o APIs pre-entrenadas sobre el dataset de muestra (*Criterio Fail-Fast*).
7. **Cálculo de TCO & GO Financiero:** El Líder Técnico estima el costo recurrente mensual (tokens, licencias, consumo Cloud) y el Product Owner aprueba directamente sin comités.

### Fase 4: Construcción, Despliegue y Auto-Soporte (2-4 semanas)
8. **Desarrollo Ágil Kanban:** Integración del flujo y configuración de límites de consumo (*Billing Caps*).
9. **Despliegue a Producción:** Entrega al usuario final.
10. **Transición Operativa:** El Desarrollador genera el *Runbook* de soporte Nivel 2 y capacita al usuario.

---

## 📊 4. Diagramas de Proceso (Mermaid.js)

### Flujograma Formal: Ciclo de Vida Lean AI 2.0

```mermaid
flowchart LR
    subgraph F1["Fase 1: Entrada y<br/>Filtro Express (1-2 días)"]
        direction TB
        A(["1. Idea / Ficha Única"]) --> B{"2. Filtro &<br/>Matriz de Prioridad"}
        B -->|"Bajo Impacto /<br/>Alto Esfuerzo"| Z(["Archivar / Descartar"])
        B -->|"Quick Win /<br/>Estratégico"| C["3. Aprobación<br/>de Intención"]
    end

    subgraph F2["Fase 2: Refinamiento Técnico<br/>& Data Handoff (2-3 días)"]
        direction TB
        D["4. Refinamiento & Data Handoff<br/>(2-3 días máx.)"] --> E{"¿Cumple DoR?<br/>Datos + Accesos + I/O"}
        E -->|"No"| F["Bloqueado:<br/>Pendiente por Negocio"]
        F -.->|"Completar<br/>datos / accesos"| D
    end

    subgraph F3["Fase 3: PoC Timeboxed y<br/>Aprobación Financiera (1-2 sem.)"]
        direction TB
        G["5. PoC Timeboxed<br/>(7-10 días)"] --> H{"¿PoC Exitosa?"}
        H -->|"No"| Y(["Cancelar / Fail-Fast"])
        H -->|"Sí"| I["6. Cálculo TCO<br/>& Aprobación"]
    end

    subgraph F4["Fase 4: Construcción, Despliegue<br/>y Auto-Soporte (2-4 sem.)"]
        direction TB
        J["7. Desarrollo<br/>Ágil Kanban"] --> K["8. Paso a<br/>Producción"]
        K --> L["9. Transición Operativa<br/>& Runbook"]
    end

    F1 -->|"Aprobado"| F2
    F2 -->|"Sí (DoR OK)"| F3
    F3 -->|"GO Financiero"| F4
    F4 --> M(["Solución<br/>Operativa"])

    style F1 fill:#3b82f6,fill-opacity:0.08,stroke:#3b82f6,stroke-width:1.5px
    style F2 fill:#f97316,fill-opacity:0.08,stroke:#f97316,stroke-width:1.5px
    style F3 fill:#f59e0b,fill-opacity:0.08,stroke:#f59e0b,stroke-width:1.5px
    style F4 fill:#22c55e,fill-opacity:0.08,stroke:#22c55e,stroke-width:1.5px

    classDef start_end fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#ffffff
    classDef discard fill:#991b1b,stroke:#f87171,stroke-width:2px,color:#ffffff
    classDef phase1 fill:#2563eb,stroke:#60a5fa,stroke-width:1.5px,color:#ffffff
    classDef phase2 fill:#c2410c,stroke:#fb923c,stroke-width:1.5px,color:#ffffff
    classDef blocked fill:#9a3412,stroke:#fdba74,stroke-width:2px,stroke-dasharray:5 5,color:#ffffff
    classDef phase3 fill:#b45309,stroke:#fcd34d,stroke-width:1.5px,color:#ffffff
    classDef phase4 fill:#15803d,stroke:#4ade80,stroke-width:1.5px,color:#ffffff
    classDef decision fill:#6d28d9,stroke:#c4b5fd,stroke-width:1.5px,color:#ffffff

    class A,M start_end
    class Z,Y discard
    class C phase1
    class D phase2
    class F blocked
    class G,I phase3
    class J,K,L phase4
    class B,E,H decision
```

### Diagrama de Secuencia: Refinamiento y Handoff de Datos

```mermaid
sequenceDiagram
    autonumber
    participant PO as Product Owner<br/>(Negocio)
    participant LT as Líder Técnico IA
    participant DEV as Desarrollador /<br/>DevOps

    rect rgba(37, 99, 235, 0.12)
        Note over PO,DEV: FASE 1: ENTRADA Y FILTRO EXPRESS
        PO->>LT: Presenta Ficha Única (Idea, KPIs)
        LT->>LT: Evalúa en Matriz de Prioridad
    end

    alt Es Quick Win / Prioritario
        rect rgba(194, 65, 12, 0.14)
            Note over PO,DEV: FASE 2: REFINAMIENTO TÉCNICO & DATA HANDOFF
            PO->>DEV: Entrega muestra de datos reales (5-10 ejemplos)
            PO->>DEV: Define Contrato de Entrada/Salida (I/O) y Accesos
            DEV->>LT: Revisa Definition of Ready (DoR)
        end

        alt Datos Incompletos / Sin Accesos
            DEV-->>PO: Estado: Bloqueado (Pendiente información por Negocio)
        else DoR Cumplida
            rect rgba(217, 119, 6, 0.14)
                Note over PO,DEV: FASE 3: PoC TIMEBOXED Y APROBACIÓN
                DEV->>DEV: Ejecuta PoC<br/>(7-10 días máx.)
                DEV-->>LT: Presenta resultados técnicos y precisión
                LT->>PO: Presenta Costos TCO y viabilidad
                PO->>DEV: Aprueba Presupuesto (GO)
            end

            rect rgba(21, 128, 61, 0.14)
                Note over PO,DEV: FASE 4: CONSTRUCCIÓN Y DESPLIEGUE
                DEV->>DEV: Desarrollo Ágil y<br/>Despliegue en Prod
                DEV-->>PO: Entrega Solución y Runbook de Soporte
            end
        end
    else Es Baja Prioridad o Inviable
        LT-->>PO: Rechaza / Archiva Iniciativa
    end
```
