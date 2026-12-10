# Los niveles de API, las bibliotecas de compatibilidad y Jetpack

> **UT01 · Tecnologías para aplicaciones en dispositivos móviles** · Punto 2.3
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Explicar qué es un nivel de API y cómo se relaciona con `minSdk`, `targetSdk` y `compileSdk`.
- Usar una API moderna sin romper la app en versiones antiguas de Android.
- Explicar qué problema resuelven las bibliotecas de compatibilidad y qué es **AndroidX**.
- Conocer qué es **Jetpack** e identificar las bibliotecas que ya usamos en nuestros proyectos.

---

## 1. El nivel de API

Como vimos en el punto 2.1, cada versión de Android tiene un **nivel de API**: un número entero que identifica qué clases, métodos y atributos ofrece su framework. Cada versión nueva **añade** APIs (y a veces marca otras como obsoletas), pero mantiene las anteriores, de modo que una app hecha para una API antigua sigue funcionando en un Android moderno.

En nuestros proyectos el nivel de API aparece en tres sitios del `build.gradle.kts` del módulo, que ya conoces del punto 3.1:

| Propiedad | Pregunta que responde |
|---|---|
| `minSdk` | ¿En qué versión **mínima** se puede instalar la app? |
| `targetSdk` | ¿Para qué versión está **diseñada y probada**? El sistema aplica los comportamientos de esa versión |
| `compileSdk` | ¿Con qué versión de las APIs se **compila**? Determina qué APIs se pueden escribir en el código |

> 📌 Google Play exige que las apps nuevas y las actualizaciones tengan un `targetSdk` reciente: como mucho, un año por detrás de la última versión de Android. Así obliga a que las apps adopten las mejoras de seguridad y privacidad de cada versión.

---

## 2. Usar APIs nuevas en dispositivos antiguos

Imagina una app con `minSdk = 24` y `compileSdk = 36`. El compilador nos deja usar cualquier API hasta la 36, pero la app se puede instalar en un móvil con API 24. Si llamamos a un método que **no existe** en ese móvil, la app se cerrará con un error.

Android Studio nos avisa con un error de *Lint* del tipo **«Call requires API level XX (current min is 24)»**. Hay dos formas de resolverlo.

### 2.1. Comprobar la versión en tiempo de ejecución

La constante `Build.VERSION.SDK_INT` indica el nivel de API del dispositivo, y `Build.VERSION_CODES` tiene una constante por versión:

```kotlin
import android.os.Build

if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {   // API 33, Android 13
    // Solo a partir de Android 13: pedir permiso para mostrar notificaciones
    solicitarPermisoNotificaciones()
} else {
    // En versiones anteriores no hace falta ese permiso
}
```

Es correcto, pero llena el código de comprobaciones y obliga a conocer en qué versión apareció cada API.

### 2.2. Usar una biblioteca de compatibilidad

La alternativa es usar clases que **hacen esa comprobación por nosotros** y ofrecen el mismo comportamiento, o el más parecido posible, en todas las versiones. Por ejemplo:

```kotlin
// ContextCompat elige internamente el método adecuado según la versión de Android
val color = ContextCompat.getColor(this, R.color.primario)
```

Para eso existen las **bibliotecas de compatibilidad**.

---

## 3. De la Support Library a AndroidX

Desde 2011, Google publicaba la **Android Support Library**: un conjunto de bibliotecas que llevaban funcionalidades nuevas a versiones antiguas de Android. Sus paquetes empezaban por `android.support.*` e incluían el número de versión mínima en el nombre (`appcompat-v7`, por ejemplo), lo que resultaba confuso.

En 2018 se sustituyó por **AndroidX**:

- Todos los paquetes empiezan por **`androidx.*`**: `androidx.appcompat`, `androidx.core`, `androidx.constraintlayout`…
- Cada biblioteca tiene **su propia versión** y se actualiza por separado, **sin depender de la versión de Android** del dispositivo.
- La Support Library ya **no se mantiene**: todo el desarrollo actual usa AndroidX.

> 🔗 Ya has usado AndroidX: `MainActivity` hereda de **`androidx.appcompat.app.AppCompatActivity`**, y el código de la plantilla usa **`androidx.core.view.ViewCompat`** y **`androidx.activity.enableEdgeToEdge`**. La terminación *Compat* indica precisamente una clase de compatibilidad.

> ⚠️ Si en un tutorial antiguo ves `import android.support.v7.app.AppCompatActivity`, está escrito con la Support Library. Hay que usar la equivalente de AndroidX: `androidx.appcompat.app.AppCompatActivity`.

---

## 4. Jetpack

**Jetpack** es el nombre del **conjunto de bibliotecas, herramientas y guías** que Google recomienda para desarrollar apps Android. Todas sus bibliotecas se distribuyen en los paquetes **AndroidX**. Su objetivo es que escribamos menos código repetitivo, que la app funcione igual en todas las versiones y que siga buenas prácticas de arquitectura.

Algunas de las bibliotecas de Jetpack, agrupadas por uso:

| Área | Bibliotecas | Para qué sirven | ¿Dónde las veremos? |
|---|---|---|---|
| **Base** | `core-ktx`, `appcompat`, `activity` | Compatibilidad, extensiones de Kotlin, actividades | Desde el primer proyecto |
| **Interfaz** | `constraintlayout`, `recyclerview`, `fragment`, Material Components | Layouts, listas, fragmentos | UT01 y UT02 |
| **Interfaz declarativa** | Jetpack Compose | Interfaces escritas en Kotlin | Punto 3.2 (comparación) |
| **Arquitectura** | `lifecycle`, `viewmodel`, `navigation` | Ciclo de vida observable, conservar datos de pantalla, navegación | Más adelante |
| **Datos** | `room`, `datastore` | Base de datos SQLite, preferencias | Persistencia |
| **Segundo plano** | `work` (WorkManager) | Tareas que deben completarse aunque se cierre la app | Más adelante |
| **Cámara y multimedia** | `camerax`, `media3` | Cámara y reproducción de audio y vídeo | Multimedia |

### Cómo se añaden a un proyecto

Las bibliotecas de Jetpack se declaran como **dependencias** en Gradle. En los proyectos actuales, las versiones se reúnen en el **catálogo de versiones** `gradle/libs.versions.toml`:

```toml
[versions]
appcompat = "1.7.0"

[libraries]
androidx-appcompat = { group = "androidx.appcompat", name = "appcompat", version.ref = "appcompat" }
```

Y se usan en el `build.gradle.kts` del módulo:

```kotlin
dependencies {
    implementation(libs.androidx.appcompat)
}
```

> 📌 Los números de versión de este ejemplo son orientativos. Android Studio marca en amarillo las dependencias que tienen una versión más reciente y permite actualizarlas.

---

## 5. Práctica

1. **Las dependencias de tu proyecto.** Crea un proyecto nuevo con la plantilla **Empty Views Activity** (o abre uno que ya tengas). En `gradle/libs.versions.toml` y en `build.gradle.kts (Module :app)`, localiza todas las bibliotecas de AndroidX. Para cada una, anota su nombre, su versión y a qué área de la tabla del apartado 4 pertenece.
2. **Las clases Compat.** Busca en `MainActivity.kt` las importaciones que empiezan por `androidx.`. ¿Qué clases son de compatibilidad?
3. **El aviso de Lint.** Cambia temporalmente el `minSdk` del proyecto a 21 y sincroniza. Después, escribe esta línea en `onCreate()`:

   ```kotlin
   val idioma = resources.configuration.locales[0]   // requiere API 24
   ```

   ¿Qué aviso marca Android Studio? Resuélvelo con una comprobación de `Build.VERSION.SDK_INT` y escribe el idioma en el Logcat. Al terminar, deja el `minSdk` como estaba.
4. **Investiga.** Entra en la página de Jetpack de Android Developers y elige una biblioteca que no hayamos visto. Explica en tres líneas qué hace.

---

## 6. Autoevaluación

1. ¿Qué ocurre si una app con `minSdk = 24` llama a un método que apareció en la API 33 y se ejecuta en un móvil con API 26?
2. ¿Para qué sirven `Build.VERSION.SDK_INT` y `Build.VERSION_CODES`?
3. ¿Qué diferencia hay entre la Support Library y AndroidX? ¿Cómo distingues una de otra en un `import`?
4. ¿Qué indica la terminación *Compat* en el nombre de una clase, como `ContextCompat`?
5. ¿Qué es Jetpack? Nombra tres de sus bibliotecas y para qué sirven.
6. ¿En qué fichero se reúnen las versiones de las dependencias de un proyecto actual?

---

## 📚 Para saber más

- [¿Qué es el nivel de API?](https://developer.android.com/guide/topics/manifest/uses-sdk-element?hl=es-419#ApiLevels) · Elemento `uses-sdk` y niveles de API.
- [Android Jetpack](https://developer.android.com/jetpack?hl=es-419) · Página principal de Jetpack.
- [Descripción general de AndroidX](https://developer.android.com/jetpack/androidx?hl=es-419)
- [Versiones de las bibliotecas de AndroidX](https://developer.android.com/jetpack/androidx/versions?hl=es-419) · Lista de bibliotecas y sus versiones estables.
- [Migrar al catálogo de versiones](https://developer.android.com/build/migrate-to-catalogs?hl=es-419)
- [Requisitos de nivel de API objetivo de Google Play](https://support.google.com/googleplay/android-developer/answer/11926878?hl=es)
