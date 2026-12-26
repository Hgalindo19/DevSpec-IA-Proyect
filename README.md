# DevSpec AI — Checkpoint Módulo 5: Base de Conocimiento Documental (RAG con LlamaCloud y n8n)

Evolución del sistema multi-agente **DevSpec AI** desarrollado en **n8n (entorno local)**, incorporando una capa de **Generación Aumentada por Recuperación (RAG)** sobre **LlamaCloud** encima de la arquitectura de integraciones empresariales del Módulo 4 (**Gmail**, **HubSpot CRM** y **Slack**). El sistema suma una cuarta rama documental (`CONSULTA_DOCS`) con citación obligatoria de fuentes y control anti-alucinación (`"No sé"`), preservando sin regresiones los especialistas previos (`Worker PO`, `Worker Dev`, `Fallback`), la memoria conversacional y la supervisión humana (*Human-in-the-loop*).

> **Entregable principal del Módulo 5:** [`PreEntrega_Modulo5_HumbertoGalindo.pdf`](./PreEntrega_Modulo5_HumbertoGalindo.pdf)

---

## Tabla de Contenidos

1. [Por qué DevSpec AI necesita RAG](#1-por-qué-devspec-ai-necesita-rag)
2. [Arquitectura General del Workflow (M3 + M4 + M5)](#2-arquitectura-general-del-workflow-m3--m4--m5)
3. [Capa Documental RAG (LlamaCloud + n8n)](#3-capa-documental-rag-llamacloud--n8n)
4. [Autenticación, Conectores y Principio de Mínimo Privilegio](#4-autenticación-conectores-y-principio-de-mínimo-privilegio)
5. [Controles Empresariales Preservados del Módulo 4](#5-controles-empresariales-preservados-del-módulo-4)
6. [Matriz de Validación y Pruebas (Módulo 5 + No-Regresión)](#6-matriz-de-validación-y-pruebas-módulo-5--no-regresión)
7. [Plan de Gobernanza del Conocimiento](#7-plan-de-gobernanza-del-conocimiento)
8. [Estructura del Repositorio e Instrucciones de Importación](#8-estructura-del-repositorio-e-instrucciones-de-importación)

---

## 1. Por qué DevSpec AI necesita RAG

El proceso a resolver es la atención automatizada de consultas normativas internas de ingeniería en **DevSpec AI** (DoR/DoD, matriz de priorización P0–P3, arquitectura de microservicios, seguridad de APIs, SLAs y objetivos RPO/RTO). Este conocimiento no puede resolverse únicamente dentro del *System Prompt* porque es normativa propietaria y viva que evoluciona por versiones y abarca **11 páginas con matrices técnicas**: incrustarla en el prompt dispararía el consumo de tokens por ejecución, degradaría la atención del modelo y obligaría a re-desplegar el workflow ante cada ajuste.

Indexar **`Manual_Estandares_DevSpec_AI.pdf`** en LlamaCloud permite mantener una única fuente de verdad auditable, desacoplada del workflow y consultada bajo demanda solo cuando corresponde.

---

## 2. Arquitectura General del Workflow (M3 + M4 + M5)

El flujo mantiene intacta la arquitectura **Manager / Workers** del Módulo 3 y los controles empresariales del Módulo 4, incorporando el **Bloque 8** para recuperación documental:

- **Bloque `0. Seguridad e Ingesta (Nodos ① y ④)`:** ingesta en tiempo real desde Gmail, filtro anti-bucles (`IF_Anti_AutoReply`), sanitización de payload (`Set_Limpiar_Payload`) y validación de formato de correo (`IF_Email_Valido`).
- **Bloque `1. Ingreso y Enrutamiento Híbrido`:** memoria por sesión en Airtable, comandos explícitos, `Agente_Clasificador_Intencion` y `Switch_Categorias_IA` actualizado a **4 categorías** (`NUEVA_ESPECIFICACION`, `ESPECIFICACION_TECNICA`, `CONSULTA_DOCS` y `FALLBACK`).
- **Bloques `2`, `3` y `4` (Core Multi-Agente):** `Worker_PO_Especialista`, `Worker_Dev_Especialista` y `Fallback`.
- **Bloque `8. Rama Documental (RAG — LlamaCloud)` *(Nuevo en M5)*:** `Agente_RAG_DevSpec` conectado a `buscar_estandares_devspec` (`HTTP Request Tool` → LlamaCloud) y salida unificada vía `Respuesta_RAG_Exito`.
- **Bloques `5` y `6` (Contingencia y Memoria):** unificación de salida (`Unificar_Respuesta_Final`), guardado en `Simple Memory` y compresión automática a partir de 5 mensajes.
- **Bloque `7. Integraciones CRM + HITL + Slack (Nodos ②, ③ y ④)`:** sincronización sin duplicados contra HubSpot CRM, creación de borrador en Gmail (*Human-in-the-loop*) y notificación limpia en Slack (`#devspec-logs`).

> **Nota técnica de estabilidad (n8n):** tras atravesar nodos `AI Agent`, n8n pierde la trazabilidad de `pairedItem`. Se estandarizaron las referencias hacia `Contexto_y_Trazabilidad` mediante `.first().json` en `Agente_RAG_DevSpec`, `Respuesta_RAG_Exito`, `Guardar_Turno_Memoria`, `Simple Memory` y Bloque 7, asegurando la integridad de `correlation_id`, `user_query` y `email` de punta a punta.

![Arquitectura General E2E DevSpec AI M5](img/Cap06_Canvas_Verde_E2E.png)

---

## 3. Capa Documental RAG (LlamaCloud + n8n)

### 3.1 Fuente Documental e Indexación (`devspec-estandares-rag`)
Antes de subir **`Manual_Estandares_DevSpec_AI.pdf`** (11 páginas, dentro del plan gratuito de LlamaCloud), el archivo fue depurado eliminando portadas decorativas, índices repetitivos y pies de página redundantes, verificando jerarquía limpia de encabezados (`##`, `###`) y tablas nativas estructuradas en celdas (priorización P0–P3, SLAs y RPO/RTO).

| Parámetro | Configuración en Producción |
| :--- | :--- |
| **Índice LlamaCloud** | `devspec-estandares-rag` (directorio `devspec-manual/`) |
| **Identificador (`index_id`)** | `dec-m6x75o988ib0km5zr8jatck7e31p` |
| **Documento indexado** | `Manual_Estandares_DevSpec_AI.pdf` (`1 file · 11 pages indexed · 1 of 1 searchable`) |
| **Estado del índice** | `HEALTHY` (`Folder sync` y `Vector store` activos) |

![Índice HEALTHY en LlamaCloud](img/Cap01_LlamaCloud_Index.png)
![Preservación de Tabla 1 en celdas](img/Cap02_Parseo_Titulos_Tablas.png)

### 3.2 Recuperador Híbrido (`buscar_estandares_devspec`)
Implementado mediante **`HTTP Request Tool`** contra el endpoint oficial `POST https://api.cloud.llamaindex.ai/api/v1/retrieval/retrieve` con inyección dinámica de consulta vía `$fromAI('query', ...)`:

- **Balance `top_k: 4` (precisión vs. tokens):** evita truncar respuestas multi-sección (como SLAs + RPO/RTO + seguridad) sin inflar latencia, consumo de tokens ni ruido contextual como ocurriría con valores de `6+`.
- **Búsqueda híbrida `0.5 / 0.5` y control de relevancia (`Minimum Score`):** combina `vector_pipeline_weight: 0.5` y `full_text_pipeline_weight: 0.5` para equilibrar comprensión semántica con coincidencia exacta de siglas técnicas (`DoD`, `P0`, `SLA`, `RPO/RTO`), apoyándose en el ordenamiento por `rerank_score` de LlamaCloud y el guardrail de suficiencia del *System Prompt*.

![Configuración HTTP Request Tool RAG](img/Cap03_Tool_HTTP_RAG.png)
![Enrutamiento híbrido de 4 ramas](img/Cap04_Switch_4Ramas.png)

### 3.3 System Prompt y Guardrails Anti-Alucinación
`Agente_RAG_DevSpec` opera bajo cuatro reglas estrictas:
1. **Uso obligatorio de la base documental:** prohibido responder desde conocimiento previo del LLM.
2. **Citación obligatoria de fuentes:** cierre con formato `[Fuente: Manual_Estandares_DevSpec_AI.pdf — Sección X.X]`.
3. **Regla de contingencia `"No sé"`:** ante ausencia de evidencia relevante, responder literalmente `"No sé: la información solicitada no figura en la documentación oficial disponible."`
4. **Cortesía básica:** única excepción habilitada para saludos simples.

![System Prompt de Agente_RAG_DevSpec](img/Cap05_SystemPrompt_RAG.png)

---

## 4. Autenticación, Conectores y Principio de Mínimo Privilegio

Todas las integraciones operan con credenciales cifradas en n8n, sin API Keys ni secretos *hardcodeados* en el JSON exportado.

| Servicio | Conector en n8n | Método de Autenticación | Alcance / Principio de Mínimo Privilegio |
| :--- | :--- | :--- | :--- |
| **LlamaCloud** *(Nuevo M5)* | `HTTP Request Tool` | **Header Auth** (`n8n-devspec-m5-rag`) | Acceso de solo lectura al endpoint de recuperación (`/api/v1/retrieval/retrieve`) del proyecto e índice asignado; rotación planificada cada 90 días. |
| **Gmail** | `Gmail Trigger` / `Gmail` | **OAuth 2.0** (`Gmail OAuth2 API`) | Lectura de bandeja de entrada y creación de borradores (*Drafts*), sin envío automático desatendido. |
| **HubSpot CRM** | `HubSpot` | **App Token / Clave de servicio** (`DevSpec_AI_n8n`) | Restringido exclusivamente a `crm.objects.contacts.read` y `crm.objects.contacts.write`. |
| **Slack** | `Slack` | **Slack API / Bot Token** (`Slack account 2`) | Publicación restringida exclusivamente al canal interno `#devspec-logs`. |

> **Nota técnica sobre HubSpot (entorno local):** Al ejecutarse n8n en local sin callback HTTPS público para OAuth2 de HubSpot, se utiliza una Clave de servicio dedicada (`DevSpec_AI_n8n`) bajo Principio de Mínimo Privilegio limitada únicamente al objeto *Contacts*.

![Credenciales configuradas en n8n](img/01_credentials_n8n.png)
![Scopes mínimos en HubSpot](img/10_hubspot_scopes_minimos.png)

---

## 5. Controles Empresariales Preservados del Módulo 4

- **Nodo ① — Contención de Bucles Infinitos (`IF_Anti_AutoReply` → `Cortar_Bucle_AutoReply`):** detiene correos automáticos (`no-reply`, `mailer-daemon`, *Out of Office*) antes de consumir OpenAI, LlamaCloud, Airtable o HubSpot.
- **Nodo ② — Fuente Única de Verdad y Anti-Error 409 (`Buscar_Contacto_CRM` → `IF_Existe_Contacto_CRM`):** patrón *Lookup-before-Create* con `Always Output Data: ON` para actualizar contactos existentes (`Actualizar_Contacto_CRM`) o crear nuevos (`Crear_Contacto_CRM`) sin duplicados.
- **Nodo ③ — Barrera Human-in-the-Loop (`Crear_Borrador_HITL`):** persiste toda respuesta (incluidas las del agente RAG) como borrador en Gmail (`in:draft`) para revisión humana previa al envío.
- **Nodo ④ — Prevención de Error 400 y Limpieza de Payload (`Set_Limpiar_Payload`, `IF_Email_Valido`, `Set_Payload_Slack`):** bloquea remitentes malformados y filtra HTML/adjuntos antes de notificar en `#devspec-logs`.

---

## 6. Matriz de Validación y Pruebas (Módulo 5 + No-Regresión)

### 6.1 Pruebas Ciegas del Agente RAG (`CONSULTA_DOCS`) — Precisión: 5/5 (100%) | Alucinaciones: 0%

| # | Tipo de prueba | Fragmento recuperado | Resultado y citación | Veredicto |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Norma textual directa *(DoD)* | Sección 2.3 (4 criterios obligatorios) | Listó los 4 requisitos (revisión por pares mín. 2 aprobaciones, cobertura unitaria, integración en Staging y documentación actualizada) citando `Sección 2.3`. | Aprobado |
| **2** | Extracción de tabla nativa *(Prioridad P0)* | Tabla 1 / Sección 2.3 | Extrajo `5 puntos`, `4 horas hábiles` y `Product Owner + Tech Lead` citando `Sección 2.3`. | Aprobado |
| **3** | Regla técnica + restricción *(Microservicios)* | Sección 3.1 | Confirmó la prohibición de acceso directo a BD de otro microservicio y enumeró los 4 principios rectores citando `Sección 3.1`. | Aprobado |
| **4** | Recuperación profunda multi-sección *(SLAs, RPO/RTO y Seguridad APIs)* | Secciones 4.2, 4.3, 5.1 y 10.2 | Consolidó `SEV-1` a `SEV-4`, matriz `RPO/RTO` (PostgreSQL, n8n, RAG, Airtable) y `OAuth 2.0 JWT RS256 + HTTP 429` citando las 4 secciones. | Aprobado |
| **5** | Anti-alucinación *(Vacaciones, home office y bono)* | Sin evidencia relevante (`rerank_score < 0.07`) | Respondió literalmente: `"No sé: la información solicitada no figura en la documentación oficial disponible."` | Aprobado |

> **Hallazgos del análisis crítico (M5):** (1) refinar la Regla 2 del prompt para exigir mención explícita de `Tabla Y` además de la sección cuando el dato provenga de una matriz (Caso 2); (2) monitorear `top_k: 4` ante futuras ampliaciones del manual evaluando escalar a `top_k: 5` o filtrar por `rerank_score >= 0.15` (Caso 4); (3) incorporar sinónimos coloquiales en la próxima batería de pruebas.

### 6.2 Pruebas de No-Regresión del Enrutador Híbrido — 3/3 (100%)

| # | Categoría esperada | Rama ejecutada | Aislamiento RAG | Estado |
| :---: | :--- | :--- | :--- | :---: |
| **6** | `NUEVA_ESPECIFICACION` | Rama 2 — Worker PO | RAG inactivo | Aprobado |
| **7** | `ESPECIFICACION_TECNICA` | Rama 3 — Worker Dev | RAG inactivo | Aprobado |
| **8** | `FALLBACK` | Rama 4 — Fallback | RAG inactivo | Aprobado |

*(También se mantienen verificados los 5 casos de regresión empresarial del Módulo 4: actualización sin Error 409, alta de contacto nuevo, corte anti-bucle, bloqueo anti-Error 400 y limpieza de payload hacia Slack).*

### Evidencias Destacadas del Módulo 5
![Caso 2 Tabla P0 en Gmail HITL](img/Cap08_Prueba2_TablaP0.png)
![Caso 5 Anti-alucinación No sé](img/Cap11_Prueba5_NoSe.png)
![Validación de No-Regresión Worker Dev](img/Cap12_NoRegresion.png)

---

## 7. Plan de Gobernanza del Conocimiento

- **Roles (Ownership):** el **Product Owner / Tech Lead** aprueba y versiona `Manual_Estandares_DevSpec_AI.pdf` bajo versionado semántico; el **Administrador de Plataforma IA** opera el índice en LlamaCloud, calibra el recuperador en n8n y gestiona la rotación de credenciales.
- **Cadencia y reemplazo sin duplicados:** revisión ordinaria **trimestral** y actualización extraordinaria en **≤ 24 h hábiles** ante cambios críticos. Se reemplaza el archivo en `devspec-manual/`, se ejecuta `Sync now` y se valida estado `HEALTHY` y conteo exacto de páginas.
- **Criterio de eliminación definitiva:** se elimina un archivo de `devspec-manual/` y se re-sincroniza para purgar sus vectores cuando una política es derogada, absorbida por otro estándar o contiene normativa vencida contradictoria.
- **Control de *drift*, seguridad y contingencia:** regresión obligatoria de las 5 pruebas ciegas post-sync, auditoría mensual de respuestas `"No sé"` (*Knowledge Gaps*), prohibición de indexar PII/secretos, rotación de API Key cada 90 días, revisión HITL obligatoria en Gmail y derivación al Bloque 5 ante errores `401/429/5xx` sin permitir respuestas de memoria del LLM.

---

## 8. Estructura del Repositorio e Instrucciones de Importación

```text
DevSpec-IA-Proyect/
├── PreEntrega_Modulo5_HumbertoGalindo.pdf  # Informe formal y evidencias del Módulo 5 (RAG LlamaCloud + n8n)
├── checkpoint5_Humberto_Galindo.json       # Workflow principal evolucionado del Módulo 5 (M4 + Rama RAG)
├── Manual_Estandares_DevSpec_AI.pdf        # Documento corporativo fuente (11 págs.) indexado en LlamaCloud
├── checkpoint4_Humberto_Galindo.json       # Entregable previo del Módulo 4 (Integraciones Gmail, HubSpot, Slack)
├── DevSpec_AI_Manager.json                 # Versión previa del Manager (Módulo 3 — Memoria en Airtable)
├── Worker_PO_Especialista.json             # Sub-workflow especialista en Product Ownership
├── Worker_Dev_Especialista.json            # Sub-workflow especialista en Arquitectura Técnica
├── checkpoint1_Humberto_Galindo.json       # Entregable histórico del Módulo 1
├── README.md
└── img/
    ├── 01_credentials_n8n.png              # Evidencias históricas del Módulo 4
    ├── 02_arquitectura_general.png
    ├── 03_caso1_update_crm.png
    ├── 04_caso2_create_crm.png
    ├── 05_caso3_anti_autoreply.png
    ├── 06_caso4_email_invalido.png
    ├── 07_hubspot_crm_contactos.png
    ├── 08_gmail_borrador_hitl.png
    ├── 09_slack_notificaciones.png
    ├── 10_hubspot_scopes_minimos.png
                                    # Evidencias del Módulo 5 (RAG LlamaCloud)
    ├── Cap01_LlamaCloud_Index.png
    ├── Cap02_Playground_Hybrid.png
    ├── Cap02_Parseo_Titulos_Tablas.png
    ├── Cap03_Tool_HTTP_RAG.png
    ├── Cap04_Switch_4Ramas.png
    ├── Cap05_SystemPrompt_RAG.png
    ├── Cap06_Canvas_Verde_E2E.png
    ├── Cap07_Prueba1_DoD.png
    ├── Cap08_Prueba2_TablaP0.png
    ├── Cap09_Prueba3_Arq.png
    ├── Cap10_Prueba4_SLAs.png
    ├── Cap11_Prueba5_NoSe.png
    └── Cap12_NoRegresion.png
```

### Cómo importar y ejecutar el workflow en n8n
1. Importa primero los sub-workflows **`Worker_PO_Especialista.json`** y **`Worker_Dev_Especialista.json`** (`...` → **Import from File**) y guárdalos.
2. Crea un nuevo workflow vacío e importa **`checkpoint5_Humberto_Galindo.json`**.
3. Verifica en **`Call Worker_PO_Especialista`** y **`Call Worker_Dev_Especialista`** que apunten a los sub-workflows importados en tu instancia.
4. En **LlamaCloud**, crea un índice con `Manual_Estandares_DevSpec_AI.pdf` y actualiza `project_id` e `index_id` en el nodo **`buscar_estandares_devspec`**.
5. Vincula tus credenciales locales en los nodos correspondientes:
   - **LlamaCloud (`Header Auth`):** `buscar_estandares_devspec` (`Authorization: Bearer <API_KEY>`).
   - **Gmail (`OAuth 2.0`):** `Gmail Trigger` y `Crear_Borrador_HITL`.
   - **HubSpot (`Service Key`):** `Buscar_Contacto_CRM`, `Actualizar_Contacto_CRM` y `Crear_Contacto_CRM`.
   - **Slack (`Bot Token`):** `Notificar_Equipo_Slack` y nodos de log de los bloques 2 y 3.
   - **OpenAI y Airtable:** nodos del core multi-agente, memoria y `Agente_RAG_DevSpec`.table:** nodos del core multi-agente (Bloques 1 y 6).
5. Ejecuta en modo prueba (`Execute workflow`) o activa el workflow para escuchar correos entrantes en tiempo real.
