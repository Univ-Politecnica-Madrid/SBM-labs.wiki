# Keil µVision vs VS Code + CMSIS Solution

Comparativa de las dos formas de trabajar con proyectos CMIS/CMSIS-Pack: el
IDE clásico **Keil µVision (MDK)** y **VS Code** con la extensión
**Arm CMSIS Solution**, apoyada en el **CMSIS-Toolbox** (`csolution`,
`cbuild`, `cpackget`).

## Diferencias básicas de arquitectura

| Aspecto | Keil µVision (MDK) | VS Code + CMSIS Solution |
|---|---|---|
| Tipo de herramienta | IDE monolítico integrado | Extensión sobre VS Code + herramientas de línea de comandos (CMSIS-Toolbox) |
| Sistema operativo | Solo Windows | Windows, Linux y macOS |
| Fichero de proyecto | `.uvprojx` (proyecto) + `.uvoptx` (opciones de sesión/IDE), XML binario/propietario | `.csolution.yml` (solución) + `.cproject.yml` (proyecto), YAML en texto plano |
| Ficheros generados en build | `.axf/.hex/.bin`, `.map`, carpetas `Objects/Listings` | Igual, más `*.cbuild.yml`, `*.cbuild-idx.yml`, `*.cbuild-run.yml` (metadatos de build/depuración generados) |
| Compilador por defecto | Arm Compiler (integrado, de pago salvo versión Community) | Agnóstico: Arm Compiler, GCC, IAR, LLVM/Clang, según lo que configures |
| Control de versiones | Poco amigable (XML/binario, difícil de diffear/mergear) | Amigable (YAML plano, diffs claros, apto para PRs) |
| Build por línea de comandos / CI | `UV4.exe -b` (solo Windows, requiere licencia de µVision) | `csolution`/`cbuild` (multiplataforma, sin depender del IDE) |
| Coste/licencia | µVision requiere licencia (excepto límites de la edición Community) | VS Code, la extensión y el CMSIS-Toolbox son gratuitos; el coste depende del compilador que elijas |
| Multi-proyecto | *Multi-project Workspace* (`.uvmwp`) | *Solution* (`.csolution.yml`) con varios `.cproject.yml` |

## Correspondencia de operaciones típicas

| Operación en Keil µVision | Equivalente en VS Code (CMSIS Solution) |
|---|---|
| **New µVision Project** (asistente de nuevo proyecto, elegir dispositivo) | Comando **Create Solution**: partir de un *Example*, una *Reference application*, una *Template*, o un `main.c` vacío |
| **Manage Run-Time Environment (RTE)** — activar/desactivar componentes | Panel **CMSIS → Software Components**, pestaña **Components** |
| **Pack Installer** (instalar/actualizar packs) | Panel **CMSIS → Software Components**, pestaña **Software packs** |
| **Add New Item to Group** → galería de plantillas (p. ej. "CMSIS-RTOS2 Thread") | Icono **"+" (Add new item)** sobre el target/grupo → lista de **user code templates** de los componentes activos |
| **Options for Target → Device** (elegir MCU) | Se fija en el `.csolution.yml` / al crear la solución; visible en **Manage Solution Target** (columna *Device*) |
| **Options for Target → Target** (reloj, layout de memoria) | Definido en el `.cproject.yml`/`.csolution.yml` (sección de memoria/linker), o heredado del *Device*/*Board* seleccionado |
| **Options for Target → C/C++** (defines, include paths, optimización) | Se edita en el `.cproject.yml` (`define:`, `add-path:`, `misc:`); el soporte gráfico en la extensión es parcial y depende de la versión |
| **Options for Target → Output** (generar .hex/.bin, nombre de salida) | `output-type:`/`output:` en el `.cproject.yml` |
| **Options for Target → Debug** (elegir sonda, protocolo, velocidad) | Panel **Manage Solution Target → Debug Adapter** + **Debug Interface** (Protocol, Clock, Telnet) |
| **Configuration Wizard** (vista gráfica de ficheros `RTE_Config.h`/similares) | Botón **Open Preview** en la esquina superior del editor, sobre ficheros con anotaciones de configuration wizard; **Show Source** para volver al texto |
| **Project window** (árbol de grupos y ficheros) | Árbol del panel **CMSIS** (Device, target, *Source Groups*, *Components*, *constructed-files*) |
| **Books** (icono de documentación de un componente) | Icono de libro junto a cada componente en **Software Components** |
| **Build / Rebuild** (F7 / botón martillo) | Botón/comando **Build solution** |
| **Download** (F8, programar Flash sin depurar) | Botón/comando **Load & Run application** |
| **Start/Stop Debug Session** (Ctrl+F5) | Botón/comando **Load & Debug application**, o la vista **Run and Debug** de VS Code con las configuraciones `launch`/`attach` generadas |
| **Batch Build / múltiples targets** | Selector de **Target Set** en **Manage Solution Target**, uno por target definido en `target-types:` |
| **`RTE_Components.h`** (macros de componentes activos) | Mismo fichero, generado igual dentro de `RTE/` |
