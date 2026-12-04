```markdown
# DevSpec AI — Arquitectura Modular Multi-Agente (Patrón Manager-Worker)

**Segunda Pre-entrega — Proyecto Integrador de AI Automation Avanzado (Coderhouse)**  
**Autor:** Humberto Galindo | **Comisión:** 97325 | **Stack:** n8n · OpenAI API · JavaScript · Slack

---

## 1. Descripción del Proyecto

**DevSpec AI** es un sistema agéntico modular desarrollado en **n8n** que transforma requerimientos informales en especificaciones funcionales (historias de usuario y criterios de aceptación BDD) o diseños de arquitectura técnica (endpoints REST, modelos de datos y componentes).

En esta segunda entrega, el sistema evoluciona de un flujo único hacia una arquitectura distribuida bajo el patrón **Manager-Worker**, desacoplando la orquestación de la ejecución especializada en tres workflows independientes:

* **`DevSpec_AI_Manager`:** Orquestador central estructurado en 5 bloques (*Ingreso y Enrutamiento Híbrido*, *Rama Funcional*, *Rama Técnica*, *Fallback* y *Contingencia y Salida*).
* **`Worker_PO_Especialista`:** Sub-workflow de ingeniería de requerimientos que valida el contrato de entrada, genera historias de usuario con criterios BDD mediante IA y devuelve un JSON estructurado de éxito o error controlado.
* **`Worker_Dev_Especialista`:** Sub-workflow de arquitectura de software que valida el contrato de entrada, diseña endpoints REST, modelos de datos y componentes técnicos con IA y retorna un JSON estructurado de éxito o contingencia.

---

## 2. Arquitectura y Decisiones Técnicas

* **Enrutamiento Híbrido en Dos Capas:**
  * *Capa 1 — Determinista (`Switch_Comandos_Explicitos`):* Detecta prefijos explícitos (`/spec` para rama funcional; `/arch`, `/tech` o `/dev` para rama técnica) y deriva sin consumir tokens del clasificador.
  * *Capa 2 — Semántica (`Agente_Clasificador_Intencion` + `Switch_Categorias_IA`):* Clasifica mensajes en lenguaje natural dentro de una taxonomía cerrada de 3 categorías: `NUEVA_ESPECIFICACION`, `ESPECIFICACION_TECNICA` y `FALLBACK`.
* **Mitigación del "Pasillo de la Muerte" (*Data Stuffing*):** Nodos de sanitización (`Sanitizar_Nueva_Spec` y `Sanitizar_Spec_Tecnica`) con *Include Other Input Fields: OFF* para enviar únicamente el payload atómico requerido por cada Worker.
* **Ejecución Síncrona:** Los nodos `Call Worker_PO_Especialista` y `Call Worker_Dev_Especialista` operan con **`Wait For Sub-Workflow Completion: ON`**.
* **Resiliencia y Time-Out:** Ambos Workers tienen configurado **`Timeout Workflow: 45 segundos`** y validación interna de esquema (`Validar_Contrato_*`). Ante entradas inválidas retornan un JSON controlado (`status: "error"`, `error_code: "INVALID_INPUT_SCHEMA"`); ante fallos de infraestructura, el Manager utiliza **`On Error: Continue (using error output)`**.
* **Observabilidad:** Cada consulta genera un `correlation_id` único en `Contexto_y_Trazabilidad` que viaja de extremo a extremo y se audita automáticamente en Slack (`#devspec-logs`).

---

## 3. Contratos de Interfaz (JSON)

### Entrada (`Manager → Worker`)
```json
{
  "user_query": "Descripción limpia del requerimiento",
  "correlation_id": "req_1796344800579_129",
  "categoria": "NUEVA_ESPECIFICACION"
}
```
*(En `Worker_Dev_Especialista`, el payload incluye además los campos `Titulo` e `Historia_Usuario`).*

### Salida Exitosa (`Worker → Manager`)
```json
{
  "status": "success",
  "worker": "Worker_PO_Especialista",
  "correlation_id": "req_1796344800579_129",
  "data": {
    "titulo": "Aplicación de cupones de descuento en el checkout",
    "historia_usuario": "Como cliente, quiero aplicar cupones...",
    "criterios_aceptacion": [ "..." ]
  }
}
```

### Salida de Contingencia (`Worker → Manager`)
```json
{
  "status": "error",
  "worker": "Worker_Dev_Arquitecto",
  "correlation_id": "req_1796343946904_123",
  "error_code": "INVALID_INPUT_SCHEMA",
  "message": "Falta información mínima válida (Titulo o Historia_Usuario) para diseñar los componentes técnicos."
}
```

---

## 4. Estructura de Archivos del Repositorio

* `preentrega_modulo2_Galindo_Humberto.pdf` — Documentación técnica completa y evidencias de ejecución.
* `manager_modulo2_Galindo_Humberto.json` — Flujo orquestador principal (`DevSpec_AI_Manager`).
* `worker1_po_modulo2_Galindo_Humberto.json` — Sub-workflow especialista funcional (`Worker_PO_Especialista`).
* `worker2_dev_modulo2_Galindo_Humberto.json` — Sub-workflow especialista técnico (`Worker_Dev_Especialista`).

---

## 5. Prerrequisitos y Credenciales Requeridas

1. **OpenAI Credential:** Tipo *OpenAI API* con cuota activa para el modelo configurado en los nodos `OpenAI Chat Model` (Manager y ambos Workers).
2. **Slack Credential:** Tipo *Slack API* (OAuth2 o Bot User Token) con permisos `chat:write` en el canal de auditoría (`#devspec-logs`).

---

## 6. Guía de Instalación e Importación en n8n

> **Importante:** Importa primero los dos Workers para poder vincularlos luego desde el Manager.

1. **Importar los Workers:** En n8n, crea dos workflows nuevos, abre el menú superior derecho (`...`) → **Import from File** e importa `worker1_po_modulo2_Galindo_Humberto.json` y `worker2_dev_modulo2_Galindo_Humberto.json`.
2. **Configurar los Workers:** En cada uno, vincula tu credencial en `OpenAI Chat Model`, verifica en *Settings* que **Timeout Workflow** esté en **45 segundos** y guarda los cambios.
3. **Importar el Manager:** Crea un nuevo workflow e importa `manager_modulo2_Galindo_Humberto.json`.
4. **Vincular Sub-workflows y Credenciales en el Manager:**
   * En `Call Worker_PO_Especialista`, selecciona `Worker_PO_Especialista` en el campo *Workflow* y verifica que **Wait For Sub-Workflow Completion** esté en **ON**.
   * En `Call Worker_Dev_Especialista`, selecciona `Worker_Dev_Especialista` y verifica que **Wait For Sub-Workflow Completion** esté en **ON**.
   * Asigna tu credencial de OpenAI en el nodo `OpenAI Chat Model` (conectado a `Agente_Clasificador_Intencion`).
   * Asigna tu credencial de Slack y el canal `#devspec-logs` en los nodos de notificación (`Notificar_Exito_Slack*` y `Notificar_Error_Slack*`).
5. **Guardar y Probar:** Haz clic en **Save** y abre el chat integrado (**Open chat**) en `DevSpec_AI_Manager`.

---

## 7. Casos de Prueba Rápidos

| Escenario | Entrada en el Chat | Resultado Esperado |
| :--- | :--- | :--- |
| **Rama Funcional (PO)** | `Necesito que los clientes puedan aplicar cupones de descuento en el checkout validando vigencia y límite de usos.` | Clasifica como `NUEVA_ESPECIFICACION`, ejecuta `Worker_PO_Especialista`, registra en Slack y devuelve Historia de Usuario + BDD. |
| **Rama Técnica (Dev)** | `Diseña la arquitectura, endpoints REST y modelo relacional para autenticación con JWT y refresh tokens.` | Clasifica como `ESPECIFICACION_TECNICA`, ejecuta `Worker_Dev_Especialista`, registra en Slack y devuelve el diseño técnico. |
| **Ruta de Error Controlado** | `/arch` *(o `/spec` sin descripción)* | Enruta por Capa 1, el Worker devuelve `status: "error"` (`INVALID_INPUT_SCHEMA`), notifica en Slack y responde en el chat sin bloquear al Manager. |
````[cite: 21, 22, 23, 24, 25, 26, 27]

```
