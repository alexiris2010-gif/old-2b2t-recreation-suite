# Lava2016 Mixto 0.4.0

**Reproducción del look de los lavacasts de 2b2t 2016, cuando Hausemaster usaba un optimizador de fluidos que calculaba las cristalizaciones agrupadas.**

## Qué hace

Intercepta el cobblegen agua-lava en Paper 1.12.2 y lo ejecuta de forma controlada en vez de dejar que vanilla propague la cristalización célula a célula. El efecto visual es una geometría más "limpia", más batcheada, que recuerda al look que tenían los lavacasts del spawn del 2b2t de 2016, antes del cambio a React + FastDryLava en 2017.

No es una reconstrucción exacta del optimizador original (ese plugin no se conoce ni está documentado públicamente), sino una reproducción del **efecto observable** usando un enfoque distinto: interceptar los `BlockPhysicsEvent` y formar la cobblestone manualmente con rate limiting.

## Cómo funciona por dentro

**Clases**:

- `es.lava2016.Lava2016` — `JavaPlugin` principal, implementa `Listener`. Mantiene un `Map<UUID, Session>` indexado por UUID de mundo.
- `es.lava2016.Lava2016$Session` — estado por mundo. Campos:
  - `formed` (long) — timestamp del último cobble formado, para throttling temporal
  - `cancelled` (long) — timestamp del último evento cancelado
  - `writing` (boolean) — flag de reentrancia para evitar recursión infinita

**Métodos clave**:

- `onEnable()` — verifica que la versión de Bukkit empieza por `1.12.2` (si no, auto-disable). Hace una **reflexión defensiva** probando `BlockPhysicsEvent.class.getMethod("getSourceBlock")` para detectar si el fork de Paper tiene ese método; si lo tiene, `hasSource=true` y lo usa; si no, cae al modo "comprobar los vecinos del agua".
- `physics(BlockPhysicsEvent)` — handler principal. Si hay sesión activa en el mundo del evento y el bloque es agua, llama a `neighbour()` y luego `form()` si procede.
- `neighbour(Block, Session)` — recorre los vecinos del bloque de agua buscando lava adyacente.
- `form(Block, Session)` — crea el cobble usando `setType(COBBLESTONE)` + `setRawData(getRawData())` para preservar la metadata, dentro del flag `writing` para prevenir recursión.
- `loaded(World, int, int, int)` — acceso seguro al chunk, verifica `isChunkLoaded` antes de `getBlockAt` para evitar cargar chunks accidentalmente.
- `onCommand(...)` — maneja `/lava2016 on|off [mundo]`.

## Comando y permiso

```
/lava2016 on <mundo>    # activa la sesión en el mundo indicado
/lava2016 off <mundo>   # la desactiva
/lava2016 on            # activa en el mundo donde estás (si eres jugador)
/lava2016 off           # idem desactivar
```

Permiso: `lava2016.admin` (default: `op`).

## Mensajes en consola / log

- `OFF en todos los mundos. <versión de Paper>` al cargar
- `Lava2016 Mixto 0.4 [<mundo>] ON. Activo desde ahora.` al activar
- `Lava2016 Mixto 0.4 [<mundo>] OFF. Física habitual.` al desactivar
- `OFF por error en <mundo>` si una `RuntimeException` detiene la sesión (fail-safe)
- `Sin origen de física. Se comprobarán los vecinos del agua.` si `getSourceBlock` no está disponible
- `Esta versión requiere Paper 1.12.2.` si se intenta cargar en otra versión

## Limitaciones conocidas

- **1.12.2 estricto**. Chequeo explícito al arranque; no funciona en 1.13+.
- **No persiste el estado entre reinicios**. Las sesiones activas se olvidan al apagar el servidor.
- **Un solo cobble por evento**. No forma cascadas de cobble en una sola llamada; depende de que vanilla siga emitiendo `BlockPhysicsEvent` para continuar.
- **No hay tab completion** en el comando (manual escribir nombre del mundo).

## Combinación con el resto del suite

Lava2016 trabaja en paralelo a React y Apollo, no secuencialmente. React se encarga de que el flujo de líquidos quede suspendido durante el lag; Lava2016 se encarga de que las cristalizaciones que sí ocurren (en los puntos de contacto directo agua-lava source) se hagan de forma controlada y no desordenada. Juntos replican el aspecto "batcheado" + "paredes incompletas" que caracteriza al look de la época.
