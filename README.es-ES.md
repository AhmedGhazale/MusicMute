

# 🎧 MusicMute  
**Filtrado de música en tiempo real usando IA**

![cover](assets/cover.png)

MusicMute es una aplicación de escritorio ligera que realiza **filtrado de música en tiempo real** usando **IA**.  
Se ejecuta silenciosamente en la **bandea del sistema**, procesa transmisiones de audio en vivo y está diseñada para empaquetarse como un **ejecutable independiente** usando PyInstaller.

La aplicación está construida con **PyQt6**, **sounddevice** y **PyTorch + torchaudio**, con aceleración CUDA cuando está disponible.

---
## 🧠 Cómo funciona

1. El audio se captura desde un **dispositivo de entrada virtual** (VB-Cable).
2. El audio se almacena en búfer y se pasa al modelo de IA en bloques pequeños.
3. Solo se extrae la **salida de voces**.
4. El audio procesado se transmite a un **dispositivo de salida** seleccionado.
5. Las tareas pesadas (carga del modelo e inferencia) se ejecutan fuera del hilo de la interfaz de usuario.

---
## 🚀 Primeros pasos

Esta sección cubre las **maneras más rápidas de comenzar a usar MusicMute en Windows**, ya sea que prefieras un **ejecutable listo para usar** o ejecutar la aplicación **desde el código fuente**.


### 🪟 Windows

Antes de comenzar, asegúrate de tener: **VB-Audio Virtual Cable** instalado.

Descarga VB-Cable si no lo tienes:  
👉 https://vb-audio.com/Cable/
---

### 📦 Opción 1: Descargar aplicación precompilada (Recomendada)

Esta es la **manera más rápida** de comenzar.  
Puedes ir a la página de [Releases](https://github.com/AhmedGhazale/HaramMute/releases) o descargar la versión adecuada aquí:
* **versión para CPU** : [Aquí](https://drive.google.com/file/d/181IzkqJ5JZ43DNLj9uik6N5hjEUjwTtg/view?usp=sharing)
*  **versión para CUDA** : [Aquí](https://drive.google.com/file/d/10q4QrfysxY_IyCx8zr0Z3iHJuDUUVEj6/view?usp=sharing)
### 🧪 Opción 2: Ejecutar desde el código fuente (Desarrolladores / Usuarios avanzados)
Elige esta opción si deseas:
* Modificar el código
* Experimentar con parámetros de audio
* Crear tu propio ejecutable

#### 1️⃣ Clonar el repositorio
```bash
git clone https://github.com/AhmedGhazale/MusicMute
cd MusicMute
```
#### 2️⃣ Crear un entorno virtual (Opcional)
```bash
python -m venv .venv
.venv\Scripts\activate
```

#### 3️⃣ Instalar dependencias
* instala PyTorch (consulta https://pytorch.org/)
* luego instala los demás requisitos:
```bash
pip install -r requirements.txt
```
#### 4️⃣ Ejecutar la aplicación
Ejecuta siempre la aplicación como un módulo:
```bash
python -m app.main
```

#### 🛠 Opcional: Crear tu propio ejecutable

Si deseas empaquetar la aplicación tú mismo:
```bash
pyinstaller build.spec
```
El ejecutable se creará en: $root/dist/MusicMute.exe

---   
## ▶️ Cómo ejecutar MusicMute

MusicMute está diseñado para ejecutarse silenciosamente en segundo plano como una **aplicación de bandea del sistema** mientras procesa el audio en tiempo real.

---

### 1️⃣ Iniciar la aplicación

- Inicia la aplicación ejecutando **MusicMute.exe** (versión precompilada)  
  **o**
- Desde el código fuente:
  ```bash
  python -m app.main
Al iniciar, aparecerá la ventana y la aplicación también colocará un icono en la bandea del sistema.

### 2️⃣ Esperar a que se cargue el modelo
La IA se carga automáticamente en segundo plano.
En la primera ejecución, es posible que el modelo necesite descargarse y almacenarse en caché.
Durante este tiempo:
* Los registros mostrarán el estado de carga del modelo
* El botón Iniciar servicio está deshabilitado

Una vez que el modelo esté listo, el botón Iniciar servicio quedará habilitado.

### 3️⃣ Seleccionar un dispositivo de salida
Selecciona el dispositivo de audio de salida deseado desde el menú desplegable.
El dispositivo de entrada es fijo y debe configurarse externamente (por ejemplo, VB-Cable).

### 4️⃣ Establecer VB-Cable como dispositivo de salida del sistema (Windows)

Antes de iniciar el servicio, debes configurar el **audio del sistema de Windows** para enrutar el sonido a través de VB-Cable:

1. Haz clic derecho en el **icono de altavoz** en la barra de tareas de Windows
2. Abre la **configuración de sonido**
3. Bajo **Salida**, selecciona: **CABLE Input (VB-Audio Virtual Cable)**

Este paso asegura que todo el audio del sistema se enrute a MusicMute a través del cable virtual y pueda ser procesado por el modelo de IA.

> ⚠️ Si se omite este paso, MusicMute no recibirá ningún audio para procesar.
### 5️⃣ Ajustar parámetros de audio (Opcional)
Puedes ajustar los siguientes parámetros antes de iniciar el servicio:
* Block Size – Controla la latencia frente a la estabilidad.
* Max Buffer Size – Controla el contexto temporal.
* Back Offset – Compensa la anticipación del modelo.

Se recomiendan los valores predeterminados para la mayoría de los sistemas.

### 6️⃣ Comprender las métricas de rendimiento
La interfaz muestra información de rendimiento en tiempo real para ayudarte a evaluar la estabilidad del sistema:
* **Processing Time (ms)**: Tiempo que tarda el modelo Demucs en procesar un bloque de audio.

* **Block Time (ms)**: Duración del bloque de audio actual, calculada como:
```
Block Time = Block Size / Sample Rate × 1000
```
* **Real-Time Factor (RTF)**: Indica si el procesamiento puede mantenerse al ritmo del audio en vivo:

```
RTF = Processing Time / Block Time
```
| Valor de RTF | Significado |
|----------|---------|
| `< 0.7` | Seguro |
| `0.7 – 0.9` | Límite crítico |
| `≥ 1.0` | Caídas de audio |

**IMPORTANTE** : Si el RTF alcanza o supera 1.0, aumenta el tamaño del bloque o reduce la carga del sistema.
### 7️⃣ Iniciar el servicio
Haz clic en Iniciar servicio para comenzar el procesamiento de audio en tiempo real.
La aplicación comenzará a capturar audio, procesarlo con IA y transmitir el resultado al dispositivo de salida.
Las métricas de rendimiento (tiempo de procesamiento, tiempo del bloque, RTF) se actualizan en vivo en la interfaz.

### 8️⃣ Ejecutar en segundo plano
Cerrar la ventana minimizará la aplicación a la bandea del sistema
El servicio continúa ejecutándose hasta que lo detengas o salgas de la aplicación desde el menú de la bandea

### 9️⃣ Detener o salir
Haz clic en Detener servicio para finalizar el procesamiento de audio
Usa el menú de la bandea del sistema para salir de la aplicación por completo

---
## ❗ Solución de problemas

### 🔇 Sin salida de audio
- Asegúrate de que se haya seleccionado el **dispositivo de salida** correcto
- Verifica que el **dispositivo de entrada** (por ejemplo, VB-Cable) esté configurado correctamente a nivel del sistema
- Asegúrate de que el servicio esté iniciado y de que la carga del modelo haya finalizado

---

### 🎧 Fallos o caídas de audio
- Revisa el **Real-Time Factor (RTF)**  
  - Si `RTF ≥ 1.0`, el sistema no puede mantenerse al ritmo en tiempo real
- Aumenta el **Block Size**
- Reduce la carga de la GPU cerrando otras aplicaciones
- Asegúrate de que se esté usando CUDA si está disponible

---

### 🧲 La aplicación se cierra al cerrar la ventana
- Este es el comportamiento esperado  
- La aplicación se minimiza en la **bandea del sistema**
- Revisa el área de la bandea para ver el icono de la aplicación

---

### 🐌 Alta latencia
- Reduce el **Block Size** (si el RTF lo permite)
- Reduce el **Back Offset**
- Asegúrate de que la tasa de muestreo de audio coincida con la configuración del sistema

---

### 🚫 El botón Iniciar servicio está deshabilitado
- El modelo aún se está cargando
- En la primera ejecución, es posible que el modelo se esté descargando
- Espera hasta que el registro indique que el modelo está listo

---

### 🧠 La carga del modelo tarda mucho tiempo
- La descarga del modelo por primera vez puede tardar varios minutos
- Los pesos del modelo se almacenan en caché localmente después de la primera ejecución
- Los lanzamientos posteriores deberían cargarse mucho más rápido
