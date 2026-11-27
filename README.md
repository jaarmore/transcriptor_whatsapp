# 🎙️ Transcriptor Automático de Audios de WhatsApp

Herramienta local y gratuita en Python para transcribir lotes de audios de WhatsApp (`.ogg`, `.opus`, `.mp3`, `.m4a`, `.wav`) a texto con alta precisión en español, optimizada para funcionar con fluidez en equipos de **4 GB a 6 GB de memoria RAM** usando **Faster-Whisper**.

* **100% Privado:** Todo se procesa localmente en tu computador; los audios nunca salen a servidores externos.
* **Ligero y Rápido:** Configurado en modo de bajo consumo de memoria (`int8` + modelo `small`) para evitar bloqueos en Windows.
* **Automático:** Genera un archivo `.txt` individual por cada audio y mueve los archivos ya procesados para no repetirlos.

---

## 📋 Requisitos Previos (Solo se hace una vez)

### En Windows 10 / 11:
1. Descarga Python desde la página oficial: [python.org/downloads](https://python.org) *(Se recomienda Python 3.12 o 3.13)*.
2. Ejecuta el instalador. **⚠️ PASO CRÍTICO:** En la primera pantalla, marca la casilla inferior que dice **"Add python.exe to PATH"** antes de hacer clic en *Install Now*.
3. Completa la instalación.

### En Ubuntu / Lubuntu / Linux:
Abre una terminal y ejecuta:
```bash
sudo apt update && sudo apt install -y python3-venv python3-pip
```

---

## ⚙️ Instalación del Proyecto (Solo se hace una vez)

1. Descarga este repositorio (botón verde **Code > Download ZIP** y descomprímelo en tu Escritorio) o clónalo con Git.
2. Abre una terminal dentro de la carpeta principal del proyecto (`transcriptor_whatsapp`):
   * **En Windows:** Abre la carpeta, haz clic en la barra de direcciones superior, escribe `cmd` y presiona **Enter**.
   * **En Linux:** Haz clic derecho dentro de la carpeta y selecciona **Abrir terminal aquí**.

3. Ejecuta los siguientes comandos uno por uno según tu sistema operativo:

#### Si usas Windows:
```cmd
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

#### Si usas Linux:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
*(Sabrás que funcionó correctamente cuando veas `(venv)` al inicio de la línea en tu terminal).*

---

## 🚀 Cómo usar el Transcriptor diariamente

1. **Recomendación para equipos con 4 GB de RAM:** Cierra pestañas pesadas del navegador antes de transcribir lotes grandes de audios para dejar memoria libre.
2. **Descarga tus audios:** Desde WhatsApp Web, descarga los mensajes de voz y guárdalos dentro de la carpeta **`audios_entrada`**.
3. **Ejecuta el programa:**
   * **En Windows (Fácil):** Haz doble clic sobre el archivo **`EJECUTAR_WINDOWS.bat`**.
   * **En Windows o Linux (Por terminal):** Con el entorno `(venv)` activo, ejecuta:
     ```bash
     python transcribir.py
     ```
4. **Recoge tus textos:**
   * Ve a la carpeta **`transcripciones_salida`**. Allí encontrarás un archivo `.txt` con el mismo nombre de cada audio.
   * Los audios ya procesados se moverán automáticamente a `audios_entrada/procesados` para mantener el orden.

> **Nota sobre la primera ejecución:** La primera vez que ejecutes el programa, descargará automáticamente el modelo neuronal (~460 MB). Esto tardará un par de minutos según tu conexión. A partir de la segunda vez, funcionará **sin internet** y al instante.

---

## 🛠️ Solución a problemas comunes

* **Error `'python' no se reconoce como un comando interno o externo` (Windows):**
  Ocurre si olvidaste marcar *"Add python.exe to PATH"* al instalar Python. Vuelve a ejecutar el instalador de Python, elige *Modify*, avanza con *Next* y marca la casilla **"Add Python to environment variables"**.
* **Ajustar precisión según la RAM de tu PC:**
  Por defecto el script usa el modelo `"small"` (ideal para 4 GB de RAM). Si tu equipo tiene **6 GB u 8 GB de RAM** y deseas mayor precisión en términos complejos, abre `transcribir.py` con el Bloc de notas, cambia `MODELO = "small"` por `MODELO = "medium"` y guarda los cambios.

---

## 👤 Autor y Contacto

* **Autor:** Smith Brown
* **Correo de contacto:** [smithbrown@gmail.com](mailto:smithbrown@gmail.com)

## 📄 Licencia

Este proyecto está bajo la **Licencia MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.