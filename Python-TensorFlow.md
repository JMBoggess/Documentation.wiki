<sub>[Home](./)</sub>

# Hiding model output display
Using `model.predict(x)` automatically outputs a status line similar to: `1/1 [======================] 0s 17ms/step`. This is called "verbosity" and is controlled through the verbose argument. 

| Verbose | Description |
| --- | --- |
| "auto" | (default) usually defaults to 1 |
| 0 | Silent - hide all output |
| 1 | Progress bar - displays [=======] |
| 2 | Single line - displays text info only |

Set verbose to 0 to hide the output: `model.predict(x, verbose=0)`
- [Keras Model Training APIs](https://keras.io/api/models/model_training_apis/#predict-method)

