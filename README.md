# 🦙 Ollama Manager

¡Una interfaz web premium, ultra-rápida, responsive y **100% local** diseñada para controlar, monitorizar e interactuar con tus servidores **Ollama** de forma integrada!

**Ollama Manager** está construida sobre un diseño sofisticado de **panel lateral de navegación (Sidebar-Layout)** inspirado en interfaces de desarrollo modernas. Compuesta por un **único archivo HTML autónomo**, no requiere servidores intermedios, dependencias ni configuraciones complejas. El navegador web interactúa directamente con la API local de tu servidor Ollama.

---

## 🎯 ¿Para qué sirve?

**Ollama Manager** te proporciona un control absoluto sobre tu entorno de Inteligencia Artificial local. Sirve para:
* **Administrar Servidores:** Añadir, editar y alternar entre múltiples servidores Ollama directamente desde la barra lateral.
* **Monitorizar Recursos (VRAM):** Conocer en tiempo real qué modelos están cargados en tu tarjeta gráfica y cuánta memoria consumen, pudiendo liberar RAM/VRAM con un clic.
* **Interactuar en el Playground:** Chatear con streaming fluido, inyectar roles de sistema personalizados, revisar historiales y exportar tus conversaciones.
* **Descargar e Importar:** Instalar modelos oficiales de Ollama, descargar variantes GGUF directamente desde Hugging Face, crear modelos mediante `Modelfile` o subir archivos `.gguf` locales.
* **Laboratorio de Pruebas:** Ejecutar benchmarks y comparativas en paralelo, generar embeddings vectoriales o realizar completions rápidas con parámetros JSON.

---

## 🛡️ Privacidad Absoluta: Todo se queda en tu PC

> [!IMPORTANT]
> **Tus datos te pertenecen.** Ollama Manager funciona sin intermediarios en la nube ni telemetría. 

* **Ejecución 100% Cliente (Browser-Only):** Toda la lógica corre en tu propio navegador web, sin conectarse a servidores externos.
* **Conexión Directa y Segura:** Las llamadas de red viajan de tu navegador directamente al puerto de Ollama (`http://localhost:11434` o la dirección IP de tu red local).
* **Persistencia Local y Migrable:** El historial de chats, los perfiles de roles y tu lista de servidores se guardan en el `localStorage` de tu navegador de manera encriptada y privada. Puedes exportar e importar esta base de datos en un solo archivo `.json` cuando quieras.

---

## ✨ Características Principales y Apartados

Ollama Manager organiza sus herramientas a través de secciones bien delimitadas. A continuación se describe cada pestaña junto con su respectiva captura de pantalla:

### 1. 📊 Dashboard (Cuadro de Mando)
* Estado de conexión en tiempo real (indicador verde/rojo) y versión del servidor Ollama.
* Métricas clave: Cantidad de modelos instalados, modelos cargados en RAM/VRAM, almacenamiento total en disco y chats locales guardados.
* **Modelos Activos:** Tabla en tiempo real que monitoriza qué modelos están consumiendo recursos de tu GPU (VRAM), indicando el volumen en bytes, el número de parámetros, el tiempo de expiración y un botón de **Parado Forzado (⏹)** para liberar memoria de inmediato.
* Botón de refresco manual y enlaces de acceso rápido a herramientas comunes.

![Apartado Dashboard](./assets/dashboard.png)

---

### 2. 📦 Gestión de Modelos Instalados
* Tabla detallada con todos los LLMs instalados en tu servidor local.
* Muestra información clave: Nombre oficial del modelo, tamaño en disco duro, número de parámetros, nivel de cuantización (ej: `Q4_K_M`) y fecha de modificación.
* Acciones de control:
  * 💬 **Chat:** Iniciar una conversación instantánea cargando el modelo.
  * 🔄 **Actualizar:** Descarga la versión más reciente del modelo del repositorio oficial (*repull*).
  * 🗑 **Eliminar:** Borra el modelo de tu servidor local con confirmación modal segura.
* **Actualizar Todos:** Proceso automatizado y secuencial que recorre toda tu biblioteca, descarga las actualizaciones pendientes y muestra una tarjeta con el resumen final de éxitos y fallos.

![Apartado Modelos](./assets/modelos.png)

---

### 3. 📥 Hub de Instalaciones e Importación
* **Desde Ollama:** Descarga directa por nombre desde la biblioteca oficial.
* **Cola de Descargas:** Añade múltiples modelos separados por comas y procésalos en cola. Un gestor secuencial irá descargando cada uno indicando si está pendiente, descargando, completado o fallido.
* **Hugging Face GGUF:** Conéctate directamente al repositorio de Hugging Face ingresando su ID (ej. `TheBloke/Llama-2-7B-Chat-GGUF`) para listar y descargar los archivos GGUF disponibles.
* **Crear desde Modelfile:** Escribe tu propio archivo de configuración (`FROM`, `SYSTEM`, `PARAMETER`) y crea una variante personalizada en segundos.
* **Cargar GGUF desde tu PC:** Selecciona un archivo `.gguf` de tu disco local; la web calculará su SHA256 de forma segura, subirá el blob y creará tu modelo local automáticamente.

![Apartado Instalar](./assets/instalar.png)

---

### 4. 💬 Playground de Chat (Streaming)
* Interfaz de conversación fluida con streaming en tiempo real (respuesta letra por letra).
* Selector dinámico de **Modelo** y de **Rol de Sistema** (Personajes).
* Historial interactivo: Guarda tus chats en el disco local (`localStorage`), abre el panel de historial para restaurar sesiones pasadas con su modelo y rol asignado, limpia la pantalla o borra el registro completo.
* Estadísticas de generación detalladas al finalizar cada respuesta: Duración exacta en segundos/milisegundos y tokens totales procesados.
* Exportación directa a archivos **`.md` (Markdown)** para almacenar tus notas o compartirlas fácilmente.

![Apartado Chat](./assets/chat.png)

---

### 5. 🎭 Administración de Roles (CRUD)
* Diseña asistentes especializados adaptados a tus tareas habituales (ej: *Tutor de Programación, Editor Creativo, Traductor Técnico*).
* Permite crear, editar (✏️) y eliminar (🗑) roles mediante modales interactivos integrados.
* Cada rol permite configurar un **System Prompt** único que guiará y condicionará las respuestas del modelo en el Chat.

![Apartado Roles](./assets/roles.png)

---

### 6. ⚖️ Comparador Lado a Lado
* Selecciona dos o más modelos mediante casillas de verificación.
* Envía un prompt unificado para que se ejecute de manera secuencial y paralela en cada uno.
* Permite comparar las respuestas de forma visual lado a lado, mostrando además los tiempos de generación de cada modelo para evaluar su velocidad y precisión.

![Apartado Comparador de Modelos](./assets/comparador%20de%20modelos.png)

---

### 7. 🔧 Herramientas Avanzadas
* **Copiar Modelo:** Duplica modelos localmente con un alias distinto sin ocupar el doble de espacio (copia ligera por referencia).
* **Subir a Registro:** Sube tus modelos creados a ollama.com u otros servidores seguros.
* **Embeddings:** Vectorizador de texto en tiempo real. Ingresa cualquier fragmento de texto y obtén el vector numérico correspondiente de forma visual.
* **Completion Rápido:** Genera respuestas a prompts directos sin guardar historial ni contexto, permitiendo ajustar parámetros mediante configuraciones JSON.

![Apartado Herramientas](./assets/herramientas.png)

---

### 8. ⚙️ Ajustes y Backups
* **Apariencia:** Alterna entre el tema visual oscuro (por defecto) y el tema claro.
* **Copias de Seguridad (Backup):** Exporta e importa tu base de datos (servidores, roles, chats guardados y tema) en un único archivo `.json` de forma rápida para migrar o hacer copias de seguridad entre navegadores o dispositivos.
* **Atajos de teclado:** Panel de referencia con combinaciones rápidas para manejar la web sin tocar el ratón.

![Apartado Ajustes](./assets/ajustes.png)

---

## 📱 Diseño Sidebar y Adaptación Responsive

Ollama Manager cuenta con una maquetación líquida y adaptativa:
* **Sidebar Layout:** Menú lateral fijo de 250px para una navegación cómoda e intuitiva en ordenadores.
* **Modo Responsive (< 768px):** Al abrir la web en móviles o tablets, el sidebar se transforma en una cabecera superior compacta y horizontal, se ocultan los datos redundantes y las secciones principales ocupan el 100% de la pantalla para evitar scroll horizontal innecesario.
* Los botones y formularios se reorganizan de manera vertical en pantallas muy pequeñas (< 480px) para facilitar la pulsación táctil.

---

## 🚀 Cómo Empezar a Usarlo

### Paso 1: Habilitar CORS en tu servidor Ollama
Es indispensable configurar Ollama para permitir conexiones locales desde el navegador antes de abrir la aplicación:

* **En Windows:**
  1. Cierra Ollama desde el icono al lado del reloj.
  2. Abre PowerShell y escribe:
     ```powershell
     [Environment]::SetEnvironmentVariable("OLLAMA_ORIGINS", "*", "User")
     ```
  3. Ejecuta de nuevo Ollama desde el menú Inicio.

* **En macOS:**
  Abre la consola y ejecuta:
  ```bash
  launchctl setenv OLLAMA_ORIGINS "*"
  ```
  Reinicia la aplicación Ollama.

* **En Linux (Systemd):**
  1. Edita el servicio: `sudo systemctl edit ollama.service`
  2. Bajo la sección `[Service]`, añade:
     ```ini
     Environment="OLLAMA_ORIGINS=*"
     ```
  3. Recarga y reinicia:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl restart ollama
     ```

### Paso 2: Lanzar la Interfaz
1. Abre tu carpeta `ollama-manager`.
2. Haz doble clic en `ollama-manager.html` para abrirlo en cualquier navegador moderno.
3. El panel se conectará automáticamente a tu servidor. Puedes pulsar en **＋ Añadir servidor** en la barra lateral para configurar URLs externas o remotas.

---

## ⌨️ Atajos de Teclado Globales

| Atajo | Acción |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Ir a **Dashboard** |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Ir a **Modelos** |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Ir a **Instalar** |
| <kbd>Ctrl</kbd> + <kbd>4</kbd> | Ir a **Chat** |
| <kbd>Ctrl</kbd> + <kbd>5</kbd> | Ir a **Roles** |
| <kbd>Ctrl</kbd> + <kbd>6</kbd> | Ir a **Herramientas** |
| <kbd>Ctrl</kbd> + <kbd>7</kbd> | Ir a **Ajustes** |
| <kbd>Ctrl</kbd> + <kbd>8</kbd> | Ir a **Ayuda** |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Enviar mensaje en el **Chat** |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>T</kbd> | Alternar **Tema Claro / Oscuro** |
| <kbd>Esc</kbd> | Cerrar cualquier ventana modal abierta |

---

## 📄 Licencia

Este proyecto está distribuido bajo la licencia **MIT**. Consulta el archivo [LICENSE](file:///C:/Users/jonat/Downloads/antigravity/ollama-manager/LICENSE) para conocer el texto completo. Puedes clonar, modificar, distribuir y usar este proyecto comercialmente de forma libre y gratuita.
