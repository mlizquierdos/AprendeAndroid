# Caso práctico: el Device Manager y el emulador

> **UT01 · Tecnologías para aplicaciones en dispositivos móviles** · Punto 2.5
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Acceder al **Device Manager** y crear un dispositivo virtual (AVD).
- Elegir el perfil de hardware y la imagen de sistema adecuados, y entender qué significa cada opción.
- Usar las opciones de un dispositivo: editar, duplicar, borrar datos, arranque en frío…
- Comprobar y activar la **aceleración de hardware** del emulador.

---

## 1. Emuladores y dispositivos virtuales

El **emulador de Android** (*Android Emulator*) simula un dispositivo Android en el ordenador. Permite probar las apps en muchas configuraciones distintas (tamaños de pantalla, versiones de Android, tipos de dispositivo) sin tener cada aparato físico.

Cada configuración se guarda como un **dispositivo virtual Android** o **AVD** (*Android Virtual Device*). Un AVD combina:

| Parte | Qué define | Ejemplo |
|---|---|---|
| **Perfil de hardware** | Tipo de dispositivo, tamaño y resolución de pantalla, densidad, botones, sensores | *Pixel 9*, *Medium Tablet*, *Wear OS Large Round* |
| **Imagen de sistema** | La versión de Android (nivel de API), la arquitectura del procesador (ABI) y si incluye servicios de Google | API 35, `x86_64`, *Google Play* |
| **Propiedades del AVD** | Nombre, orientación inicial, memoria RAM, almacenamiento, cámaras, aceleración gráfica | `Movil_API35`, vertical, 2 GB |

> 🔗 El **perfil de hardware** y el **nivel de API** de la imagen son los datos que determinan si una app se puede instalar (su `minSdk`) y qué recursos alternativos usará (densidad, tamaño, orientación). Por eso conviene probar en **varios** AVD.

---

## 2. Accediendo al Device Manager

Hay tres formas de abrirlo:

- Desde el icono **Device Manager** de la barra lateral derecha.
- Desde el menú **View → Tool Windows → Device Manager**.
- Desde el **selector de dispositivo** de la barra superior, con la opción **Device Manager**.

La ventana muestra dos grupos: los **dispositivos virtuales** (AVD) y los **dispositivos físicos** conectados.

---

## 3. Creación de un dispositivo

1. En el Device Manager, pulsa **+** y elige **Create Virtual Device**.
2. **Elige el perfil de hardware.** A la izquierda, la categoría: *Phone*, *Tablet*, *Wear OS*, *Desktop*, *TV*, *Automotive* o *XR*. A la derecha, el modelo, con su tamaño, resolución y densidad. Para empezar, elige un móvil *Pixel* reciente.
3. **Elige la imagen de sistema.** Fíjate en tres datos:
   - **Nivel de API**: debe ser igual o mayor que el `minSdk` de tu app. Conviene tener una imagen reciente y otra más antigua.
   - **Servicios**: las imágenes **Google Play** incluyen la tienda (no se puede tener acceso *root*); las **Google APIs** incluyen los servicios de Google sin la tienda; las **AOSP** no incluyen nada de Google.
   - **ABI**: usa `x86_64` en ordenadores con procesador Intel o AMD, y `arm64-v8a` en Mac con procesador Apple. Las de otra arquitectura funcionan mucho más lentas, o no funcionan.

   Si la imagen no está descargada, aparece un icono de descarga al lado.
4. **Revisa la configuración.** Ponle un **nombre** descriptivo (por ejemplo, `Pixel_API35`). En las opciones adicionales puedes cambiar la orientación inicial, la RAM, el almacenamiento interno, las cámaras (emulada, webcam del ordenador) y la **aceleración gráfica** (*Automatic*, *Hardware* o *Software*). Para empezar, deja los valores por defecto.
5. Pulsa **Finish**. El AVD aparece en el Device Manager.

> 💡 Cada AVD ocupa varios gigas en disco. En los ordenadores del aula, crea solo los que necesites y bórralos al terminar si te lo pide el profesorado.

---

## 4. Opciones sobre el dispositivo

Desde la fila de cada AVD en el Device Manager:

| Opción | Qué hace |
|---|---|
| **▶ Start** | Arranca el emulador. Por defecto se muestra **dentro de Android Studio**, en la ventana *Running Devices* |
| **■ Stop** | Apaga el emulador |
| **Edit** | Cambia la configuración del AVD (nombre, imagen, RAM, orientación…) |
| **Duplicate** | Crea una copia, útil para tener la misma configuración con otra versión de Android |
| **Wipe Data** | Borra todos los datos del AVD, como un restablecimiento de fábrica |
| **Cold Boot** | Arranca desde cero, sin usar la **instantánea** (*snapshot*) que guarda el emulador para arrancar rápido. Útil cuando el emulador se queda bloqueado |
| **Show on Disk** | Abre la carpeta donde se guardan los ficheros del AVD |
| **View Details** | Muestra todas las propiedades del AVD |
| **Delete** | Elimina el AVD y libera su espacio en disco |

### Controles del emulador en ejecución

Con el emulador en marcha, la barra de herramientas de *Running Devices* permite **girar** el dispositivo, cambiar el **volumen**, pulsar **Atrás**, **Inicio** y **Recientes**, hacer **capturas de pantalla** y abrir los **controles extendidos** (**⋯**). Desde estos se simulan la **ubicación GPS**, el estado de la **batería**, **llamadas y SMS**, los **sensores** o la **cámara**.

---

## 5. Activando la aceleración de hardware para el emulador

El emulador funciona mucho mejor si puede usar directamente el hardware del ordenador, en vez de simularlo todo por software. Hay dos tipos de aceleración:

- **Aceleración gráfica**: usa la **GPU** del ordenador para dibujar la pantalla. La opción *Automatic* del AVD la elige sola.
- **Aceleración de la máquina virtual**: usa las **extensiones de virtualización del procesador** para ejecutar el sistema mucho más rápido. **Es la que más influye** en la velocidad.

En la mayoría de equipos viene activada por defecto. Si el emulador va muy lento o no arranca, revisa esto:

### 5.1. Requisito: la virtualización en la BIOS/UEFI

El procesador debe tener extensiones de virtualización (**Intel VT-x** o **AMD-V/SVM**) y deben estar **activadas en la BIOS/UEFI** del ordenador. En muchos equipos vienen desactivadas de fábrica.

### 5.2. El hipervisor según el sistema operativo

| Sistema | Hipervisor | Cómo se activa |
|---|---|---|
| **Windows** | **Windows Hypervisor Platform (WHPX)**, el **recomendado** | **Activar o desactivar las características de Windows** → marcar **Plataforma del hipervisor de Windows** → reiniciar |
| **Windows** | **Android Emulator hypervisor driver (AEHD)**, alternativa para procesadores Intel o AMD | **SDK Manager → SDK Tools** → marcar *Android Emulator hypervisor driver* |
| **macOS** | **Hypervisor.Framework** | Incluido en el sistema, no hay que hacer nada |
| **Linux** | **KVM** | Instalar los paquetes de KVM de la distribución y añadir el usuario al grupo `kvm` |

> ⚠️ En tutoriales antiguos verás **Intel HAXM**. Está **obsoleto**: las versiones actuales del emulador ya no lo usan en Windows. Usa WHPX o AEHD.

### 5.3. Comprobar la aceleración

Desde un terminal, en la carpeta del SDK (su ruta aparece en el SDK Manager):

```
emulator/emulator -accel-check
```

En Windows: `emulator\emulator -accel-check`. Si todo está bien, el resultado termina indicando qué hipervisor está instalado y que se puede usar.

---

## 6. Práctica

1. **Móvil.** Crea un AVD de tipo **Phone** con una imagen **Google Play** reciente. Anota su perfil, resolución, densidad, nivel de API y ABI. Arráncalo y ejecuta en él un proyecto creado con **Empty Views Activity**.
2. **Tableta y versión antigua.** Crea un AVD de tipo **Tablet** y otro **Phone** con una imagen de API más antigua (pero mayor o igual que el `minSdk` del proyecto). Ejecuta la app en los dos. ¿Se ve igual?
3. **Opciones.** En uno de los AVD, prueba **Duplicate**, **Wipe Data** y **Cold Boot**. Explica con tus palabras la diferencia entre *Wipe Data* y *Cold Boot*.
4. **Controles extendidos.** Con el emulador en marcha, gira la pantalla, simula que la batería está al 5 % y cambia la ubicación GPS a tu ciudad.
5. **Aceleración.** Ejecuta `emulator -accel-check` y anota qué hipervisor usa tu ordenador.

---

## 7. Autoevaluación

1. ¿Qué es un AVD? ¿Qué tres partes lo forman?
2. ¿Qué diferencia hay entre una imagen *Google Play*, una *Google APIs* y una *AOSP*?
3. ¿Qué ABI elegirías en un PC con procesador Intel? ¿Y en un Mac con procesador Apple?
4. Tu app tiene `minSdk = 26`. ¿Podrías probarla en un AVD con API 24? ¿Por qué?
5. ¿Para qué sirve el arranque en frío (*Cold Boot*)?
6. ¿Qué dos tipos de aceleración usa el emulador? ¿Cuál influye más en su velocidad?
7. ¿Qué hipervisor se recomienda en Windows? ¿Qué requisito debe cumplir antes el ordenador?

---

## 📚 Para saber más

- [Crear y administrar dispositivos virtuales](https://developer.android.com/studio/run/managing-avds?hl=es-419)
- [Ejecutar apps en Android Emulator](https://developer.android.com/studio/run/emulator?hl=es-419)
- [Cómo configurar la aceleración de hardware para Android Emulator](https://developer.android.com/studio/run/emulator-acceleration?hl=es)
- [Iniciar el emulador desde la línea de comandos](https://developer.android.com/studio/run/emulator-commandline?hl=es-419)
- [Solucionar problemas conocidos de Android Emulator](https://developer.android.com/studio/run/emulator-troubleshooting?hl=es-419)
