# React Native Fix 4.2.7p-1.12.2-native-fix

**Fork del React de cyberpwn para Paper 1.12.2, con una capa `apollo` que activa `paperConfig.fastDrainLava` por mundo y descongela líquidos por lotes.**

## Situación de licencia (importante)

El proyecto **React** ha cambiado de licencia a lo largo del tiempo:

- **Versión 4.2.7 (2017)** — la que usa este proyecto históricamente. Se distribuía bajo una EULA propietaria de Overcode Technologies (© 2016). El binario incluye `META-INF/eula.txt` que prohíbe copia, redistribución, derivative works y decompilación. **Ese binario concreto no se redistribuye aquí.**

- **React actual** — mantenido por **VolmitSoftware** en https://github.com/VolmitSoftware/React. **Licenciado bajo GPL-3.0**. El código fuente está público, se puede forkear y modificar, y los derivative works son legítimos siempre que se publiquen también como GPL-3.0 con los copyrights intactos.

## Rutas para reproducir esta receta

Hay dos caminos legítimos para tener la combinación React + Apollo funcionando en tu servidor:

**Ruta A — React moderno (recomendada):**
1. Clonar https://github.com/VolmitSoftware/React y compilarlo según sus instrucciones (`gradlew setup`, `gradlew React`).
2. Portar la capa Apollo descrita más abajo al código moderno de React. La API ha cambiado desde 2017; la implementación concreta será distinta pero el **concepto** es el mismo.
3. Publicar tu fork también como GPL-3.0 si lo compartes.
4. Nota: React moderno es para Paper/Purpur/Folia en versiones modernas (1.21+), no para 1.12.2. Este camino implica que todo el suite acabaría en una versión moderna, lo cual también requiere portar Lava2016 y revisar si `paperConfig.fastDrainLava` sigue existiendo (en Paper moderno el flag se llama distinto o está integrado por defecto).

**Ruta B — React histórico (si tienes el binario para 1.12.2):**
1. Obtener una copia del React 4.2.7 bajo los términos de su EULA original (la EULA permitía uso por servidor con licencia comprada).
2. Aplicar la capa Apollo descrita más abajo. Para uso privado en tu propio servidor, esto queda dentro del margen que un usuario con licencia puede hacerse para sí mismo; redistribuir el binario modificado no es una opción legal bajo esa EULA.
3. No publicar ese binario.

Este documento describe la capa Apollo como **especificación técnica** para ambos caminos.

## Qué hace la capa Apollo

El **React original** (`org.cyberpwn.react`) es un plugin de optimización de servidor que detecta inestabilidad (TPS bajo, demasiados líquidos fluyendo, demasiado redstone) y reacciona congelando o eliminando esas fuentes de lag. Su `ActionSuppressLiquid` cancela `BlockFromToEvent` cuando el servidor está bajo lag.

La **capa Apollo** añade dos cosas sobre React:

1. **Activación automática de `paperConfig.fastDrainLava`** por mundo. Esta opción de Paper hace que la lava flowing se evapore mucho más rápido de lo normal. Combinada con la supresión de líquidos de React, es el ingrediente que hace que los lavacasts queden con las paredes incompletas: el flujo exterior se evapora antes de llegar a cristalizar.
2. **Un `NativeRecovery` background task** que descongela los líquidos por lotes a un ritmo controlado, usando NMS directo. Esto evita que un "deshielo" masivo cause spikes de lag al liberar todos los `BlockFromToEvent` pendientes a la vez.

También incluye el comando `/reactthaw` para forzar el descongelado manualmente, con status y counters.

## Especificación técnica — cómo implementar la capa Apollo

**Paquete objetivo**: `org.cyberpwn.react.apollo` (dentro de un fork de React) o un plugin separado con `depend: [React]`, lo que prefieras según la ruta.

### Clase `ApolloReact` (plugin principal)

Responsabilidades:
- Extiende o reemplaza el entrypoint de React
- Implementa `org.bukkit.event.Listener`
- Campos:
  - `Map<UUID, Boolean> previous` — valor anterior de `fastDrainLava` por mundo, para poder restaurar
  - `boolean nativeEnabled` — flag de si la capa nativa está activa
  - `NativeRecovery recovery` — instancia del thaw background task

Métodos clave:
- `onEnable()`:
  1. Verifica estar en Paper (comprueba `Bukkit.getVersion()` / `Bukkit.getBukkitVersion()`)
  2. Si no es Paper, logra un warning y deja `nativeEnabled = false`. El suppress sigue funcionando vía React puro, solo pierdes la evaporación de lava flowing
  3. Registra listeners de `WorldLoadEvent` y `WorldUnloadEvent`
  4. Por cada `World` ya cargado, llama a `apply(world)`
  5. Inicializa `recovery = new NativeRecovery(this)` y la asocia a su comando (`reactthaw`)

- `apply(World world)`:
  1. Lee el valor actual de `world.paperConfig.fastDrainLava` (en Paper moderno se accede distinto; en 1.12.2 era accesible por reflexión del CraftWorld)
  2. Lo guarda en `previous.put(world.getUID(), valorAnterior)`
  3. Lo setea a `true`

- `restore(World world)`:
  1. Lee el valor guardado en `previous`
  2. Si existe, lo restaura; borra la entrada del map

- Handler `worldLoad(WorldLoadEvent e)` → `apply(e.getWorld())`
- Handler `worldUnload(WorldUnloadEvent e)` → `restore(e.getWorld())`

- `onDisable()`:
  1. Para cada mundo en `previous`, restaura su valor
  2. Cancela el `BukkitTask` de `recovery`

### Clase `NativeRecovery` (background thaw task)

Implementa `java.lang.Runnable` y `org.bukkit.command.CommandExecutor`.

Campos:
- `ApolloReact plugin`
- `BukkitTask task` — la tarea programada
- `Scan scan` — estado del escaneo actual (ver abajo)
- `ArrayDeque<Cell> queue` — cola de celdas candidatas a thaw
- Contadores `long`: `scheduled`, `woken`, `skipped`, `denied`, `unavailable`, `found`
- `String last` — último mensaje de estado
- Constantes: `long BUDGET` (presupuesto temporal por tick, nanos), `int PER_TICK` (celdas máx por tick)

Clases internas:
- `Cell`: coordenadas `(UUID world, int x, int y, int z)` de una celda a procesar
- `Scan`: estado para recorrer un chunk — `minX`, `maxX`, `minZ`, sección actual, etc.

Métodos clave:
- `begin(World world, int x, int y, int z)`: encola una nueva zona de escaneo alrededor del punto dado
- `readSection(WorldServer ws)`: lee una `ChunkSection` del mundo usando NMS directo (`ws.getChunkProviderServer().getChunkIfLoaded(cx, cz)`), itera sus celdas, y añade a `queue` las que contienen `LAVA` o `WATER` con `LEVEL` no 0 (es decir, líquidos flowing que se quedaron en estado intermedio por el suppress)
- `recover(WorldServer ws, Cell c)`: para una celda concreta, obtiene su `IBlockData`, lee la propiedad `LEVEL`, llama a `block.getFlowSpeed(world, pos)` para calcular cuándo debería fluir, y programa el flujo con `ws.a(pos, block, delay)` (o equivalente en la versión destino)
- `run()`: el tick principal. Mientras quede budget y celdas, toma de la cola, decide si procesar y actualiza contadores
- `onCommand(...)`: maneja `/reactthaw` y `/reactthaw status` mostrando los contadores actuales
- `close()`: cancela el `BukkitTask`

### Modificación de `ActionSuppressLiquid` (opcional)

En la versión histórica, se añadió un campo `boolean frozen` y métodos `freeze()` / `unfreeze()` para control externo. **Esta modificación no es estrictamente necesaria**: React ya cancela `BlockFromToEvent` por su cuenta cuando el servidor está bajo lag y `freeze-all-liquid-on-lag: true` está en el config. El control explícito desde Apollo era para debugging y para que `/reactthaw` pudiera forzar transiciones.

Si implementas Apollo como plugin separado con `depend: [React]`, no necesitas tocar esta clase y evitas cualquier polémica de derivative work.

## Comando y permisos

- `/reactthaw` — fuerza descongelado y muestra status y counters
- `/reactthaw status` — solo muestra el estado actual sin forzar nada

Permiso: `react.act` (hereda del sistema de permisos original de React).

## Configuración

La capa Apollo no añade ficheros de config propios. Usa los del React original. Las dos entradas clave están en:

- `plugins/React/reactions/action-suppress-liquid.yml` — `freeze-all-liquid-on-lag: true`
- `plugins/React/reactions/action-instability-cause.yml` — `low.tps: 16.8` (con TpsHold a 8, siempre por debajo)

Ver [`configs/`](../../configs) del repo para los ficheros completos.

## Limitaciones conocidas

- **1.12.2 estricto en la implementación histórica**. El NMS es `net.minecraft.server.v1_12_R1`. Un port a otra versión requiere adaptar los imports NMS.
- **Paper obligatorio**. Chequeo explícito de versión al arrancar (en la versión histórica se busca `git-Paper-1492` en la cadena de versión; en una implementación nueva basta con buscar `Paper` o detectar si existe la clase `com.destroystokyo.paper.PaperConfig`).
- **`paperConfig.fastDrainLava` puede no existir en todos los builds de Paper**. Si el flag no está, Apollo logra un warning y continúa; en ese caso solo tendrás la congelación vía React, sin la evaporación rápida.

## Combinación con el resto del suite

React + Apollo es el corazón del suite. TpsHold es lo que fuerza la situación de lag permanente que necesita React para entrar en modo suppress. Lava2016 opera en paralelo para controlar el cobblegen de los puntos de contacto directo agua-lava source. Sin Apollo activando `fastDrainLava`, el look de las paredes incompletas no sale — con solo React la cresta cristaliza igual pero las paredes acaban fluyendo cuando el descongelado llega.
