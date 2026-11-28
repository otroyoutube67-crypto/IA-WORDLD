# AI WORLD — CONTINUIDAD DEL PROYECTO

Este archivo sirve para continuar el trabajo de AI WORLD desde otra cuenta o conversación de ChatGPT. Adjunta este archivo en el nuevo chat y pide continuar desde el último punto verificado.

## 1. Objetivo del proyecto

Crear una aplicación Android llamada **AI WORLD**, con una estética oscura y morada, inspirada en aplicaciones de chat con personajes.

El usuario quiere:
- Tarjetas de personajes anime, realistas o 3D.
- Chat con personajes de IA.
- Mensajes de voz de los personajes.
- Dictado por voz para escribir mensajes.
- Historial de conversaciones local.
- Un **Centro de IA** para descargar, importar, actualizar, eliminar y cambiar modelos.
- IA ejecutándose localmente en el teléfono.
- Aplicación gratuita, sin límites artificiales de mensajes.
- Que la app funcione al instalarla en Android.

## 2. Dispositivo objetivo

- Motorola Edge 70 Fusion.
- Android 16.
- 8 GB de RAM física y 2 GB de RAM Boost virtual (la RAM virtual no equivale a RAM física).
- 256 GB de almacenamiento, según lo compartido anteriormente.

**Importante:** todavía no se ha comprobado la compatibilidad real en este teléfono. No se ha instalado ni probado ningún APK en el dispositivo.

## 3. Estado de las funciones y del código comentado

La versión de código mencionada más recientemente fue AI WORLD 0.6.4, pero hay que verificar el contenido real de los archivos antes de darla por válida.

En una versión anterior (0.6.3) se describieron estas funciones:
- Interfaz en Jetpack Compose, tema oscuro/morado.
- Cinco personajes de ejemplo: Mizuki, Alex, Luna, Serena y Kiro.
- Búsqueda de personajes por nombre, estilo o descripción.
- Historial local de conversaciones usando SharedPreferences.
- Borrado de conversación con confirmación.
- Android TextToSpeech para leer respuestas.
- Reconocimiento de voz/dictado con configuración es-MX.
- Administrador de IA local (LocalAIManager) y opciones para cargar/importar/descargar/eliminar modelos.
- Catálogo de ejemplo con un modelo Qwen3 0.6B en formato LiteRT-LM.

Limitaciones conocidas:
- Las tarjetas usaban emojis como avatares; todavía no se confirmaron retratos reales de personajes.
- El catálogo de modelos no se ha verificado en el dispositivo.
- La descarga/carga real del modelo y el funcionamiento de inferencia local deben probarse.
- La voz TextToSpeech no equivale necesariamente a voces personalizadas por personaje.
- No se ha validado que la app funcione sin conexión en todos sus flujos.

## 4. Compilación y APK: estado honesto

**No existe una compilación APK confirmada ni una prueba exitosa.**

En el entorno de trabajo anterior se indicó que faltaban herramientas/dependencias Android necesarias para compilar (Gradle/Android SDK/android.jar y dependencias de Android/Compose/LiteRT). Había un workflow de GitHub Actions pensado para ejecutar `:app:assembleDebug`, usando Java 17 y Gradle 8.13, pero no se verificó que el workflow funcionara.

No afirmar que el APK está compilado, probado o que es compatible hasta que:
1. El código esté realmente subido al repositorio.
2. GitHub Actions complete una compilación exitosa.
3. Se descargue el APK generado.
4. Se instale y pruebe en el Motorola Edge 70 Fusion.

## 5. Repositorio de GitHub

Repositorio creado por el usuario:

https://github.com/otroyoutube67-crypto/IA-WORDLD

Nombre exacto: `IA-WORDLD` (con esa ortografía).
Rama principal: `main`.
Visibilidad: público.

La integración de GitHub mostró permisos de push/admin, pero en la última comprobación el repositorio aparecía con tamaño **0**. Por eso, aunque el usuario comentó que veía los archivos de AI WORLD en la pantalla, no estaba confirmado que se hubieran guardado mediante **Commit changes**.

Último punto exacto de la conversación:
- Se le preguntó al usuario si ya pulsó el botón verde **Commit changes** y luego confirmó **Commit changes**.
- El usuario respondió que va a crear otra cuenta de ChatGPT y pidió guardar todo el proceso en un archivo para continuar desde la nueva cuenta.
- **Pendiente inmediato:** en el nuevo chat, revisar el repositorio otra vez. Si sigue vacío, guiar al usuario para subir y confirmar los archivos. No empezar la compilación hasta verificar que hay código en GitHub.

## 6. Archivos/versiones mencionados anteriormente

En conversaciones previas se mencionaron ZIP:
- `AI_WORLD_GitHub_build.zip`
- `AI_WORLD_0.6.1.zip`
- `AI_WORLD_0.6.2.zip`
- `AI_WORLD_0.6.3.zip`
- `AI_WORLD_0.6.4.zip`

No asumir que esos archivos están disponibles en la nueva conversación ni que todos contienen un proyecto completo. El ZIP inicial que el usuario había compartido se llamaba `AI_WORLD_GitHub_build.zip`. Si el usuario puede, debe adjuntar el ZIP más reciente o el proyecto extraído en la nueva conversación para inspeccionarlo.

## 7. Plan de continuación recomendado

1. Revisar el repositorio `otroyoutube67-crypto/IA-WORDLD` en GitHub y confirmar si ya tiene archivos/commits.
2. Si está vacío, ayudar a subir el contenido completo del proyecto Android (no solo una carpeta vacía ni un ZIP si se necesita el contenido extraído).
3. Comprobar que exista `settings.gradle` o `settings.gradle.kts`, `build.gradle` raíz, carpeta `app/`, manifiesto y workflow de GitHub Actions.
4. Revisar y corregir el workflow de compilación si hace falta.
5. Ejecutar GitHub Actions para generar `app-debug.apk`.
6. Descargar el artefacto APK y comprobar que el archivo existe y tiene tamaño razonable.
7. Explicar al usuario cómo instalarlo en su Motorola. No afirmar compatibilidad total hasta probarlo en el dispositivo.
8. Probar primero inicio, navegación, personajes, chat, voz, Centro de IA y descarga/carga de un modelo pequeño.
9. Optimizar el modelo para el dispositivo y documentar requisitos de RAM/almacenamiento y limitaciones.

## 8. Preferencias del usuario para trabajar

- El usuario quiere que el asistente avance y haga la mayor parte del trabajo posible, no que solo dé instrucciones largas.
- Prefiere pasos cortos y concretos cuando necesita tocar GitHub desde el teléfono.
- Cuando dice “sigue”, “hazlo todo” o “prosiguamos”, continuar desde el siguiente paso técnico disponible.
- No pedirle repetir decisiones ya documentadas.
- Mantener la estética oscura/morada y las funciones ya acordadas.
- Responder en español.

## 9. Mensaje para pegar en la nueva conversación

Puedes escribir esto junto con el archivo:

“Este archivo contiene el historial y estado de mi proyecto AI WORLD. Léelo completo y continúa desde el último punto exacto. Primero revisa mi repositorio https://github.com/otroyoutube67-crypto/IA-WORDLD y confirma si ya se subieron los archivos. Quiero que hagas el máximo trabajo posible y que no digas que el APK está listo hasta compilarlo y verificarlo.”
