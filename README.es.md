# Lucas F. Meneses — Portafolio de Ingeniería y Casos de Estudio de Arquitectura

> Software Engineer · Applied AI · Full-stack · Argentina

Bienvenido a mi portafolio público de arquitectura e ingeniería. Este repositorio documenta casos de estudio técnicos, patrones de diseño y prácticas de ingeniería desarrolladas en sistemas reales, elaborado bajo una metodología clean-room para equipos técnicos y reclutadores.

---

## Índice del Portafolio

### Casos de Estudio de Arquitectura

| Sistema | Dominio y Alcance | Aspectos Destacados | Caso de Estudio |
| :--- | :--- | :--- | :--- |
| **Quiddit** | Orquestación de IA Multi-Proveedor y Memoria a Largo Plazo | PostgreSQL + pgvector, failover multi-proveedor (Gemini, Together AI, Ollama), salidas con esquema JSON estricto, defensa contra prompt injection (aislamiento con delimitadores XML + sanitización recursiva de JSON), sanitización local de imágenes con DETR, Docker + Nginx (~60k LOC) | [Leer Caso de Estudio](case-studies/quiddit.es.md) |
| **Qvision** | Captura Edge de Video y Sensores en Tiempo Real | App React Native con módulos nativos en Kotlin capturando video + IMU (100 Hz acelerómetro/giroscopio, 50 Hz magnetómetro), privacidad on-device (detección facial con TFLite, detección de documentos con ML Kit → descartar segmento y pausar), admin en React/Vite/Supabase para validación de datasets, Roboflow para anotación y entrenamiento de segmentación semántica YOLO (~55k LOC) | [Leer Caso de Estudio](case-studies/qvision.es.md) |
| **umi** | Delegación de retiros de última milla | MVP en Flutter (Android-first), lectura on-device de QR y OCR con Google ML Kit, Supabase Realtime y RLS | [Leer Caso de Estudio](case-studies/umi.es.md) |

### Metodologías de Desarrollo

- **[Desarrollo Agéntico Human-in-the-Loop](workflow/agentic-development.es.md)**: Una metodología estructurada para combinar agentes de IA (Claude, Jules/Antigravity, Codex) con disciplina de ingeniería, auditorías de seguridad, barreras de tests automatizados y supervisión humana.

### Repositorios de Código Abierto

Repositorios pequeños y ejecutables que extraen los patrones reutilizables de los sistemas anteriores. No contienen código propietario.

| Repositorio | Qué es | Aspectos Destacados |
| :--- | :--- | :--- |
| **[rag-memory-starter](https://github.com/qproyect/rag-memory-starter)** | Microservicio de memoria RAG (TypeScript, Fastify, PostgreSQL + pgvector) | Recuperación híbrida (full-text + vectorial fusionadas con RRF), respuestas validadas por esquema con verificación de citas, failover entre proveedores, suite de evaluación reproducible con guarda de regresión en CI |
| **[sentinel-guard](https://github.com/qproyect/sentinel-guard)** | Librería TypeScript sin dependencias | Aislamiento por delimitadores de entradas no confiables para LLM, sanitización recursiva de JSON, comparación en tiempo constante |
| **[privacy-gate](https://github.com/qproyect/privacy-gate)** | Máquina de estados determinística en TypeScript | Histéresis temporal entre un detector y un pipeline de grabación, con modos `enforce` y `shadow` |

---

## Evaluación y Calidad

`rag-memory-starter` incluye una [suite de evaluación](https://github.com/qproyect/rag-memory-starter/tree/main/evals) reproducible: un corpus de referencia de 30 documentos con distractores difíciles y 38 consultas etiquetadas (6 sin respuesta). Mide Recall@K, MRR, NDCG@K, HitRate@K, tasa de esquema válido, validez de citas, recall de citas, abstención y recuperación ante fallas de proveedores. El CI falla si una métrica cae por debajo de los umbrales commiteados.

Baseline commiteado (embedder simulado, K=5, 32 consultas de recuperación):

| Modo de recuperación | Recall@5 | MRR |
| :--- | :--- | :--- |
| Híbrido (RRF) | 0,66 | 0,51 |
| Solo vectorial | 0,41 | 0,27 |
| Solo texto | 0,38 | 0,38 |

El embedder simulado es una aproximación léxica, por lo que estas cifras subestiman la recuperación semántica, y los umbrales son guardas de regresión, no afirmaciones de calidad. Lo próximo: resultados con embeddings reales, una métrica de fidelidad con juez LLM y trazabilidad.

---

## Competencias Técnicas Principales

- **Sistemas de IA Aplicada y ML**: Failover multi-proveedor de LLMs, validación estricta de esquemas JSON, búsqueda semántica con pgvector, evaluación de recuperación (Recall@K, MRR, NDCG) con guardas de regresión en CI, modelos de visión en el edge (DETR, segmentación semántica YOLO, TFLite, ML Kit).
- **Ingeniería de Seguridad y Privacidad**: Aislamiento multicapa contra prompt injection, validación recursiva de esquemas, redacción local y disparadores de privacidad (sanitización de personas y detección de documentos/rostros antes de salir del dispositivo), Row-Level Security (RLS).
- **Arquitectura Full-Stack y Mobile**: Servicios en Node.js/TypeScript, Flutter, React Native con módulos nativos en Kotlin, interfaces en React/Vite, despliegues contenerizados en Docker con proxies inversos.
- **Metodologías Modernas de Ingeniería**: Flujos agénticos supervisados por humanos, tests como compuerta de merge, integración continua automatizada y separación clara de responsabilidades.

---

## Decisiones de Diseño

1. **Documentación Clean-Room**: Todos los casos de estudio describen arquitecturas, fronteras de interfaz y compromisos operativos a nivel de componentes. No se incluye lógica propietaria, esquemas internos, tokens ni datos de usuarios.
2. **Privacidad Primero en el Edge**: Tanto en visión computacional como en flujos generativos, los elementos sensibles se procesan localmente en el dispositivo de captura o en la frontera de red local.
3. **Resiliencia Mediante Redundancia Multi-Proveedor**: En lugar de atar flujos a un único proveedor de modelos, el orquestador implementa esquemas de contingencia ordenada entre proveedores cloud y locales.
4. **Validación Estricta de Esquemas**: Las respuestas de los modelos se tratan como entradas no confiables, pasando por sanitización recursiva y validadores de esquemas JSON antes de su utilización.

---

## Inicio Rápido y Navegación

Para explorar el repositorio y visualizar los diagramas de arquitectura:

```bash
# Clonar el repositorio
git clone https://github.com/qproyect/qproject-showcase.git
cd qproject-showcase

# Ejecutar la validación de markdown localmente
npm install
npm run lint
```

- Revisá los diagramas de arquitectura en `/case-studies/` (renderizados de forma nativa en GitHub mediante Mermaid).
- Revisá el flujo de ingeniería agéntica en `/workflow/agentic-development.es.md`.

---

## Limitaciones

- **Alcance Documental**: Este repositorio funciona como un portafolio de arquitectura técnica y no contiene código fuente propietario, pesos de modelos internos ni credenciales operativas.
- **Nivel de Abstracción**: Los diagramas representan relaciones entre subsistemas y flujos de datos a nivel de cajas, sin exponer detalles de clases internas de implementación.

---

## Licencia

Este repositorio se distribuye bajo los términos de la [Licencia MIT](LICENSE).
