# AprendeAndroid

Repositorio de apuntes del módulo **Programación Multimedia y Dispositivos Móviles** (2º DAM).

## UT01 · Análisis de tecnologías para aplicaciones en dispositivos móviles

Unidad **introductoria** del módulo: del hardware de un dispositivo móvil a la primera aplicación nativa en Kotlin. Las unidades siguientes están en el repositorio [**AprendeAndroid2**](https://github.com/mlizquierdos/AprendeAndroid2).

### Objetivos de aprendizaje

1. Analizar las limitaciones que plantea la ejecución de aplicaciones en dispositivos móviles.
2. Identificar las tecnologías de desarrollo de aplicaciones móviles, nativas y multiplataforma.
3. Instalar, configurar y utilizar Android Studio y sus emuladores.
4. Conocer las características, versiones y arquitectura de Android, y la estructura de una aplicación.
5. Comprender el ciclo de vida de las actividades y depurar aplicaciones con las herramientas de Android Studio.
6. Analizar y modificar aplicaciones existentes.

### Índice de contenidos

| Punto | Contenido | Apuntes |
|------|-----------|---------|
| **1** | **Dispositivos móviles. Hardware y tecnologías de desarrollo** | Trabajado mediante una **tarea** (en aula virtual) |
| **2** | **El sistema operativo Android. Herramientas de desarrollo y gestión de dispositivos** | |
| 2.1 | El sistema operativo Android: características y versiones | [02-1-el-sistema-operativo-android.md](UT01/02-1-el-sistema-operativo-android.md) |
| 2.2 | Arquitectura de la plataforma Android · aplicaciones Android | [02-2-arquitectura-android.md](UT01/02-2-arquitectura-android.md) |
| 2.3 | Los niveles de las API, las bibliotecas de compatibilidad y Jetpack | [02-3-niveles-api-y-jetpack.md](UT01/02-3-niveles-api-y-jetpack.md) |
| 2.4 | Android Studio: instalación, SDK Manager e interfaz | [02-4-android-studio.md](UT01/02-4-android-studio.md) |
| 2.5 | Caso práctico: el Device Manager y la aceleración de hardware del emulador | [02-5-device-manager.md](UT01/02-5-device-manager.md) |
| **3** | **Estructura y componentes de una aplicación Android** | |
| 3.1 | Estructura de una aplicación: componentes, intents, manifiesto, recursos y Gradle | [03-1-estructura-app-android.md](UT01/03-1-estructura-app-android.md) |
| 3.2 | El sistema de vistas (Views + XML) y por qué no usamos Jetpack Compose | [03-2-sistema-de-vistas.md](UT01/03-2-sistema-de-vistas.md) |
| **4** | **El lenguaje Kotlin** | Trabajado aparte en el [repositorio de Kotlin](https://github.com/mlizquierdos/AprendeKotlin) |
| **5** | **Actividades, ciclo de vida y depuración** | |
| 5.1 | Actividades: `MainActivity` y su layout | [05-1-actividades-mainactivity.md](UT01/05-1-actividades-mainactivity.md) |
| 5.2 | El ciclo de vida de las actividades | [05-2-ciclo-de-vida-actividades.md](UT01/05-2-ciclo-de-vida-actividades.md) |
| 5.3 | Depuración y logs | [05-3-depuracion-y-logs.md](UT01/05-3-depuracion-y-logs.md) |

Se recomienda seguir **este orden**: cada apartado se apoya en el anterior. Todos los apuntes terminan con una **práctica**, una **autoevaluación** y una sección **Para saber más** con enlaces para ampliar.

### Estructura del repositorio

```
AprendeAndroid/
├── README.md
└── UT01/
    ├── 02-1-el-sistema-operativo-android.md
    ├── 02-2-arquitectura-android.md
    ├── 02-3-niveles-api-y-jetpack.md
    ├── 02-4-android-studio.md
    ├── 02-5-device-manager.md
    ├── 03-1-estructura-app-android.md
    ├── 03-2-sistema-de-vistas.md
    ├── 05-1-actividades-mainactivity.md
    ├── 05-2-ciclo-de-vida-actividades.md
    └── 05-3-depuracion-y-logs.md
```

> **Requisitos:** Android Studio (versión estable actual) con un emulador configurado en el *Device Manager* (o un móvil Android con la depuración USB activada), Kotlin y el sistema de vistas basado en **XML** (no Jetpack Compose). Al crear un proyecto, usa la plantilla **Empty Views Activity** y la configuración de Gradle en **Kotlin DSL** (`build.gradle.kts`). El motivo de usar vistas se explica en el [apartado 8 del punto 3.2](UT01/03-2-sistema-de-vistas.md#8-por-qué-empezamos-con-el-sistema-de-vistas).

---

## 🔗 Enlaces web

En esta sección encontrarás aquellos enlaces de interés necesarios para ampliar e investigar los contenidos de la unidad.

### 1. Dispositivos móviles. Hardware y tecnologías de desarrollo

- **Página oficial Desarrolladores de Android. Descripción general de la compatibilidad de pantallas.** (developer.android.com)
  https://developer.android.com/guide/practices/screens_support?hl=es-419
- **web.dev. Aprende sobre las aplicaciones web progresivas (PWA)** (en inglés). (web.dev)
  https://web.dev/learn/pwa
- **Flutter. Documentación oficial** (en inglés). (flutter.dev)
  https://docs.flutter.dev/
- **Kotlin Multiplatform. Documentación oficial** (en inglés). (kotlinlang.org)
  https://kotlinlang.org/docs/multiplatform.html

### 2. El sistema operativo Android. Herramientas de desarrollo y gestión de dispositivos

- **Página oficial Desarrolladores de Android. Versiones de la plataforma Android.** (developer.android.com)
  https://developer.android.com/about/versions?hl=es-419
- **Página oficial Desarrolladores de Android. Notas de la versión de la plataforma del SDK.** (developer.android.com)
  https://developer.android.com/tools/releases/platforms?hl=es-419
- **Página oficial Desarrolladores de Android. Android 17 is here** (en inglés). (developer.android.com)
  https://developer.android.com/blog/posts/android-17-is-here
- **Android Open Source Project. Android Open Source Project** (en inglés). (source.android.com)
  https://source.android.com/
- **Historial de versiones de Android (Wikipedia).** (es.wikipedia.org)
  https://es.wikipedia.org/wiki/Anexo:Historial_de_versiones_de_Android
- **Página oficial Desarrolladores de Android. Arquitectura de la plataforma.** (developer.android.com)
  https://developer.android.com/guide/platform?hl=es-419
- **Android Open Source Project. Architecture overview** (en inglés). (source.android.com)
  https://source.android.com/docs/core/architecture
- **Android Open Source Project. Kernel** (en inglés). (source.android.com)
  https://source.android.com/docs/core/architecture/kernel
- **Android Open Source Project. Binder (comunicación entre procesos)** (en inglés). (source.android.com)
  https://source.android.com/docs/core/architecture/ipc/binder-overview
- **Android Open Source Project. Hardware Abstraction Layer (HAL)** (en inglés). (source.android.com)
  https://source.android.com/docs/core/architecture/hal
- **Android Open Source Project. Android Runtime (ART) y Dalvik** (en inglés). (source.android.com)
  https://source.android.com/docs/core/runtime
- **Android Open Source Project. Zygote: cómo se arrancan los procesos de las apps** (en inglés). (source.android.com)
  https://source.android.com/docs/core/runtime/zygote
- **Página oficial Desarrolladores de Android. d8: compilador a bytecode DEX** (en inglés). (developer.android.com)
  https://developer.android.com/tools/d8
- **Página oficial Desarrolladores de Android. Android NDK** (en inglés). (developer.android.com)
  https://developer.android.com/ndk
- **Página oficial Desarrolladores de Android. Analizar la compilación con el APK Analyzer.** (developer.android.com)
  https://developer.android.com/studio/debug/apk-analyzer?hl=es-419
- **Página oficial Desarrolladores de Android. Guía de arquitectura de apps.** (developer.android.com)
  https://developer.android.com/topic/architecture/intro?hl=es-419
- **Página oficial Desarrolladores de Android. ¿Qué es el nivel de API?.** (developer.android.com)
  https://developer.android.com/guide/topics/manifest/uses-sdk-element?hl=es-419#ApiLevels
- **Página oficial Desarrolladores de Android. Android Jetpack.** (developer.android.com)
  https://developer.android.com/jetpack?hl=es-419
- **Página oficial Desarrolladores de Android. Descripción general de AndroidX.** (developer.android.com)
  https://developer.android.com/jetpack/androidx?hl=es-419
- **Página oficial Desarrolladores de Android. Versiones de las bibliotecas de AndroidX.** (developer.android.com)
  https://developer.android.com/jetpack/androidx/versions?hl=es-419
- **Página oficial Desarrolladores de Android. Migrar al catálogo de versiones.** (developer.android.com)
  https://developer.android.com/build/migrate-to-catalogs?hl=es-419
- **Ayuda de Google Play Console. Requisitos de nivel de API objetivo de Google Play.** (support.google.com)
  https://support.google.com/googleplay/android-developer/answer/11926878?hl=es
- **Página oficial Desarrolladores de Android. Descargar Android Studio.** (developer.android.com)
  https://developer.android.com/studio?hl=es-419
- **Página oficial Desarrolladores de Android. Instalar Android Studio.** (developer.android.com)
  https://developer.android.com/studio/install?hl=es-419
- **Página oficial Desarrolladores de Android. Conoce Android Studio.** (developer.android.com)
  https://developer.android.com/studio/intro?hl=es-419
- **Página oficial Desarrolladores de Android. Actualizar el IDE y las herramientas del SDK.** (developer.android.com)
  https://developer.android.com/studio/intro/update?hl=es-419
- **Página oficial Desarrolladores de Android. Ejecutar apps en un dispositivo de hardware.** (developer.android.com)
  https://developer.android.com/studio/run/device?hl=es-419
- **Página oficial Desarrolladores de Android. Atajos de teclado.** (developer.android.com)
  https://developer.android.com/studio/intro/keyboard-shortcuts?hl=es-419
- **Página oficial Desarrolladores de Android. Crear y administrar dispositivos virtuales.** (developer.android.com)
  https://developer.android.com/studio/run/managing-avds?hl=es-419
- **Página oficial Desarrolladores de Android. Ejecutar apps en Android Emulator.** (developer.android.com)
  https://developer.android.com/studio/run/emulator?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo configurar la aceleración de hardware para Android Emulator.** (developer.android.com)
  https://developer.android.com/studio/run/emulator-acceleration?hl=es
- **Página oficial Desarrolladores de Android. Iniciar el emulador desde la línea de comandos.** (developer.android.com)
  https://developer.android.com/studio/run/emulator-commandline?hl=es-419
- **Página oficial Desarrolladores de Android. Solucionar problemas conocidos de Android Emulator.** (developer.android.com)
  https://developer.android.com/studio/run/emulator-troubleshooting?hl=es-419

### 3. Estructura y componentes de una aplicación Android

- **Página oficial Desarrolladores de Android. Fundamentos de las aplicaciones.** (developer.android.com)
  https://developer.android.com/guide/components/fundamentals?hl=es-419
- **Página oficial Desarrolladores de Android. Introducción a las actividades.** (developer.android.com)
  https://developer.android.com/guide/components/activities/intro-activities?hl=es-419
- **Página oficial Desarrolladores de Android. Intents y filtros de intents.** (developer.android.com)
  https://developer.android.com/guide/components/intents-filters?hl=es-419
- **Página oficial Desarrolladores de Android. Intents comunes.** (developer.android.com)
  https://developer.android.com/guide/components/intents-common?hl=es-419
- **Página oficial Desarrolladores de Android. Descripción general del manifiesto de la app.** (developer.android.com)
  https://developer.android.com/guide/topics/manifest/manifest-intro?hl=es-419
- **Página oficial Desarrolladores de Android. Descripción general de los recursos de la app.** (developer.android.com)
  https://developer.android.com/guide/topics/resources/providing-resources?hl=es-419
- **Página oficial Desarrolladores de Android. Localizar tu app.** (developer.android.com)
  https://developer.android.com/guide/topics/resources/localization?hl=es-419
- **Página oficial Desarrolladores de Android. Descripción general de los proyectos.** (developer.android.com)
  https://developer.android.com/studio/projects?hl=es-419
- **Página oficial Desarrolladores de Android. Configurar la compilación.** (developer.android.com)
  https://developer.android.com/build?hl=es-419
- **Página oficial Desarrolladores de Android. Control de versiones de la app.** (developer.android.com)
  https://developer.android.com/studio/publish/versioning?hl=es-419
- **Página oficial Desarrolladores de Android. Diseños en vistas (Layouts in views).** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/declaring-layout?hl=es-419
- **Página oficial Desarrolladores de Android. Crear una IU adaptable con ConstraintLayout.** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/constraint-layout?hl=es-419
- **Página oficial Desarrolladores de Android. Crear listas dinámicas con RecyclerView.** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/recyclerview?hl=es-419
- **Página oficial Desarrolladores de Android. View Binding.** (developer.android.com)
  https://developer.android.com/topic/libraries/view-binding?hl=es-419
- **Página oficial Desarrolladores de Android. Migrar de Kotlin synthetics a View Binding.** (developer.android.com)
  https://developer.android.com/topic/libraries/view-binding/migration?hl=es-419
- **Página oficial Desarrolladores de Android. Recursos de tipo string.** (developer.android.com)
  https://developer.android.com/guide/topics/resources/string-resource?hl=es-419
- **Página oficial Desarrolladores de Android. Jetpack Compose.** (developer.android.com)
  https://developer.android.com/compose?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo pensar en Compose.** (developer.android.com)
  https://developer.android.com/develop/ui/compose/mental-model?hl=es-419
- **Página oficial Desarrolladores de Android. APIs de interoperabilidad entre Compose y Views.** (developer.android.com)
  https://developer.android.com/develop/ui/compose/migrate/interoperability-apis?hl=es-419

### 4. El lenguaje Kotlin

- **Repositorio AprendeKotlin. Tutorial de Kotlin del módulo.** (github.com)
  https://github.com/mlizquierdos/AprendeKotlin
- **Página oficial Desarrolladores de Android. Kotlin y Android.** (developer.android.com)
  https://developer.android.com/kotlin?hl=es-419
- **Documentación oficial de Kotlin** (en inglés). (kotlinlang.org)
  https://kotlinlang.org/docs/home.html

### 5. Actividades, ciclo de vida y depuración

- **Página oficial Desarrolladores de Android. Introducción a las actividades.** (developer.android.com)
  https://developer.android.com/guide/components/activities/intro-activities?hl=es-419
- **Página oficial Desarrolladores de Android. Diseños en vistas (Layouts).** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/declaring-layout?hl=es-419
- **Página oficial Desarrolladores de Android. Crear una IU adaptable con ConstraintLayout.** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/constraint-layout?hl=es-419
- **Página oficial Desarrolladores de Android. Crear una IU con el editor de diseño.** (developer.android.com)
  https://developer.android.com/studio/write/layout-editor?hl=es-419
- **Página oficial Desarrolladores de Android. Referencia de los atributos tools.** (developer.android.com)
  https://developer.android.com/studio/write/tool-attributes?hl=es-419
- **Página oficial Desarrolladores de Android. Mostrar contenido de borde a borde (*edge-to-edge*) en vistas.** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/edge-to-edge?hl=es-419
- **Página oficial Desarrolladores de Android. View Binding.** (developer.android.com)
  https://developer.android.com/topic/libraries/view-binding?hl=es-419
- **Página oficial Desarrolladores de Android. El ciclo de vida de una actividad.** (developer.android.com)
  https://developer.android.com/guide/components/activities/activity-lifecycle?hl=es-419
- **Página oficial Desarrolladores de Android. Cambios de estado de una actividad.** (developer.android.com)
  https://developer.android.com/guide/components/activities/state-changes?hl=es-419
- **Página oficial Desarrolladores de Android. Guardar estados de la IU.** (developer.android.com)
  https://developer.android.com/topic/libraries/architecture/saving-states?hl=es-419
- **Página oficial Desarrolladores de Android. Controlar los cambios de configuración.** (developer.android.com)
  https://developer.android.com/guide/topics/resources/runtime-changes?hl=es-419
- **Página oficial Desarrolladores de Android. Tareas y la pila de actividades.** (developer.android.com)
  https://developer.android.com/guide/components/activities/tasks-and-back-stack?hl=es-419
- **Página oficial Desarrolladores de Android. Procesos y ciclo de vida de la app.** (developer.android.com)
  https://developer.android.com/guide/components/activities/process-lifecycle?hl=es-419
- **Página oficial Desarrolladores de Android. Escribir y ver registros con Logcat.** (developer.android.com)
  https://developer.android.com/studio/debug/logcat?hl=es-419
- **Página oficial Desarrolladores de Android. Clase Log (referencia)** (en inglés). (developer.android.com)
  https://developer.android.com/reference/android/util/Log
- **Página oficial Desarrolladores de Android. Depurar tu app.** (developer.android.com)
  https://developer.android.com/studio/debug?hl=es-419
- **Página oficial Desarrolladores de Android. Analizar un seguimiento de pila.** (developer.android.com)
  https://developer.android.com/studio/debug/stacktraces?hl=es-419
- **Página oficial Desarrolladores de Android. Configurar las opciones para desarrolladores.** (developer.android.com)
  https://developer.android.com/studio/debug/dev-options?hl=es-419
- **Página oficial Desarrolladores de Android. Atajos de teclado de Android Studio.** (developer.android.com)
  https://developer.android.com/studio/intro/keyboard-shortcuts?hl=es-419

> 💡 Si alguna página no está disponible en español, cambia `?hl=es-419` por `?hl=es` o elimínalo para ver la versión original en inglés, que suele estar más actualizada.
