# DevSpec AI — Checkpoint Módulo 4: Integraciones Empresariales (n8n)

Evolución del sistema multi-agente **DevSpec AI** (`DevSpec_AI_M4_Integraciones`) desarrollado en **n8n (entorno local)**, integrando canales productivos reales con **Gmail**, **HubSpot CRM** y **Slack** bajo controles de seguridad, prevención de bucles infinitos, consistencia de datos (anti-Error 409/400) y supervisión humana (*Human-in-the-loop*).

---

## Tabla de Contenidos

1. [Arquitectura General del Workflow](#1-arquitectura-general-del-workflow)
2. [Autenticación, Conectores Nativos y Principio de Mínimo Privilegio](#2-autenticación-conectores-nativos-y-principio-de-mínimo-privilegio)
3. [Los 4 Nodos Críticos del Módulo 4](#3-los-4-nodos-críticos-del-módulo-4)
4. [Matriz de Pruebas y Evidencias (Regresión Completa)](#4-matriz-de-pruebas-y-evidencias-regresión-completa)
5. [Estructura del Repositorio e Instrucciones de Importación](#5-estructura-del-repositorio-e-instrucciones-de-importación)

---

## 1. Arquitectura General del Workflow

El flujo conserva intacta la arquitectura **Manager / Workers** del Módulo 3 (memoria por sesión en Airtable + Simple Memory, clasificación híbrida con OpenAI, `Worker_PO_Especialista`, `Worker_Dev_Especialista`, `Fallback` y compresión de historial a partir de 5 turnos) e incorpora dos nuevos bloques de integración empresarial:

* **Bloque `0. Seguridad e Ingesta (Nodos ① y ④)`:** ingesta en tiempo real desde Gmail, filtro anti-bucles (`IF_Anti_AutoReply`), sanitización de payload (`Set_Limpiar_Payload`) y validación de formato de correo (`IF_Email_Valido`).
* **Bloques `1` al `6` (Core Multi-Agente M3):** enrutamiento híbrido, ejecución de especialistas PO/Dev, contingencia y gestión de memoria conversacional.
* **Bloque `7. Integraciones CRM + HITL + Slack (Nodos ②, ③ y ④)`:** sincronización sin duplicados contra HubSpot CRM, creación de borrador en Gmail (*Human-in-the-loop*) y notificación interna limpia en Slack (`#devspec-logs`).

![Arquitectura General DevSpec AI M4](img/02_arquitectura_general.png)

---

## 2. Autenticación, Conectores Nativos y Principio de Mínimo Privilegio

Todas las integraciones operan mediante conectores nativos de n8n, sin credenciales ni claves *hardcodeadas* dentro del archivo JSON exportado.

| Servicio | Conector Nativo en n8n | Método de Autenticación | Alcance / Principio de Mínimo Privilegio |
| :--- | :--- | :--- | :--- |
| **Gmail** | `Gmail Trigger` / `Gmail` | **OAuth 2.0** (`Gmail OAuth2 API`) | Lectura de bandeja de entrada y creación de borradores (*Drafts*), sin permiso de envío automático desatendido en el flujo. |
| **HubSpot CRM** | `HubSpot` | **App Token / Clave de servicio** (`DevSpec_AI_n8n`) | Restringido exclusivamente a `crm.objects.contacts.read` y `crm.objects.contacts.write` (sin acceso a deals, tickets ni borrado masivo). |
| **Slack** | `Slack` | **Slack API / Bot Token** (`Slack account 2`) | Publicación restringida exclusivamente al canal interno `#devspec-logs`. |

> **Nota técnica sobre HubSpot (Excepción OAuth 2.0 en entorno local):** HubSpot reemplazó las aplicaciones privadas heredadas por **Claves de servicio** (*Service Keys*) para integraciones API directas. Dado que el entorno corre en n8n local sin dominio HTTPS público para el callback OAuth2 de HubSpot, se implementó una Clave de servicio dedicada (`DevSpec_AI_n8n`) aplicando estrictamente el **Principio de Mínimo Privilegio** únicamente sobre el objeto *Contacts*.

### Evidencia de Credenciales Activas en n8n
![Credenciales configuradas en n8n](img/01_credentials_n8n.png)

### Evidencia de Scopes Mínimos en HubSpot (`DevSpec_AI_n8n`)
![Scopes mínimos en HubSpot](img/10_hubspot_scopes_minimos.png)

---

## 3. Los 4 Nodos Críticos del Módulo 4

### Nodo ① — Contención de Bucles Infinitos (`IF_Anti_AutoReply` → `Cortar_Bucle_AutoReply`)
* **Ubicación:** Bloque `0. Seguridad e Ingesta`.
* **Función:** Evalúa remitente y asunto inmediatamente después de `Gmail Trigger` para detectar respuestas automáticas (`no-reply`, `noreply`, `mailer-daemon`, `out of office`, `auto-reply`, `automatic reply`, etc.).
* **Comportamiento:** Si la condición es `true`, deriva inmediatamente a `Cortar_Bucle_AutoReply`, deteniendo la ejecución antes de consumir créditos de OpenAI o consultar Airtable/HubSpot.

### Nodo ② — Fuente Única de Verdad y Anti-Error 409 (`Buscar_Contacto_CRM` → `IF_Existe_Contacto_CRM`)
* **Ubicación:** Bloque `7. Integraciones CRM + HITL + Slack`.
* **Función:** Implementa el patrón **Lookup-before-Create** buscando el correo del cliente en HubSpot antes de escribir.
* **Configuración crítica:** `Buscar_Contacto_CRM` opera con **`Always Output Data: ON`** para garantizar que, ante un cliente nuevo (0 resultados), el flujo no se corte y continúe hacia `IF_Existe_Contacto_CRM`:
  * **Rama `true` (`Actualizar_Contacto_CRM`):** actualiza el contacto existente (estado `IN_PROGRESS` / *En curso*), evitando el **Error 409 (Conflict / Duplicate)**.
  * **Rama `false` (`Crear_Contacto_CRM`):** da de alta el nuevo contacto en HubSpot (`NEW` / *Nuevo*).

### Nodo ③ — Barrera Human-in-the-Loop (`Crear_Borrador_HITL`)
* **Ubicación:** Bloque `7. Integraciones CRM + HITL + Slack`.
* **Función:** En lugar de enviar respuestas generadas por IA directamente al cliente, utiliza la operación **`Create Draft`** de Gmail.
* **Comportamiento:** Genera un borrador dentro de la carpeta **Borradores (`in:draft`)** con el destinatario, asunto y respuesta estructurada listos para revisión y aprobación final por un humano.

### Nodo ④ — Prevención de Error 400 y Limpieza de Payload (`Set_Limpiar_Payload`, `IF_Email_Valido` y `Set_Payload_Slack`)
* **Prevención de Error 400:** `Set_Limpiar_Payload` normaliza los campos entrantes y `IF_Email_Valido` valida el formato del remitente; si es inválido, corta la ejecución por la rama `false` hacia `Cortar_Bucle_AutoReply` antes de invocar APIs externas.
* **Limpieza previa a mensajería:** `Set_Payload_Slack` filtra HTML, adjuntos binarios y metadatos crudos, enviando a `Notificar_Equipo_Slack` únicamente un resumen estructurado (*Cliente, Asunto y Estado HITL*).

---

## 4. Matriz de Pruebas y Evidencias (Regresión Completa)

| Caso | Escenario Probado | Resultado Esperado | Estado |
| :--- | :--- | :--- | :---: |
| **Caso 1** | Cliente existente (`humpro209@gmail.com`) — Historias de Usuario (Módulo de Pagos / Worker PO) | `IF_Existe_Contacto_CRM` (`true`) → `Actualizar_Contacto_CRM` sin Error 409 + Borrador HITL + Aviso en Slack. | Aprobado |
| **Caso 2** | Cliente nuevo (`sofia.nueva@startupdemo.com`) — Arquitectura API JWT (Worker Dev) | `Always Output Data: ON` → `IF_Existe_Contacto_CRM` (`false`) → `Crear_Contacto_CRM` + Borrador HITL + Aviso en Slack. | Aprobado |
| **Caso 3** | Correo automático (*Out of office* / `no-reply@`) | `IF_Anti_AutoReply` (`true`) → corte inmediato en `Cortar_Bucle_AutoReply` (0 llamadas a LLM/CRM/Gmail). | Aprobado |
| **Caso 4** | Remitente corrupto (`correo-malformado-sin-arroba`) | `IF_Email_Valido` (`false`) → corte inmediato antes de Airtable/OpenAI/HubSpot (prevención de Error 400). | Aprobado |
| **Caso 5** | Consulta fuera de alcance (*Fallback*) + Payload con HTML enriquecido y adjunto | Ejecución completa sin romper referencias y notificación limpia en `#devspec-logs` sin HTML ni binarios. | Aprobado |

### Evidencia Caso 1: Actualización de Contacto Existente (`Update` en HubSpot + Worker PO)
![Caso 1 Update CRM](img/03_caso1_update_crm.png)

### Evidencia Caso 2: Alta de Contacto Nuevo (`Create` en HubSpot + Worker Dev)
![Caso 2 Create CRM](img/04_caso2_create_crm.png)

### Evidencia Caso 3: Corte de Bucle Infinito (`IF_Anti_AutoReply` = `true`)
![Caso 3 Anti AutoReply](img/05_caso3_anti_autoreply.png)

### Evidencia Caso 4: Bloqueo de Remitente Inválido (`IF_Email_Valido` = `false` — Anti-Error 400)
![Caso 4 Email Inválido](img/06_caso4_email_invalido.png)

### Evidencia en HubSpot CRM: Fuente Única de Verdad (5 contactos, sin duplicados)
![Contactos en HubSpot CRM](img/07_hubspot_crm_contactos.png)

### Evidencia en Gmail: Borrador Human-in-the-Loop (`in:draft`, sin envío automático)
![Borrador HITL en Gmail](img/08_gmail_borrador_hitl.png)

### Evidencia en Slack (`#devspec-logs`): Notificaciones Limpias y Trazables
![Notificaciones limpias en Slack](img/09_slack_notificaciones.png)

---

## 5. Estructura del Repositorio e Instrucciones de Importación

```text
DevSpec-IA-Proyect/
├── checkpoint4_Humberto_Galindo.json   # Workflow principal del Módulo 4 (Integraciones Gmail, HubSpot CRM, HITL y Slack)
├── DevSpec_AI_Manager.json             # Versión previa del Manager (Módulo 3 — Memoria persistente en Airtable)
├── Worker_PO_Especialista.json         # Sub-workflow especialista en Product Ownership (Historias de Usuario)
├── Worker_Dev_Especialista.json        # Sub-workflow especialista en Arquitectura Técnica
├── checkpoint1_Humberto_Galindo.json   # Entregable histórico del Módulo 1
├── README.md
└── img/
    ├── 01_credentials_n8n.png
    ├── 02_arquitectura_general.png
    ├── 03_caso1_update_crm.png
    ├── 04_caso2_create_crm.png
    ├── 05_caso3_anti_autoreply.png
    ├── 06_caso4_email_invalido.png
    ├── 07_hubspot_crm_contactos.png
    ├── 08_gmail_borrador_hitl.jpg
    ├── 09_slack_notificaciones.png
    └── 10_hubspot_scopes_minimos.png
```

### Cómo importar y ejecutar el workflow en n8n
1. En tu instancia de n8n, importa primero los sub-workflows **`Worker_PO_Especialista.json`** y **`Worker_Dev_Especialista.json`** (`...` → **Import from File**) y guárdalos.
2. Crea un nuevo workflow vacío e importa el flujo principal **`checkpoint4_Humberto_Galindo.json`**.
3. Verifica en los nodos **`Call Worker_PO_Especialista`** y **`Call Worker_Dev_Especialista`** que apunten a los sub-workflows recién importados en tu instancia.
4. Vincula tus propias credenciales locales en los nodos correspondientes:
   * **Gmail:** `Gmail Trigger` y `Crear_Borrador_HITL`.
   * **HubSpot:** `Buscar_Contacto_CRM`, `Actualizar_Contacto_CRM` y `Crear_Contacto_CRM`.
   * **Slack:** `Notificar_Equipo_Slack` (y los nodos de log de los bloques 2 y 3).
   * **OpenAI y Airtable:** nodos del core multi-agente (Bloques 1 y 6).
5. Ejecuta en modo prueba (`Execute workflow`) o activa el workflow para escuchar correos entrantes en tiempo real.
