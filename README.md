# Ta-Te-Ti

Tres en raya con inteligencia artificial usando TensorFlow.js.

## Descripción

Aplicación web que permite jugar al Ta-Te-Ti contra una IA entrenada con el modelo del libro *"Learning TensorFlow.js"* (GantLaborde/learn-tfjs, capítulo 5). La IA usa una red neuronal pre-entrenada (Dense 9→64→64→9 con softmax) que predice la mejor jugada según el estado del tablero.

## Cómo usar

1. Abrir `index.html` directamente en el navegador (doble clic). **No hace falta servidor local**: el modelo va embebido en el HTML para evitar errores CORS con `file://`.
2. Esperar el mensaje «Modelo cargado» antes de jugar.
3. Hacer clic en una celda vacía para colocar tu ficha (X).
4. La IA responde automáticamente (O).
5. Gana quien alinee tres fichas en línea.

## Tecnologías

- TensorFlow.js 3.0.0
- HTML5 / CSS3 / JavaScript
- Pesos del modelo embebidos en `index.html` (base64 + `tf.io.fromMemory`)

## Estructura

```
index.html              - Juego completo (incluye topología y pesos del modelo)
model/
  ttt_model.json        - Referencia de la arquitectura exportada (no se carga en runtime)
```

## Nota sobre CORS

Si ves un error como *«blocked by CORS policy»* al cargar `model/ttt_model.json`, estás usando una versión antigua que hacía `fetch` al disco. Actualiza el repositorio: la versión actual no usa `fetch` y funciona abriendo el archivo con `file://`.

## Créditos

Modelo basado en [GantMan/learn-tfjs](https://github.com/GantMan/learn-tfjs/tree/master/chapter5/simple/simple-ttt-model)
