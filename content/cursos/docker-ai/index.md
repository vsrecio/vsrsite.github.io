---
title: "Docker para IA: Modelos, Agentes y Sandboxes"
date: 2026-12-09T18:10:00-04:00
draft: false
image: "/images/docker-ai-course.png"

Summary: "Programa práctico para diseñar, ejecutar, asegurar y distribuir aplicaciones y agentes de IA utilizando el ecosistema moderno de **Docker**: **Docker Model Runner**, **Docker MCP Catalog & Gateway**, **Docker Agent (`cagent`)** y **Docker Sandboxes (`sbx`)**."

# --- Parámetros para la barra lateral ---
instructor: "Víctor S. Recio"
lectures: "10 Módulos (+50 Tópicos)"
duration: "30+ horas"
labs: "Sí, 100% prácticos"
skill_level: "Intermedio a Avanzado"
language: "Español"
quiz: "Sí, por módulo"
certificate: "Sí, de Especialista en Docker & IA"

# --- Temario Completo del Curso ---
modules:
- title: "Fundamentos de Contenedores para Cargas de IA"
  objetivo: "Comprender cómo los principios de reproducibilidad, aislamiento y empaquetado OCI de Docker resuelven los retos operativos de las aplicaciones basadas en LLMs y agentes."
  topics:
  - "Diferencias operativas entre microservicios tradicionales y cargas con LLMs"
  - "El rol de los artefactos OCI para distribuir modelos, prompts y agentes"
  - "Visión integral del stack de IA de Docker: DMR, Compose, MCP, `cagent` y Sandboxes"
  - "Slides"
  - "PDF"

- title: "Docker Model Runner (DMR): LLMs Locales como Artefactos OCI"
  objetivo: "Ejecutar, empaquetar y servir modelos de lenguaje localmente con la misma fluidez que un contenedor usando `docker model`."
  topics:
  - "Arquitectura de **Docker Model Runner** en Docker Desktop y Docker Engine"
  - "Comandos esenciales de la CLI: `docker model pull`, `run`, `list` y `package`"
  - "Descarga de modelos desde Docker Hub, registros OCI y Hugging Face"
  - "Empaquetado de pesos **GGUF** y **Safetensors** como artefactos OCI"
  - "Exposición de APIs compatibles con OpenAI y Ollama usando `llama.cpp`, `vLLM` y `Diffusers`"
  - "Slides"
  - "PDF"

- title: "Docker Compose para Aplicaciones de IA"
  objetivo: "Orquestar aplicaciones completas de IA (frontend, API, base vectorial y LLM) de forma declarativa en un único `compose.yaml`."
  topics:
  - "Uso de la sección `models` en **Docker Compose** para declarar dependencias de LLMs"
  - "Inyección automática de endpoints y configuración hacia los servicios"
  - "Construcción de un flujo RAG local con base de datos vectorial y Docker Model Runner"
  - "Configuración de aceleración por GPU y perfiles para entornos CPU/GPU"
  - "Slides"
  - "PDF"

- title: "Model Context Protocol (MCP) y Docker MCP Catalog & Toolkit"
  objetivo: "Conectar modelos y agentes con herramientas reales de forma estandarizada, segura y sin configuraciones frágiles en el host."
  topics:
  - "Fundamentos del **Model Context Protocol (MCP)**: hosts, clientes, servidores y tools"
  - "Explorando el **Docker MCP Catalog**: servidores MCP empaquetados como contenedores"
  - "Gestión de herramientas y credenciales con **Docker MCP Toolkit**"
  - "Integración con clientes modernos (VS Code, Cursor, Claude y agentes propios)"
  - "Slides"
  - "PDF"

- title: "Docker MCP Gateway: Gobernanza y Seguridad de Herramientas"
  objetivo: "Centralizar el acceso a herramientas MCP mediante un plano de control con autenticación, RBAC y auditoría."
  topics:
  - "Arquitectura del **Docker MCP Gateway** frente a conexiones directas descontroladas"
  - "Registro y descubrimiento dinámico de servidores MCP"
  - "Autenticación OAuth y políticas **RBAC** granulares por herramienta"
  - "Aislamiento de secretos, rate limiting y auditoría de invocaciones"
  - "Slides"
  - "PDF"

- title: "Docker Agent (`cagent`): Agentes Declarativos y Portables"
  objetivo: "Construir agentes de IA ligeros y portables mediante definiciones YAML declarativas listas para distribuir en registros OCI."
  topics:
  - "Enfoque *configuration-first* con **`cagent`** frente a frameworks imperativos pesados"
  - "Definición en YAML de persona, instrucciones, modelo y toolsets MCP"
  - "Conexión nativa con **Docker Model Runner** y proveedores cloud (OpenAI, Anthropic, Gemini)"
  - "Empaquetado, versionado y distribución de agentes en registros OCI"
  - "Slides"
  - "PDF"

- title: "Arquitecturas Multi-Agente con `cagent`"
  objetivo: "Diseñar equipos de agentes especializados que colaboran, delegan subtareas y mantienen límites claros de responsabilidad."
  topics:
  - "Declaración de subagentes especializados y enrutamiento de tareas en YAML"
  - "Patrones de coordinación: planificador, ejecutor y verificador"
  - "Gestión de contexto compartido y memoria entre agentes"
  - "Pruebas reproducibles y evaluación de flujos agénticos"
  - "Slides"
  - "PDF"

- title: "Docker Sandboxes (`sbx`): Ejecución Segura de Agentes Autónomos"
  objetivo: "Aislar la ejecución de código no confiable y agentes de programación usando microVMs con la CLI `sbx`."
  topics:
  - "Riesgos de ejecutar código generado por agentes directamente en el host"
  - "Arquitectura de **Docker Sandboxes** basada en microVMs"
  - "Gestión del ciclo de vida de sandboxes con la CLI `sbx`"
  - "**Sandbox Kits**: definición portable en YAML de dependencias, red y credenciales"
  - "Integración de Docker Sandboxes con **MCP Gateway** para limitar el alcance de herramientas"
  - "Slides"
  - "PDF"

- title: "AI SRE: Observabilidad, Guardrails y FinOps para IA"
  objetivo: "Operar sistemas y agentes de IA en producción con métricas específicas, guardrails de ejecución y control de costos."
  topics:
  - "Métricas clave para cargas LLM: **TTFT** (Time to First Token), tokens/s y tasa de error"
  - "Trazabilidad distribuida de llamadas a modelos y tools con **OpenTelemetry GenAI**"
  - "Dashboards y alertas de Error Budget con **Prometheus** y **Grafana**"
  - "Principios de **AI SRE**: guardrails de ejecución y control de autonomía para agentes"
  - "FinOps para IA: control de cuotas por token, caché semántica y fallback entre modelos"
  - "Slides"
  - "PDF"

- title: "Proyecto Final: Plataforma Agéntica End-to-End"
  objetivo: "Integrar todo el ecosistema Docker para IA en una solución funcional, observable y lista para entornos de producción."
  topics:
  - "Despliegue de un modelo local con **Docker Model Runner** y Compose"
  - "Exposición segura de herramientas internas a través de **Docker MCP Gateway**"
  - "Implementación de un flujo multi-agente con **Docker Agent (`cagent`)**"
  - "Ejecución aislada de tareas autónomas dentro de **Docker Sandboxes (`sbx`)**"
  - "Instrumentación completa con OpenTelemetry GenAI y revisión de arquitectura"
  - "Slides"
  - "PDF"
---

Este programa está diseñado para ingenieros de plataforma, arquitectos cloud y desarrolladores que quieren llevar modelos y agentes de IA desde el entorno local hasta producción con estándares de seguridad, portabilidad y confiabilidad **Cloud Native**.

A lo largo de 10 módulos prácticos trabajarás con las herramientas más recientes del ecosistema **Docker** para IA: servirás LLMs locales como artefactos OCI con **Docker Model Runner**, conectarás herramientas de forma gobernada con **Docker MCP Catalog & Gateway**, construirás agentes declarativos con **Docker Agent (`cagent`)** y aislarás la ejecución de código no confiable mediante **Docker Sandboxes (`sbx`)**.
