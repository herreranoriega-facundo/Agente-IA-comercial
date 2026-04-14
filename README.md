AGENTE IA COMERCIAL

Éste workflow es un sistema diseñado para brindar soporte en el área comercial como “primera línea” de contacto. Tiene una estructura bien definida para un correcto uso de vocabulario y administración de datos para enviar información organizada y “limpia” al CRM. 

Funciones principales:
- Más “humano”, con Buffer y respuestas fragmentadas.
- Capacidad de responder FAQ y enviar archivos multimedia.
- Cargar un nuevo LEAD a EXPERENCE 
- Memoria compleja 
- Detener sistema al detectar intervención humana en la conversación. 

A continuación explicaré de forma sencilla el workflow:


1. Capa de Recepción y Clasificación (Ingesta)
Esta sección se encarga de recibir el evento externo (mensajes) y determinar qué tipo de contenido envió el usuario (Texto, audio, imágenes)
Webhook: Punto de entrada que recibe los datos (POST). Está configurado para escuchar en el path que se determine de cada cuenta.
Datos (Set): Nodo de paso para inicializar o limpiar las variables de entrada. (Organización de información útil) 
Switch1: Clasificador de contenido basado en condiciones:
AUDIO: Detecta si existe message.voice.
TEXTO: Detecta si existe message.text.
IMAGENES: Detecta si existe message.photo (array).

2. Procesamiento Multimodal
Nodos especializados en transformar formatos no textuales a texto procesable.
DESCARGAR1 / DESCARGAR2 (HTTP Request): Descargan el archivo binario (audio o imagen) desde los servidores de origen (Telegram).
Transcribe a recording1 (OpenAI): Utiliza el modelo Whisper para convertir los archivos de voz en texto.
Transformer & Binario (Code): Nodos de utilidad para reconstruir la URL pública del archivo y preparar el buffer binario para la IA.
Analyze image1 (OpenAI): Utiliza GPT-4o para describir la imagen. Incluye el "System Prompt" maestro que define la identidad de Rocket (Redactor de Instint-IA) y su tono de comunicación.
AUDIO1 / TEXTO3 / IMAGEN1 (Set): Nodos que normalizan la salida de los procesos anteriores a una estructura común: MENSAJE y USUARIO.

3. Lógica de Buffer y Antispam (Capa de Redis)
Esta sección gestiona la espera y consolidación de mensajes para evitar respuestas fragmentadas o múltiples ejecuciones.
get wait seconds (Code): Calcula cuánto tiempo debe esperar el flujo según la longitud del mensaje (espera corta vs. larga).
Buffer messages (Redis): Almacena el mensaje actual en una lista de Redis bajo una clave única por usuario (buffer_in:context_id).
Set last_seen (Redis): Actualiza un timestamp de "última actividad" del usuario.
Get waiting_reply (Redis): Verifica si ya existe una instancia del flujo esperando para responder a este usuario.
waiting_reply? (If): Si ya hay una instancia esperando, esta ejecución actual finaliza aquí (para no duplicar procesos).
WaitSeconds (Wait): La instancia "maestra" espera el tiempo calculado para permitir que entren más mensajes al buffer.
Check Inactivity + Count (If): Verifica si el tiempo de espera expiró o si se alcanzó un límite de mensajes para proceder.
consolidate buffer (Code): Recupera todos los mensajes acumulados en Redis, los ordena cronológicamente, elimina duplicados y los une en una sola cadena de texto.


4. Cerebro y Orquestación de IA
Donde se genera la respuesta inteligente basada en herramientas y memoria.
AI Agent: El orquestador principal (LangChain). Recibe el texto consolidado y decide qué herramientas usar.
OpenRouter Chat Model: Proveedor de LLM (permite usar GPT-4, Claude, etc.) para el agente.
Simple Memory (Memory Buffer): Ventana de memoria de corto plazo para mantener la fluidez de la conversación.
Memory / Get memory (Supabase Tool): Herramientas para persistir y recuperar la memoria de largo plazo desde una base de datos externa.
LIBRERIA IA (Agent Tool): Herramienta que agrupa conocimientos específicos (FAQ, Imágenes) almacenados en Google Sheets.
LEAD (Agent Tool):  Herramienta para enviar información correcta a la carga de Leads en Experence.
Cerebro (Google Gemini Tool): Un nodo de apoyo que permite al agente realizar consultas adicionales o razonamientos complejos.

5. Formateo y Entrega (Salida)
Prepara la respuesta final y la envía al usuario a través de la plataforma de chat.
If (Image Check): Determina si la respuesta de la IA requiere enviar una imagen (URL presente) o solo texto.
Fragmentador (Chain LLM): Toma la respuesta larga de la IA y la divide en 3 o 4 fragmentos naturales para simular una escritura humana.
ArrayDeMensajes (Code): Convierte los fragmentos en una lista (array) para que puedan ser iterados.
IteraFragmento (Split in Batches): Procesa cada fragmento uno por uno.
TEXTO (HTTP Request): Envía el mensaje de texto a la API de Chatwoot.
envia_foto (HTTP Request): Envía la imagen (si aplica) a través de Chatwoot.
wait_DM / wait_img (Wait): Genera pausas de 3 segundos entre cada mensaje enviado para que la experiencia sea más natural.

Ésta arquitectura puede tener modificaciones basado en las pruebas que se ejecuten y sus cambios de funciones. 
Lo detallado en éste documento es para tener un detalle del workflow inicia.

__________________________________________________________________________________________
Encargado del Back-end: HERRERA NORIEGA, Facundo.
Fecha del informe: 13/03/2026
