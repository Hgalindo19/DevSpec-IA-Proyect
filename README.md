# DevSpec AI - Sistema Agentico de Especificacion Tecnica y Backlog

Proyecto Integrador de AI Automation Avanzado sobre n8n, arquitecturas probabilisticas de razonamiento ReAct y orquestacion agentica empresarial.

## \. Descripcion del Proyecto

DevSpec AI es un sistema operativo agentico disenado para transformar notas informales, minutas de reuniones y requerimientos tecnicos desestructurados en especificaciones formales y accionables para equipos de desarrollo de software. Implementa el ciclo de razonamiento ReAct (Thought - Action - Observation) para interpretar lenguaje natural ambiguo, redactar historias de usuario en formato estandar Como/Quiero/Para, formular criterios de aceptacion BDD Given/When/Then, identificar dependencias tecnicas y registrar de forma autonoma cada item en el backlog del proyecto mediante herramientas dedicadas.

## \. Prerrequisitos y Credenciales Requeridas

1. OpenAI Credential: Tipo OpenAI API con permisos y cuota para el modelo gpt-4o.
2. Google Sheets Credential: Tipo Google Sheets OAuth2 API o Service Account con permisos de lectura y escritura. Planilla requerida: archivo llamado DevSpec\_Backlog con una pestana Hoja 1 y encabezados en Fila 1: Titulo, Historia\_Usuario, Criterios\_Aceptacion, Componentes\_Tecnicos, Fecha.
3. Slack Credential: Tipo Slack API (OAuth2 o Bot User Token) con permisos chat:write hacia el canal de auditoria.

## \. Guia de Instalacion e Importacion en n8n

1. Descargar el flujo: Clonar este repositorio o descargar el archivo checkpoint1\_humberto\_apellido.json.
2. Importar en n8n: En el panel de n8n, ir a Workflows, abrir el menu de opciones superior derecho y seleccionar Import from File. Elegir el archivo .json descargado.
3. Vincular Credenciales: Abrir el nodo OpenAI Chat Model y asignar la credencial de OpenAI. Abrir el nodo Google Sheets Tool, asignar la credencial de Google Sheets, seleccionar el documento DevSpec\_Backlog y la hoja Hoja 1\. Abrir el nodo Slack, asignar la credencial y seleccionar el canal de destino.
4. Guardar y Activar: Hacer clic en Save en la esquina superior derecha.
