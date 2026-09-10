# Configurar el depurador en VS Code (CMSIS Solution)

En Keil µVision esto se hace desde **Options for Target → Debug**. En VS Code,
la extensión **Arm CMSIS Solution** agrupa toda la configuración de build +
debug de un target en la vista **Manage Solution Target**.

## Cómo abrirla

1. Panel **CMSIS** en la barra lateral de VS Code, con el `.csolution.yml`
   cargado.
2. Icono **"Manage Solution Target"** en la barra de herramientas del panel
   (o desde el `.csolution.yml` abierto, enlace **Edit csolution.yml** /
   comando equivalente).

## Qué configura cada sección

### Target Type / Target Set

Tabla superior con una fila por **target** definido en el `.csolution.yml`
(`Target Type`), el **Target Set** activo (conjunto de proyectos, imágenes y
adaptador de depuración guardado para ese target — puede haber varios Target
Sets por target, p. ej. uno para hardware real y otro para un modelo/FVP), y
de forma informativa el **Board** y **Device** resueltos para ese target.
Selecciona con el radio-button el target sobre el que quieres trabajar.

### Projects and Images for Target `<nombre>`

- **Projects**: proyectos (`*.cproject.yml`) de la solución que se incluyen
  al compilar/cargar ese target. Márcalos con la casilla.
- **Build Type**: variante de compilación a usar para ese proyecto en este
  target (p. ej. `Debug`/`Release`), si la solución define varias mediante
  `build-types:`.
- **Load Settings**: qué se transfiere al dispositivo al lanzar depuración —
  típicamente `image+symbols` (programa la Flash y carga símbolos para
  depurar), solo símbolos (adjuntar sin reprogramar) o ninguno.
- **Images**: fila para añadir binarios adicionales a cargar junto con el
  proyecto (útil en sistemas multi-core, o para cargar un binario externo
  además del que compila la solución).
- El enlace **Edit cproject.yml** abre el fichero del proyecto seleccionado
  por si necesitas tocar algo que no está expuesto en el formulario.

### Debug Adapter for Target `<nombre>`

- **Selector de adaptador**: elige la combinación **sonda + backend**, con el
  formato `<Adaptador>@<Backend>` (p. ej. `ST-Link@pyOCD`,
  `CMSIS-DAP@pyOCD`, `J-Link@pyOCD`). Debe corresponder con la sonda de
  depuración física que tengas conectada a la placa.
- **Update launch.json and tasks.json**: si está marcada, cada cambio aquí
  regenera automáticamente:
  - `launch.json`: configuraciones `attach` y `launch` para el depurador.
  - `tasks.json`: tareas `CMSIS Erase`, `CMSIS Load` y `CMSIS Run`.

  Desmárcala si ya has personalizado esos ficheros a mano y no quieres que
  se sobrescriban.

### Debug Interface

- **Protocol**: `SWD` o `JTAG`, según cómo esté cableada/soportada la
  interfaz de depuración en tu placa. La mayoría de targets Cortex-M usan
  `SWD` (menos pines).
- **Clock (kHz)**: velocidad del reloj de depuración entre la sonda y el
  target. Si la conexión falla o es inestable (cables largos, reloj del
  target muy bajo, adaptadores/level-shifters de por medio), baja este
  valor.
- **Telnet**: habilita un canal telnet expuesto por el backend de depuración
  (útil para semihosting / consola del target sin usar el puerto serie).

Internamente, estos campos se guardan en el `target-types:` del
`.csolution.yml`, bajo un nodo `debugger:` con claves como `name`,
`protocol` y `clock` — es el mismo dato que ves en el formulario, solo que
en YAML.

## Pasos para configurar el depurador en un proyecto cualquiera

1. Abre **Manage Solution Target** y selecciona el target a depurar.
2. En **Projects and Images**, marca el/los proyecto(s) a cargar y ajusta
   **Load Settings** (`image+symbols` es lo habitual para depurar desde
   cero).
3. En **Debug Adapter**, elige el adaptador que corresponda a tu sonda
   física. Dependiendo de la placa, puede haber más de un backend
   compatible (p. ej. `pyOCD`, el propio de Keil, o `OpenOCD`) — usa el que
   tengas instalado/soportado.
4. Deja marcado **Update launch.json and tasks.json** salvo que ya hayas
   personalizado esos ficheros.
5. En **Debug Interface**, deja `SWD` salvo que tu placa requiera `JTAG`, y
   ajusta el **Clock** si tienes problemas de conexión (empieza bajo, p. ej.
   1000–4000 kHz, y sube una vez que conecte de forma estable).
6. Guarda los cambios (la vista los aplica al `.csolution.yml` y regenera
   `launch.json`/`tasks.json` si procede).
7. Lanza la depuración desde los iconos de **Run/Debug** en la parte
   superior del panel CMSIS, o desde la vista estándar de **Run and Debug**
   de VS Code, usando la configuración `launch`/`attach` generada.

## Notas / problemas típicos

- **Tengo varias sondas iguales conectadas y no sé cuál coge**: fija el
  identificador de la sonda desde los ajustes de la extensión
  (`Ctrl/Cmd + ,`, busca la configuración del debugger/probe ID) para que
  siempre use la misma.
- **No conecta / timeout al depurar**: baja el `Clock (kHz)`, comprueba que
  el `Protocol` (SWD/JTAG) coincide con el cableado de la placa, y revisa
  que el adaptador seleccionado es realmente el conectado.
- **Modifiqué `launch.json`/`tasks.json` a mano y se me han sobrescrito**:
  desmarca **Update launch.json and tasks.json** antes de volver a guardar
  cambios en esta vista.
- **Equivalencia con µVision**: esta vista sustituye a *Options for Target →
  Debug* + *Settings* (selección de sonda, protocolo y frecuencia).

Sources:
- [Debug – Arm Keil Studio for VS Code](https://mdk-packs.github.io/vscode-cmsis-solution-docs/debug.html)
- [pyOCD Debugger – CMSIS-Toolbox](https://open-cmsis-pack.github.io/cmsis-toolbox/pyOCD-Debugger/)
