# Android Studio: el entorno de desarrollo

> **UT01 · Tecnologías para aplicaciones en dispositivos móviles** · Punto 2.4
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Explicar qué es Android Studio y qué herramientas incluye.
- Instalarlo y mantener actualizado el SDK con el **SDK Manager**.
- Orientarte en su interfaz: ventana del proyecto, editor, ventanas de herramientas y barra de ejecución.
- Ejecutar una app en un emulador o en un dispositivo físico.

---

## 1. ¿Qué es Android Studio?

**Android Studio** es el **entorno de desarrollo integrado (IDE) oficial** para crear apps Android. Lo desarrolla Google a partir de **IntelliJ IDEA**, de JetBrains, la misma empresa que creó Kotlin. Es gratuito y funciona en Windows, macOS y Linux.

Reúne en un solo programa todo lo necesario:

| Herramienta | Para qué sirve |
|---|---|
| **Editor de código** | Kotlin, Java y XML, con autocompletado, análisis de errores (*Lint*) y refactorización |
| **Editor de diseño** (*Layout Editor*) | Diseñar layouts XML de forma visual (lo verás a fondo en la UT02) |
| **Gradle** | Sistema de compilación: dependencias, compilación y empaquetado en APK o AAB |
| **Android SDK** | Las plataformas (niveles de API), las herramientas de compilación y las de plataforma (`adb`) |
| **Device Manager y emulador** | Crear y ejecutar dispositivos virtuales (punto 2.5) |
| **Depurador y Logcat** | Depurar la app y ver sus mensajes (punto 5.3) |
| **Profiler y App Inspection** | Analizar CPU, memoria, red y bases de datos de la app en ejecución |
| **APK Analyzer** | Ver qué hay dentro de un APK (lo usaste en la práctica del punto 2.2) |

Android Studio publica una versión estable nueva cada pocos meses, con **nombre de animal** en orden alfabético (Hedgehog, Iguana, Jellyfish, Koala, Ladybug, Meerkat…). En clase usaremos siempre la **versión estable más reciente**.

---

## 2. Instalación y SDK Manager

1. Descarga Android Studio desde la página oficial e instálalo con las opciones por defecto.
2. La primera vez que se abre, el **asistente de configuración** (*Setup Wizard*) descarga el SDK, la última plataforma de Android, el emulador y una imagen de sistema para él.
3. Comprueba los requisitos de memoria y disco en la página de descarga: el emulador necesita bastante RAM.

Para instalar o actualizar componentes del SDK más adelante, usa el **SDK Manager** (**Tools → SDK Manager**, o el icono de configuración de la pantalla de bienvenida):

- Pestaña **SDK Platforms**: las plataformas de cada nivel de API. Necesitas la que uses como `compileSdk`.
- Pestaña **SDK Tools**: *Android SDK Build-Tools*, *Android Emulator*, *Android SDK Platform-Tools* (incluye `adb`) y, en Windows, el controlador de aceleración del emulador (punto 2.5).

En la parte superior del SDK Manager aparece la **ruta del SDK** en tu disco. Es la misma que guarda el fichero `local.properties` de cada proyecto.

---

## 3. La interfaz de Android Studio

La ventana principal tiene cinco zonas:

```
┌──────────────────────────────────────────────────────────────────────┐
│ ① Barra superior: menú principal · proyecto · configuración de        │
│   ejecución · selector de dispositivo · ▶ Run · 🐞 Debug · ■ Stop     │
├──────────┬────────────────────────────────────────────┬──────────────┤
│ ② Barra  │                                            │ Barra lateral│
│ lateral  │ ④ Editor (pestañas con los ficheros        │ derecha:     │
│ izquierda│    abiertos)                               │ Gradle,      │
│ y ventana│                                            │ Device       │
│ Project  │                                            │ Manager,     │
│          │                                            │ Running      │
│          ├────────────────────────────────────────────┤ Devices…     │
│          │ ③ Ventanas de herramientas inferiores:      │              │
│          │    Logcat · Build · Terminal · Debug · Run  │              │
├──────────┴────────────────────────────────────────────┴──────────────┤
│ ⑤ Barra de estado: tareas en curso (sincronización de Gradle…)        │
└──────────────────────────────────────────────────────────────────────┘
```

| Zona | Qué contiene |
|---|---|
| **① Barra superior** | El **menú principal** (en la interfaz actual está bajo el icono ☰), el nombre del proyecto, la **configuración de ejecución** (normalmente `app`), el **selector de dispositivo** y los botones **Run** (▶), **Debug** (🐞) y **Stop** (■) |
| **② Ventana Project** | Los ficheros del proyecto. Su desplegable permite cambiar entre la vista **Android** (agrupada por tipo) y la vista **Project** (estructura real en disco), que viste en el punto 3.1 |
| **③ Ventanas de herramientas** | Se abren desde los iconos de las barras laterales o desde **View → Tool Windows**: **Logcat**, **Build** (errores de compilación), **Terminal**, **Debug**, **Device Manager**, **Running Devices**, **Gradle**, **App Inspection**… |
| **④ Editor** | Los ficheros abiertos en pestañas. En los layouts XML aparecen los modos **Code**, **Split** y **Design** |
| **⑤ Barra de estado** | El progreso de tareas como la **sincronización de Gradle** o la indexación del proyecto |

> 💡 Si la interfaz no se parece a la de un tutorial, puede que este use la **interfaz clásica**. Desde finales de 2024 Android Studio usa por defecto una interfaz nueva, más limpia, en la que el menú principal está bajo el icono ☰.

### Atajos de teclado útiles

| Atajo (Windows/Linux) | Acción |
|---|---|
| **Shift + F10** | Ejecutar la app (Run) |
| **Shift + F9** | Depurar la app (Debug) |
| **Doble Shift** | Buscar en todas partes: ficheros, clases, acciones… |
| **Ctrl + Alt + L** | Formatear el código |
| **Alt + Intro** | Soluciones rápidas para el error o aviso donde está el cursor |
| **Ctrl + clic** | Ir a la definición de una clase o método |

En macOS cambian: consúltalos en **Help → Keyboard Shortcuts PDF**.

---

## 4. Ejecutar una app

1. Elige el dispositivo en el **selector de dispositivo** de la barra superior: un emulador creado en el Device Manager o un móvil conectado.
2. Pulsa **Run** (▶). Gradle compila el proyecto, instala el APK en el dispositivo y abre la actividad principal.
3. Si el emulador está integrado en Android Studio, la app se ve en la ventana **Running Devices**.

### En un dispositivo físico

1. En el móvil, activa las **Opciones para desarrolladores**: **Ajustes → Información del teléfono** y pulsa siete veces en **Número de compilación**.
2. En **Ajustes → Sistema → Opciones para desarrolladores**, activa la **Depuración por USB**.
3. Conecta el móvil por USB y acepta en él el mensaje que pide permitir la depuración desde ese ordenador.
4. El móvil aparecerá en el selector de dispositivo.

También se puede usar la **depuración inalámbrica** (*Wireless debugging*) si el móvil y el ordenador están en la misma red Wi-Fi: desde el selector de dispositivo, elige **Pair Devices Using Wi-Fi**.

---

## 5. Práctica

1. **Instalación.** Comprueba en **Help → About** qué versión de Android Studio tienes. Si no es la estable más reciente, actualízala desde **Help → Check for Updates**.
2. **SDK Manager.** Abre el SDK Manager y anota: la ruta del SDK, las plataformas instaladas (nivel de API) y la versión de *Android Emulator* y de *Platform-Tools*.
3. **Recorrido por la interfaz.** Abre el proyecto de la práctica anterior (o crea uno con **Empty Views Activity**) y localiza: la vista *Android* y la vista *Project* de la ventana Project, la ventana Logcat, la ventana Build, el selector de dispositivo y la ventana Gradle. Haz una captura de cada una.
4. **Atajos.** Usa *Doble Shift* para abrir `activity_main.xml` sin buscarlo en el árbol, y *Ctrl + Alt + L* para formatear `MainActivity.kt`.
5. **Dispositivo físico (opcional).** Si tienes un móvil Android, activa la depuración USB y ejecuta en él ese proyecto.

---

## 6. Autoevaluación

1. ¿En qué IDE se basa Android Studio? ¿Qué empresa lo desarrolla?
2. ¿Para qué sirve el SDK Manager? ¿Qué diferencia hay entre sus pestañas *SDK Platforms* y *SDK Tools*?
3. ¿Qué herramienta incluida en *Platform-Tools* comunica el ordenador con los dispositivos Android?
4. ¿Qué diferencia hay entre la vista *Android* y la vista *Project* de la ventana Project?
5. ¿En qué ventana de herramientas buscarías un error de compilación? ¿Y los mensajes de log de la app?
6. ¿Qué pasos hay que dar para ejecutar una app en un móvil físico conectado por USB?

---

## 📚 Para saber más

- [Descargar Android Studio](https://developer.android.com/studio?hl=es-419) · Incluye los requisitos del sistema.
- [Instalar Android Studio](https://developer.android.com/studio/install?hl=es-419)
- [Conoce Android Studio](https://developer.android.com/studio/intro?hl=es-419) · Descripción general de la interfaz.
- [Actualizar el IDE y las herramientas del SDK](https://developer.android.com/studio/intro/update?hl=es-419)
- [Ejecutar apps en un dispositivo de hardware](https://developer.android.com/studio/run/device?hl=es-419)
- [Atajos de teclado](https://developer.android.com/studio/intro/keyboard-shortcuts?hl=es-419)
