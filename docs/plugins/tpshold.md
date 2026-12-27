# TpsHold 5.1

**Control del techo de TPS del servidor con cadencia variable para que la caída parezca orgánica.**

## Qué hace

Fija los TPS del servidor a un valor configurable entre 1 y 8. A diferencia de un throttler simple que te deja los TPS clavados en un plano robot (siempre 8.00), TpsHold usa una clase `Pulse` que genera intervalos entre ticks **aleatorizados** dentro del margen necesario para no exceder el techo. El resultado es que un admin mirando `/tps` ve números oscilando (7.8 / 8.2 / 7.9 / 8.1 / 8.0) como si fuera lag real de servidor sobrecargado, no como si hubiera un plugin frenando el bucle.

Esa oscilación es importante porque React (el otro plugin del suite) reacciona ante inestabilidad de TPS. Un plano fijo a 8.00 también le vale, pero hay comprobaciones internas (y potencialmente futuras) que esperan variación natural para disparar correctamente. Con TpsHold estás por debajo del umbral `low.tps: 16.8` de React de manera permanente pero no planeada, que es lo que queremos.

## Cómo funciona por dentro

**Clases**:

- `com.tpshold.TpsHold` — `JavaPlugin` principal. Mantiene el campo `tope` (el techo configurado), `tpsAhora` (el TPS actual medido), `ultimoNs` (timestamp en nanosegundos del último tick) y un `BukkitTask` que llama a `tick()` periódicamente.
- `com.tpshold.Pulse` — generador de intervalos. Usa `java.util.Random` y los métodos `nextInt` / `nextDouble` para producir valores en `nextNanos(double)` que varían tick a tick. Tiene un `reset()` para reinicializar.

**Métodos clave de `TpsHold`**:

- `onEnable()` — arranca el `BukkitTask` desde el primer tick. Log inicial: `"TpsHold 5.1-Rapido ACTIVO desde el primer tick; techo 8 TPS; solo cadencia."`
- `tick()` — mide `System.nanoTime()` contra `ultimoNs`, calcula el TPS actual, y usa `Pulse.nextNanos(tope)` para determinar cuánto esperar antes del siguiente tick. Respeta `Thread.currentThread().isInterrupted()` para poder cortar limpio.
- `onCommand(...)` — maneja `/tpshold`, soporta `off`, un número entero 1-8, o ninguno (muestra el estado actual).

## Comando y permiso

```
/tpshold              # muestra TPS actual y techo activo
/tpshold 8            # pone el techo en 8 TPS
/tpshold 1            # extremo: 1 TPS, servidor practicamente parado
/tpshold off          # desactiva el throttling
```

Permiso: `tpshold.control` (default: `op`).

## Mensajes en chat

- `TpsHold activo | tope %.2f TPS` cuando se activa
- `TpsHold off` cuando se desactiva
- `TPS %.2f (intervalo entre muestras) | tope %.2f` al consultar el estado
- `Entre 1 y 8 TPS.` si pasas un valor fuera de rango
- `Uso: /tpshold <off|1-8>` si la sintaxis no cuadra
- `No tienes permiso.` si no tienes `tpshold.control`

## Limitaciones conocidas

- Rango fijo 1-8 TPS. No permite valores más altos (el motivo es que para este suite 8 TPS ya es suficientemente bajo para mantener React en modo suppress; permitir valores mayores no aportaría nada).
- No persiste estado entre reinicios. Al reiniciar el servidor el plugin arranca con el valor por defecto (8 TPS) y sin estar necesariamente activo — hay que volver a emitir el comando.
- La aleatorización del `Pulse` usa `java.util.Random` sin semilla fija, no un PRNG criptográfico. Para el propósito del plugin (que parezca lag natural) es más que suficiente.

## Combinación con el resto del suite

Este plugin es el **primer eslabón** de la cadena. Sin él, el servidor va a TPS normales (20), React nunca entra en modo "inestable", `freeze-all-liquid-on-lag` no se activa, y Lava2016 opera sobre físicas vanilla. TpsHold es lo que garantiza que las otras piezas estén en "modo de guerra" permanente.

Configuración recomendada para el look de 2b2t 2018: **`/tpshold 8`**. Para el extremo del look (agua literalmente congelada en el aire), **`/tpshold 1`**.
