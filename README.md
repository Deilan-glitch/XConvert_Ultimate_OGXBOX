# XConvert_Ultimate_OGXBOX 🎮

**La navaja suiza definitiva para la optimización, conversión masiva y preservación de juegos de la Xbox Original.**

![Versión](https://img.shields.io/badge/Versi%C3%B3n-2.2.0-52B043?style=flat-square)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows%20x64-0078D6?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.10%2B-F2C800?style=flat-square)

**Desarrollado por:** [Deilan-glitch](https://github.com/Deilan-glitch)

---

## 📝 Descripción

**XConvert_Ultimate_OGXBOX** es una aplicación de escritorio con interfaz gráfica moderna (**CustomTkinter**) diseñada para automatizar por completo el flujo de trabajo con copias de seguridad de la Xbox Clásica. Integra dentro de un solo pipeline inteligente el poder de **tres motores de referencia de la *scene***: **XGDTool**, **extract-xiso** y **chdman**.

Está pensada tanto para usuarios de **hardware real** (discos duros FATX, CerBIOS, dashboards clásicos) como para entusiastas de la **emulación moderna** (**Xemu** y **xbased**), permitiendo limpiar imágenes, comprimir colecciones enteras y convertir entre formatos de forma masiva, segura y sin redundancias.

---

## 🆕 Novedades de la v2.2.0

* **Motor Triple con soporte completo para CHD (`chdman.exe`):** Compresión optimizada a `.chd` para el emulador **xbased**, con *Auto-Scrubbing* previo para ISOs Redump, verificación automática de integridad (`chdman verify`) y extracción desde `.chd` hacia cualquier otro formato.
* **Nueva interfaz estética Original Xbox (2001):** Rediseño completo en **CustomTkinter** con paleta negro/verde neón/dorado, barra de progreso en tiempo real y consola de log integrada.
* **Trasplante de metadatos XBE para CCI + Attacher:** Inyección automática del título original del juego (80 bytes del certificado XBE) y opción para trasplantar la textura/ícono `$$XTIMAGE` al *Attacher*.
* **Escaneo recursivo de imágenes:** Nuevo botón `+ Escanear Carpeta (ISO/XISO/CHD)` para cargar bibliotecas completas con subcarpetas evitando duplicados.

---

## ✨ Características Principales

* **🔄 Pipeline Inteligente de Motor Triple:** Normaliza automáticamente cualquier formato de entrada (**ISO estándar Redump**, **XISO**, **carpeta HDD Ready**, **CCI** o **CHD**) y enruta cada fase al motor óptimo (`XGDTool`, `extract-xiso` o `chdman`) en segundo plano y sin abrir ventanas de consola.
* **💿 Soporte Completo para CHD (`xbased`):**
  * **Compresión a CHD:** Convierte cualquier formato a `.chd` mediante `chdman createdvd`, aplicando **Auto-Scrubbing previo** si el origen es una ISO Redump con *padding* para evitar archivos inflados.
  * **Verificación de Integridad Automática:** Tras crear cada `.chd`, ejecuta `chdman verify` automáticamente; si detecta cualquier error de integridad, descarta el archivo corrupto en lugar de dejarlo en tu carpeta destino.
  * **Entrada desde CHD:** Extrae imágenes `.chd` (`extractdvd` con respaldo automático en `extractcd`) para convertirlas de vuelta a `XISO`, `CCI` o `HDD Ready`.
* **🔍 Escáner Hexadecimal en Tiempo Real:** Al cargar una imagen `.iso`, inspecciona el *Sector 32* (Offset `0x10000`) buscando la firma `MICROSOFT*XBOX*MEDIA` para diferenciar automáticamente entre un volcado Redump completo (`[STD_ISO]`) y una imagen optimizada (`[XISO]`).
* **📂 Escaneo Recursivo de Colecciones:** Recorre directorios completos con subcarpetas para cargar archivos `.iso`, `.xiso` y `.chd` de golpe, además del escáner de carpetas de juegos (`CCI` y `HDD Ready`).
* **🧬 Trasplante Quirúrgico de Metadatos XBE (CCI + Attacher):**
  * **Título Original:** Extrae el título real desde el certificado del `default.xbe` original y lo inyecta en el *Attacher* generado por XGDTool.
  * **Textura / Ícono `$$XTIMAGE` (Opcional):** Trasplanta la sección `$$XTIMAGE` del juego original al *Attacher* para mostrar el ícono correcto en los dashboards de la Xbox Original.
* **🧼 Auto-Scrubbing y Forzar Rewrite:** Elimina particiones de video redundantes y sectores basura (*padding*) de imágenes Redump. La opción **Forzar Rewrite** permite reconstruir imágenes `XISO` existentes desde cero etiquetándolas como `[Rewrite]`.
* **🛑 Filtro Anti-Redundancia Visual:** Al cambiar el formato de salida, la lista resalta en **rojo** los títulos que ya coinciden con el formato destino y los omite automáticamente al iniciar el proceso.
* **🏷️ Sanitización FATX Segura y Anti-Colisiones:** Normaliza caracteres especiales/acentos, evita nombres reservados de Windows/MS-DOS (`CON`, `PRN`, `AUX`, `NUL`, etc.), añade sufijos automáticos (`_XT_1`, `_XT_2`...) si ya existe un destino y respeta estrictamente el límite de **42 caracteres de FATX** para salidas de consola (permitiendo hasta 180 caracteres en PC para **CHD**).
* **🟢 Interfaz Estética Original Xbox (2001):** Diseño en **CustomTkinter** con barra de progreso en tiempo real, consola de log con marcas de tiempo y guardado automático de configuración (`config_local_v2.json`).

---

## 🗂 Formatos de Salida Soportados

1. **Extraer a HDD Ready:** Extrae los archivos del juego listos para consolas con softmod/chip y dashboards tradicionales, nombrando la carpeta con el título interno del `default.xbe` dentro del límite FATX.
2. **Comprimir a CCI + Attacher (CerBIOS):** Comprime el juego en formato `.cci`, genera su `default.xbe` *attacher* y trasplanta el título e ícono (`$$XTIMAGE`) desde el XBE original.
3. **Crear imagen XISO (Xemu / PC):** Genera imágenes `.iso` limpias y optimizadas con estructura de sectores LBA lista para emuladores como **Xemu**.
4. **Comprimir a CHD (xbased):** Genera archivos `.chd` comprimidos, optimizados (con *scrubbing* automático si el origen es Redump) y verificados con `chdman verify`, ideales para el emulador **xbased**.

---

## 📥 Instalación y Uso (Versión Compilada — Plug & Play)

La versión compilada para Windows se distribuye como paquete portátil **Todo en Uno**, con los tres motores ya incluidos:

1. **Descarga** `XConvert_Ultimate_v2.2.0.zip` desde la sección de [**Releases**](../../releases) de este repositorio.
2. **Extrae** todo el contenido del `.zip` en una carpeta de tu PC *(es importante mantener la carpeta `_internal` siempre junto al `.exe`)*:
   ```text
   📁 XConvert_Ultimate_v2.2.0/
   ├── 📁 _internal/                       (Librerías de Python y CustomTkinter)
   ├── 🚀 XConvert_Ultimate_v2.2.0.exe     (Aplicación principal)
   ├── 🛠️ XGDTool-v1.0.0-win-x64-CLI.exe   (Motor CCI / Attacher)
   ├── 🛠️ extract-xiso.exe                 (Motor FATX / XISO / Scrubbing)
   └── 🛠️ chdman.exe                       (Motor CHD)
   ```
3. **Ejecuta `XConvert_Ultimate_v2.2.0.exe`**. Los tres motores se enlazarán automáticamente al iniciar.
4. **Carga tus juegos:** Añade imágenes individuales, escanea una carpeta completa de imágenes (`ISO/XISO/CHD`) o carga carpetas de juegos (`CCI/HDD`).
5. **Elige el formato de salida y la carpeta destino**, y presiona **Iniciar Pipeline**.

> **Nota sobre Windows SmartScreen:** Al ser un proyecto gratuito de código abierto sin certificado comercial de firma digital, Windows 11 puede mostrar la pantalla azul *"Windows protegió su PC"* la primera vez que lo abras. Haz clic en **Más información → Ejecutar de todas formas**. No requiere permisos de Administrador para uso normal (solo ejecútalo como Administrador si escribes directamente en una unidad montada con permisos restringidos, como FATXplorer).

---

## 🐍 Ejecución desde Código Fuente (Python)

Si prefieres ejecutar el código directamente con Python (3.10 o superior):

1. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. Coloca `XGDTool-v1.0.0-win-x64-CLI.exe`, `extract-xiso.exe` y `chdman.exe` en la misma carpeta (o selecciónalos manualmente con el botón **Examinar** dentro de la app).
3. Ejecuta el script:
   ```bash
   python "XConvert_Ultimate v2.2.0.py"
   ```

---

## 🛠️ Compilación para Desarrolladores (PyInstaller)

Si modificas el código fuente y quieres generar tu propia compilación para Windows:

1. Instala PyInstaller y CustomTkinter:
   ```bash
   pip install customtkinter pyinstaller
   ```
2. En la carpeta donde están `XConvert_Ultimate v2.2.0.py` e `icono.ico`, ejecuta:
   ```bash
   pyinstaller --noconfirm --onedir --windowed --icon="icono.ico" --name="XConvert_Ultimate_v2.2.0" --collect-all customtkinter "XConvert_Ultimate v2.2.0.py"
   ```
3. El resultado quedará en `dist/XConvert_Ultimate_v2.2.0/`. Coloca ahí los tres motores externos (`XGDTool`, `extract-xiso.exe` y `chdman.exe`) para tener el paquete completo listo para distribuir.

---

## 📜 Créditos y Agradecimientos

**XConvert_Ultimate_OGXBOX** actúa como interfaz gráfica y orquestador de automatización. Todo el mérito de los motores de compresión, extracción y verificación pertenece a sus autores originales:

* **wiredopposite:** Por el desarrollo de [XGDTool](https://github.com/wiredopposite/XGDTool) (formato CCI y Attacher).
* **XboxDev Team:** Por mantener el estándar [extract-xiso](https://github.com/XboxDev/extract-xiso).
* **MAME Dev Team:** Por la herramienta [chdman](https://github.com/mamedev/mame).
* A toda la comunidad de **OGXbox**, así como a los desarrolladores de **CerBIOS**, **Xemu** y **xbased**, por mantener viva la preservación de la Xbox Original.

<img width="860" height="960" alt="ui_ogxbox_preview" src="https://github.com/user-attachments/assets/e48608b4-cbb9-4b13-a6cc-70bb3e40c04c" />
