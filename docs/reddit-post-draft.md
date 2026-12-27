# Outline — Post para r/2b2t

## Título propuesto

**ES**: "Por qué los lavacasts de 2b2t quedaban 'inacabados' entre 2017 y 2019: una investigación de meses y un suite de plugins para reproducirlo"

**EN** (para r/2b2t que es anglo): "I spent months figuring out why 2b2t lavacasts looked 'unfinished' between 2017-2019 — here's the plugin combo that caused it, and a suite to replicate it"

---

## Estructura propuesta (8 secciones)

### 1. Hook / Imagen que engancha
Una comparativa inicial lado a lado:
- **Izquierda**: lavacast real de 2b2t 2018 con el look "inacabado"
- **Derecha**: lavacast en server privado 2026 con el look reproducido
- Pie: "Mismo look. Server distinto. Pasé meses averiguando cómo."

### 2. El fenómeno
- 2-3 capturas más del look en 2b2t (crestas limpias + paredes incompletas)
- Captura del render ISO del spawn con zonas señaladas
- Breve descripción: qué características tiene este look y por qué es distinto del cobblegen vanilla

### 3. Lo que NO era
Descartar las hipótesis populares:
- "Bug de físicas" — vago, no sirve
- TNT normal — limpia la zona demasiado
- End Crystal — demasiado limpio, no deja escombros
- Wither atorado — hace túneles rectos, no agujeros redondos
- Esponjas — necesitarías cientos y además el agua se rellena

### 4. El viaje (tono personal, importante para que la gente conecte)
- Empezó en Bedrock PS5 intentando construir muros a mano → acababa saliendo la Torre Eiffel
- Pasé a 1.12 Paper
- Varias IAs consultadas, muchas noches, idea abandonada varias veces
- Capturas históricas comparando 2015, 2016, 2017-2019 fueron clave para aislar la transición de comportamiento

### 5. El hallazgo
Paso a paso:
1. **Descubrir React** de cyberpwn, un plugin de optimización de 2017
2. **Portarlo de 1.8 a 1.12** porque el binario original era antiguo
3. **Primera prueba**: con solo React, sale la cresta pero no las paredes → coincidencia con los lavacasts "inacabados" de 2018-2019
4. **La pista de FitMC**: un vídeo donde él mismo tiene que relogear para descongelar líquidos en el aire → confirmación de que React (o un plugin equivalente) estaba en 2b2t
5. **El ingrediente que faltaba**: `paperConfig.fastDrainLava`, una opción de Paper que evapora rápido la lava flowing → combinado con React da el look exacto
6. **La capa Apollo** del fork activa ese flag por mundo

### 6. La hipótesis del optimizador de 2016 (sección especulativa, hay que marcarla como tal)
- En 2015 los lavacasts se veían normales
- En 2016 empiezan a aparecer formas raras, muy geométricas, como si fuesen de 1.13 cuando 1.13 no existía aún
- Hipótesis: Hausemaster usaba un optimizador de fluidos batcheado tipo `LiquidTickOptimizer` que, por efecto secundario, hacía la cristalización agrupada
- En 2017 lo cambia por React + FastDryLava
- Hay capturas que soportan la hipótesis pero no son prueba concluyente
- **Llamar a la comunidad**: si alguien tiene datos o jugaba de admin/dev en esa época, hablar

### 7. El suite
- Linkar al repo
- Lista corta de qué incluye y qué hace cada plugin
- Advertencia: 1.12.2 only de momento
- GIF/vídeo corto del look reproducido en vivo

### 8. Agradecimientos y llamada final
- cyberpwn por React
- FitMC por el vídeo clave
- ChatGPT y Claude por asistencia técnica (mencionarlos sin detalle, no es el punto)
- Pedir ayuda: ports a 1.10/1.11, confirmaciones de la hipótesis 2016, más capturas históricas

---

## Imágenes necesarias

**Para el post** (idealmente cada una numerada como "Fig. 1, Fig. 2..."):
- [ ] Hook: comparativa 2b2t 2018 vs server propio
- [ ] 2-3 ejemplos del look en 2b2t
- [ ] Render ISO del spawn con zonas señaladas
- [ ] Antes/después de 2015 vs 2016 (capturas comparativas)
- [ ] Captura del vídeo de FitMC con los líquidos congelados en el aire
- [ ] Diagrama de flujo del suite (puedo hacerlo yo como Mermaid)
- [ ] GIF del lavacast reproduciéndose en el server propio

**Para el README** (diferentes, más técnicas):
- [ ] Captura del `/react` monitor en acción mostrando los contadores de "suppressed"
- [ ] Captura del log con "supervising" y el fix
- [ ] Antes de activar Lava2016 (lavacast vanilla) vs después (lavacast con el look)
- [ ] Diagrama "con dibujitos" estilo libro de texto explicando la receta
- [ ] Captura del `/reactthaw status` mostrando los counters

---

## Tono

Serio pero accesible. No academicista. Ni muy memero ni muy técnico. Lo que mejor funciona en r/2b2t es "investigación personal con capturas". FitMC ha educado a esa comunidad en consumir contenido tipo "lore + archaeology", así que ese formato va a funcionar.

---

## Dónde más publicarlo

- r/2b2t (prioritario)
- r/admincraft (perfil técnico, apreciará el análisis de plugins)
- Hilo en los foros de SpigotMC
- Reddit r/MinecraftArchaeology (nicho pero muy enfocado)
- Discord de 2b2t (si tienes acceso)
- Vídeo corto en YouTube si te animas (FitMC te haría eco si el contenido está bien)
