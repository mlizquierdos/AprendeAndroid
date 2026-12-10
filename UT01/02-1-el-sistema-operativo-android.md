# El sistema operativo Android: características y versiones

> **UT01 · Tecnologías para aplicaciones en dispositivos móviles** · Punto 2.1
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Describir las principales características del sistema operativo Android.
- Situar las versiones de Android en el tiempo y relacionar cada versión con su **nivel de API**.
- Identificar qué novedades de algunas versiones afectan directamente a cómo programamos.
- Explicar qué es la **fragmentación** y por qué condiciona el desarrollo de aplicaciones.

---

## 1. ¿Qué es Android?

Android es un **sistema operativo de código abierto** para dispositivos móviles, basado en el **kernel de Linux** y desarrollado por **Google**. Lo creó la empresa Android Inc., que Google compró en 2005. En 2007 se presentó junto a la **Open Handset Alliance**, un consorcio de fabricantes, operadoras y empresas de software. El primer móvil con Android salió a la venta en 2008.

Hoy es el sistema operativo móvil más usado del mundo y funciona en dispositivos muy distintos: móviles, tabletas, relojes (**Wear OS**), televisores (**Android TV / Google TV**), coches (**Android Auto** y **Android Automotive**) y gafas o visores de realidad extendida (**Android XR**).

---

## 2. Características principales

| Característica | Qué significa |
|---|---|
| **Código abierto** | El código fuente se publica en el **Android Open Source Project (AOSP)** con licencia Apache 2.0. Cualquier fabricante puede usarlo y adaptarlo |
| **Basado en Linux** | Reutiliza el kernel de Linux para procesos, memoria, drivers, energía y seguridad (lo veremos en la arquitectura, punto 2.2) |
| **Multidispositivo** | La misma plataforma se adapta a pantallas, tamaños y tipos de hardware muy distintos |
| **Multitarea** | Varias apps pueden ejecutarse a la vez; el sistema gestiona sus ciclos de vida y libera memoria cuando lo necesita |
| **Seguridad por aislamiento** | Cada app se ejecuta en su propio proceso y con su propio usuario Linux (*sandbox*), y necesita **permisos** para acceder a datos o hardware sensibles |
| **Personalizable** | Los fabricantes añaden su capa de personalización (One UI de Samsung, HyperOS de Xiaomi…), y el usuario puede cambiar el lanzador, el teclado o las apps por defecto |
| **Distribución abierta de apps** | Además de **Google Play**, se pueden instalar apps desde otras tiendas o directamente desde un APK |
| **Herramientas gratuitas** | Android Studio, el SDK y el emulador son gratuitos y funcionan en Windows, macOS y Linux |
| **Lenguajes** | Kotlin es el lenguaje recomendado desde 2019; Java sigue siendo compatible, y C/C++ se usa a través del NDK |
| **Actualizaciones modulares** | Desde Android 10, parte del sistema se actualiza a través de Google Play (**Project Mainline**) sin esperar al fabricante |

### Android y Google

Conviene distinguir dos cosas:

- **AOSP** es el sistema operativo abierto, que cualquiera puede usar.
- Los **servicios de Google** (Google Play, Gmail, Maps, Google Play Services…) **no** son código abierto. Los fabricantes los obtienen mediante un acuerdo con Google.

Por eso existen dispositivos con Android pero sin servicios de Google, como algunos de Amazon (Fire OS) o de Huawei.

---

## 3. Versiones de Android

Cada versión de Android tiene **tres nombres**:

- **Número de versión**: el que ve el usuario (Android 14, Android 15…).
- **Nombre en clave**: hasta Android 9, nombres de dulces en orden alfabético (Cupcake, Donut, Eclair… Pie). Desde Android 10 se usan solo números, aunque internamente siguen existiendo nombres en clave.
- **Nivel de API** (*API level*): un **número entero** que identifica el conjunto de APIs del framework de esa versión. **Es el que usamos los desarrolladores** (`minSdk`, `targetSdk`, `compileSdk`).

### 3.1. Versiones más relevantes para el desarrollador

| Versión | Nombre | Nivel de API | Año | Novedad que nos afecta |
|---|---|---|---|---|
| 1.0 | — | 1 | 2008 | Primera versión |
| 4.4 | KitKat | 19 | 2013 | ART como *runtime* experimental |
| 5.0 | Lollipop | 21 | 2014 | **ART** sustituye a Dalvik; Material Design |
| 6.0 | Marshmallow | 23 | 2015 | **Permisos en tiempo de ejecución** |
| 7.0 | Nougat | 24 | 2016 | Multiventana |
| 8.0 | Oreo | 26 | 2017 | **Canales de notificación**; límites a la ejecución en segundo plano |
| 9 | Pie | 28 | 2018 | `onSaveInstanceState()` pasa a llamarse **después** de `onStop()` |
| 10 | — | 29 | 2019 | Tema oscuro del sistema; fin de los nombres de dulces |
| 11 | — | 30 | 2020 | Permisos de un solo uso |
| 12 | — | 31 | 2021 | Material You; **`android:exported` obligatorio** con *intent filter*; Atrás ya no destruye la actividad principal |
| 13 | — | 33 | 2022 | **Permiso para mostrar notificaciones**; idioma por app |
| 14 | — | 34 | 2023 | Más restricciones de seguridad y privacidad |
| 15 | — | 35 | 2024 | Pantalla **de borde a borde** (*edge-to-edge*) obligatoria al apuntar a API 35 |
| 16 | — | 36 | 2025 | Más adaptación a pantallas grandes |
| 17 | — | 37 | 2026 | Redimensionado obligatorio en pantallas grandes; menos recreaciones de actividades por cambios de configuración |

> 💡 Fíjate en que **un mismo número de versión puede tener varios niveles de API** (por ejemplo, Android 12 tiene el 31 y el 32, por la actualización 12L), y de que **no hay una relación fija** entre número de versión y nivel de API (Android 13 es la API 33, pero Android 8.0 es la 26). Por eso, en el código y en Gradle siempre se trabaja con el **nivel de API**, nunca con el número de versión.

Muchas de estas novedades ya las has visto en los apuntes: el *edge-to-edge* del código que genera la plantilla, el atributo `exported` del manifiesto o el cambio del botón Atrás en el ciclo de vida.

---

## 4. La fragmentación

En un momento dado conviven en uso **muchas versiones** de Android, en dispositivos de **cientos de fabricantes** con pantallas y hardware distintos. A esto se le llama **fragmentación**, y es una de las principales dificultades de desarrollar para Android.

¿Por qué ocurre? Porque, cuando Google publica una versión, **cada fabricante** tiene que adaptarla a sus modelos y decidir cuánto tiempo los actualiza. Muchos móviles dejan de recibir versiones nuevas después de unos años.

Cómo se aborda:

- Eligiendo un **`minSdk`** que cubra la mayoría de dispositivos. Android Studio muestra, al crear un proyecto, qué porcentaje de dispositivos cubre cada nivel de API.
- Usando las **librerías de Jetpack (AndroidX)**, que ofrecen las mismas funcionalidades en versiones antiguas (punto 2.3).
- Diseñando interfaces **adaptables** y probando en **emuladores** de distintos tamaños y versiones (punto 2.5).
- Con iniciativas de Google como **Project Treble** (Android 8), que separa el sistema del código del fabricante para facilitar las actualizaciones, y **Project Mainline** (Android 10), que actualiza componentes del sistema desde Google Play.

---

## 5. Práctica

1. **Tu móvil.** En tu móvil Android, abre **Ajustes → Información del teléfono** (o similar) y anota la versión de Android, la capa del fabricante y la fecha del parche de seguridad. Compara los datos con los de tus compañeros: ¿cuántas versiones distintas hay en clase?
2. **Cobertura de versiones.** En Android Studio, empieza a crear un proyecto nuevo (**File → New → New Project → Empty Views Activity**). En el desplegable **Minimum SDK**, pulsa **Help me choose** y anota qué porcentaje de dispositivos cubren API 24, API 26 y API 30. Cancela el asistente.
3. **Investiga.** Elige una de las versiones de la tabla del apartado 3.1 y busca en la documentación oficial (sección *Android versions* de Android Developers) **dos cambios** que afecten a los desarrolladores.

---

## 6. Autoevaluación

1. ¿Qué es AOSP? ¿Forman parte de él Google Play o Gmail?
2. Indica cuatro características del sistema operativo Android.
3. ¿Qué diferencia hay entre el número de versión, el nombre en clave y el nivel de API? ¿Cuál se usa en Gradle?
4. ¿En qué versión de Android sustituyó ART a Dalvik? ¿Y en cuál se introdujeron los permisos en tiempo de ejecución?
5. ¿Qué es la fragmentación? Indica dos formas de abordarla.
6. ¿Qué cambio de Android 12 afecta al manifiesto? ¿Y cuál afecta al ciclo de vida de la actividad principal?

---

## 📚 Para saber más

- [Versiones de la plataforma Android](https://developer.android.com/about/versions?hl=es-419) · Novedades de cada versión para desarrolladores.
- [Notas de la versión de la plataforma del SDK](https://developer.android.com/tools/releases/platforms?hl=es-419) · Relación entre versiones y niveles de API.
- [Android 17 is here](https://developer.android.com/blog/posts/android-17-is-here) (en inglés) · Novedades de la última versión.
- [Android Open Source Project](https://source.android.com/) (en inglés) · El código abierto de Android.
- [Historial de versiones de Android (Wikipedia)](https://es.wikipedia.org/wiki/Anexo:Historial_de_versiones_de_Android) · Fechas y nombres de todas las versiones.
