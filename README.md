# Old-2b2t Recreation Suite

**Reproduce el comportamiento de líquidos y lavacasts del 2b2t clásico (2016-2019) en un servidor privado de pruebas.**

Este proyecto es el resultado de varios meses de investigación sobre por qué los lavacasts del 2b2t de 2017-2019 quedaban con formas imposibles de replicar en vanilla: crestas solidificadas limpias, paredes incompletas, agua con huecos, lava congelada en el aire y geometrías "batcheadas" que parecían de otra versión del juego.

Spoiler: no es un bug, no es un render raro, no es una técnica secreta de griefeo. Es una combinación específica de plugins de optimización que, cuando se usan juntos y el servidor está bajo lag constante, producen ese look como **efecto secundario** del proceso de supresión de líquidos.

Este suite empaqueta esa combinación para que cualquier admin pueda reproducirla.

![Lavacast con el suite activado — look de 2b2t 2018 reproducido en server privado](docs/images/hero-lavacast.png)

---

## El look que reproduce este suite

Lo que caracteriza el fenómeno:

- La **cresta** (bloques de contacto directo agua-lava source) cristaliza como cobblestone
- Las **paredes exteriores** se quedan incompletas o directamente no se forman
- **Tierra y bloques sueltos** quedan flotando en el perímetro
- El **agua adyacente** presenta huecos que no se rellenan solos
- En el extremo: **lava literalmente congelada en el aire** (vídeo de FitMC de 2018 confirmando el fenómeno)

---

## Qué hay dentro

| Plugin | Versión | Papel en la receta |
|---|---|---|
| **[React Native Fix](docs/plugins/react-native-fix.md)** | `4.2.7p-1.12.2-native-fix` | Fork del React de cyberpwn con la capa `apollo`. Congela líquidos y redstone cuando detecta inestabilidad, activa `paperConfig.fastDrainLava` por mundo, y tiene un `NativeRecovery` que descongela por lotes. Ver [su doc](docs/plugins/react-native-fix.md) para la situación de licencia y la ruta de reproducción recomendada. |
| **[Lava2016 Mixto](docs/plugins/lava2016-mixto.md)** | `0.4.0` | Intercepta la generación de cobblestone agua-lava a nivel `BlockPhysicsEvent` y la hace de forma controlada, por sesiones por-mundo, con reentrance guards y throttling temporal. Replica el look "batcheado" del optimizador de fluidos que 2b2t tenía en 2016. |
| **[TpsHold](docs/plugins/tpshold.md)** | `5.1` | Fija los TPS del servidor a un techo configurable (1-8) usando intervalos aleatorizados entre ticks (clase `Pulse`) para que la caída de TPS parezca orgánica en lugar de un plano fijo. Es el que mantiene al servidor por debajo del umbral `low.tps` de React y por tanto el que activa la supresión constante de líquidos. Comando: `/tpshold <off\|1-8>`. |

Cada plugin tiene su documentación técnica detallada en [`docs/plugins/`](./docs/plugins). Los binarios de los plugins propios (Lava2016 Mixto, TpsHold) se distribuyen en la pestaña [Releases](../../releases) del repo.

---

## Compatibilidad de versiones

Los binarios están compilados para **Paper 1.12.2**. Ese es el único entorno probado.

| Versión | Estado | Comentario |
|---|---|---|
| **1.12.2** | ✅ Funciona | Versión estudiada y testeada |
| **1.10 / 1.11** | ⚠️ Portable | React existía para esas versiones; Lava2016 habría que recompilar contra `v1_10_R1` o `v1_11_R1`. Confirmar que `paperConfig.fastDrainLava` existe en el Paper de esa versión |
| **1.13+** | ❌ Requiere reescritura | Mojang reescribió el sistema de fluidos (FluidState) y eliminó el sistema de metadata (`getRawData`/`setRawData`). Un port sería un rediseño, no una recompilación |

Si alguien quiere portar a 1.10/1.11, los dos puntos de cambio están en:
- Imports NMS en `NativeRecovery` (clase de la capa Apollo)
- Chequeo de versión en `onEnable` del Lava2016

---

## Instalación

1. Montar un Paper 1.12.2 limpio.
2. Descargar los JARs disponibles de la [última release](../../releases/latest): `Lava2016-Mixto-0.4.0.jar` y `TpsHold-5.1.jar`.
3. Obtener un binario de **React** para 1.12.2. Ver [la doc de React Native Fix](docs/plugins/react-native-fix.md) para las opciones (adquirir una licencia de la versión histórica de Spigot, o reconstruir el plugin con el código fuente moderno de VolmitSoftware/React) y aplicar los cambios de la capa `apollo` según lo descrito ahí.
4. Copiar todos los JARs a `plugins/`.
5. Arrancar el servidor una vez para generar los `config.yml` por defecto.
6. Parar el servidor.
7. Copiar los ficheros del directorio `configs/` de este repo encima de los generados por React.
8. Arrancar el servidor y probar con `/lava2016 on <nombre-del-mundo>` y `/tpshold 8`.

---

## Configuración recomendada

Las configuraciones concretas para replicar el look del 2018 están en [`configs/`](./configs). Puntos clave:

**React** (`plugins/React/reactions/action-suppress-liquid.yml`):
```yaml
freeze-all-liquid-on-lag: true
```

**React** (`plugins/React/reactions/action-instability-cause.yml`):
```yaml
low:
  tps: 16.8  # con TpsHold a 8, el servidor está siempre por debajo → suppress siempre activo
```

**World settings** (`plugins/React/worlds/<nombre>-settings.yml`):
```yaml
save:
  auto-save: false              # preserva el estado "sucio" del chunk
  conditions:
    save-while-lagging: true    # guarda mid-lag para fijar la corrupción
```

**Lava2016**:
```
/lava2016 on <nombre-del-mundo>
```

**TpsHold**:
```
/tpshold 8      # o 1 si quieres el extremo. Ajusta el techo; off lo desactiva.
```

---

## Cómo funciona todo junto

El flujo durante un lavacast en el server configurado así:

```
[Jugador coloca lava source]
         ↓
[TpsHold mantiene TPS artificialmente bajo con intervalos aleatorizados]
         ↓
[React detecta inestabilidad continua → activa freeze-all-liquid]
         ↓
[ActionSuppressLiquid cancela BlockFromToEvent → líquidos no fluyen]
         ↓
[Apollo activa paperConfig.fastDrainLava → la lava que sí fluye se evapora]
         ↓
[Lava2016 intercepta el contacto agua-lava source → forma cobblestone de forma controlada]
         ↓
[NativeRecovery descongela por lotes → algunas celdas vuelven a la vida tarde]
         ↓
Resultado: cresta sólida, paredes incompletas, bloques flotando, huecos en el agua.
```

### Comparativa visual

Mismo lavacast construido de las dos formas. En vanilla, el cobblegen propaga en todas direcciones y rellena la pirámide limpia. Con el suite activado, la cresta cristaliza pero las paredes exteriores quedan incompletas, con estrías visibles y bloques sueltos — el look característico del 2b2t 2018.

| Vanilla (sin plugins) | Con el suite activado |
|---|---|
| ![vanilla](docs/images/comparison-vanilla.png) | ![con suite](docs/images/comparison-with-suite.png) |

---

## Breve historia del proyecto

Entre 2017 y 2019, los lavacasts de 2b2t tenían un look que ningún jugador externo conseguía replicar en un mundo propio. La hipótesis popular era "bug de físicas", pero nadie documentó el mecanismo.

Este proyecto nació del intento de reproducirlo. Tras varios meses de pruebas (empezando en Spigot 1.8 y acabando en Paper 1.12.2) se identificó el plugin **React de cyberpwn** como componente principal: su `ActionSuppressLiquid` cancela eventos de flujo de líquido cuando el servidor está bajo lag, lo que deja la cresta sólida pero no las paredes. La pista decisiva vino de un vídeo de **FitMC** donde él mismo tenía que relogear para descongelar líquidos en el aire, confirmando que React estaba corriendo en 2b2t.

Portando React a 1.12.2 se descubrió que Paper tenía una opción oculta llamada `fastDrainLava` que, combinada con la supresión de React, producía el look exacto. La capa `apollo` encapsula esto.

El plugin **Lava2016 Mixto** es independiente: reproduce otro fenómeno distinto, el look de los lavacasts de 2016 (antes del React), que presentaba geometrías "batcheadas" compatibles con la hipótesis de que Hausemaster usaba por entonces un optimizador de fluidos tipo `LiquidTickOptimizer` que calculaba las cristalizaciones agrupadas en lugar de propagándolas célula a célula.

Una versión más detallada del proceso se publicará en un post de Reddit en r/2b2t; el borrador final está en [`docs/reddit-post-final.md`](./docs/reddit-post-final.md).

---

## Créditos

- **React** por **cyberpwn** y el equipo de **VolmitSoftware** — proyecto actual en https://github.com/VolmitSoftware/React (GPL-3.0)
- **Capa Apollo y Native Fix** por **FUAN389FUNA3F**
- **Lava2016 Mixto** por **FUAN389FUNA3F**, con asistencia de ChatGPT y Claude en depuración
- **TpsHold** por **FUAN389FUNA3F**
- **FitMC** por su vídeo mostrando el freezing de líquidos en 2b2t, pieza clave para la identificación del React

## Licencia

- **Lava2016 Mixto** y **TpsHold**: **MIT** — ver [`LICENSE`](./LICENSE). Código y binarios propios.
- **React (upstream)** actualmente está publicado como **GPL-3.0** por VolmitSoftware. Esto permite forks siempre que (a) sean también GPL-3.0, (b) mantengan los copyrights originales, (c) publiquen el código fuente. El React 4.2.7 que este proyecto usó históricamente se distribuía bajo una EULA propietaria anterior, por lo que **ese binario concreto no se redistribuye** aquí. La documentación de la capa `apollo` en [`docs/plugins/react-native-fix.md`](docs/plugins/react-native-fix.md) describe el enfoque para que cualquiera pueda reproducirlo con el React moderno bajo GPL-3.0 o con su propia licencia histórica de React.

---

## Contribuir

Si tienes capturas de 2b2t de 2015-2019 que muestren los fenómenos descritos, si jugaste en aquella época y tienes información sobre los plugins que usaba Hausemaster, o si quieres portar los binarios a 1.10/1.11, abre un issue. Toda ayuda bienvenida.
