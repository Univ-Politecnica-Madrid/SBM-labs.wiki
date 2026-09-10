# Plantillas de código CMSIS-RTOS2 en VS Code (equivalente a µVision)

En Keil µVision, al añadir un fichero nuevo a un grupo aparece un diálogo con una
galería de *plantillas de código* (p. ej. "CMSIS-RTOS2 Thread"). La extensión
**Arm CMSIS Solution** para VS Code ofrece el mismo mecanismo a través de los
llamados **user code templates**: ficheros de plantilla que los propios *packs*
CMSIS declaran (vía el atributo `attr="template"` en su `.pdsc`) y que cualquier
herramienta compatible con CMSIS-Pack — µVision o VS Code — puede listar.

## Cómo acceder a las plantillas

1. Abre el panel **CMSIS** en la barra lateral de VS Code, con el `.csolution.yml`
   cargado.
2. Asegúrate de que el componente que provee la plantilla que buscas está
   añadido al proyecto (en este caso `ARM::CMSIS:RTOS2:Keil RTX5&Library`,
   gestionado desde **Manage Software Components**).
3. En el árbol del proyecto, sobre el **target** o el **grupo de fuentes**
   (p. ej. `Source Group 1`), usa el icono **"+" (Add new item)**.

<img width="544" height="797" alt="Screenshot 2026-09-10 182052" src="https://github.com/user-attachments/assets/e933e0e4-35fd-41d7-9f72-e1341fa7314b" />

4. Se abre un cuadro de búsqueda con todas las plantillas disponibles de los
   componentes activos en el proyecto. Escribe para filtrar (p. ej. `Thread`)
   y selecciona la que necesites.

<img width="544" height="797" alt="Screenshot 2026-09-10 182052" src="https://github.com/user-attachments/assets/d880d8d3-ccdd-4c46-adfd-932e26e56fed" />

5. VS Code genera el fichero `.c` (y, si aplica, `.h`) ya relleno con el
   código base, lo añade automáticamente al grupo correspondiente en el
   `*.cproject.yml`, y lo abre en el editor listo para personalizar.

## Plantillas disponibles en este proyecto (b2-cmsis-rtos)

### `ARM::CMSIS:RTOS2:Keil RTX5&Library`

Cada una genera un `.c` con el código de creación del objeto CMSIS-RTOS2
correspondiente.

| Plantilla | Qué genera |
|---|---|
| **RTX Thread** | Función de hilo + `osThreadNew()`. Es el equivalente directo a la plantilla de "thread" de µVision. |
| **RTX Events** | Objeto *Event Flags* (`osEventFlagsNew`) — señalización entre hilos mediante bits de flag. |
| **RTX Memory Pool** | Objeto *Memory Pool* (`osMemoryPoolNew`) — reserva de bloques de memoria de tamaño fijo. |
| **RTX Message Queue** | Objeto *Message Queue* (`osMessageQueueNew`) — cola FIFO para pasar mensajes entre hilos/ISRs. |
| **RTX Mutex** | Objeto *Mutex* (`osMutexNew`) — exclusión mutua para proteger un recurso compartido. |
| **RTX Semaphore** | Objeto *Semaphore* (`osSemaphoreNew`) — semáforo contador para sincronización/control de acceso. |
| **RTX Timer** | Objeto *Timer* (`osTimerNew`) — temporizador software (one-shot o periódico) con callback. |
| **RTX 'main' function** | `main.c` completo: `osKernelInitialize()`, creación del/los hilo(s) inicial(es) y `osKernelStart()`. Punto de entrada, no un objeto suelto. |
| **RTX SVC User Table** | Tabla de llamadas SVC (supervisor call) de usuario para extender RTX a nivel de kernel. Uso avanzado, poco habitual. |

### `ARM::CMSIS:CORE`

| Plantilla | Qué genera |
|---|---|
| **Secure mode 'main' module for ARMv8-M** | `main.c` para el mundo *Secure* en MCUs ARMv8-M con TrustZone (Cortex-M23/M33 con extensión de seguridad). |
| **RTOS Context Management (TrustZone for ARMv8-M)** | Fichero de gestión de contexto seguro/no-seguro que necesita RTX cuando el RTOS corre con TrustZone habilitado. |

### `Keil::Device:Startup`

| Plantilla | Qué genera |
|---|---|
| **Flash Option Bytes** | Configuración por código de los *Option Bytes* de la Flash (protección de lectura/escritura, configuración de arranque, etc.). |
| **Flash One-Time programmable Bytes** | Configuración de la zona OTP (memoria de un solo uso) del micro. |

### `Keil::Device:STM32Cube Framework:Classic`

| Plantilla | Qué genera |
|---|---|
| **'main' module for STM32Cube HAL** | `main.c` al estilo STM32CubeMX clásico usando los drivers **HAL** (`HAL_Init`, `SystemClock_Config`, `MX_GPIO_Init`...). |
| **Exception Handlers and Peripheral IRQ** | `stm32f4xx_it.c` con los handlers de excepción/IRQ (HardFault, SysTick, interrupciones de periféricos) ya con sus prototipos. |
| **MCU Specific HAL Initialization / De-Initialization** | `stm32f4xx_hal_msp.c` — callbacks MSP de HAL para inicializar/desinicializar pines y relojes de cada periférico. |
| **'main' module for STM32Cube LL** | Igual que el primero pero usando los drivers **LL** (Low-Layer) en vez de HAL. |

## Crear un thread paso a paso

1. Panel **CMSIS** → sobre `Source Group 1` (o el grupo donde quieras el fichero) → icono **"+"**.
2. Filtra por `Thread` y elige **ARM::CMSIS:RTOS2:Keil RTX5&Library — RTX Thread**.
3. Se crea un `.c` (renómbralo a algo descriptivo, p. ej. `Thread_Sensor.c`) ya
   añadido al `*.cproject.yml`.
4. Ajusta en el fichero generado: nombre del hilo, `stack_size`, `priority` y
   el cuerpo de la función.
5. Llama a la función de creación del hilo desde `app_main()` (o desde
   `main()`, antes de `osKernelStart()`).

## Notas

- Si al buscar no aparece ninguna plantilla, revisa que el componente esté
  realmente añadido al proyecto y que el RTE esté resuelto (**Resolve** /
  `--update-rte`).
- Las plantillas dependen de la versión del pack instalado
  (`ARM::CMSIS-RTX`); versiones distintas pueden ofrecer un listado distinto.

Crear un template de usuario.

Colocar el ratón encima de "Source Group 1" y seleccionar el "+", seleccionar "Add from Component Code Template". Se despliega una lista de opciones
