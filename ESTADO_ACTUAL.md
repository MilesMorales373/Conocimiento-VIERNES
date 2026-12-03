# Estado al 2026-11-15

## 2026-12-03 · iDreamer
OpenAI Codex Desktop presentó iDreamer como marca web y Viernes como producto. Ajustó contacto, promoción, visor de fotos y checkout. Pruebas HTTP y de navegador locales. Informe local: Indicaciones/INFORME_WEB_IDREAMER.md.

## 2026-12-03 · Checkout superpuesto
OpenAI Codex Desktop ajustó la portada e integró el checkout superpuesto con seguimiento firmado. Prueba en navegador del correo y aviso en la misma pestaña, y prueba HTTP de confirmación tras cotejo. Quedan las cuentas reales y la entrega por correo. Informe local: Indicaciones/INFORME_WEB_MODAL.md.

## 2026-12-03 · Checkout y web comercial
OpenAI Codex Desktop incorporó el rediseño de perfiles, guías y Legal, además del checkout con revisión del correo y tres canales configurables. Pruebas de navegador y HTTP local aprobadas. Quedan cuentas comerciales, cobros reales, entrega por Drive y despliegue. Informe local: Indicaciones/INFORME_WEB_CHECKOUT.md.

## 2026-12-03 · Web de la beta
OpenAI Codex Desktop incorporó el diseño claro de la beta, guías, comprobador de perfiles y buzón local. Verificados en navegador el comprobador y el formulario. Pendiente despliegue. Informe local: Indicaciones/INFORME_WEB_BETA_Y_GUIAS.md.

## 2026-12-03 · Continuidad de audio y latencia
OpenAI Codex Desktop mantuvo la protección de Cider durante el cálculo, ajustó el margen de escucha y redujo el tiempo de síntesis inicial. Cider y salida de Windows verificados con ensayos controlados; 58 pruebas dirigidas pasaron. Captura física pendiente. Informe local: Indicaciones/INFORME_AUDIO_TURNO_Y_PRIMER_FRAGMENTO.md.

## 2026-12-03 · Portada comercial
OpenAI Codex Desktop incorporó la portada comercial con demo ilustrativa, espacios para videos y acceso al piloto local. Se verificó el formulario en navegador y la prueba HTTP. Quedan videos y vista alojada. Informe local: Indicaciones/INFORME_WEB_COMERCIAL_VIERNES.md.

## 2026-12-03 · Piloto comercial local
OpenAI Codex Desktop incorporó el piloto comercial local con importe fijo en servidor, cotejo manual y registro de entrega. Prueba HTTP local verificada; publicación, transacción y Drive reales pendientes. Informe local: Indicaciones/INFORME_PILOTO_COMERCIAL.md.

## 2026-12-03 · Plan web comercial
OpenAI Codex Desktop preparó dos planes locales para la web comercial y el flujo seguro de pagos y entregas. Planificación completa; implementación y piloto pendientes. El plan local presenta el radar en afinación, registra el precio aprobado para el piloto y recoge controles para limitar la exposición de servicios.

## 2026-12-03 · Tono conversacional
OpenAI Codex Desktop incorporó tono conversacional adaptado al contexto en los modos local y API. Probado con el Ollama local real y con pruebas de rutas. Informe local: Indicaciones/INFORME_TONO_CONVERSACIONAL.md.

## 2026-12-03 · Calendarios y contexto web
OpenAI Codex Desktop ajustó búsqueda y seguimiento para conservar la entidad actual, reformular respuestas sin dato principal y buscar calendarios pertinentes. Verificó en una sesión real el cambio de equipo, el seguimiento abreviado y una corrección explícita; pasaron 58 pruebas dirigidas. Informe local: Indicaciones/INFORME_CALENDARIOS_Y_CONTEXTO_WEB.md.

## 2026-12-02 · Diseño de la tarjeta Micrófono
OpenAI Codex Desktop alineó la tarjeta Micrófono con el área del historial, reservó espacio para avisos y ocultó la barra de la lista. En Windows se comprobó la geometría, avisos de una y dos líneas, rueda, teclado y recorridos de Opciones y chat. Informe local: Indicaciones/INFORME_DISENO_TARJETA_MICROFONO.md.

## 2026-12-02 · Selección y edición del chat
OpenAI Codex Desktop agregó selección continua entre burbujas y desplazamiento al borde. Ctrl+C copia la selección y el borrador admite Ctrl+Z y Ctrl+Y. Se retiró la copia por burbuja. El panel real verificó selección, navegación y teclas con el portapapeles interceptado para proteger el contenido del usuario. Informe local: Indicaciones/INFORME_COPIA_CONTINUA_CHAT.md.

## 2026-12-02 · Desplazamiento de Opciones
OpenAI Codex Desktop agregó desplazamiento invisible a la tarjeta de Opciones. Una prueba en dos paneles reales comprobó geometría de las filas, rueda y foco por teclado hasta Cerrar Viernes. Informe local: Indicaciones/INFORME_SCROLL_OPCIONES.md.

## 2026-12-02 · Selector de micrófono
OpenAI Codex Desktop incorporó un selector de micrófono con prueba de la llamada antes de guardar, preferencia local y retorno a la entrada habitual si falla la externa. El panel real envió la selección y el servicio de voz abrió entrada interna, externa y nuevamente interna sin cambiar el predeterminado de Windows. Pasaron 63 pruebas dirigidas. Falta validar activación e interrupción con voz humana y reconexión física. Informe local: Indicaciones/INFORME_SELECTOR_MICROFONO.md.

## 2026-12-02 · Consultas básicas locales
OpenAI Codex Desktop amplió datos directos a calendario relativo, batería, RAM, disco y aritmética básica. Se midieron 16 consultas reales del coordinador entre Automático y offline sin llamadas a modelos ni buscadores. Pasaron 50 pruebas dirigidas. Dos pruebas de música también fallaron con el respaldo anterior. Informe local: Indicaciones/INFORME_CONSULTAS_BASICAS_LOCALES.md.

## 2026-12-02 · Búsquedas generales y latencia de voz
OpenAI Codex Desktop unificó el orden de respuestas en búsquedas rápidas e investigaciones, mantuvo las fuentes en el texto y limitó la espera de atenuación de voz. Verificó búsquedas en tres temas con Gemma local, 120 pruebas dirigidas y medición antes/después al dispositivo de Windows. Con ausencia de confirmación inyectada, el inicio bajó de unos 3,4 s a 1,9 s. Pendiente medir el arranque frío y música activa con interrupciones habladas. Informe local: Indicaciones/INFORME_BUSQUEDA_GENERAL_Y_LATENCIA_VOZ.md.

## 2026-12-02 · Marcadores, Ollama y voz
OpenAI Codex Desktop eliminó los recortes de narración de investigaciones y Gaming, conservó fuentes solo en el chat y agregó un reintento local acotado ante HTTP 500 de Ollama. Se verificaron consulta real, marcador y goles contra la ficha oficial, y salida completa en el dispositivo de Windows con micrófono activo. Sigue pendiente reproducir el corte intermitente y comprobar la audibilidad física. Informe local: Indicaciones/INFORME_OLLAMA_MARCADOR_Y_LECTURA.md.

## 2026-12-02 · Gaming y respuesta hablada
OpenAI Codex Desktop unificó las variantes para activar y apagar Gaming, conservó Local explícito frente a la detección de juegos y permitió Kokoro cuando la atenuación no se confirma. Se verificó escritura de audio en Windows, cancelación antes de la salida y 57 pruebas dirigidas. Falta dictado humano. Informe local: Indicaciones/INFORME_GAMING_Y_RESPUESTA_HABLADA.md.

## 2026-12-01 · Selección de playlists de Cider
OpenAI Codex Desktop unificó la selección de playlists por nombre y número y corrigió la validación de las pistas sin artista. Se confirmó reproducción en el chat de texto con Cider real. Pendiente la prueba por voz. Informe local: Indicaciones/INFORME_PLAYLIST_NOMBRE_NUMERO.md.

## 2026-12-01 · Reconocimiento visual y radar
OpenAI Codex Desktop corrigió el enrutamiento de objetivos explícitos, monitores ordinales, OCR ampliado y la comprobación geométrica de Gemma. Pasaron 14 órdenes reales, incluyendo botones en ambos monitores, texto renderizado, portada, dibujos sin texto, objetos ausentes y un mapa de capitales. Pasaron 103 regresiones dirigidas. Pendientes: voz y generalización a otros mapas mudos. Informe local: Indicaciones/INFORME_CORRECCION_RECONOCIMIENTO_VISUAL.md.

## 2026-12-01 · Visión local en todos los modos
OpenAI Codex Desktop dejó Gemma y las herramientas de escritorio locales a cargo de las capturas, cuestionarios y marcadores, incluso cuando el modo de texto es remoto. Gaming libera Ollama al terminar la orden visual. La búsqueda pública conserva el proveedor de texto seleccionado. Se verificó la lectura del monitor en dos modos, un radar real con cero consultas de IA y dos búsquedas reales con Gemma y Groq. Pasaron 108 pruebas dirigidas. Queda por medir la síntesis real con DeepSeek y otros tipos de objetivo. Informe local: Indicaciones/INFORME_VISION_LOCAL_Y_BUSQUEDA_POR_MODO.md.

## 2026-11-29 · Corrección de mapas y voz
OpenAI Codex Desktop corrigió el OCR de capitales estatales, la confirmación del radar y la locución por respuesta completa. Los casos South Carolina, Guayas, Kansas y Alaska mostraron el radar en Windows con las capturas de referencia. Pasaron 60 regresiones. Falta la prueba física de voz y comprobar otras proyecciones de mapas. Informe local: Indicaciones/INFORME_CORRECCION_MAPAS_VOZ.md.

## 2026-11-29 · Actualización en cinco etapas
OpenAI Codex Desktop integró continuidad visual, radar adaptativo, corrección de nombres y búsquedas contextuales. Pasaron 43 pruebas dirigidas. Una prueba real de Windows y Gemma respondió Nevada y mostró un radar de 92 píxeles sin quitar foco ni capturar el clic. Se midió la recopilación web de tres consultas y se recuperaron candidatos para cuatro nombres. Quedan pendientes la verificación acústica, los recuadros del mapa y horarios que el portal no expone. Informe local: Indicaciones/INFORME_CINCO_ETAPAS.md.

## 2026-11-29 · Variantes de pantalla
OpenAI Codex Desktop añadió variantes dictadas y ordinales para mover la isla entre pantallas. Ocho frases verificadas en el intérprete. Informe local: Indicaciones/INFORME_VARIANTES_PANTALLA.md.

## 2026-11-29 · Orientación visual y matemáticas
OpenAI Codex Desktop reforzó el marcador de escritorio y añadió Markdown y MathJax local a Viernes. Una orden completa con Gemma local mostró el círculo sobre la región correcta en una ventana Windows de prueba. Se verificó también una etiqueta de escritorio y se compusieron ecuaciones en el chat sin perder su código para copiar. Pasaron 26 pruebas dirigidas. Otras escalas, proyecciones y voz en vivo siguen pendientes. Informe local: Indicaciones/INFORME_MARCADOR_Y_MATEMATICAS.md.

## 2026-11-29 · Alias de Cider
OpenAI Codex Desktop añadió dos variantes fonéticas de Cider al diccionario de aplicaciones y órdenes musicales. Whisper Turbo reprodujo una confusión en audio sintético. Pasaron 39 pruebas dirigidas. Informe local: Indicaciones/INFORME_ALIAS_CIDER.md.

## 2026-11-29 · Interlineado y títulos de Viernes
OpenAI Codex Desktop aumentó los rótulos de estado y proveedor, rotuló Gemma Local en la cápsula, igualó los encabezados de música y Codex con Viernes y agregó interlineado al chat. La prueba nativa comprobó mensajes progresivos, paletas y dimensiones originales. Pasaron 21 pruebas dirigidas y ocho ciclos de la cápsula. Informe local: Indicaciones/INFORME_INTERLINEADO_VIERNES.md.

## 2026-11-29 · Tipografía de Viernes
OpenAI Codex Desktop aplicó Times New Roman al texto de la interfaz y conservó las fuentes de los títulos de Viernes, canciones y Codex. La comprobación nativa validó las fuentes y las dimensiones originales. Pasaron 21 pruebas dirigidas y ocho ciclos de la cápsula. Informe local: Indicaciones/INFORME_TIPOGRAFIA_VIERNES.md.

## 2026-11-29 · Tarjeta de opciones ampliada
OpenAI Codex Desktop conservó los 210 píxeles de ancho de la tarjeta, uniformó el texto a 14 píxeles y los iconos a 18, separó las filas y restauró la lista vertical de pantallas y extendió su altura sobre la barra de escritura, trasladó Gaming, retiró minimizar y redujo el icono de menú. En Windows se verificó la alineación, se mantuvieron 398 × 318 y se comprobaron los dos eventos de Gaming. Pasaron 21 pruebas dirigidas y ocho ciclos de la cápsula. Informe local: Indicaciones/INFORME_TARJETA_OPCIONES_AMPLIA.md.

## 2026-11-29 · Telegram y cápsula nativa
OpenAI Codex Desktop recuperó la sincronización de Aula Virtual con Telegram. Brave habitual quedó como respaldo y se ejecutaron la lectura programada, la sincronización del Worker y una entrega al chat vinculado. La cápsula nativa independiente pasó ocho ciclos de Windows. Pasaron 61 pruebas dirigidas y 12 del Worker. La auditoría integrada de 285 pruebas tuvo 20 fallos y 30 errores. Informe local: Indicaciones/INFORME_AGENDA_Y_SUPERFICIE_ISLA.md.

## 2026-11-29 · Isla, continuidad visual y cierre
OpenAI Codex Desktop corrigió el marco residual de la isla, incorporó seguimiento de preguntas visuales y reconoció la variante de cierre masivo. En Windows se verificaron las cuatro esquinas tras contraer y un marcador sobre una etiqueta real. La localización puntual del mapa sin etiquetas sigue pendiente; la estimación de Gemma fue rechazada. Pasaron 19 pruebas dirigidas. Informe local: Indicaciones/INFORME_CONTEXTO_MARCADOR_ISLA.md.

## 2026-11-28 · Curvas suaves de la isla
OpenAI Codex Desktop implementó transparencia por píxel en la isla compacta. Prueba real sobre dos fondos y apertura mediante clic confirmadas. Isla con Gemma local de 200 × 31 y chat de 398 × 318. Otras escalas de pantalla quedan pendientes.

## 2026-11-28 · Tamaño original de Viernes
OpenAI Codex Desktop restauró las dimensiones del panel anterior. En la sesión de prueba de Windows se midieron 398 × 318 en el chat, 628 × 318 con tarjetas y 200 × 31 en la isla con Gemma local. Informe local: Indicaciones/INFORME_TAMANO_ORIGINAL_VIERNES.md.

## 2026-11-28 · Ajuste de simetría de la isla
OpenAI Codex Desktop redujo el menú de opciones, uniformó el margen del panel, redibujó el interruptor y corrigió el recorte compacto. El panel real de Windows confirmó cuatro márgenes iguales y la simetría horizontal y vertical del recorte. Se comprobaron rótulos y selección con datos de prueba. Pasaron 66 pruebas dirigidas. Informe local: Indicaciones/INFORME_AJUSTE_SIMETRIA_ISLA.md.

## 2026-11-28 · Menú flotante y tipografía del panel
OpenAI Codex Desktop implementó un menú sobre el chat con botón de tres rayas, etiquetas cortas de monitor y el campo de entrada accesible. La paleta de música conservó la posición y selección de sus tarjetas con ajustes tipográficos. Pasaron 66 pruebas dirigidas. Se verificaron apertura, cierre, geometría y selección en el panel gráfico de prueba de Windows. La comprobación no reproduce audio. Informe local: Indicaciones/INFORME_MENU_FLOTANTE_Y_MUSICA.md.

## 2026-11-28 · Paleta, envíos fijos y contexto
OpenAI Codex Desktop añadió comandos de paleta y destinos, protegió el paquete pendiente y verificó la continuidad en búsquedas al cambiar el periodo o la competición. Pasaron 113 pruebas dirigidas y se probó el chat de texto real. El cliente independiente recibió un rechazo por escritor activo al preparar un chat fijo, sin iniciar un turno. Próximo paso: verificar la isla gráfica y la entrega real cuando se libere el chat. Gemma 4 12B sigue instalado y probado en conversación local. MiMo y GPT-OSS se retiraron tras la comparación. Informe local: Indicaciones/INFORME_PALETA_CODEX_Y_CONTEXTO.md.

## 2026-11-27 · Comparación local de modelos
2026-11-27 · OpenAI Codex Desktop comparó Gemma 4 12B, MiMo 9B Q4 y GPT-OSS 20B en Ollama local. En 8K obtuvieron 19, 16 y 23 de 33 respectivamente; en 32K, 4, 2 y 4 de 6. GPT-OSS lideró coordinación y rechazó imágenes directas; Gemma mantuvo la mejor visión de la muestra. Se conservó la configuración y queda pendiente la decisión del usuario. Informe: Indicaciones/INFORME_COMPARACION_TRES_MODELOS_LOCALES.md.

## 2026-11-27 · Modelos locales instalados
2026-11-27 · OpenAI Codex Desktop instaló MiMo V2.6 9B Q4_K_M y GPT-OSS 20B. Ambos están confirmados en el catálogo local de Ollama. Gemma sigue como modelo activo. La comparación de rendimiento queda pendiente.

## 2026-11-26 · Apertura de aplicaciones y toma de turno
2026-11-26 · OpenAI Codex Desktop unificó la preparación de ventanas para mostrar aplicaciones y recuperar la biblioteca de Cider. Verificó Cider real con la sección colapsada y Calculadora. Añadió pausa temprana para la llamada y conservó el turno siguiente. Pasaron 92 pruebas y seis casos de audio inyectado, con validación física de voz pendiente. Informe: Indicaciones/INFORME_APERTURA_Y_TOMA_DE_TURNO_2026_11_26.md.

## 2026-11-26 · Verificación de parada con continuidad
2026-11-26 · OpenAI Codex Desktop verificó «para» y «cancela»: 70 pruebas de voz, cancelación y continuidad aprobadas; ambas órdenes detuvieron cuatro emisiones sintéticas con Whisper Turbo y Kokoro en los dos estados de modo juego. Se comprobó que el siguiente turno conserva la pregunta anterior y el avance interrumpido. Sin cambios de código; falta prueba acústica con micrófono y altavoces.

## 2026-11-26 · Playlists de Cider y aplicaciones
2026-11-26 · OpenAI Codex Desktop corrigió la prioridad de las órdenes de playlists y su selección numerada por nombre o número. Verificó el listado real mediante accesibilidad de Cider cuando la API local agotó el plazo. Auditó las 189 entradas registradas y añadió selección para nombres duplicados. Pasaron 20 pruebas de playlists y dos comprobaciones dirigidas de aplicaciones. Pendiente validar la reproducción física al elegir. Informe: Indicaciones/INFORME_CIDER_PLAYLISTS_CATALOGO_2026_11_26.md.

## 2026-11-26 · Conexión a Control en Teams
2026-11-26 · OpenAI Codex Desktop corrigió la transición de ventanas y la preferencia por la cuenta institucional en Teams para Control. Conservó la comprobación de fecha, reunión activa y dispositivos antes de entrar. Pasaron 47 pruebas de clases; la orden real de preparación localizó una tarjeta de fecha anterior y no confirmó tarjeta para el día de la prueba. Queda pendiente la unión durante una reunión activa y la prueba por voz. Informe: Indicaciones/INFORME_CONTROL_TEAMS_2026_11_26.md.

## 2026-11-26 · Bloques visibles completos
OpenAI Codex Desktop corrigió el acceso a todos los grupos visibles, admitió tarjetas numeradas con poca sangría y añadió el filtro de preguntas pendientes. Verificó cuatro grupos simultáneos con Windows OCR y Gemma, además de 39 pruebas. Informe: Indicaciones/INFORME_PREGUNTAS_VISIBLES_COMPLETAS.md.

## 2026-11-26 · Voz del cuestionario
OpenAI Codex Desktop separó los avances visuales de los fragmentos de voz del cuestionario. La respuesta hablada lee las opciones finales en orden. Añadió variantes breves para continuar y mover la isla. Pasaron 38 pruebas y el servicio Kokoro completó la síntesis sin salida física. Informe: Indicaciones/INFORME_VOZ_RESPUESTAS_CUESTIONARIO.md.

## 2026-11-26 · Evidencia exacta en cuestionarios
OpenAI Codex Desktop adelantó la búsqueda pública, exigió citas literales para respaldar las respuestas, incorporó extracción directa de cantidades y cálculo reproducible y reforzó OCR de cuadrículas. Validó un banco renderizado de quince preguntas con Windows OCR, Gemma y búsquedas reales. Documentó resultados y límites en Indicaciones/INFORME_EVIDENCIA_EXACTA_CUESTIONARIO.md.

## 2026-11-25 · Banco visual de regresión
OpenAI Codex Desktop amplió el banco visual a diez escenarios y ejecutó órdenes de texto con OCR y Gemma. Corrigió opciones con letras bajas y selecciones múltiples serializadas. Pasaron 10 escenarios y 32 regresiones. Informe: Indicaciones/INFORME_BANCO_VISUAL.md.

## 2026-11-25 · Simulador de cuestionarios
OpenAI Codex Desktop añadió OCR en español para tarjetas visuales sin número, cuadrículas y campos abiertos; incorporó un simulador local. OCR y Gemma resolvieron seis escenarios controlados y el trabajador leyó el simulador desde el monitor físico. Pasaron 32 regresiones. Pendiente prueba por voz y oclusiones complejas. Informe: Indicaciones/INFORME_SIMULADOR_CUESTIONARIOS.md.

## 2026-11-25 · Latencia de cuestionarios
OpenAI Codex Desktop agrupó la verificación de material académico en una llamada a Gemma, solapó búsquedas web con evidencia local débil, canceló búsquedas redundantes y midió la primera respuesta comprobada. Pasaron 13 pruebas. Pendiente medición en sesión real. Informe: Indicaciones/INFORME_LATENCIA_CUESTIONARIO.md.

## 2026-11-25 · Biblioteca académica local
OpenAI Codex Desktop preparó una biblioteca académica local para tres materias. Incorporó indexación incremental de PDF y diapositivas, búsqueda bilingüe por términos y citas comprobadas contra fragmentos locales antes de recurrir a la web. Verificó la recuperación en material real y cuatro pruebas automatizadas. Pendiente medición con voz y modelo durante una sesión real. Informe local: Indicaciones/INFORME_BIBLIOTECA_MATERIAS.md.

## 2026-11-25 · Captura directa del Aula Virtual en Brave
OpenAI Codex Desktop incorporó al comando de captura un enlace nativo de Brave restringido a ESPOL. Se verificaron en la sesión real la consigna, la imagen y un adjunto PDF original, sin depender del perfil de trabajo. Pasaron 61 regresiones. Codex Desktop retuvo la escritura del chat asignado y Viernes conservó el material con envío pendiente. Falta confirmar una recepción automática en el chat y probar micrófono y botón físico. Informe local: Indicaciones/INFORME_BRAVE_DIRECTO_CODEX.md.

## 2026-11-24 · Aprendizaje de correcciones visuales
OpenAI Codex Desktop incorporó memoria local de correcciones explícitas por huella y lectura de opciones OCR por alineación. Se extrajeron 4 preguntas con 4 opciones cada una de una captura real; pasaron 26 regresiones y comprobaciones de persistencia, privacidad y opciones distintas. Informe: Indicaciones/INFORME_ENTRENAMIENTO_PREGUNTAS.md.

## 2026-11-24 · Letras en modo juego
OpenAI Codex Desktop permitió mostrar letras en el MiniPlayer de Cider durante modo juego y agregó la variante de voz «likes de la canción». Prueba del enrutamiento satisfactoria con controlador simulado. Informe: Indicaciones/INFORME_LETRAS_CIDER_MODO_JUEGO.md.

## 2026-11-24 · Lectura y verificación paralela
OpenAI Codex Desktop separó lectura actual y continuación, añadió accesibilidad/OCR antes de Gemma, validación de múltiples opciones y búsquedas concurrentes con caché por pestaña. Pasaron 32 regresiones y simulación de continuidad y orden. Pendiente prueba en Aula Virtual y por micrófono. Informe: Indicaciones/INFORME_LECTURA_Y_VERIFICACION_PARALELA.md.

## 2026-11-24 · Respaldo local del cuestionario
OpenAI Codex Desktop añadió respaldo de Gemma local cuando el cuestionario visual no consigue una fuente útil. El panel distingue las respuestas sin verificar y conserva las fuentes por pregunta. Prueba de bloque mixto documentada en Indicaciones/INFORME_RESPALDO_LOCAL_CUESTIONARIO.md.

## 2026-11-24 · Búsqueda enfocada del cuestionario
OpenAI Codex Desktop incorporó búsquedas por tema y nombres propios al cuestionario visual. La prueba real de la imagen de Othello respondió Iago con fuente Folger, en 31,36 s. Pasaron 16 pruebas. Informe local: Indicaciones/INFORME_BUSQUEDA_ENFOCADA_CUESTIONARIO.md.

## 2026-11-24 · Respuesta visual breve
OpenAI Codex Desktop dejó las respuestas visuales en formato enunciado y dato directo. Se conserva la fuente para consulta explícita. Informe local: Indicaciones/INFORME_RESPUESTA_VISUAL_BREVE.md.

## 2026-11-24 · Cámara, chat nuevo y fuentes
OpenAI Codex Desktop unificó el comando de captura de voz y cámara, añadió Chat nuevo solo en texto y permitió consultar la procedencia registrada de las últimas respuestas visuales. Se reinició Viernes. Pasaron 54 regresiones. La prueba web real dejó las preguntas 11 y 12 pendientes al no hallar respaldo utilizable. Informe local: Indicaciones/INFORME_CAMARA_CHAT_NUEVO_Y_FUENTES.md.

## 2026-11-24 · Selector de chat para Brave
OpenAI Codex Desktop incorporó un selector de cinco chats existentes al envío de pestañas de Brave. Conserva el paquete capturado, acepta selección por voz, texto o tarjetas y preserva el destino fijo al reanudar. Pasaron 54 regresiones. Pendiente primer envío real autorizado. Informe local: Indicaciones/INFORME_SELECTOR_CHAT_BRAVE.md.

## 2026-11-24 · Continuidad y verificación
OpenAI Codex Desktop agregó listas, rangos, patrones y memoria por sesión al cuestionario visual. Se verifica contra fuentes por defecto, se omite la inferencia local de texto redundante y se guardan tiempos de captura, Gemma y web. Medición de dos preguntas y simulación de continuidad documentadas en Indicaciones/INFORME_CUESTIONARIO_VERIFICADO.md.

## 2026-11-24 · Preguntas abiertas y verificación
OpenAI Codex Desktop separó lectura de pantalla y respuesta razonada. Se admiten preguntas abiertas, pedidos por números y respaldo web para lo no resuelto en modo compartido. Finlandia respondió Helsinki en la captura real; la respuesta local sobre Rembrandt sigue sin garantía. Informe local: Indicaciones/INFORME_PREGUNTAS_ABIERTAS_Y_NUMEROS.md.

## 2026-11-24 · Preguntas sin número y captura sin panel
OpenAI Codex Desktop admitió diapositivas sin número en la lectura visual y excluyó temporalmente el panel propio de la captura. Gemma respondió la captura de prueba, el panel real desapareció solo durante la captura y pasaron 35 regresiones. Pendiente repetir por voz. Informe: Indicaciones/INFORME_PREGUNTAS_VISUALES_SIN_NUMERO.md.

## 2026-11-24 · Pantallas y código rojo
OpenAI Codex Desktop agregó selección de monitor por menú y voz para la isla y el panel. También agregó «código rojo» para cerrar Viernes y los procesos de ChatGPT, Codex y Ollama de la cuenta. La prueba detectó dos monitores, verificó la geometría en el segundo, cerró el panel y ocho procesos de prueba y preservó un proceso ajeno. Pendientes cierre de instancias personales y prueba oral. Informe local: Indicaciones/INFORME_PANTALLAS_Y_CODIGO_ROJO.md.

## 2026-11-22 · Cierre del cuestionario visual
OpenAI Codex Desktop agregó «terminamos el cuestionario» como cierre explícito del seguimiento visual. Borra el punto guardado para empezar de nuevo desde lo visible sin capturar la pantalla. Se conserva el alias anterior. Informe local: Indicaciones/INFORME_CIERRE_CUESTIONARIO_VISUAL.md.

## 2026-11-22 · Continuidad visual de cuestionarios
OpenAI Codex Desktop añadió continuidad visual numerada a la lectura de cuestionarios. Las órdenes de continuación solicitan una captura nueva del mismo monitor y exigen el próximo número, sin avanzar si falta. Gemma leyó la captura de la pregunta 12 y la secuencia 9–12 pasó con capturas simuladas. Pasaron 35 pruebas dirigidas. Pendiente desplazamiento y voz en la sesión habitual. Informe: Indicaciones/INFORME_CONTINUIDAD_CUESTIONARIO_VISUAL.md.

## 2026-11-22 · Lectura de preguntas sin grupo visible
OpenAI Codex Desktop amplió la lectura directa de cuestionarios en Brave a grupos accesibles sin nombre, encabezados y enunciados interrogativos próximos a opciones. En Brave real aislado se verificaron 3 selecciones en el mismo documento con respuestas de referencia. Falta inspeccionar el cuestionario específico. Informe local: Indicaciones/INFORME_LECTURA_CUESTIONARIOS_BRAVE.md.

## 2026-11-22 · Cuestionario directo sin extensión
OpenAI Codex Desktop corrigió resuelve/resuelva y sustituyó Playwright para este comando por accesibilidad de Windows en la pestaña activa de Brave. En Brave real de práctica se verificaron 3/3 selecciones con respuestas de referencia y se conservó la identidad de la pestaña. Gemma no se cargó en esa sesión por RAM disponible insuficiente. Pasaron 57 pruebas. Pendiente confirmar el flujo completo con Gemma y la página habitual. Informe local: Indicaciones/INFORME_CUESTIONARIO_BRAVE_DIRECTO.md.

## 2026-11-22 · Cuestionario en Brave
OpenAI Codex Desktop implementó un modo de cuestionario para leer las preguntas detectadas en una pestaña de Brave y marcar radios y casillas con Gemma local. Verifica el documento antes de cada selección. En Brave real aislado, un cuestionario web servido localmente obtuvo 3/3 sin crear pestañas ni enviar el formulario. Un cambio de pregunta bloqueó la selección. Pasaron 54 regresiones. Pendiente repetir con el perfil habitual de Brave y por voz. Informe local: Indicaciones/INFORME_CUESTIONARIO_BRAVE.md.

## 2026-11-15 · Búsqueda documental recuperable
Se añadió búsqueda local por contenido y proyecto con índice incremental y respaldo E5 para coincidencias estimadas. Telegram consulta, cancela y retoma la búsqueda con estado persistente. Pasaron 86 pruebas Python y 12 del Worker; el codificador real acertó en un ensayo controlado. Pendientes cliente web, configuración de carpetas y ensayo real del bot. Informe: Indicaciones/INFORME_INDICE_DOCUMENTAL_MOVIL.md.

## 2026-11-15 · Primera etapa de Viernes móvil
OpenAI Codex Desktop conectó una búsqueda local por nombre en carpetas configuradas con selección y envío por Telegram al propietario vinculado. Se definió una ruta de web privada instalable en iPhone. Pasaron 31 pruebas Python y 12 del Worker en local. El próximo bloque es la búsqueda por contenido y proyecto. Queda pendiente verificar Telegram desde un iPhone con el receptor real y aplicar el cambio del Worker donde esté desplegado. Informe local: Indicaciones/INFORME_MEJORA_MOVIL_ARCHIVOS.md.

## 2026-11-15 · Búsqueda HTTP y variantes de lyrics
OpenAI Codex Desktop añadió variantes de lyrics al MiniPlayer y priorizó consultas HTTP de Yahoo, luego DuckDuckGo y Mojeek, con Brave sin ventana como último respaldo. Consultas de clasificación y de concierto recuperaron fuentes sin iniciar Brave. Se comprobó también la respuesta completa de clasificación con el modelo rápido y pasaron 117 pruebas seleccionadas. Pendiente comprobación de pronunciaciones al micrófono. Informe local: Indicaciones/INFORME_BUSQUEDA_EN_SEGUNDO_PLANO_Y_LYRICS.md.

## 2026-11-15 · Minirreproductor, cierre y redacción
OpenAI Codex Desktop actualizó la orden de letras para abrir el MiniPlayer de Cider, preservó primer plano y aplicaciones protegidas en el cierre masivo, y añadió estilo académico con seguimiento de revisiones y comprobación de extensión en foros. Se probaron la apertura real del minirreproductor y la repetición de la orden desde Viernes, dos respuestas de foro con el modelo rápido y 111 pruebas seleccionadas. El cierre se verificó con ventanas simuladas; los iconos sin ventana identificable quedan fuera. Pendiente prueba por micrófono y otras escalas. Informe local: Indicaciones/INFORME_MINIPLAYER_CIERRE_Y_REDACCION.md.

## 2026-11-15 · Continuidad de voz
OpenAI Codex Desktop añadió una conversación de voz opcional con «Viernes, conversemos», ventana de seguimiento de 15 s y pausa de 1,35 s por frase en esa modalidad. La escucha y el contexto reutilizan los motores actuales. Durante la voz sintetizada o con audio de fondo se conserva la activación habitual. Pasaron 115 pruebas seleccionadas, 10 nuevas, con transcripción y respuesta simuladas en el bucle. Pendiente comprobar habla real y comparar detectores locales de final de turno. Informe local: Indicaciones/INFORME_CONTINUIDAD_DE_VOZ.md.

## 2026-11-15 · Limpieza de almacenamiento
OpenAI Codex Desktop retiró respaldos antiguos, los pilotos exclusivos de Apple Music y MusicKit, el entorno de Browser Use y archivos descartados de evaluación NPU. Se eliminaron duplicados del modelo semántico por SHA-256 y cachés regenerables. Tamaño lógico retirado: aproximadamente 2,14 GB. Pasaron 132 pruebas antes y después. Se verificaron la inferencia semántica CPU, Chromium local y la disponibilidad de Cider y Whisper Turbo. Informe local: Indicaciones/INFORME_LIMPIEZA_ALMACENAMIENTO.md.

## 2026-11-15 · Captura de PowerPoint y recuperación de la extensión
OpenAI Codex Desktop implementó lectura de PPTX y un reintento acotado de captura tras recuperar la extensión de Playwright. Se verificaron texto, imágenes y SHA-256 en un adjunto real previamente descargado. El perfil oculto necesita renovar su sesión. Falta comprobar el interruptor en Brave y el envío completo a Codex. Informe local: Indicaciones/INFORME_PPTX_Y_RECUPERACION_PLAYWRIGHT.md.

El piloto Apple Music Web CDP se retiró de la instalación. A continuación se conserva únicamente la historia de sus pruebas.

## Apple Music Web CDP
El perfil aislado llegó a Apple Music y encontró el resultado exacto Ghost Town (feat. PARTYNEXTDOOR) de Kanye West. La corrección anterior permitió enviar el clic DOM con focus=false y visibility=visible, pero la reproducción no avanzó durante 42 s (currentTime=0, playbackState=none). Se modificó el piloto para pasar el puntero por el arte y enviar un clic de ratón CDP al centro del botón Play observado. Se añadió telemetría segura para estado de carga y error del elemento multimedia, sin imprimir URLs firmadas. node --check pasó. El nuevo gesto no tiene aún validación física. Los archivos locales de este piloto se retiraron en la limpieza del 15 de noviembre.

## Trabajo previo
El coordinador académico conserva un paquete con hashes y bloquea reenvíos inciertos. Se documentaron 44 pruebas y una simulación adicional, sin validar una tarea real completa. El piloto Apple Music confirmó Ghost Town en primer plano; fondo sigue en evaluación. Cider y MusicKit son pilotos separados.

Paso que quedó pendiente antes de retirar el piloto: probar un clic CDP autenticado. Se espera focus=false, título correcto, currentTime creciente hasta superar 30 s y sin que Brave recupere el foco. Si no inicia, distinguirlo con paused, readyState, networkState, srcHost y error de la salida. No integrar a Viernes hasta confirmar.

## Recuperación de voz, música y búsqueda pública
OpenAI Codex Desktop verificó Python 3.11.9 y sus dependencias en la ejecución de Windows. Corrigió falsas continuaciones y cancelaciones, agregó atenuación mediante la API local cuando Windows no expone sesión activa del reproductor y confirmó pausa, letras, aleatorio, repetición y volumen. 122 pruebas automatizadas pasaron. La prueba conjunta con música y micrófono completó la frase sintética, redujo y restauró el volumen y conservó el estado inicial. La búsqueda pública funciona en el perfil separado de Brave mediante Playwright cuando el conector personal no responde. La extensión personal sigue agotando su plazo. Apple Music Web por CDP queda pausado, porque el hover recuperó el foco antes del clic.
Pendiente: medir habla natural con música y conversaciones de fondo y mejorar la latencia de la parada confirmada. Informe local en Indicaciones/ENTREGA_RECUPERACION_VOZ_CIDER_BRAVE.md.

## Actualización de música y voz · 2026-11-08
Cider es el reproductor de la ruta principal de música. Pruebas reales de consola confirmaron pista, progreso y conservación de foco con Cider al frente y con Brave al frente. También se verificaron arranque en frío, cola de playlist y panel de letras. Los lanzadores habituales reutilizan la autorización local protegida por Windows. El conector personal Playwright respondió desde Brave. Se verificaron Groq y DeepSeek y se ejecutaron regresiones de voz y música. El comportamiento con voz natural, ruido del cuarto y juego real a pantalla completa queda por medir. Informe local: `Indicaciones/INFORME_CIDER_CONSOLA_Y_VOZ.md`.

## Selección por título y recepción de voz · 2026-11-08
Viernes reproduce una coincidencia musical clara o devuelve opciones numeradas, conserva elecciones tras la interrupción por activación y reconoce títulos confirmados en la sesión. La captura permanece activa entre ciclos en reposo. Se verificaron desde consola selección, avance de cola y volumen de Cider. El micrófono configurado entregó muestras y los casos sintéticos validaron la ruta de voz. Siguiente comprobación: órdenes naturales con música de fondo. Informe local: `Indicaciones/INFORME_TITULOS_Y_RECEPCION_CIDER.md`.

## Interrupción de voz y retroceso · 2026-11-08
Viernes 0.16.1 activa una pausa provisional ante indicios de voz cercana mientras habla. La parada o la nueva llamada se decide después de confirmar la toma. Se redujo la ganancia de la voz sintetizada para reducir eco y se comprobó retroceso de pista y de opción en Cider real. La lógica de voz pasó las pruebas tras el filtro de eco. La entrada previa al filtro presentó detección variable durante la salida, por lo que queda contrastar voz natural en el equipo. Informe local: `Indicaciones/INFORME_INTERRUPCION_VOZ_REAL.md`.

## Seguimiento musical de Cider
OpenAI Codex Desktop · Cider conserva la última lista musical para ordinales consecutivos y corrige variantes de letras y de artista en órdenes musicales. El panel usa UI Automation de Windows. 75 pruebas automáticas correctas. Falta comprobar voz y Cider en sesión interactiva. Informe local: Indicaciones/INFORME_SEGUIMIENTO_CIDER.md.

## Captura de ESPOL hacia Codex
OpenAI Codex Desktop · Orden explícita para adjuntar la captura de una actividad visible de ESPOL y enviar su consigna y materiales verificados a un solo chat de Codex mediante el coordinador existente. 72 pruebas automáticas correctas; falta la comprobación en sesión real. Informe local: Indicaciones/INFORME_CAPTURA_ESPOL_CODEX.md.

## Prueba real de captura académica
OpenAI Codex Desktop · Corregidas variantes del comando de captura ESPOL y añadido el enlace al chat confirmado. El conector guarda PNG temporal sin exponer imágenes en sus respuestas. La prueba real desde Viernes en texto confirmó el turno y dos imágenes en el paquete tras abrir la actividad por el conector. Pendiente adjuntar automáticamente pestañas manuales que el conector no expone. Informe local: Indicaciones/INFORME_CORRECCION_CAPTURA_ESPOL.md.

## Captura de pestaña visible
OpenAI Codex Desktop · Captura ESPOL verifica la URL en Brave al frente mediante accesibilidad de Windows y conserva el PNG de la vista original. Playwright recopila la misma actividad aunque vea otra pestaña. La prueba real en texto guardó la captura y reutilizó el chat existente sin duplicarlo. 73 pruebas automáticas. Falta prueba de micrófono y confirmar el cambio visual al chat. Informe local: Indicaciones/INFORME_PESTANA_VISIBLE_ESPOL.md.

## Captura desde consola
OpenAI Codex Desktop · Captura de ESPOL desde consola recupera la ventana de Brave con una actividad seleccionada y admite encargo por título desde la agenda local. Ambas rutas verificadas en Viernes en texto con la misma actividad y sin chat duplicado. Pasaron 74 pruebas. Informe: Indicaciones/INFORME_CAPTURA_DESDE_CONSOLA.md.

## Captura web para Codex
OpenAI Codex Desktop · Captura general de páginas web de Brave, con recopilación específica para ESPOL. Codex Desktop se localiza mediante AppX si falta en PATH y se verifica la existencia del chat antes de reutilizarlo. Confirmados chat eliminado y captura pública real; 83 pruebas automáticas. Pendiente enviar página general y verificar voz. Informe: Indicaciones/INFORME_CAPTURA_WEB_CODEX.md.

## Apertura del chat original
OpenAI Codex Desktop · Viernes abre el chat de captura después de cerrar el cliente del encargo. Reconoce las órdenes de reapertura y recupera la referencia al reiniciar. Pasaron 83 pruebas y la reapertura se verificó en Codex Desktop. Informe: Indicaciones/INFORME_APERTURA_CHAT_CODEX.md.

## Panel Umbral
OpenAI Codex Desktop · Panel Umbral local con isla, conversación compartida por voz y texto, cámara, Gaming, control de plano e inicio con Windows opcional. Se verificaron dimensiones, repliegue y controles Enviar y Corregir con el motor real. Pasaron 132 pruebas automáticas. Pendiente comprobar micrófono, arranque y cámara con dos pestañas. Informe: Indicaciones/INFORME_PANEL_UMBRAL.md.

## Umbral como aplicación · 2026-11-09
Umbral incorpora un lanzador Windows gráfico sin consola, isla compacta animada y panel expandido con conversación, compositor fijo y tarjeta de Codex al completar el encargo. Pasaron 132 regresiones y pruebas gráficas en Windows con datos de ejemplo y arranque real del ejecutable en modo texto. Falta verificar voz natural y un envío real desde la cámara. Informe local en Indicaciones/INFORME_UMBRAL_APP.md.

## Ajuste visual de Umbral · 2026-11-09
Umbral se compactó a 356 × 274 y la isla a 172 × 31. Se alineó la composición con las referencias y se suavizó la onda con interpolación temporal y un intervalo de 16 ms. Prueba gráfica con eventos de ejemplo y 132 regresiones satisfactorias. Informe local: Indicaciones/INFORME_UMBRAL_COMPACTO.md.

## Umbral y opciones musicales · 2026-11-09
Umbral amplió legibilidad, edición y copia, añadió bandeja musical por lista vigente y fijado por voz. La captura de voz separa paradas y elecciones fusionadas. Pasaron 73 pruebas y verificaciones gráficas con datos de ejemplo. Quedan pruebas de voz natural y reproducción real. Informe: Indicaciones/INFORME_UMBRAL_OPCIONES.md.

## Legibilidad y copia de Umbral · 2026-11-09
Umbral calcula el ancho de la isla según su contenido, adopta la tipografía de Windows, incorpora iconos suavizados y menú oscuro, y permite copiar texto o enlaces mediante el portapapeles Unicode. Pasaron 145 pruebas y una verificación gráfica en Windows con datos de ejemplo. Informe: Indicaciones/INFORME_UMBRAL_COPIA.md.

## Tarjetas laterales y consulta del Barcelona · 2026-11-09
Umbral muestra las opciones musicales a la derecha y reduce los iconos de cámara y envío. La consulta simple del próximo partido del FC Barcelona usa el calendario oficial y convierte a la zona local. Ante 403/429, el respaldo general usa otros motores. Se verificaron la consulta real, la geometría con datos de ejemplo y 52 regresiones. Informe: Indicaciones/INFORME_UMBRAL_LATERAL.md.

## Diseño Pulso · 2026-11-09
Pulso se aplicó a Umbral en Windows con paleta carbón y coral, onda centrada y tarjetas laterales con título y artista separados. Se verificaron la ventana real con datos de ejemplo y 75 pruebas. Informe: Indicaciones/INFORME_UMBRAL_PULSO.md.

## Refinamiento de Pulso · 2026-11-09
Pulso refina la cabecera en una sola fila, integra Escuchando al final del chat y separa la rueda del chat y las tarjetas. Se oscureció el borde y se solicitó redondeo nativo para el panel. Pasaron 75 pruebas y una verificación gráfica. Informe: Indicaciones/INFORME_PULSO_REFINADO.md.

## Teams y carga de aplicaciones · 2026-11-12
OpenAI Codex Desktop incorporó espera por ventana y controles, expansión y desplazamiento de canales, verificación de fecha y señal de clase activa y comprobación del micrófono y la cámara antes de Join now. La espera común se conectó también a los puntos de arranque de Zoom, Cider y Apple Music descritos en Indicaciones/INFORME_TEAMS_Y_CARGA_DE_APPS.md. Pasaron 92 pruebas. Se verificó OCR sobre capturas. Siguiente paso: validar el recorrido desde Teams cerrado y la unión en una clase real activa.

## Mejoras integrales · 2026-11-13
OpenAI Codex Desktop · Cancelación de entrega, continuidad de agenda, espera de ventana, gestión de recuerdos, búsqueda textual y encargo por actividad. Tarea diaria de Windows verificada a las 20:00. Pasaron 94 pruebas dirigidas. La batería completa sigue con fallos preexistentes. Pendientes: voz física, clase en vivo, encargo hasta Telegram, índice personal de PDF/DOCX y ampliación de conversación y herramientas. Informe: Indicaciones/INFORME_MEJORAS_INTEGRALES.md.

## Continuidad · 2026-11-13
OpenAI Codex Desktop incorporó contexto extractivo desde el historial persistente, caché local de PDF/DOCX, selección acotada de consultas y entrega opcional con /resolver N por Telegram. Pasaron 78 pruebas dirigidas. Pendientes: validación física y con cuentas reales, OCR documental y ampliación del selector. Informe: Indicaciones/INFORME_CONTINUIDAD_VIERNES.md.

## Integración de escritorio
OpenAI Codex Desktop · Entrega desde escritorio a Telegram con recuperación del chat y registro por archivo, reconexión acotada de Brave, contexto de acuerdos explícitos, OCR local y estados de ejecución. Pasaron 82 pruebas dirigidas y OCR real sintético. La batería repitió 26 fallos y 26 errores previos. Pruebas físicas y con cuentas reales pendientes. Guía: Indicaciones/GUIA_PRUEBAS_INTEGRACION_VIERNES.md.

## Reparación de voz y Cider
OpenAI Codex Desktop corrigió «Cambie canción», añadió respaldo multimedia de Windows y recuperación de escucha y conectó el cierre normal de ventanas. Micrófono capturó señal real. Cider agotó el plazo HTTP y no confirmó cambio con el respaldo, incluso tras reapertura normal. Pasaron 68 pruebas dirigidas. La batería general mantuvo los fallos anteriores. Informe: Indicaciones/INFORME_REPARACION_VOZ_CIDER_CIERRE.md.

## Pausa de Cider y corrección de órdenes · 2026-11-14
OpenAI Codex Desktop añadió pausa temporal de Cider durante la interacción de voz, reanudación condicionada a la misma pista y posición de cola, y prioridad para órdenes explícitas de transporte. Integró variantes de repetición, Outlook, Calculadora, Settings y Gaming. Cider real confirmó pausa, reanudación y repetición. Windows confirmó la minimización de Calculadora y la apertura y el cierre de Outlook. Pasaron 75 pruebas dirigidas. Queda validar el recorrido con voz humana y música de fondo. Informe: Indicaciones/INFORME_PAUSA_CIDER_Y_ORDENES.md.

## Transporte y aplicaciones generales · 2026-11-14
OpenAI Codex Desktop · Viernes 0.16.2 distingue la atenuación preliminar de la pausa confirmada, conserva respaldo por sesión y comprueba el avance de Cider también por posición de cola. La resolución de ventanas usa el catálogo y los identificadores de Windows para aplicaciones registradas. Prueba real de pausa, reanudación, salto y ciclo abrir/minimizar/mostrar/cerrar Paint. Pasaron 79 pruebas dirigidas. Pendiente: recorrido completo con voz humana y altavoces. Informe: Indicaciones/INFORME_TRANSPORTE_Y_APPS_GENERALES.md.

## Prioridad de voz sobre Cider · 2026-11-14
OpenAI Codex Desktop · Viernes 0.16.3 atenúa sesiones en las salidas activas de Windows, conserva la atenuación al solicitar pausa en Cider y comprueba la protección antes de iniciar Kokoro. Medición real de Cider al 4 % de su nivel anterior y restauración. El flujo real de voz confirmó pausa antes de Kokoro, 6,51 s escritos en los altavoces y reanudación de la misma pista. Pasaron 64 pruebas dirigidas. La activación hablada por una persona queda pendiente de comprobación. Informe: Indicaciones/INFORME_PRIORIDAD_VOZ_CIDER.md.

## Actualización · 2026-11-14
OpenAI Codex Desktop · 0.16.4 · La captura conserva la referencia del intento actual y confirma la recepción antes de vincular el chat. Las preguntas sociales llegan al modelo sin una consulta web. Apertura local de carpetas por nombre o ruta. 60 pruebas seleccionadas satisfactorias. Pendiente confirmar el flujo real desde Brave y voz. Informe local: Indicaciones/INFORME_CAPTURA_Y_CONVERSACION.md.

## Atajos para Codex
OpenAI Codex Desktop · Atajos para enviar la página visible a Codex. «Pasa esta página a Codex» y «pásale esta página a Codex» usan la ruta de captura existente. Clasificación local comprobada; pendiente el envío real. Informe: Indicaciones/INFORME_CAPTURA_Y_CONVERSACION.md.

## Captura y agenda en segundo plano
OpenAI Codex Desktop · Captura y agenda de ESPOL usan un perfil de Brave sin ventana. La captura fija la URL y el chat queda disponible bajo petición. 57 pruebas dirigidas satisfactorias y foco de Windows conservado en una captura real con página de ejemplo. Pendiente autenticar el perfil de trabajo y validar ESPOL. Informe: Indicaciones/INFORME_BRAVE_SEGUNDO_PLANO.md.

## Pausa al llamar a Viernes
OpenAI Codex Desktop · Cider recibe la orden de pausa al detectar el nombre de activación. 61 pruebas dirigidas satisfactorias. RealtimeSTT abrió la entrada Bluetooth predeterminada; reconocimiento físico pendiente. Informe: Indicaciones/INFORME_PAUSA_AL_LLAMAR_Y_AIRPODS.md.

## Captura de ESPOL y parada
OpenAI Codex Desktop · Corregidas las variantes de envío a Codex, la espera de la entrada autenticada de ESPOL y la descarga de adjuntos en segundo plano. El respaldo solo lee una pestaña existente de URL coincidente. El trabajador real confirmó tablero, consigna y materiales con foco conservado, sin enviar a Codex. «Para» y «cancele» interrumpieron TTS con voz sintética; pendiente voz natural. Informe: Indicaciones/INFORME_CAPTURA_ESPOL_Y_PARADA.md.


## 2026-11-16 · Recuperación web y revisión de parada
OpenAI Codex Desktop corrigió la reserva de contexto para fuentes e incorporó Bing RSS y la API pública de Wikipedia, además de los respaldos previos. Filtra resultados irrelevantes y adapta la extensión de la respuesta a la petición. Gemma respondió consultas reales de Semana Santa, fotosíntesis y PWM; energía solar recuperó evidencia. Pasaron 114 pruebas. Para y cancela interrumpieron síntesis con STT/TTS reales y audio sintético (sin hardware). Próximo paso: voz del usuario con música/ruido y reproducción separada de la cancelación al entrar en clase. Informe: Indicaciones/INFORME_CORRECCION_WEB_Y_PARADA_20261116.md.

## 2026-11-20 · Tarjeta de batería

El panel expandido incluye una tarjeta opcional en el menú, con lectura bajo demanda en segundo plano. La apertura, actualización y cierre pasaron en Tk con datos de ejemplo y la aplicación se reinició. Se verificó la detección de un ratón por USB; falta validar su porcentaje y probar auriculares físicamente. Informe local: Indicaciones/INFORME_TARJETA_BATERIA.md.

### Ajuste del porcentaje de batería

Se habilitó la lectura directa USB HID. En hardware se recibió una trama de batería del receptor y se confirmó que el valor se conserva como última lectura al conectar el cable. Falta verificar actualizaciones desde el cable. Los detalles locales están en Indicaciones/INFORME_TARJETA_BATERIA.md.

## 2026-11-20 · Objetivos de escritorio

OpenAI Codex Desktop integró encargos locales reanudables, tarjetas de selección, acciones de accesibilidad en la pestaña activa, ajustes de continuidad de voz, recuperación de Codex por comprobante y preferencias versionadas por proyecto. La búsqueda añadió descubrimiento temporal, fuentes institucionales y síntesis de respaldo. Se corrigió la cesión de Cider y el salto por índice verificado. Pendientes: voz física y recuperación autenticada de extremo a extremo. Alcance y pruebas: Indicaciones/INFORME_OBJETIVOS_ESCRITORIO_20261120.md.

## 2026-11-20 · Destinos y entrada de audio

Se rutearon encargos locales a chats fijos por materia y subcarpeta. Tres chats admitieron reanudación y un cuarto mantuvo el bloqueo normal de escritura. Se corrigió la selección de micrófono según roles de Windows, la búsqueda por pistas locales y el desplazamiento de la interfaz. Pendiente la prueba física con el auricular disponible. Informe: Indicaciones/INFORME_MATERIAS_MICROFONO_BUSQUEDA_20261120.md.

## 2026-11-20 - Reconocimiento de voz en auriculares Bluetooth

OpenAI Codex Desktop ajustó la captura cuando entrada y salida se emparejan en los AirPods y recuperó el nombre omitido solo con confirmación acústica de la misma toma. La cancelación de eco continúa durante la voz de Viernes. Pasaron 91 pruebas automáticas y la prueba sintética aceptó llamadas completas y rechazó la frase sin nombre. La parada breve se vuelve a comprobar en español si la detección de idioma falla; la prueba sintética detuvo ambas respuestas de Gaming. Se verificaron micrófono activo y reinicio del ejecutable. Pendiente reconocimiento con la voz del usuario. Informe local: Indicaciones/INFORME_RECONOCIMIENTO_AIRPODS_20261120.md.

### Segunda comprobación de la entrada Bluetooth

OpenAI Codex Desktop recibió confirmación de que la prueba con los auriculares Bluetooth no produjo respuesta en el chat. El diagnóstico en la app encontró actividad de entrada y ninguna activación confirmada, incluso al pausar el reproductor. La comparación de interfaces locales no confirmó una alternativa. Se restauró el ejecutable habitual, sin modificar código ni configuración. Pendiente comprobar que la misma voz llegue inteligible a otra aplicación con ese micrófono. Actualizado el informe local INFORME_RECONOCIMIENTO_AIRPODS_20261120.md.

## 2026-11-21 · Perfil de audio Bluetooth

OpenAI Codex Desktop corrigió la prioridad automática de captura: Viernes sigue la entrada multimedia principal de Windows, con el rol de comunicaciones solo si falta la principal. La selección por índice se conserva. Se confirmó que antes abría el micrófono Bluetooth aunque Windows seleccionaba el interno. Tras reiniciar, Viernes capturó por el micrófono integrado, Windows mantuvo los auriculares de salida y el micrófono Bluetooth quedó libre y disponible para elegirlo. Pasaron 92 pruebas dirigidas. La calidad audible y el reconocimiento por el micrófono de los auriculares requieren prueba física. Informe: Indicaciones/INFORME_PERFIL_BLUETOOTH_20261121.md.

### 2026-11-21 · Recuperación de captura

OpenAI Codex Desktop añadió comprobación de señal al abrir la entrada, descartando ceros y bloques repetidos al elegir una interfaz del mismo micrófono. Pasaron 93 pruebas y se verificó el arranque con captura integrada tras reiniciar el servicio de audio. El usuario indicó que el reconocimiento seguía fallando. La prueba directa no confirmó la orden; falta verificar voz inteligible con la Grabadora de Windows. Informe: Indicaciones/INFORME_RECUPERACION_CAPTURA_20261121.md.

### 2026-11-21 · Procesamiento y activación de voz

OpenAI Codex Desktop desactivó las mejoras de procesamiento del micrófono integrado para comprobar la captura. La señal se volvió continua durante la medición y se reconoció la pregunta de prueba sin el nombre. Se extendió la recuperación de «Viernes» por confirmación acústica de la misma toma a la entrada integrada. Pasaron 93 pruebas. Se reinició el ejecutable. Pendiente confirmar la respuesta a una orden completa con voz real. Informe: Indicaciones/INFORME_RECUPERACION_CAPTURA_20261121.md.

### 2026-11-21 · Reversión de captura y confirmación real

OpenAI Codex Desktop revirtió las modificaciones recientes de voz y restauró la apertura de micrófono anterior mediante RealtimeSTT. Se comprobó la configuración original de procesamiento del micrófono, la sesión de captura integrada y la transcripción después de reiniciar. Pasaron 90 pruebas. El usuario confirmó que Viernes volvió a responder a su llamada. Informe: Indicaciones/INFORME_RECUPERACION_CAPTURA_20261121.md.

### Adelantos y recomendaciones de Cider

OpenAI Codex Desktop implementó una sugerencia proactiva de agenda que requiere confirmación explícita para preparar un borrador en el chat académico asignado. Añadió elección de una pista vía Cider según biblioteca, género, contexto y preferencias locales. La reproducción directa requiere delegación o una orden de poner música. Pasaron 151 pruebas y la integración de solo lectura con Cider y una copia de la agenda. Pendientes el borrador con una actividad real aceptada y la aceptación por voz. Informe: Indicaciones/INFORME_ADELANTOS_Y_RECOMENDACIONES.md.
