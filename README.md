# Proyecto Final - AI Automation: Agente Comercial Autónomo con RAG (Marketing Walls)

**Alumno:** Sebastián Paredes  
**Curso:** AI Automation con n8n - Coderhouse  
**Caso de uso:** Atención comercial automatizada, consulta de tarifas/servicios mediante RAG y registro de cotizaciones para la agencia digital **Marketing Walls**.

---

## 1. Problema y Objetivo
Los clientes que consultan por servicios de marketing digital suelen hacer preguntas repetitivas sobre tarifas, plazos y condiciones fuera del horario hábil. El objetivo de este proyecto es implementar un **Agente Autónomo en n8n** capaz de:
1. Responder consultas comerciales con precisión usando una base de conocimiento oficial (**RAG**) para evitar alucinaciones.
2. Mantener contexto conversacional mediante memoria de sesión.
3. Registrar automáticamente solicitudes formales de cotización en **Google Sheets**.
4. Gestionar errores de entrada y fallos de respuesta mediante nodos condicionales (`If`) y mensajes de respaldo (*fallback*).

---

## 2. Arquitectura y Herramientas Utilizadas
* **Orquestador:** n8n Cloud.
* **Modelo de Lenguaje (LLM):** Google Gemini (`models/gemini-3.5-flash-lite`) vía Google AI Studio API.
* **Embeddings y Base Vectorial (RAG):** `Embeddings Google Gemini` + *In-Memory Vector Store* (`info_marketing_walls.txt.txt` dividido en chunks con `Recursive Character Text Splitter`).
* **Memoria:** `Simple Memory` (Window Buffer).
* **Fuentes de datos e integraciones (3 fuentes):**
  1. **Formulario de Ingesta (Form Trigger):** Carga y vectorización del documento base de la agencia.
  2. **Chat Trigger:** Interfaz conversacional que simula el canal de atención de WhatsApp.
  3. **Google Sheets (`Cotizaciones Clientes Marketing Walls` / pestaña `Solicitudes`):** Herramienta conectada al agente para registrar `Cliente`, `Empresa`, `Servicio` y `Email`.
* **Manejo de Errores:** Nodos `If` (`Validar mensaje` y `Validar respuesta IA`) conectados a nodos `Set` de contingencia (`Error: Mensaje inválido` y `Respuesta respaldo (Fallback)`).

---

## 3. Cómo replicar el flujo
1. Importar el archivo `workflow-agente-rag-marketing-walls.json` en n8n.
2. Configurar las credenciales de **Google Gemini (PaLM) API** y **Google Sheets OAuth2**.
3. Ejecutar el flujo de ingesta (`Execute`) y subir el archivo `info_marketing_walls.txt.txt` en el formulario.
4. Abrir el chat (`Open chat`) y enviar una consulta comercial o solicitud de cotización.

---

## 4. Evidencia de Ejecución

### Flujo completo ejecutado en n8n
![Flujo n8n en verde](./workflow-canvas.png.png)
### Respuesta del Agente y confirmación de registro
![Ejecución exitosa en chat](./ejecucion-exitosa.png.png)

### Respuesta del Agente y confirmación de registro
![Ejecución exitosa en chat](./ejecucion-exitosa.png.png)
