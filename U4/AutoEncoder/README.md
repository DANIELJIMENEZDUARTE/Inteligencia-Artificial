# Autoencoder convolucional para quitar ruido en imágenes de ropa

Materia: Fundamentos de Inteligencia Artificial
Alumno: Daniel Jimenez Duarte
No. de control: 23170198

## ¿De qué trata?

Hice un **autoencoder convolucional** con PyTorch. Un autoencoder es una red que aprende a reconstruir su entrada: el
encoder comprime la imagen en un vector pequeño (el espacio latente) y el decoder la vuelve a armar a partir de ese
vector. En lugar de solo copiar imágenes, lo usé para **quitar ruido**: a la red le doy una imagen de ropa con ruido y
le pido que regrese la imagen limpia. Como el vector latente es mucho más chico que la imagen, la red no puede
memorizar el ruido y aprende solo la forma de cada prenda.

## Archivos de esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `autoencoder_denoising.ipynb` | Cuaderno con todo el trabajo: datos, modelo, entrenamiento, resultados y guardado |
| `requirements.txt` | Librerías que se necesitan |

## Dataset

**Fashion-MNIST**: 70,000 imágenes de ropa en escala de grises de 28 × 28 píxeles, con 10 tipos de prenda (camiseta,
pantalón, suéter, vestido, abrigo, sandalia, camisa, tenis, bolsa y bota). Trae 60,000 para entrenar y 10,000 para
probar. Del conjunto de entrenamiento aparté el 10 % para validación. El cuaderno lo descarga solo con `torchvision`,
no hay que subir archivos ni conectar Google Drive.

## El modelo

| Parte | Capa | Salida |
|---|---|---|
| Encoder | Conv2d (32 filtros, stride 2) + ReLU | 32 × 14 × 14 |
| Encoder | Conv2d (64 filtros, stride 2) + ReLU | 64 × 7 × 7 |
| Encoder | Flatten + Linear | vector latente de 32 números |
| Decoder | Linear + ReLU + Unflatten | 64 × 7 × 7 |
| Decoder | ConvTranspose2d (32 filtros, stride 2) + ReLU | 32 × 14 × 14 |
| Decoder | ConvTranspose2d (1 filtro, stride 2) + Sigmoid | 1 × 28 × 28 |

Cada imagen de 784 píxeles se comprime a 32 números. El modelo tiene unos 241,000 parámetros.

## Cómo se entrena

- Pérdida: **MSE** entre la imagen que regresa la red y la imagen **limpia** original.
- Optimizador Adam con learning rate de 0.001, lotes de 128 y 10 épocas.
- A cada lote se le suma **ruido gaussiano** (desviación de 0.4, con los píxeles entre 0 y 1). El ruido es nuevo en
  cada lote, así que la red nunca ve la misma imagen con el mismo ruido dos veces.
- Para validación y prueba el ruido se fija con una semilla, para que las comparaciones sean justas.

## Qué muestra el cuaderno

1. Ejemplo de una prenda con distintos niveles de ruido.
2. Curva de pérdida de entrenamiento y validación.
3. **PSNR** (en decibeles, más alto es mejor) de la imagen con ruido contra la imagen limpiada, con las 10,000
   imágenes de prueba.
4. Comparación visual: original, con ruido, vector latente (32 barras) e imagen limpiada.
5. El espacio latente proyectado a 2D con PCA y coloreado por tipo de prenda.
6. El error de reconstrucción de cada tipo de prenda.
7. El PSNR con distintos niveles de ruido (de 0.1 a 0.8) para ver hasta dónde funciona la red.
8. Guardado de los pesos en `autoencoder_denoising_fashion.pth` y comprobación de que al cargarlos se obtiene la
   misma salida.

Al final el cuaderno imprime un resumen con los números de esa ejecución (PSNR antes y después, prenda más fácil y más
difícil, y pérdida final).

## Cómo ejecutarlo

En Google Colab: se sube el cuaderno (Archivo > Subir cuaderno) y se ejecuta todo (Entorno de ejecución > Ejecutar
todo). Con GPU (T4) tarda unos minutos y con CPU un poco más. No hay que instalar nada.

En la computadora:

```bash
pip install -r requirements.txt
jupyter notebook autoencoder_denoising.ipynb
```

## Cosas que noté

- No usa las etiquetas para entrenar: compara la salida con la imagen limpia. Por eso es aprendizaje no supervisado
  (las etiquetas solo sirven para colorear las gráficas).
- El cuello de botella es lo que quita el ruido: con solo 32 números la red no puede guardar el ruido al azar.
- Limpiar también suaviza detalles finos, así que las prendas con textura se reconstruyen peor que las lisas.
- Funciona mejor con niveles de ruido parecidos al del entrenamiento; con mucho más ruido pierde detalle.
- Se puede mejorar con más épocas, un vector latente más grande o más capas convolucionales.
