# DevSpec AI — Sistema Multi-Agente con RAG y Voice AI en n8n (Módulo 6)

Evolución del sistema multi-agente **DevSpec AI** desarrollado en **n8n (entorno local Docker)**, que combina automatización empresarial (**Gmail**, **HubSpot CRM** y **Slack** — M4), una capa de **Generación Aumentada por Recuperación (RAG)** sobre **LlamaCloud** (M5) y un circuito cerrado de **Voice AI** desacoplado sobre **Telegram**, **OpenAI Whisper** y **ElevenLabs** (M6).

El ecosistema preserva sin regresiones el orquestador principal de texto (`Worker PO`, `Worker Dev`, `Agente RAG` y `Fallback`) con memoria conversacional y supervisión humana (*Human-in-the-loop*), y suma un **Voice Gateway** independiente con contingencia anti-alucinación, reglas VUI estrictas y política de cero persistencia de audios.

> **Entregables principales:**
> - **Módulo 6 (Voice AI):** [`PreEntrega_Modulo6_HumbertoGalindo.pdf`](./PreEntrega_Modulo6_HumbertoGalindo.pdf)
> - **Módulo 5 (RAG LlamaCloud):** [`PreEntrega_Modulo5_HumbertoGalindo.pdf`](./PreEntrega_Modulo5_HumbertoGalindo.pdf)

---

## Tabla de Contenidos

1. [Arquitectura General del Sistema](#1-arquitectura-general-del-sistema)
2. [Capa de Voz Multimedia: Voice Gateway (Módulo 6)](#2-capa-de-voz-multimedia-voice-gateway-módulo-6)
3. [Capa Documental RAG: LlamaCloud y n8n (Módulo 5)](#3-capa-documental-rag-llamacloud-y-n8n-módulo-5)
4. [Autenticación, Seguridad y Privacidad Transaccional](#4-autenticación-seguridad-y-privacidad-transaccional)
5. [Controles Empresariales Preservados (Módulo 4)](#5-controles-empresariales-preservados-módulo-4)
6. [Matriz de Validación y Pruebas](#6-matriz-de-validación-y-pruebas)
7. [Plan de Gobernanza del Conocimiento](#7-plan-de-gobernanza-del-conocimiento)
8. [Estructura del Repositorio e Instrucciones de Importación](#8-estructura-del-repositorio-e-instrucciones-de-importación)

---

## 1. Arquitectura General del Sistema

DevSpec AI opera bajo una arquitectura modular de **dos workflows coordinados por capa de canal** y dos sub-workflows especialistas, compartiendo una única fuente de verdad documental en **LlamaCloud (`devspec-estandares-rag`)**:

- **Orquestador Principal de Texto (`checkpoint5_Humberto_Galindo.json` — M3 + M4 + M5):**
  - **Bloque `0. Seguridad e Ingesta`:** ingesta en tiempo real desde Gmail, filtro anti-bucles (`IF_Anti_AutoReply`), sanitización de payload (`Set_Limpiar_Payload`) y validación de correo (`IF_Email_Valido`).
  - **Bloque `1. Ingreso y Enrutamiento Híbrido`:** memoria por sesión en Airtable, `Agente_Clasificador_Intencion` y `Switch_Categorias_IA` con **4 ramas** (`NUEVA_ESPECIFICACION`, `ESPECIFICACION_TECNICA`, `CONSULTA_DOCS` y `FALLBACK`).
  - **Bloques `2`, `3`, `4` y `8` (Core Multi-Agente + RAG):** `Worker_PO_Especialista`, `Worker_Dev_Especialista`, `Fallback` y `Agente_RAG_DevSpec` conectado a LlamaCloud (`buscar_estandares_devspec`).
  - **Bloques `5`, `6` y `7` (Memoria + CRM + HITL + Slack):** compresión de memoria, sincronización sin duplicados en HubSpot CRM, creación de borrador en Gmail (*Human-in-the-loop*) y log en Slack (`#devspec-logs`).
- **Voice Gateway Desacoplado (`DevSpec_AI_M6_VoiceAI.json` — M6):**
  - Workflow independiente dedicado al canal multimedia de Telegram (`Telegram_Trigger_Voz` → `Whisper_Transcribir_Voz` → `IF_Audio_Valido` → `AI Agent` + RAG LlamaCloud → `ElevenLabs_Generar_Voz` → `Telegram_Enviar_Voz`).

### Decisión de arquitectura: por qué desacoplar el Voice Gateway
Mantener el flujo de voz en un workflow separado del orquestador principal responde a tres criterios de producción en n8n:
1. **Aislamiento de privacidad (`Workflow Settings`):** la política `Do not save` aplica a todo el workflow completo; separarlo permite garantizar cero persistencia de archivos binarios de voz sin perder el historial de ejecuciones del orquestador de texto.
2. **Formatos de salida opuestos:** el orquestador de texto genera especificaciones extensas en Markdown, mientras que la interfaz de voz (VUI) exige texto plano estricto (máx. 200 caracteres) para evitar lecturas literales de símbolos en TTS y controlar el consumo de cuota.
3. **Estabilidad y mantenimiento:** aísla las dependencias externas del canal de audio (túnel HTTPS de `ngrok`, webhook de Telegram, binarios `.oga`/`.mp3`, Whisper y ElevenLabs).

> **Nota técnica de estabilidad (n8n — M5):** tras atravesar nodos `AI Agent`, n8n pierde la trazabilidad de `pairedItem`. En el orquestador principal se estandarizaron las referencias hacia `Contexto_y_Trazabilidad` mediante `.first().json`, asegurando la integridad de `correlation_id`, `user_query` y `email` de punta a punta.

---

## 2. Capa de Voz Multimedia: Voice Gateway (Módulo 6)

El flujo **`DevSpec_AI_VoiceAI`** implementa un circuito cerrado de extremo a extremo en cuatro etapas sobre el mismo índice RAG de LlamaCloud del Módulo 5:

![Arquitectura del Voice Gateway M6](img/01_m6_arquitectura_workflow.png)

### 2.1 Parametrización del Circuito Cerrado

| Etapa / Nodos | Configuración Técnica |
| :--- | :--- |
| **1. Ingesta y Descarga Binaria**<br>`Telegram_Trigger_Voz`<br>`Telegram_Descargar_Audio` | Bot de Telegram (`DevSpec AI Voice`, creado con BotFather) conectado por Webhook sobre túnel HTTPS (`ngrok 3.39.11` + `WEBHOOK_URL` en Docker). Descarga explícita del binario `.oga` (`audio/ogg`) mediante `Telegram Get a file` (`File ID: {{ $json.message.voice.file_id }}`, `Download: ON`) en la propiedad binaria `data`. |
| **2. Oídos del Agente (STT)**<br>`Whisper_Transcribir_Voz` | Nodo `OpenAI Audio → Transcribe a Recording` con mapeo estricto `Input Data Field Name: data` e idioma forzado `Language of the Audio File: es` para acelerar la transcripción y reducir latencia. |
| **3. Validación y Contingencia**<br>`IF_Audio_Valido`<br>`Telegram_Error_Audio` | Condición `IF` con lógica `AND` inmediatamente posterior a Whisper: exige longitud mínima `($json.text \|\| '').trim().length > 2` y descarta alucinaciones conocidas de Whisper en silencios mediante regex (`amara\.org\|subt[ií]tulos\|gracias por ver\|suscr[ií]bete`). La rama `false` envía un aviso en texto sin consumir tokens de LLM ni créditos de ElevenLabs. |
| **4. Razonamiento RAG + VUI**<br>`AI Agent` + sub-nodos | Modo `Tools Agent` con estímulo `{{ $json.text }}`, conectado a `OpenAI Chat Model` (`gpt-4o-mini`), `Simple Memory` aislada por `chat.id` y la herramienta RAG `buscar_estandares_devspec` contra LlamaCloud. |
| **5. Síntesis TTS y Entrega**<br>`ElevenLabs_Generar_Voz`<br>`Telegram_Enviar_Voz` | Nodo nativo de ElevenLabs (`Text to Speech`) sobre `{{ $json.output }}`, modelo `eleven_multilingual_v2` y `Voice Settings` calibrados (`stability: 0.55`, `similarity_boost: 0.75`, `style: 0`, `use_speaker_boost: true`, `speed: 1`). Entrega del binario `audio.textToSpeech.mp3` (`data`) mediante `Telegram Send Audio` al `chat.id` original. |

### 2.2 Optimización VUI (System Prompt de Voz)
El `System Message` del `AI Agent` de voz impone dos guardrails obligatorios para interfaces de audio:
- **Tope estricto de 200 caracteres** (incluyendo espacios) para asegurar respuestas ágiles y proteger la cuota de caracteres de ElevenLabs.
- **Prohibición total de enlaces (URLs), viñetas, listas, emojis y Markdown** (asteriscos, guiones, encabezados o bloques de código), evitando que ElevenLabs los lea en voz alta de forma literal.

![Validación anti-alucinación en IF_Audio_Valido](img/02_m6_if_audio_valido_regex.png)
![Configuración de ElevenLabs TTS](img/07_m6_config_elevenlabs.png)

---

## 3. Capa Documental RAG: LlamaCloud y n8n (Módulo 5)

### 3.1 Por qué DevSpec AI utiliza RAG
La normativa interna de ingeniería de **DevSpec AI** (DoR/DoD, matriz de priorización P0–P3, arquitectura de microservicios, seguridad de APIs, SLAs y objetivos RPO/RTO) vive en **`Manual_Estandares_DevSpec_AI.pdf`** (11 páginas con tablas nativas estructuradas). Indexarla en LlamaCloud permite mantener una única fuente de verdad auditable, reutilizada tanto por el orquestador de correo (M5) como por el **Voice Gateway** de Telegram (M6), sin saturar el *System Prompt* ni re-desplegar workflows ante actualizaciones.

| Parámetro | Configuración en Producción |
| :--- | :--- |
| **Índice LlamaCloud** | `devspec-estandares-rag` (directorio `devspec-manual/`) |
| **Identificador (`index_id`)** | `dec-m6x75o988ib0km5zr8jatck7e31p` |
| **Documento indexado** | `Manual_Estandares_DevSpec_AI.pdf` (`1 file · 11 pages indexed · 1 of 1 searchable`) |
| **Estado del índice** | `HEALTHY` (`Folder sync` y `Vector store` activos) |

### 3.2 Recuperador Híbrido (`buscar_estandares_devspec`)
Implementado mediante **`HTTP Request Tool`** contra `POST https://api.cloud.llamaindex.ai/api/v1/retrieval/retrieve` con inyección dinámica vía `$fromAI('query', ...)`:
- **Balance `top_k: 4`:** recupera respuestas multi-sección completas sin inflar tokens ni ruido contextual.
- **Búsqueda híbrida `0.5 / 0.5`:** combina `vector_pipeline_weight: 0.5` y `full_text_pipeline_weight: 0.5` para equilibrar semántica y siglas exactas (`DoD`, `P0`, `SLA`, `RPO/RTO`).
- **Guardrails del agente documental de correo (`Agente_RAG_DevSpec`):** uso obligatorio de la base documental, citación `[Fuente: Manual_Estandares_DevSpec_AI.pdf — Sección X.X]` y respuesta literal `"No sé: la información solicitada no figura en la documentación oficial disponible."` ante falta de evidencia.

![Arquitectura General E2E DevSpec AI M5](img/Cap06_Canvas_Verde_E2E.png)
![Índice HEALTHY en LlamaCloud](img/Cap01_LlamaCloud_Index.png)

---

## 4. Autenticación, Seguridad y Privacidad Transaccional

Todas las integraciones operan con credenciales cifradas en n8n, sin API Keys ni tokens *hardcodeados* en los archivos `.json` exportados.

### 4.1 Política de Cero Persistencia de Audios (Compliance — M6)
En `Workflow Settings` de **`DevSpec_AI_VoiceAI`**, las cuatro políticas de retención se configuraron en **`Do not save`**:
- `Save failed production executions`: **Do not save**
- `Save successful production executions`: **Do not save**
- `Save manual executions`: **Do not save**
- `Save execution progress`: **Default - Do not save**

De este modo, los binarios de audio (`.oga` de entrada y `.mp3` de salida) existen únicamente en memoria volátil durante la ejecución y se descartan automáticamente al finalizar; ningún nodo del flujo guarda audios en bases de datos, Google Drive o planillas.

![Política Do not save en Workflow Settings](img/03_m6_privacidad_workflow_settings.png)
![Permisos de mínimo privilegio en ElevenLabs](img/04_m6_seguridad_elevenlabs_apikey.png)

### 4.2 Conectores y Principio de Mínimo Privilegio

| Servicio | Conector en n8n | Autenticación | Alcance / Mínimo Privilegio |
| :--- | :--- | :--- | :--- |
| **ElevenLabs** *(M6)* | `ElevenLabs` | **API Key** (`n8n-devspec-voice`) | Acceso restringido exclusivamente a *Texto a voz*, *Modelos*, *Usuario* y lectura de *Voces*; resto de permisos administrativos bloqueados. |
| **Telegram** *(M6)* | `Telegram Trigger` / `Telegram` | **Bot Token** (`DevSpec AI Voice`) | Token dedicado vía BotFather limitado a la recepción/envío en el bot del proyecto. |
| **OpenAI (LLM + Whisper)** | `OpenAI` | **API Key** | Inferencia de modelos (`gpt-4o-mini`) y transcripción (`Whisper`). |
| **LlamaCloud** *(M5/M6)* | `HTTP Request Tool` | **Header Auth** (`n8n-devspec-m5-rag`) | Solo lectura sobre `/api/v1/retrieval/retrieve` en el índice asignado; rotación cada 90 días. |
| **Gmail** *(M4)* | `Gmail Trigger` / `Gmail` | **OAuth 2.0** | Lectura de bandeja y creación de borradores (*Drafts*), sin envío automático desatendido. |
| **HubSpot CRM** *(M4)* | `HubSpot` | **Service Key** (`DevSpec_AI_n8n`) | Limitada exclusivamente a `crm.objects.contacts.read` y `crm.objects.contacts.write`. |
| **Slack** *(M4)* | `Slack` | **Bot Token** (`Slack account 2`) | Publicación restringida exclusivamente a `#devspec-logs`. |

---

## 5. Controles Empresariales Preservados (Módulo 4)

- **Contención de Bucles Infinitos (`IF_Anti_AutoReply`):** detiene correos automáticos (`no-reply`, `mailer-daemon`, *Out of Office*) antes de consumir APIs externas.
- **Fuente Única de Verdad Anti-Error 409 (`Buscar_Contacto_CRM` → `IF_Existe_Contacto_CRM`):** patrón *Lookup-before-Create* con `Always Output Data: ON` para actualizar o crear contactos en HubSpot sin duplicados.
- **Barrera Human-in-the-Loop (`Crear_Borrador_HITL`):** toda respuesta por correo (incluidas las del agente RAG) se guarda como borrador en Gmail para revisión humana previa.
- **Prevención de Error 400 y Limpieza de Payload (`Set_Limpiar_Payload`, `IF_Email_Valido`, `Set_Payload_Slack`):** bloquea remitentes malformados y filtra HTML/adjuntos antes de notificar en `#devspec-logs`.

---

## 6. Matriz de Validación y Pruebas

### 6.1 Pruebas End-to-End del Voice Gateway (Módulo 6) — 2/2 (100%)

| # | Escenario probado en Telegram | Comportamiento verificado | Veredicto |
| :---: | :--- | :--- | :---: |
| **V1** | **Happy Path** *(Nota de voz de 0:06 sobre estándares DevSpec)* | Descarga `.oga` en `data` → Whisper (`es`) → `IF_Audio_Valido` (`true`) → `AI Agent` consulta `buscar_estandares_devspec` y responde en texto plano (≤ 200 caracteres) → ElevenLabs genera `audio.textToSpeech.mp3` (`389.4 KB`) → entregado en Telegram. | Aprobado |
| **V2** | **Contingencia y anti-alucinación** *(Nota de voz de 0:01 en silencio)* | Whisper devuelve la alucinación de silencio `"Subtítulos realizados por la comunidad de Amara.org"` → el regex de `IF_Audio_Valido` desvía a `False Branch` → `Telegram_Error_Audio` responde aviso en texto sin consumir LLM ni cuota de ElevenLabs. | Aprobado |

![Validación E2E en Telegram](img/05_m6_prueba_telegram_e2e.jpeg)

### 6.2 Pruebas Ciegas RAG y No-Regresión del Orquestador (Módulo 5) — 8/8 (100%)

| # | Tipo de prueba | Resultado verificado | Veredicto |
| :---: | :--- | :--- | :---: |
| **1** | Norma textual directa *(DoD — Sección 2.3)* | Listó los 4 criterios obligatorios citando `Sección 2.3`. | Aprobado |
| **2** | Tabla nativa *(Prioridad P0 — Tabla 1)* | Extrajo `5 puntos`, `4 horas hábiles` y `Product Owner + Tech Lead` citando `Sección 2.3`. | Aprobado |
| **3** | Regla técnica *(Microservicios — Sección 3.1)* | Confirmó prohibición de acceso directo entre BDs y los 4 principios rectores citando `Sección 3.1`. | Aprobado |
| **4** | Multi-sección *(SLAs, RPO/RTO y Seguridad APIs)* | Consolidó `SEV-1` a `SEV-4`, matriz `RPO/RTO` y `OAuth 2.0 JWT RS256 + HTTP 429` citando Secciones 4.2, 4.3, 5.1 y 10.2. | Aprobado |
| **5** | Anti-alucinación *(Vacaciones, home office y bono)* | Sin evidencia (`rerank_score < 0.07`); respondió literalmente `"No sé: la información solicitada no figura en la documentación oficial disponible."` | Aprobado |
| **6–8** | No-regresión (`NUEVA_ESPECIFICACION`, `ESPECIFICACION_TECNICA`, `FALLBACK`) | Ejecución limpia en `Worker PO`, `Worker Dev` y `Fallback` con rama RAG inactiva (más los 5 casos empresariales de M4). | Aprobado |
