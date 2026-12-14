# Agendamiento de citas con Hermes (MCP + n8n)

Agente de IA (**Hermes**) que agenda citas médicas por **Telegram**. **n8n** expone las herramientas por **MCP**, verifica la identidad del paciente y protege las credenciales.

> Proyecto de demostración (MVP). Los datos de pacientes, médicos y teléfonos son ficticios. No reemplaza la atención médica ni atiende emergencias.

## Arquitectura

~~~mermaid
flowchart LR
    P[Paciente] -->|Telegram| H[Hermes Agent]
    H -->|MCP + Bearer token| S[n8n: Servidor MCP]
    S --> V[Sub-workflow: Validar paciente]
    S --> A[Sub-workflow: Agenda]
    V --> GS[(Google Sheet de pacientes)]
    A --> GS
    V --> DT[(Data Tables: sesiones y auditoría)]
    A --> DT2[(Data Table: citas ocupadas)]
~~~

**Separación estricta:** Hermes conversa y decide qué herramienta usar; n8n ejecuta, valida y es el único que guarda credenciales.

## Herramientas MCP

| Herramienta | Qué hace |
|---|---|
| obtener_pregunta_seguridad | Recibe la cédula y devuelve solo la pregunta de seguridad |
| validar_paciente | Verifica la respuesta; si es correcta devuelve nombre, próxima cita y un token de sesión |
| consultar_cita_con_token | Consulta la cita del mismo paciente sin repetir la pregunta |
| consultar_mis_citas | Lista las citas futuras que el paciente agendó por el chat |
| ver_horarios_disponibles | Horarios libres de los 3 próximos días con cupo de una especialidad |
| consultar_disponibilidad | Todos los horarios libres de un día concreto (AAAA-MM-DD) |
| agendar_cita | Agenda el horario elegido, solo tras confirmación explícita del paciente |

La especialidad la sugiere Hermes con 3 a 5 preguntas breves (Medicina General, Pediatría, Cardiología, Dermatología, Ginecología, Traumatología). Ante señales de alarma responde con un texto fijo que indica llamar al 911.

## Seguridad

- **La respuesta de seguridad nunca sale de n8n:** Hermes solo recibe verificado o no verificado.
- **Validación de cédula** ecuatoriana con dígito verificador (módulo 10).
- **Bloqueo** de la cédula por 15 minutos tras 3 intentos fallidos, y pausa global si hay 30 fallos en 10 minutos.
- **Cédula inexistente:** se devuelve una pregunta genérica para no revelar quién es paciente.
- **Token de sesión** de 10 minutos, ligado a la cédula que lo pidió.
- **Auditoría sin datos personales:** se guarda un hash con sal y una máscara (23******03), nunca la cédula.
- **Consentimiento:** si el paciente no aceptó atención por chatbot, no se muestra su información.
- **Mínimo dato:** al agente solo le llega el primer nombre.

## Estructura

~~~
workflows/
  1-servidor-mcp.json       Servidor MCP con las 7 herramientas y las reglas del agente
  2-validar-paciente.json   Verificación, bloqueos, sesiones y auditoría
  3-agenda.json             Horarios generados (lun-vie 9:00-17:00, 14 días), agendamiento y mis citas
hermes/
  prompt-asistente-citas.md Prompt del sistema para el asistente de citas en Hermes
data_tables/
  clinica_auditoria.csv     Plantilla (solo encabezados)
  clinica_sesiones.csv      Plantilla (solo encabezados)
  clinica_horarios.csv      Plantilla: guarda solo citas ocupadas
~~~

## Cómo importarlo en n8n

1. Crea las 3 Data Tables importando los CSV de data_tables/ (en ts y expira usa tipo número).
2. Importa primero **2-validar-paciente.json** y **3-agenda.json**, y después **1-servidor-mcp.json**.
3. En los nodos de Google Sheets reemplaza **TU_GOOGLE_SHEET_ID** por el ID de tu hoja y conecta tu credencial de Google.
4. En los nodos de Data Tables elige las tablas que creaste.
5. En cada herramienta del servidor elige el sub-workflow importado: obtener_pregunta_seguridad, validar_paciente y consultar_cita_con_token van a Validar paciente, y las otras 4 a Agenda.
6. En el MCP Server Trigger crea una credencial **Bearer Auth** y publica los 3 workflows.

La hoja de pacientes necesita estas columnas: id_paciente, nombres, apellidos, cedula, pregunta_seguridad, respuesta_seguridad, proxima_cita, estado_cita, aceptacion_chatbot.

## Conectar Hermes

En la configuración MCP de Hermes:

~~~yaml
mcp_servers:
  clinica:
    url: https://TU-N8N/mcp/clinica-pacientes
    headers:
      Authorization: Bearer ${MCP_CLINICA_API_KEY}
~~~

Guarda el token en el archivo .env de Hermes, nunca en el repositorio.

Como prompt del sistema usa **hermes/prompt-asistente-citas.md** (en Hermes va en SOUL.md). Define el tono, el flujo para agendar, la guía de especialidades, las emergencias y las reglas de privacidad.

> Recomendación: conecta a este bot solo el servidor MCP de la clínica. Las herramientas administrativas (calendario, logs) deben ir en otro servidor con otro token.

## Implementaciones futuras

- Texto de consentimiento versionado y opción de darse de baja.
- Respuestas de seguridad guardadas con hash.
- Una sola cita activa por paciente.
- Recordatorios automáticos de citas.

## Equipo

- Paulo Tapia
- Gabriel Salvador
