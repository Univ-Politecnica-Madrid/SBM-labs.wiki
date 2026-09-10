# Añadir un componente de software en VS Code (CMSIS Solution)

En Keil µVision esto se hace desde **Manage Run-Time Environment (RTE)**. En
VS Code, la extensión **Arm CMSIS Solution** ofrece el mismo gestor bajo el
nombre **Software Components**.

## Qué es un "componente software"

Un *componente* es un módulo de código reutilizable y versionado que viene
dentro de un **CMSIS-Pack** (un driver, una pila RTOS, un stack de
comunicaciones, middleware gráfico, etc.). Cada componente se identifica por
una jerarquía **Class → Group → Sub-group/Variant**, por ejemplo
`CMSIS → RTOS2 (API) → Keil RTX5`. Al activarlo, la herramienta copia sus
ficheros fuente/plantilla al proyecto y actualiza el **RTE** (Run-Time
Environment) — de ahí el mensaje `use --update-rte` que aparece cuando el RTE
queda desincronizado.

## Cómo abrir el gestor de componentes

1. Panel **CMSIS** en la barra lateral de VS Code, con el `.csolution.yml`
   cargado.
2. Abre la pestaña **Software Components** (icono correspondiente en la
   barra de herramientas del panel, o clic derecho sobre el proyecto →
   *Manage Software Components*).
3. Dentro, selecciona la pestaña **Components** (la otra pestaña,
   **Software packs**, es para instalar/actualizar packs, no para
   seleccionar componentes de tu proyecto).

## La interfaz

- **Selector de proyecto/target** (arriba): elige sobre qué `*.cproject.yml`
  / target se van a aplicar los cambios, cuando la solución tiene más de uno.
- **Packs in solution / All installed packs**: alterna entre mostrar solo
  los componentes de los packs que ya usa tu `*.csolution.yml`, o **todos**
  los packs instalados en el sistema (útil cuando quieres añadir un
  componente de un pack que aún no está referenciado en la solución).
- **Árbol Class → Group → Variant**, con columnas:
  - **Component**: nombre del grupo/componente, con un contador
    `(seleccionados de disponibles)`, p. ej. `CMSIS (3 of 3)` o
    `Device (8 of 65)`.
  - **Variant**: implementación concreta a usar cuando el componente tiene
    varias (p. ej. `Keil RTX5` como variante de `RTOS2 (API)`, o `Library`
    vs. `Source` para esa misma implementación).
  - **Version**: versión del componente dentro del pack.
  - **Vendor**: proveedor del pack (ARM, Keil, STMicroelectronics...).
  - **Description**: descripción corta, con enlace a la documentación del
    componente.
- **Casilla de selección**: marca/desmarca el componente para añadirlo o
  quitarlo del proyecto.
- **Resolve**: se activa cuando la selección actual tiene dependencias sin
  resolver (falta un componente requerido, hay conflicto de versiones,
  etc.). Al pulsarlo, la herramienta ajusta automáticamente la selección
  para dejar el RTE consistente.
- **Save**: escribe los cambios en el `*.cproject.yml`.

## Pasos para añadir un componente

1. Abre **Software Components** → pestaña **Components**.
2. Despliega la **Class** correspondiente (`CMSIS`, `Device`, `CMSIS Driver`,
   `Board Support`, etc.) hasta llegar al **Group** que necesitas.
3. Si el componente tiene variantes, elígela en el desplegable **Variant**
   antes de marcarlo (p. ej. `Library` para usar RTX5 precompilado, o
   `Source` si necesitas los fuentes para depurar/modificar el kernel).
4. Marca la **casilla** de la fila para añadir el componente al proyecto.
5. Si aparecen conflictos o dependencias pendientes, pulsa **Resolve** — la
   herramienta añade automáticamente los componentes que falten (p. ej. al
   activar `RTOS2`, puede pedir que añadas `OS Tick (API)`).
6. Pulsa **Save**.
7. Vuelve al árbol del proyecto (panel izquierdo) y comprueba que el
   componente aparece bajo **Components** — si es la primera vez que lo
   activas, puede traer consigo ficheros de configuración nuevos
   (`RTE_Components.h`, `*_Config.h`) que conviene revisar.
8. Si tras guardar VS Code marca el proyecto con un aviso de RTE
   desactualizado, ejecuta **Resolve** de nuevo o `csolution update-rte`
   (`--update-rte`) para regenerar `.cmsis/`.

## Ejemplo genérico

| Class | Group | Variant seleccionada | Notas |
|---|---|---|---|
| CMSIS | CORE | — | Prácticamente siempre requerido; base de CMSIS-Core. |
| CMSIS | OS Tick (API) | según el driver de timer disponible en el MCU | Fuente del tick del sistema para el RTOS. |
| CMSIS | RTOS2 (API) | la implementación deseada (p. ej. Keil RTX5), variante Library o Source | Kernel CMSIS-RTOS2 del proyecto. |
| Device | Startup | la del vendor del MCU | Arranque específico del microcontrolador/familia elegida. |

Cualquier otro grupo (drivers de periféricos, capas HAL/LL del fabricante,
middleware gráfico o de comunicaciones, etc.) que aparezca con `(0 of N)`
significa que ninguno de sus componentes está activo todavía — se añade
exactamente con los mismos pasos de arriba.

## Notas / problemas típicos

- **No veo el componente que busco**: cambia a **All installed packs** — puede
  pertenecer a un pack instalado pero aún no referenciado por la solución.
  Si tampoco aparece ahí, el pack no está instalado (pestaña
  **Software packs** → buscarlo e instalarlo).
- **El número "(x of y)" no baja a 0 aunque desmarque uno**: revisa si otro
  componente activo depende de él; en ese caso hay que desmarcar primero el
  que depende, o pulsar Resolve tras desmarcarlo.
- **Cambié de variante y algo dejó de compilar**: las distintas variantes
  (p. ej. `Library` vs `Source`) pueden exponer o requerir ficheros de
  configuración distintos (`RTX_Config.h`, etc.) — revisa el grupo
  `constructed-files` del árbol del proyecto tras el cambio.
