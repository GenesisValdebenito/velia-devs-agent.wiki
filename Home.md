<html>
<body>
<!--StartFragment--><h1 dir="ltr">VELIA — Agente Inteligente para Planificación de Proyectos de Software</h1>

<blockquote>
<p dir="ltr"><strong>VELIA</strong> (Velocidad + IA) es un agente basado en LLM que transforma el análisis estratégico de un proyecto de software en un backlog ágil ejecutable, y permite consultar el proyecto mediante un sistema RAG.</p>

</blockquote>

<hr>
<h2 dir="ltr">Tabla de Contenidos</h2>

<ul dir="ltr">
<li><a href="#descripci%C3%B3n-general">Descripción General</a></li>
<li><a href="#el-problema-que-resuelve">El Problema que Resuelve</a></li>
<li><a href="#objetivos">Objetivos</a></li>
<li><a href="#soluci%C3%B3n-propuesta">Solución Propuesta</a></li>
<li><a href="#arquitectura">Arquitectura</a></li>
<li><a href="#stack-tecnol%C3%B3gico">Stack Tecnológico</a></li>
<li><a href="#equipo">Equipo</a></li>
<li><a href="#roadmap">Roadmap</a></li>
</ul>

<hr>
<h2 dir="ltr">Descripción General</h2>

<p dir="ltr">VELIA es un agente inteligente que acompaña a equipos de desarrollo de software —especialmente aquellos sin experiencia formal en gestión de proyectos— desde la definición inicial de un proyecto hasta un backlog ágil listo para ejecutar. A diferencia de herramientas como Trello o Jira, que asumen que el backlog ya existe, VELIA lo <strong>genera automáticamente</strong> a partir del análisis estratégico del proyecto, usando un LLM vía API.</p>

<blockquote>
<p dir="ltr"><strong>Objetivo del sistema:</strong> reducir el tiempo y la fricción entre "tener una idea de proyecto" y "tener un tablero de trabajo ejecutable", automatizando el paso que hoy se hace manualmente.</p>

</blockquote>

<hr>
<h2 dir="ltr">El Problema que Resuelve</h2>

<ul dir="ltr">
<li>Equipos y estudiantes que no saben estructurar la problemática, objetivos y requerimientos de un proyecto de software.</li>
<li>Construcción manual de épicas, historias de usuario y sprints: lenta, propensa a errores y sin estandarización.</li>
<li>Documentación del proyecto (actas, requerimientos, decisiones) dispersa y sin forma de consultarla de manera centralizada.</li>
<li>Falta de trazabilidad entre la estrategia inicial del proyecto y las tareas que efectivamente se ejecutan.</li>
</ul>

<hr>
<h2 dir="ltr">Objetivos</h2>

<p dir="ltr"><strong>Objetivo general</strong>
Desarrollar un agente inteligente basado en LLM y RAG que asista la planificación de proyectos de software, generando un backlog ágil ejecutable a partir del análisis inicial del proyecto.</p>

<p dir="ltr"><strong>Objetivos específicos</strong></p>

<ul dir="ltr">
<li>Diseñar un flujo guiado que capture problemática, objetivos y requerimientos (RF/RNF) del proyecto.</li>
<li>Implementar un agente generador que traduzca ese análisis en épicas, historias de usuario y sprints.</li>
<li>Implementar un pipeline RAG que permita consultar la documentación del proyecto vía chat.</li>
<li>Visualizar el backlog generado en un tablero tipo Kanban.</li>
</ul>

<hr>
<h2 dir="ltr">Solución Propuesta</h2>

<p dir="ltr">VELIA se compone de dos capas complementarias:</p>

<ol dir="ltr">
<li><strong>Agente generador (núcleo del sistema)</strong>: recibe el análisis inicial del proyecto (problemática, objetivos, requerimientos) y genera automáticamente un backlog estructurado (épicas → historias de usuario → tareas), distribuido en sprints.</li>
<li><strong>Sistema RAG (capa de consulta)</strong>: indexa los documentos del proyecto (actas, requerimientos, decisiones) en una base vectorial, permitiendo que cualquier integrante —incluyendo quienes recién se suman al equipo— consulte el contexto del proyecto mediante un chat.</li>
</ol>

<hr>
<h2 dir="ltr">Arquitectura</h2>

<div role="group" aria-label="Código" tabindex="0"><div><div></div></div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">┌─────────────────────────────┐
│      Análisis inicial        │   Problemática, objetivos, RF/RNF
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│     Agente generador         │   LLM vía API (DeepSeek / Gemini)
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│      Backlog generado        │   Épicas, historias, sprints
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│       Tablero Kanban         │   Backlog · Sprint actual · Hecho
└───────────────────────────────┘

┌─────────────────────────────┐      ┌─────────────────────────────┐
│   Documentos del proyecto     │ ──▶  │        Chat RAG              │
│   (PDFs, actas)               │      │   Consulta contextual        │
└─────────────────────────────┘      └─────────────────────────────┘</code></pre></div></div>

<p dir="ltr"><em>(Diagrama detallado con componentes técnicos en la página <a href="Arquitectura">Arquitectura</a> de esta wiki)</em></p>

<hr>
<h2 dir="ltr">Stack Tecnológico</h2>

<div dir="ltr">
Componente | Tecnología
-- | --
Frontend | React
Backend | FastAPI
Base de Datos | PostgreSQL + pgvector
Embeddings | Modelo de embeddings ligero (ej. FastEmbed)
LLM | DeepSeek o Gemini vía API
Control de versiones | GitHub (Wiki + Projects)

</div>

<hr>
<h2 dir="ltr">Roadmap</h2>

<ul dir="ltr">
<li><input disabled="" type="checkbox" checked=""> Definición del caso y objetivos</li>
<li><input disabled="" type="checkbox" checked=""> Diseño de arquitectura</li>
<li><input disabled="" type="checkbox"> Implementación del agente generador de backlog</li>
<li><input disabled="" type="checkbox"> Implementación del pipeline RAG</li>
<li><input disabled="" type="checkbox"> Tablero Kanban conectado al backlog generado</li>
<li><input disabled="" type="checkbox"> Evaluación de calidad (Faithfulness, Answer Relevancy)</li>
</ul>

<hr>
<p dir="ltr"><em>Proyecto desarrollado como parte de la Evaluación Parcial N°1 — ISY0101, Duoc UC.</em></p><!--EndFragment-->
</body>
</html>VELIA — Agente Inteligente para Planificación de Proyectos de Software

VELIA (Velocidad + IA) es un agente basado en LLM que transforma el análisis estratégico de un proyecto de software en un backlog ágil ejecutable, y permite consultar el proyecto mediante un sistema RAG.

Tabla de Contenidos
[Descripción General](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#descripci%C3%B3n-general)
[El Problema que Resuelve](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#el-problema-que-resuelve)
[Objetivos](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#objetivos)
[Solución Propuesta](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#soluci%C3%B3n-propuesta)
[Arquitectura](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#arquitectura)
[Stack Tecnológico](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#stack-tecnol%C3%B3gico)
[Equipo](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#equipo)
[Roadmap](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/_new#roadmap)
Descripción General

VELIA es un agente inteligente que acompaña a equipos de desarrollo de software —especialmente aquellos sin experiencia formal en gestión de proyectos— desde la definición inicial de un proyecto hasta un backlog ágil listo para ejecutar. A diferencia de herramientas como Trello o Jira, que asumen que el backlog ya existe, VELIA lo genera automáticamente a partir del análisis estratégico del proyecto, usando un LLM vía API.

Objetivo del sistema: reducir el tiempo y la fricción entre "tener una idea de proyecto" y "tener un tablero de trabajo ejecutable", automatizando el paso que hoy se hace manualmente.

El Problema que Resuelve
Equipos y estudiantes que no saben estructurar la problemática, objetivos y requerimientos de un proyecto de software.
Construcción manual de épicas, historias de usuario y sprints: lenta, propensa a errores y sin estandarización.
Documentación del proyecto (actas, requerimientos, decisiones) dispersa y sin forma de consultarla de manera centralizada.
Falta de trazabilidad entre la estrategia inicial del proyecto y las tareas que efectivamente se ejecutan.
Objetivos

Objetivo general Desarrollar un agente inteligente basado en LLM y RAG que asista la planificación de proyectos de software, generando un backlog ágil ejecutable a partir del análisis inicial del proyecto.

Objetivos específicos

Diseñar un flujo guiado que capture problemática, objetivos y requerimientos (RF/RNF) del proyecto.
Implementar un agente generador que traduzca ese análisis en épicas, historias de usuario y sprints.
Implementar un pipeline RAG que permita consultar la documentación del proyecto vía chat.
Visualizar el backlog generado en un tablero tipo Kanban.
Solución Propuesta

VELIA se compone de dos capas complementarias:

Agente generador (núcleo del sistema): recibe el análisis inicial del proyecto (problemática, objetivos, requerimientos) y genera automáticamente un backlog estructurado (épicas → historias de usuario → tareas), distribuido en sprints.
Sistema RAG (capa de consulta): indexa los documentos del proyecto (actas, requerimientos, decisiones) en una base vectorial, permitiendo que cualquier integrante —incluyendo quienes recién se suman al equipo— consulte el contexto del proyecto mediante un chat.
Arquitectura
┌─────────────────────────────┐
│      Análisis inicial        │   Problemática, objetivos, RF/RNF
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│     Agente generador         │   LLM vía API (DeepSeek / Gemini)
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│      Backlog generado        │   Épicas, historias, sprints
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│       Tablero Kanban         │   Backlog · Sprint actual · Hecho
└───────────────────────────────┘

┌─────────────────────────────┐      ┌─────────────────────────────┐
│   Documentos del proyecto     │ ──▶  │        Chat RAG              │
│   (PDFs, actas)               │      │   Consulta contextual        │
└─────────────────────────────┘      └─────────────────────────────┘

(Diagrama detallado con componentes técnicos en la página [Arquitectura](https://github.com/GenesisValdebenito/velia-devs-agent/wiki/Arquitectura) de esta wiki)

Stack Tecnológico
Componente	Tecnología
Frontend	React
Backend	FastAPI
Base de Datos	PostgreSQL + pgvector
Embeddings	Modelo de embeddings ligero (ej. FastEmbed)
LLM	DeepSeek o Gemini vía API
Control de versiones	GitHub (Wiki + Projects)
Equipo
Integrante	Rol
[Nombre 1]	[Rol]
[Nombre 2]	[Rol]
Roadmap
 Definición del caso y objetivos
 Diseño de arquitectura
 Implementación del agente generador de backlog
 Implementación del pipeline RAG
 Tablero Kanban conectado al backlog generado
 Evaluación de calidad (Faithfulness, Answer Relevancy)

Proyecto desarrollado como parte de la Evaluación Parcial N°1 — ISY0101, Duoc UC.