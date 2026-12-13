# Hechos que afirma la página y su fuente

Rutas relativas al repositorio privado de Empresa Automatizada (`Empresa_automatizada/`), revisado en solo lectura el 13-12-2026 (último commit del repo: 30-09-2026). Lo que no se pudo verificar no aparece en la página.

## Portada

| Afirmación | Fuente |
|---|---|
| Automatización con IA a medida, diagnóstico gratuito, implementación en 1-2 semanas, soporte continuo, sin permanencia | `landing/index.html:15`, `landing/index.html:593`, `landing/index.html:599`; texto de la tarjeta del portfolio facilitado por David |
| 16 agentes con código en el registro final | `config/agents.yaml:2` («16 agents with implemented code»); 16 entradas `- id:` en `config/agents.yaml:11-150`; 16 carpetas en `agents/` |
| 9 áreas con agentes en ese registro (Gobierno, Finanzas, Ventas, Producto, Marketing, Operaciones, Personas, I+D, Legal) | campos `department:` en `config/agents.yaml:14,23,32,41,50,59,68,77,90,99,108,117,126,135,144,153` |
| Una cola única de decisiones humanas | `core/hitl_queue.py:1-5`; `docs/adr/ADR-001-arquitectura-multi-agente.md:78-85` |
| Alertas de L1 a L4 | `core/schemas.py:36-40` |
| En pausa desde noviembre de 2026 | No está en el repo. Brief de David (13-12-2026) y nota de memoria `project_parada_proyectos_2111.md` (decisión del 21-11-2026). No se da motivo porque el repo no lo documenta |

## La oferta

| Afirmación | Fuente |
|---|---|
| Quien dirige dedica 1-2 horas al día abriendo varios paneles; desviaciones detectadas tarde | `landing/index.html:623`; `docs/PRD.md:20-21` |
| Paso 1: diagnóstico gratuito de unos 3 minutos | `landing/index.html:875-876` |
| Paso 2: sesión estratégica de 30 min por videollamada sobre los 3 procesos de mayor impacto | `landing/index.html:880-881` |
| Paso 3: propuesta con alcance, plazos y precio cerrado | `landing/index.html:885-886` |
| Paso 4: implementación en 1-2 semanas con soporte continuo | `landing/index.html:890-891` |
| Incluía integración con herramientas, formación del equipo, soporte y optimización mensual | `landing/index.html:904-906` |
| Briefing cada mañana en el que el agente coordinador cruza los datos de los departamentos | `landing/index.html:654-655` |
| Sin permanencia ni penalización; exportación en CSV antes de cancelar | `landing/index.html:1021` |
| 8 áreas ofrecidas (Finanzas, Ventas, Producto, Marketing, Operaciones, Personas, I+D, Gobierno) | `landing/index.html:693`, `landing/index.html:698-751` (I+D en 741, Gobierno en 748) |
| Integraciones citadas: GitHub, Stripe, Slack, Google Workspace, n8n | `landing/index.html:1017` |

## Organización de agentes

| Afirmación | Fuente |
|---|---|
| Orquestador global en Gobierno | `config/agents.yaml:11-16` |
| Finanzas: Tesorería y runway (núcleo), Pipeline contractual, Cumplimiento fiscal | `config/agents.yaml:20-25`, `96-101`, `105-110` |
| Ventas: Coordinador comercial y Pipeline y forecast (núcleo ambos) | `config/agents.yaml:29-34`, `38-43` |
| Marketing: Coordinador de marketing e Inteligencia competitiva (núcleo); Producción de contenido, Social media consolidado, Marketing ops y analítica (apoyo) | `config/agents.yaml:123-128`, `56-61`, `87-92`, `132-137`, `141-146` |
| Producto: Observabilidad (núcleo) | `config/agents.yaml:47-52` |
| Operaciones: Seguimiento OKRs (núcleo) | `config/agents.yaml:65-70` |
| Personas: Pulso organizacional (núcleo) | `config/agents.yaml:74-79` |
| I+D: Vigilancia tecnológica (apoyo) | `config/agents.yaml:114-119` |
| Legal: Análisis riesgo legal (apoyo) | `config/agents.yaml:150-155` |
| Núcleo con horario programado, apoyo dependiente del núcleo | `config/agents.yaml:8`, `docs/adr/ADR-001-arquitectura-multi-agente.md:32-38` |
| Contrato común de salida; un solo documento en vez de un informe por agente | `docs/adr/ADR-001-arquitectura-multi-agente.md:52`, `:125-127`; `core/schemas.py:1-5` |
| Diseño de abril de 2026: 24 agentes (7 + 17) en 8 departamentos | `docs/PRD.md:5`, `docs/PRD.md:12`; `docs/adr/ADR-001-arquitectura-multi-agente.md:4,19` |
| Consolidación de agosto de 2026: 16 con código, 16 pendientes, 12 absorbidos | `config/agents.yaml:2-4`; `config/agents-backlog.yaml:1-2` (16 entradas); `config/agents-deprecated.yaml:1-3` (12 entradas) |
| Cuatro niveles de autonomía | `docs/PRD.md:106-113`; `docs/adr/ADR-001-arquitectura-multi-agente.md:58-63` |
| Autonomía total descartada para contratos, publicaciones y precios | `docs/adr/ADR-001-arquitectura-multi-agente.md:65` |

## Centro de control

| Afirmación | Fuente |
|---|---|
| Panel de observabilidad en tiempo real del sistema | `README.md:15`; `docs/PRD.md:12` |
| Cola de decisiones con impacto bajo/medio/alto/crítico y plazo | `core/schemas.py:43-47`; `core/hitl_queue.py:29-37`; `docs/PRD.md:52`, `:190` |
| Ordenada por urgencia e impacto | `core/hitl_queue.py:3-5` |
| Acción por defecto al vencer el plazo: no ejecutar | `core/hitl_queue.py:7`; `README.md:287` |
| Alertas L1 informativa, L2 aviso, L3 urgente, L4 crítica; marca de falso positivo | `core/schemas.py:36-40`; `dashboard/models.py:98`; `docs/PRD.md:54` |
| Informes: briefing diario, resumen semanal, informe mensual para consejo, con KPI, riesgos, oportunidades y decisiones clave | `dashboard/models.py:320` y campos siguientes de `ExecutiveReport`; `docs/PRD.md:64` |
| Actividad, errores SEV1-SEV4, métricas de tokens/latencia/coste, salud del sistema | `docs/PRD.md:50-56`; `README.md:156-165` |

## Arquitectura

| Afirmación | Fuente |
|---|---|
| Jerarquía de tres capas (orquestador, núcleo, apoyo) | `docs/adr/ADR-001-arquitectura-multi-agente.md:25-39`; `docs/PRD.md:88-104` |
| Python 3.11 y FastAPI | `README.md:6-7`; `docs/PRD.md:126` |
| Jinja2 + HTMX + Tailwind, sin paso de compilación | `docs/adr/ADR-001-arquitectura-multi-agente.md:87-102`; `docs/PRD.md:127-128` |
| SQLAlchemy 2.0; nació en SQLite | `docs/PRD.md:130-131`; `docs/adr/ADR-001-arquitectura-multi-agente.md:104-114` |
| Pasó a PostgreSQL con aislamiento por cliente | `dashboard/db.py:1-10`, `:21-24`; `dashboard/tenant.py:81-91` |
| Planificador con trabajos persistentes | `core/scheduler.py:3`, `:15-16` |
| Acceso a modelos con varios proveedores, incluido un endpoint autoalojado | `core/llm/providers.py:1-8` |
| Ejecución protegida con salida degradada | `core/agent_base.py:68`, `:102`, `:138` |
| Bus de eventos en vez de llamadas directas | `docs/adr/ADR-001-arquitectura-multi-agente.md:67-76` |
| Auditoría de solo anexado | `core/audit_logger.py:1` |
| Programado más reacción a eventos críticos | `docs/adr/ADR-001-arquitectura-multi-agente.md:116-123` |

## Capturas

Capturas reales del dashboard (`dashboard/`) arrancado en local el 13-12-2026 con una copia del código, base SQLite nueva en `.tmp/demo.db` y datos inventados (`.tmp/seed_demo.py`, no versionado). El texto de marca de la barra lateral se eliminó del DOM antes de capturar.

## Dejado fuera a propósito

- Precios: la web (`landing/index.html:889-931`) y `docs/PRICING.md:52` dan esquemas distintos; David decide si se muestran.
- Afirmaciones de soberanía, ENS Alto, NIS2, inferencia 100 % local, «22 agentes» (`landing/index.html:765-800`): no verificables con el código y en parte contradictorias con `core/llm/providers.py`.
- «37 agentes»: solo aparece en `dashboard/seed.py:99` (docstring) y en la descripción de un servidor MCP local; no coincide con ningún registro.
- Hora del briefing (7:30): el registro final movió el orquestador a lunes 9:30 (`config/agents.yaml:15`).
- Clientes, partners, métricas de uso y el motivo de la pausa.
