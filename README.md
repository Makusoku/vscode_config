# VS Code Minimalist Setup 🎨

Una configuración limpia, centrada y estética para Visual Studio Code, diseñada para eliminar distracciones y mejorar la experiencia visual. Basada en el estilo "Focus Mode" con efectos de desenfoque y bordes redondeados.

## ✨ Características

* **Interfaz Centrada:** La barra de actividad y navegación se mueven al centro para reducir el movimiento de los ojos.
* **Efecto "Focus Blur":** El editor se desenfoca automáticamente cuando abres la paleta de comandos, permitiéndote concentrarte en la búsqueda.
* **Estética Redondeada:** Bordes suaves en menús, terminal y widgets.
* **Minimalismo:** Eliminación de elementos innecesarios (flechas de navegación redundantes, barras de título saturadas).
* **Iconografía Premium:** Uso de iconos Fluent y JetBrains para una apariencia más moderna.

## 🛠️ Requisitos Previos

Para que esta configuración funcione, necesitas instalar las siguientes extensiones desde el Marketplace de VS Code:

1. **Custom CSS and JS Loader** (Esencial para aplicar los estilos visuales).
2. **GitHub Theme** (O el tema oscuro de tu preferencia).
3. **JetBrains Icon Theme** (Para iconos de archivos/carpetas).
4. **Fluent Icons** (Para los iconos de la interfaz del programa).

## 🚀 Instalación Paso a Paso

Sigue estos pasos para replicar la configuración:

### 1. Descargar Archivos

Clona este repositorio o descarga los archivos. Asegúrate de guardar la carpeta de estilos (ej. `vscode-custom`) en una ubicación segura de tu computadora donde **no la borres accidentalmente** (Documentos o tu carpeta de usuario).

### 2. Configurar VS Code

1. Abre tu archivo de configuración de usuario (`settings.json`) en VS Code.
2. Copia el contenido del archivo `settings.json` de este repositorio y pégalo en tu configuración.
3. **Importante:** Busca la línea que indica la ruta de los archivos CSS/JS y cámbiala por la ubicación real donde guardaste los archivos descargados en el paso 1.

### 3. Activar los Estilos

La extensión *Custom CSS and JS* no funciona automáticamente. Debes activarla manualmente:

1. Abre la paleta de comandos (`Ctrl + Shift + P` o `Cmd + Shift + P`).
2. Busca y ejecuta el comando: **"Reload Custom CSS and JS"**.
3. Reinicia VS Code cuando te lo pida.

## ⚠️ Notas Importantes

* **Aviso de "Instalación Corrupta":** Al reiniciar, VS Code te mostrará un aviso diciendo que la instalación está "corrupta". **Esto es normal** e inofensivo; ocurre porque estamos modificando los archivos internos de la interfaz. Simplemente haz clic en el engranaje del aviso y selecciona "No volver a mostrar".
* **Permisos (Mac/Linux):** Si estás en macOS o Linux, es posible que necesites dar permisos de escritura a la carpeta de instalación de VS Code para que el cargador de CSS funcione correctamente.

## 📂 Estructura del Repositorio

* `style.css` - Contiene todas las reglas visuales (bordes, colores, alineación).
* `script.js` - Contiene la lógica para el efecto de desenfoque (blur).
* `settings.json` - Configuración de referencia para activar las extensiones y ocultar elementos nativos.

---

*Créditos al tutorial original de nursandiid por la inspiración del flujo de trabajo.*