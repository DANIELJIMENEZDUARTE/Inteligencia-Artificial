# Tarea 10. Clasificación con KNN

Materia: Fundamentos de Inteligencia Artificial
Alumno: Daniel Jimenez Duarte
No. de control: 23170198

## ¿De qué trata?

Hicimos un clasificador **KNN (K vecinos más cercanos)** que adivina qué actividad física está haciendo una persona
(**Reposo**, **Caminar** o **Correr**) a partir de lo que mediría un reloj inteligente. Para entrenarlo generamos un
dataset de **12,000 registros** (4,000 de cada actividad).

## Archivos de esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `knn_actividad_fisica.ipynb` | Cuaderno con todo el trabajo: dataset, gráficas, entrenamiento y resultados |
| `dataset_actividad_fisica.csv` | El dataset de 12,000 registros que genera el cuaderno |
| `modelo_knn_actividad.joblib` | El modelo ya entrenado (escalador y KNN en un solo archivo) |
| `requirements.txt` | Librerías que se necesitan |

## El dataset

Cada registro tiene tres mediciones y la actividad:

| Columna | Qué es |
|---|---|
| `Variacion_Aceleracion` | Qué tanto se mueve el brazo (en g) |
| `Pulso` | Frecuencia cardíaca (latidos por minuto) |
| `Pasos_Por_Minuto` | Cadencia de los pasos |
| `Actividad` | Reposo, Caminar o Correr (lo que se quiere predecir) |

Los datos son **simulados**: los generamos con distribuciones normales con valores típicos de cada actividad y una
semilla fija, así que siempre salen los mismos. Para que no fuera demasiado fácil, una parte de las personas que
caminan lo hace rápido y una parte de las que corren trota suave, así que Caminar y Correr se traslapan un poco.

## Cómo funciona KNN

KNN guarda todos los ejemplos de entrenamiento. Para clasificar un dato nuevo calcula la distancia a todos, se queda
con los K más cercanos y cada uno vota con su clase. Gana la clase que más veces aparece.

## Qué hace el cuaderno

1. Genera el dataset y lo guarda en `dataset_actividad_fisica.csv`.
2. Lo explora: revisa que no falten datos, que las clases estén balanceadas y grafica las variables.
3. Lo divide en 80 % para entrenar y 20 % para probar (`stratify` para mantener las proporciones).
4. Compara el resultado con y sin escalar las variables (KNN usa distancias, así que hay que escalar).
5. Busca el mejor K con validación cruzada de 5 partes, probando los impares del 1 al 31.
6. Prueba también `weights` (`uniform` o `distance`) y `metric` (`euclidean` o `manhattan`).
7. Entrena el modelo final y lo evalúa con el conjunto de prueba: exactitud, reporte por clase y matriz de confusión.
8. Dibuja las regiones de decisión y los vecinos de un dato dudoso.
9. Clasifica datos nuevos y guarda el modelo con `joblib`.

## Resultados

Con los datos de este cuaderno el mejor valor fue **K = 23** (`uniform`, distancia euclidiana) y el modelo acertó
alrededor del **98.5 %** de los 2,400 registros de prueba. Reposo se reconoce sin errores. Los pocos errores son entre
Caminar y Correr, que es donde se traslapan las clases. La exactitud en entrenamiento (98.4 %) casi es igual a la de
prueba, así que no hay sobreajuste.

## Cómo ejecutarlo

En Google Colab: se sube el cuaderno (Archivo > Subir cuaderno) y se ejecuta todo (Entorno de ejecución > Ejecutar
todo). No hay que instalar nada.

En la computadora:

```bash
pip install -r requirements.txt
jupyter notebook knn_actividad_fisica.ipynb
```

Para usar el modelo guardado sin volver a entrenar:

```python
import joblib
import pandas as pd

modelo = joblib.load("modelo_knn_actividad.joblib")
dato = pd.DataFrame({"Variacion_Aceleracion": [0.40], "Pulso": [100], "Pasos_Por_Minuto": [110]})
print(modelo.predict(dato))   # ['Caminar']
```

## Cosas que notamos

- Escalar las variables es la práctica correcta en KNN. Aquí el efecto fue pequeño (98.1 % sin escalar contra
  98.5 % escalando, con K = 5) porque los pasos por minuto ya separan bien las actividades.
- K muy chico se fija en el ruido y K muy grande promedia demasiado. El mejor K salió de la validación cruzada, no del
  conjunto de prueba.
- KNN es lento con muchos datos porque calcula la distancia a todos los ejemplos guardados cada vez que clasifica.
- Como los datos son simulados, la exactitud es más alta de lo que sería con mediciones de personas reales.
