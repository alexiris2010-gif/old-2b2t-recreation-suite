# Configs de ejemplo

Esta carpeta contiene las configuraciones mínimas que hay que tocar sobre una instalación limpia de React para reproducir el look de 2b2t 2018.

Los ficheros siguen la misma estructura que `plugins/React/` en el servidor: cópialos encima de los que React genera por defecto al primer arranque. No hace falta copiar los que no están aquí (defaults sirven).

## Estructura

```
configs/
└── React/
    ├── config.yml                          # ajustes generales
    ├── reactions/
    │   ├── action-suppress-liquid.yml      # freeze-all-liquid-on-lag: true
    │   └── action-instability-cause.yml    # umbrales de disparo
    └── worlds/
        └── sample-world-settings.yml       # plantilla; renombrar al nombre real del mundo
```

## Importante

- Renombra `sample-world-settings.yml` al nombre exacto del mundo donde quieres el efecto, con el sufijo `-settings.yml`. Ejemplo: si tu mundo se llama `lavacasts_test`, el archivo tiene que llamarse `lavacasts_test-settings.yml`.
- Los umbrales de `action-instability-cause.yml` son los defaults de React; con TPS Hold a 8 el server ya está siempre por debajo del `low.tps: 16.8`, así que React dispara el freeze de líquidos constantemente, que es lo que queremos.
