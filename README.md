# AI WORLD — Android 0.6.2

Aplicación Android Kotlin + Jetpack Compose con catálogo de personajes, chat local y Centro IA.

## Incluido en esta versión 0.6.2

- Catálogo de cinco perfiles de personajes (anime, realista, 3D y fantasía).
- Chat separado por personaje.
- Historial de conversaciones guardado localmente mediante SharedPreferences.
- Dictado de mensajes mediante el reconocedor de voz disponible en Android (requiere servicio compatible y puede requerir internet según el dispositivo).
- Síntesis de voz del sistema Android para escuchar las respuestas de los personajes (la voz e idioma disponibles dependen de los servicios de voz instalados en el teléfono; no son voces clonadas ni una voz exclusiva por personaje).
- Centro IA con descarga del modelo Qwen3-0.6B LiteRT-LM desde el repositorio público `litert-community/Qwen3-0.6B` en Hugging Face, indicador de progreso y cancelación.
- Importación manual de modelos `.litertlm` desde el selector de archivos Android.
- Carga e inferencia local con LiteRT-LM 0.18.0 y backend CPU.
- El archivo del modelo se almacena fuera del APK, en el directorio privado de la aplicación.
- Descarga con archivo temporal, cancelación y comprobación del tamaño recibido antes de sustituir el modelo existente.
- GitHub Actions para generar un APK debug.

## Modelo recomendado

`Qwen3-0.6B.litertlm` (aprox. 614 MB, licencia Apache 2.0):

`https://huggingface.co/litert-community/Qwen3-0.6B/resolve/main/Qwen3-0.6B.litertlm`

El modelo es un archivo grande y la memoria máxima usada al ejecutarlo es mayor que el tamaño descargado. Aunque el teléfono del usuario indica 8 GB de RAM física, el rendimiento y la posibilidad de cargarlo deben comprobarse en el dispositivo; cerrar otras aplicaciones ayuda a disponer de memoria. RAM Boost es memoria virtual y no equivale a RAM física.

## Compilar

1. Abrir la carpeta `AI_WORLD_Android` en Android Studio.
2. Sincronizar Gradle con JDK 17 o compatible.
3. Ejecutar `gradle :app:assembleDebug` o `./gradlew :app:assembleDebug` si se añade el wrapper.
4. En GitHub, subir el proyecto y ejecutar la acción **Construir APK de AI WORLD** para obtener `app-debug.apk` como artifact.

## Uso

1. Abrir **Centro IA**.
2. Pulsar **Descargar modelo recomendado** (requiere internet y espacio libre suficiente).
3. Al terminar, pulsar **Cargar modelo** y esperar a que el estado indique que está listo.
4. Abrir un personaje y enviar un mensaje.
5. Usar el icono de altavoz en una respuesta para escucharla con la síntesis de voz del teléfono.

También se puede importar un archivo `.litertlm` compatible. Los archivos GGUF y TFLite genéricos no son intercambiables con `.litertlm`.

## Límites conocidos

- Esta versión no ha sido compilada ni probada en un dispositivo físico desde este entorno. Es necesario ejecutar el build de Android Studio o GitHub Actions antes de instalarla.
- La descarga del modelo usa Hugging Face y requiere conexión a internet; una vez descargado, la inferencia de texto puede ejecutarse sin conexión.
- La voz es TTS del sistema Android. La disponibilidad/calidad del español depende de las voces instaladas en el dispositivo.
- El dictado usa el servicio de reconocimiento instalado en Android; no garantiza funcionamiento sin conexión.
- No incluye sincronización en nube, avatares animados ni voces personalizadas por personaje.
- El historial se guarda en el almacenamiento privado de la app; al borrar los datos o desinstalarla puede perderse.

## Tecnologías

- Kotlin, Jetpack Compose, Material 3
- LiteRT-LM Android 0.18.0
- Android TextToSpeech
- Coroutines


## Novedades 0.6.2

- Corrección de un import Kotlin que impedía analizar el archivo fuente.
- La eliminación del modelo ahora cierra primero el motor LiteRT-LM y libera sus conversaciones antes de borrar el archivo.
- La memoria contextual evita repetir el mensaje actual dentro del contexto enviado al modelo.

## Novedades 0.6.1

- Corrección de imports y del estado del dictado para evitar referencias antes de su declaración.
- Conexión del botón de eliminar modelo con el borrado del archivo y la limpieza de la preferencia guardada.
- El contexto reciente se adjunta a cada mensaje, no solo al crear la conversación local.

## Novedades 0.6.0

- Dictado por voz en español mediante el reconocedor de voz disponible en Android (puede requerir internet según el proveedor del dispositivo).
- Perfiles de locución por personaje usando ajustes de tono y velocidad del motor TTS instalado; no son voces clonadas ni voces exclusivas.
- Avatares emoji con animación sutil de pulso en Compose; no son modelos 3D ni animaciones faciales.
- Memoria de continuidad: el contexto reciente de hasta 12 mensajes se añade a las instrucciones del personaje. El historial sigue guardándose localmente.
- Administración del modelo: muestra el tamaño instalado y permite cerrar el motor local antes de eliminar el archivo, incluso si estaba cargado.
- Versionado de aplicación 0.6.0.

## Límites de esta versión

Las funciones de voz dependen de los servicios instalados en Android. La memoria es un resumen contextual de mensajes recientes, no una memoria ilimitada. Los avatares son gráficos sencillos animados, no imágenes generadas ni personajes 3D. No se ha ejecutado una compilación Gradle ni pruebas físicas en este entorno; valida el build con GitHub Actions o Android Studio antes de instalar.


## Versión 0.6.4

- Búsqueda de personajes por nombre, estilo y descripción.
- Opción para borrar una conversación con confirmación.
- Al borrar un chat también se cierra la sesión de conversación correspondiente del motor local para que el siguiente chat empiece limpio.
- Se incrementó la versión Android a 0.6.4 (versionCode 10).

La compilación y las pruebas en un dispositivo Android siguen siendo necesarias antes de considerar esta versión lista para instalar.


### 0.6.4 - preparación para pruebas en Motorola
- Validación básica del archivo de modelo antes de inicializar LiteRT-LM.
- Caché de LiteRT-LM ubicada en el directorio privado de caché de la app.
- Verificación SHA-256 del modelo Qwen3 descargado para evitar cargar archivos alterados o incompletos.
- Flujo de compilación de GitHub Actions instala explícitamente Android SDK 36 y Build Tools 36.0.0.
- Compatibilidad objetivo: Android 7.0 o superior (minSdk 24); el Motorola Edge 70 Fusion con Android 16 queda dentro del rango de instalación.
