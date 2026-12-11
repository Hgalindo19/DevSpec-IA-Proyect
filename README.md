# DevSpec AI — Arquitectura Modular Multi-Agente con Memoria Persistente

**Tercera Pre-entrega — Proyecto Integrador de AI Automation Avanzado (Coderhouse)**  
**Autor:** Humberto Galindo | **Comisión:** 97325 | **Stack:** n8n · OpenAI API (`gpt-4o-mini`) · Airtable · JavaScript · Slack

---

## 1. Descripción del Proyecto

**DevSpec AI** es un sistema agéntico modular desarrollado en **n8n** que transforma requerimientos informales en especificaciones funcionales (historias de usuario y criterios de aceptación BDD) o diseños de arquitectura técnica (endpoints REST, modelos de datos y componentes).

Construido bajo el patrón **Manager-Worker** en tres workflows independientes, en esta tercera entrega el sistema incorpora una **Capa de Memoria Híbrida** (corto plazo en RAM + persistencia externa en **Airtable — Plan Free**) con inyección segura de contexto, compresión automática al superar los 5 mensajes e idempotencia estricta por sesión:

- **`DevSpec_AI_Manager`:** Orquestador central estructurado en **6 bloques funcionales** (*Ingreso y Enrutamiento Híbrido*, *Rama Funcional*, *Rama Técnica*, *Fallback*, *Contingencia y Salida*, y *Memoria y Compresión > 5 mensajes*).
- **`Worker_PO_Especialista`:** Sub-workflow de ingeniería de requerimientos que valida el contrato de entrada, genera historias de usuario con criterios BDD mediante IA y devuelve un JSON estructurado de éxito o error controlado.
- **`Worker_Dev_Especialista`:** Sub-workflow de arquitectura de software que valida el contrato de entrada, diseña endpoints REST, modelos de datos y componentes técnicos con IA y retorna un JSON estructurado de éxito o contingencia.

---

## 2. Arquitectura y Decisiones Técnicas

### Orquestación y Resiliencia (Manager-Worker)
- **Enrutamiento Híbrido en Dos Capas:**
  - *Capa 1 — Determinista (`Switch_Comandos_Explicitos`):* Detecta prefijos explícitos (`/spec` para rama funcional; `/arch`, `/tech` o `/dev` para rama técnica) y deriva sin consumir tokens del clasificador.
  - *Capa 2 — Semántica (`Agente_Clasificador_Intencion` en modo Tools Agent + `Switch_Categorias_IA`):* Clasifica mensajes en lenguaje natural dentro de una taxonomía cerrada de 3 categorías (`NUEVA_ESPECIFICACION`, `ESPECIFICACION_TECNICA` y `FALLBACK`), apoyándose en el contexto persistido para desambiguar mensajes cortos.
- **Mitigación del "Pasillo de la Muerte" (*Data Stuffing*):** Nodos de sanitización (`Sanitizar_Nueva_Spec` y `Sanitizar_Spec_Tecnica`) con *Include Other Input Fields: OFF* para enviar únicamente el payload atómico requerido por cada Worker.
- **Ejecución Síncrona:** `Call Worker_PO_Especialista` y `Call Worker_Dev_Especialista` operan con **`Wait For Sub-Workflow Completion: ON`**.
- **Resiliencia y Time-Out:** Ambos Workers tienen **`Timeout Workflow: 45 segundos`** y validación interna de contrato (`Validar_Contrato_*`). Ante entradas inválidas retornan un JSON controlado (`status: "error"`, `error_code: "INVALID_INPUT_SCHEMA"`); ante fallos de infraestructura, el Manager utiliza **`On Error: Continue (using error output)`**.
- **Observabilidad:** Cada consulta genera un `correlation_id` único en `Contexto_y_Trazabilidad` que viaja de extremo a extremo y se audita automáticamente en Slack (`#devspec-logs`).

### Capa de Memoria Persistente, Seguridad y Compresión (Módulo 3)
- **Persistencia Externa en Airtable (`DevSpec_AI_Memoria` → `Memoria_Sesiones`):**
  - Lectura resiliente por `Session_ID` (`Buscar_Memoria_Sesion` con **`Always Output Data: ON`**) para evitar que sesiones nuevas detengan el flujo.
  - Bifurcación determinista (`Existe_Memoria_Sesion`): los usuarios recurrentes cargan su estado desde `Set_Contexto_Recurrente`; los nuevos crean su registro base (`Crear_Memoria_Inicial` con estado `nuevo`) y continúan por `Set_Contexto_Nuevo`.
- **Buffer Unificado de Corto Plazo:** Tras la respuesta en `Chat`, los nodos `Guardar_Turno_Memoria` y `Leer_Historial_Memoria` comparten un único sub-nodo **`Simple Memory`** (`Context Window Length: 20`, `Key: sessionId`).
- **Context Engineering y Blindaje de Seguridad:**
  - Desacoplamiento del motor de base de datos mediante mapeo explícito en `Set_Contexto_Recurrente`: `Nombre del usuario` → `user_name`, `Estado del caso` → `status`, `Resumen consolidado` → `last_summary`.
  - Inyección en el *System Message* encerrada entre delimitadores rígidos `[INICIO DE CONTEXTO COMPARTIDO]` y `[FIN DEL CONTEXTO COMPARTIDO]`, instruyendo al modelo a tratar el bloque únicamente como referencia pasiva (mitigación de *prompt injection*).
  - Saneamiento en tiempo de ejecución con `.replace(/[{}]/g, '')` para evitar colisiones de llaves JSON con el motor de plantillas de LangChain en n8n.
- **Compresión Agéntica (`> 5 mensajes`) e Idempotencia:**
  - El nodo IF `Supero_5_Mensajes` dispara la compresión solo cuando el historial supera el umbral, evitando consumo innecesario de tokens en charlas cortas.
  - `Resumir_Conversacion_LLM` invoca a **`gpt-4o-mini`** (`Temperature = 0.1`) con un *System Prompt* estricto que prohíbe bloques markdown y exige JSON puro.
  - `Parsear_Resumen_JSON` (JavaScript) limpia saltos de línea, protege el `JSON.parse()` con `try/catch` de contingencia y compacta `resumen_consolidado` y `datos_clave` (separados por `|`) en una sola línea segura.
  - `Actualizar_Memoria_Sesion` ejecuta **`Create or update a record` (`upsert`)** haciendo match por `Session_ID`, omitiendo `Nombre del usuario` para no sobreescribirlo, actualizando la marca temporal ISO 8601 y transicionando `Estado del caso` a `en_progreso` sin generar filas duplicadas.

---

## 3. Esquema de Base de Datos (Airtable)

Base: `DevSpec_AI_Memoria` · Tabla: `Memoria_Sesiones`

| Columna | Tipo | Propósito |
| :--- | :--- | :--- |
| `Session_ID` | Single line text | Clave primaria lógica de aislamiento e idempotencia (`sessionId` de n8n). |
| `Nombre del usuario` | Single line text | Identificador del usuario (`Usuario` por defecto; preservado en actualizaciones). |
| `Fecha de actualización` | Date & time | Timestamp ISO 8601 (`{{ $now.toISO() }}`) del último guardado o compresión. |
| `Resumen consolidado` | Long text | JSON compactado en una sola línea generado por `gpt-4o-mini`. |
| `Estado del caso` | Single select | Ciclo de vida de la sesión (`nuevo` → `en_progreso`). |
| `Datos clave` | Long text | Hechos accionables y próxima acción en línea única separados por `\|`. |

---

## 4. Contratos de Interfaz (JSON)

### Entrada (`Manager → Worker`)
```json
{
  "user_query": "Descripción limpia del requerimiento",
  "correlation_id": "req_1796344800579_129",
  "categoria": "NUEVA_ESPECIFICACION"
}
```

### Salida de Contingencia (`Worker → Manager`)
```json
{
  "status": "error",
  "worker": "Worker_Dev_Arquitecto",
  "correlation_id": "req_1796343946904_123",
  "error_code": "INVALID_INPUT_SCHEMA",
  "message": "Falta información mínima válida para procesar la solicitud."
}
```

### Memoria Comprimida (`Resumir_Conversacion_LLM → Airtable`)
```json
{
  "asunto_principal": "Implementación de cupones de descuento en el checkout",
  "puntos_clave": [
    "Humberto es el solicitante del proyecto",
    "Fecha de vencimiento y monto mínimo de compra de 10000 pesos",
    "Un solo uso por usuario y no acumulable con otras promociones"
  ],
  "accion_requerida": "Definir los índices de la tabla de cupones y cerrar criterios de aceptación"
}
```

---

## 5. Validación Punta a Punta (Testing)

El flujo completo fue validado mediante una batería secuencial de pruebas funcionales y de regresión:
1. **Usuario Nuevo (Turno 1):** Creación limpia de sesión en Airtable (`nuevo`) sin abortar ante búsqueda vacía ni disparar compresión.
2. **Usuario Recurrente sin Compresión:** Recuperación e inyección del contexto compartido manteniendo `Supero_5_Mensajes = false` y una única fila.
3. **Compresión Automática (`> 5 mensajes`) e Idempotencia:** Generación de JSON estricto con `gpt-4o-mini`, saneamiento en una sola línea sin caer en `catch` y `upsert` sobre la misma fila (`en_progreso`).
4. **Lectura de Memoria Comprimida:** Re-inyección del JSON almacenado sin errores de llaves `{}` en LangChain y preservación de `Nombre del usuario`.
5. **Aislamiento Estricto entre Sesiones:** Generación de un nuevo `Session_ID` independiente (`nuevo`) sin filtración de contexto entre conversaciones activas.
```
