# React Native Fix 4.2.7p-1.12.2-native-fix

**Fork del React de cyberpwn para Paper 1.12.2, con una capa `apollo` que activa `paperConfig.fastDrainLava` por mundo y descongela líquidos por lotes.**

> **⚠️ Licencia propietaria — este plugin no se distribuye en Releases.**
>
> El React de cyberpwn está protegido por una EULA propietaria (© 2016 Overcode Technologies, ver `META-INF/eula.txt` dentro del JAR original) que prohíbe explícitamente:
> - Copiar, compartir, redistribuir o re-vender el JAR
> - Crear trabajos derivados u obras basadas en React en todo o en parte
> - Modificar, descompilar, hacer ingeniería inversa
>
> Por tanto, **este repositorio NO incluye el binario de React Native Fix** en Releases, aunque sí se documenta aquí cómo funciona la capa `apollo` para que alguien con una licencia válida de React pueda reproducirla. Para usar React legalmente en un servidor, hay que contactar con cyberpwn / Overcode Technologies.

## Qué hace

El **React original** (`org.cyberpwn.react`) es un plugin de optimización de servidor que detecta inestabilidad (TPS bajo, demasiados líquidos fluyendo, demasiado redstone, etc.) y reacciona congelando o eliminando esas fuentes de lag. Es software de producción de 2017.

La **capa Apollo** (nueva, en `org.cyberpwn.react.apollo`) añade dos cosas sobre el React original:

1. **Activación automática de `paperConfig.fastDrainLava`** por mundo. Esta opción de Paper hace que la lava flowing se evapore mucho más rápido de lo normal. Combinada con la supresión de líquidos de React, es el ingrediente que hace que los lavacasts queden con las paredes incompletas: el flujo exterior se evapora antes de llegar a cristalizar.
2. **Un `NativeRecovery` background task** que descongela los líquidos por lotes a un ritmo controlado, usando NMS directo. Esto evita que un "deshielo" masivo cause spikes de lag al liberar todos los `BlockFromToEvent` pendientes a la vez.

También incluye el comando `/reactthaw` para forzar el descongelado manualmente, con status y counters.

## Cómo funciona por dentro

**Paquete nuevo**: `org.cyberpwn.react.apollo`

- `ApolloReact` — nueva clase principal. Extiende `org.cyberpwn.react.reflect.R` (parent del React original) e implementa `Listener`. En `onEnable()`:
  - Verifica que estamos en Paper buscando `git-Paper-1492` en la versión
  - Registra `WorldLoadEvent` / `WorldUnloadEvent`
  - Por cada mundo cargado llama a `apply(World)` que setea `paperConfig.fastDrainLava = true`
  - Guarda el valor previo en un `Map<UUID, Boolean>` para poder restaurarlo luego con `restore(World)`
  - Inicializa un `NativeRecovery` y lo asocia al comando `/reactthaw`

- `NativeRecovery` — implementa `Runnable` y `CommandExecutor`. Mantiene un `ArrayDeque<Cell>` como work queue y un `Scan` interno para recorrer chunks. En cada ejecución (programada con `BukkitTask.runTaskTimer`):
  - Toma `PER_TICK` celdas de la cola (constante `int PER_TICK`)
  - Para cada celda llama a `recover()` que usa NMS directo (`WorldServer`, `IBlockData`, `ChunkSection`, `BlockPosition`) para leer la propiedad `LEVEL` del fluido y `getFlowSpeed()` para despertarlo controladamente
  - Respeta un presupuesto temporal `BUDGET` para no acaparar el tick
  - Lleva contadores: `scheduled`, `woken`, `skipped`, `denied`, `unavailable`, `found` (observables por `/reactthaw status`)

- `NativeRecovery$Cell` — coordenadas de una celda a procesar (world UUID, x, y, z).
- `NativeRecovery$Scan` — estado del escaneo (minX, maxX, minZ, sección actual, etc.) para poder pausar y continuar.

**Clase modificada** (del React original): `org.cyberpwn.react.action.ActionSuppressLiquid`

- Nuevo campo `frozen` (boolean)
- Nuevos métodos `freeze()` / `unfreeze()` que lo controlan
- Handlers `onRedstone(BlockPhysicsEvent)` y `onLiquid(BlockFromToEvent)` que cuando `frozen=true` llaman a `setCancelled(true)` en el evento
- El resto de la clase sigue siendo el React original

## Comando y permisos

Los comandos del React original se mantienen (`/react`, `/re`, `/stability`, etc.).

**Nuevo comando** añadido por Apollo:

```
/reactthaw            # fuerza descongelado y muestra status y counters
/reactthaw status     # solo muestra el estado actual sin forzar nada
```

Permiso: `react.act` (hereda del sistema de permisos original de React).

## Configuración

La capa Apollo no añade ficheros de config propios. Usa los del React original. Las dos entradas clave están en:

- `plugins/React/reactions/action-suppress-liquid.yml` — `freeze-all-liquid-on-lag: true`
- `plugins/React/reactions/action-instability-cause.yml` — `low.tps: 16.8` (con TpsHold a 8, siempre por debajo)

Ver [`configs/`](../../configs) del repo para los ficheros completos.

## Limitaciones conocidas

- **Licencia propietaria del upstream**. No distribuible públicamente (ver aviso al principio).
- **1.12.2 estricto**. El paquete `net.minecraft.server.v1_12_R1` está hardcodeado en `NativeRecovery`. Un port a 1.10/1.11 requiere cambiar los imports NMS y recompilar.
- **Paper obligatorio**. Chequeo explícito de `git-Paper-1492` en la versión. En Spigot puro no arranca.
- **`paperConfig.fastDrainLava` puede no existir en todos los builds de Paper**. Si el flag no está, Apollo logra un warning y continúa; en ese caso solo tendrás la congelación vía React, sin la evaporación rápida.

## Combinación con el resto del suite

React + Apollo es el corazón del suite. TpsHold es lo que fuerza la situación de lag permanente que necesita React para entrar en modo suppress. Lava2016 opera en paralelo para controlar el cobblegen de los puntos de contacto directo agua-lava source. Sin Apollo activando `fastDrainLava`, el look de las paredes incompletas no sale — con solo React la cresta cristaliza igual pero las paredes acaban fluyendo cuando el descongelado llega.
