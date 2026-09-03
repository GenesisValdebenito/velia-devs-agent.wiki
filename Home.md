# VELIA — Agente Inteligente para Planificación de Proyectos de Software

**VELIA** (Velocidad + IA) es un agente basado en LLM que transforma el análisis estratégico de un proyecto de software en un backlog ágil ejecutable y permite consultar el proyecto mediante un sistema RAG.

---

## Tabla de Contenidos

- [El Problema que Resuelve](#el-problema-que-resuelve)
- [Objetivos](#objetivos)
- [Solución Propuesta](#solución-propuesta)
- [Arquitectura](#arquitectura)
- [Stack Tecnológico](#stack-tecnológico)
- [Equipo](#equipo)
- [Roadmap](#roadmap)

---

## El Problema que Resuelve

- Equipos y estudiantes que no saben estructurar la problemática, objetivos y requerimientos de un proyecto de software.
- Construcción manual de épicas, historias de usuario y sprints: lenta, propensa a errores y sin estandarización.
- Documentación del proyecto (actas, requerimientos, decisiones) dispersa y sin forma de consultarla de manera centralizada.
- Falta de trazabilidad entre la estrategia inicial del proyecto y las tareas que efectivamente se ejecutan.

---

## Objetivos

### Objetivo general

Desarrollar un agente inteligente basado en LLM y RAG que asista la planificación de proyectos de software, generando un backlog ágil ejecutable a partir del análisis inicial del proyecto.

### Objetivos específicos

- Diseñar un flujo guiado que capture problemática, objetivos y requerimientos (RF/RNF) del proyecto.
- Implementar un agente generador que traduzca ese análisis en épicas, historias de usuario y sprints.
- Implementar un pipeline RAG que permita consultar la documentación del proyecto vía chat.
- Visualizar el backlog generado en un tablero tipo Kanban.

---

## Solución Propuesta

VELIA se compone de dos capas complementarias:

### Agente generador

Recibe el análisis inicial del proyecto (problemática, objetivos y requerimientos) y genera automáticamente un backlog estructurado:

**Épicas → Historias de usuario → Tareas**

El backlog generado se distribuye en sprints.

### Sistema RAG

Indexa los documentos del proyecto (actas, requerimientos y decisiones) en una base vectorial, permitiendo que cualquier integrante —incluyendo quienes recién se suman al equipo— consulte el contexto del proyecto mediante un chat.

---

## Arquitectura

```text
┌─────────────────────────────┐
│       Análisis inicial      │
│ Problemática, objetivos,    │
│ RF/RNF                      │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Agente generador       │
│      LLM vía API            │
│    DeepSeek / Gemini        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Backlog generado       │
│ Épicas, historias, sprints  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│        Tablero Kanban       │
│ Backlog · Sprint actual     │
│ · Hecho                     │
└─────────────────────────────┘


┌─────────────────────────────┐
│   Documentos del proyecto   │
│      (PDFs, actas)          │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│          Chat RAG           │
│    Consulta contextual      │
└─────────────────────────────┘
```

> Diagrama detallado con componentes técnicos en la página [Arquitectura](Arquitectura) de esta Wiki.

---

## Stack Tecnológico

| Componente | Tecnología |
|---|---|
| Frontend | React |
| Backend | FastAPI |
| Base de Datos | PostgreSQL + pgvector |
| Embeddings | Modelo de embeddings ligero (ej. FastEmbed) |
| LLM | DeepSeek o Gemini vía API |
| Control de versiones | GitHub (Wiki + Projects) |

---

## Equipo

| Integrante | Rol |
|---|---|
| [Nombre 1] | [Rol] |
| [Nombre 2] | [Rol] |

---

## Roadmap

- [x] Definición del caso y objetivos
- [x] Diseño de arquitectura
- [ ] Implementación del agente generador de backlog
- [ ] Implementación del pipeline RAG
- [ ] Tablero Kanban conectado al backlog generado
- [ ] Evaluación de calidad (Faithfulness, Answer Relevancy)

---

> Proyecto desarrollado como parte de la **Evaluación Parcial N°1 — ISY0101, Duoc UC**.
