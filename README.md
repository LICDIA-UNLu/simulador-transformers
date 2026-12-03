# Simulador de Transformer

Simulador visual que muestra, paso a paso, cómo la frase "Cuenta una historia." atraviesa un Transformer. Está pensado para proyectar en clase en *Aprendizaje Profundo* (Diplomatura en IA Generativa, Universidad Nacional de Luján). Se desarrolló en el marco del Laboratorio de Ciencia de Datos & Inteligencia Artificial (LICDIA).

## Variantes

- **Encoder-only**: tokenización, embeddings, encoding posicional, self-attention, Add & Norm, feed-forward y capas apiladas.
- **Decoder-only**: masked self-attention, capa Linear con W<sub>vocab</sub>, softmax sobre las candidatas y generación autorregresiva hasta EOS.
- **Encoder-decoder**: el encoder procesa el prompt y el decoder usa cross-attention, con Q del decoder y K y V del encoder, como en T5 o en traducción.

Cada variante tiene su dirección: `index.html#encoder-only`, `index.html#decoder-only` e `index.html#encoder-decoder`.

Al pie del panel, un esquema de la arquitectura, redibujado del de Vaswani et al. (2017), marca en rojo la parte que se está viendo. Lo que la variante no usa queda casi borrado.

## Valores

Los tokens, los IDs, los embeddings (d = 3), el encoding posicional, las matrices W<sub>Q</sub>, W<sub>K</sub> y W<sub>V</sub> y la tabla de Q, K y V son los de las diapositivas de la materia. El decoder-only usa otro vocabulario, con sus propios IDs.

Las diapositivas siguen a "Cuenta" en la primera capa del encoder: su atención con todas las palabras, el Add & Norm y la salida de la feed-forward son los de las diapositivas. Los demás tokens usan las mismas fórmulas. Lo que las diapositivas no traen (los pesos de la feed-forward, las capas 2 a N, el decoder y la cross-attention) se calcula en el navegador con pesos fijos y se marca como ilustrativo. En la primera capa, el sesgo b<sub>2</sub> de la feed-forward se elige para que la salida de "Cuenta" coincida con la de las diapositivas.

## Uso

Es un único archivo autocontenido, sin dependencias: se abre `index.html` en cualquier navegador moderno, o la versión publicada en GitHub Pages. Se recorre con los botones Anterior, Reproducir y Siguiente, con las flechas del teclado y la barra espaciadora, o con la barra de pasos. En los pasos de atención, un clic en un token muestra sus pesos.
