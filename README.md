# Simulador de Transformer

Simulador visual e interactivo que muestra, paso a paso, cómo la frase *"Cuenta una historia."* atraviesa un Transformer, desde la tokenización hasta la predicción del token siguiente, y cómo se entrena. Con vectores de dimensión 3, cada cuenta puede seguirse con lápiz y papel.

Se usa en *Aprendizaje Profundo*, materia de la Diplomatura en IA Generativa de la Universidad Nacional de Luján, y se desarrolló en el [Laboratorio de Ciencia de Datos & Inteligencia Artificial (LICDIA)](https://licdia.unlu.edu.ar/).

**[Abrir el simulador](https://licdia-unlu.github.io/simulador-transformers/)**

![Self-attention de "Cuenta" en el encoder, con el peso α hacia cada palabra y el embedding contextualizado que resulta](imagenes/self-attention.png)

## Variantes

Las tres variantes parten de la misma frase y de los mismos embeddings, de modo que las diferencias entre arquitecturas quedan a la vista.

| Variante | Recorrido | Modelos de referencia |
|---|---|---|
| [Encoder‑only](https://licdia-unlu.github.io/simulador-transformers/#encoder-only) | Tokenización, embeddings, encoding posicional, self-attention, Add & Norm, feed-forward y capas apiladas, hasta el embedding contextualizado de cada token | BERT |
| [Decoder‑only](https://licdia-unlu.github.io/simulador-transformers/#decoder-only) | El prompt entra como mensaje de chat, dentro de una plantilla con tokens de rol. Masked self-attention, capas apiladas, capa Linear con W<sub>vocab</sub>, softmax y la respuesta, que se genera de a un token hasta `<\|end\|>` | GPT |
| [Encoder‑decoder](https://licdia-unlu.github.io/simulador-transformers/#encoder-decoder) | El encoder procesa el prompt y el decoder genera la traducción *"Tell a story."* con cross-attention, donde Q sale del decoder y K y V salen del encoder | T5 |

<table>
  <tr>
    <td width="50%"><img src="imagenes/masked-self-attention.png" alt="Matriz de masked self-attention del decoder-only, con los tokens posteriores enmascarados con menos infinito"></td>
    <td width="50%"><img src="imagenes/cross-attention.png" alt="Cross-attention del encoder-decoder: el token a del decoder mira a los tokens del encoder"></td>
  </tr>
  <tr>
    <td align="center"><b>Decoder-only.</b> La máscara triangular impide que cada token mire hacia adelante.</td>
    <td align="center"><b>Encoder-decoder.</b> El token "a" del decoder mira sobre todo a "historia".</td>
  </tr>
</table>

Al pie del panel, un esquema de la arquitectura redibujado del de Vaswani et al. (2017) marca en rojo la parte que se está viendo. Lo que la variante no usa queda casi borrado.

## Modo entrenamiento

El interruptor de arriba a la derecha pasa de la inferencia al entrenamiento, en la misma variante. Cada variante muestra su forma de entrenar, con la pérdida y la retropropagación.

| Variante | Entrenamiento |
|---|---|
| [Encoder‑only](https://licdia-unlu.github.io/simulador-transformers/#encoder-only-entrenamiento) | Se oculta "una" con [MASK] y el modelo la predice. La pérdida es −ln p("una") y la retropropagación ajusta W<sub>Q</sub>, W<sub>K</sub> y W<sub>V</sub> |
| [Decoder‑only](https://licdia-unlu.github.io/simulador-transformers/#decoder-only-entrenamiento) | La frase es la entrada y, corrida un lugar, el objetivo. Teacher forcing, pérdida promedio de las posiciones y gradiente hasta W<sub>vocab</sub> y los embeddings |
| [Encoder‑decoder](https://licdia-unlu.github.io/simulador-transformers/#encoder-decoder-entrenamiento) | El par *"Cuenta una historia."* y *"Tell a story."*, la salida desplazada con BOS como entrada del decoder, teacher forcing frente a la generación token por token y el gradiente que llega al encoder por la cross-attention |

![Teacher forcing en el encoder-decoder: el decoder recibe la salida desplazada completa y predice las cinco posiciones en una sola pasada](imagenes/teacher-forcing.png)

## Uso

El simulador está pensado para proyectar en clase. El escenario mantiene la proporción 16:9 y se adapta a la ventana sin barras de desplazamiento. En un teléfono se usa en horizontal: en vertical pide girarlo.

| Acción | Cómo |
|---|---|
| Avanzar y retroceder | Botones Siguiente y Anterior, flechas → y ←, o AvPág y RePág (las teclas que envían los punteros de presentación). En pantallas táctiles, deslizando el dedo |
| Reproducir y pausar | Botón Reproducir o barra espaciadora |
| Saltar a un paso | Barra de pasos, debajo del título |
| Cambiar de variante | Selector arriba a la derecha, o la dirección con `#encoder-only`, `#decoder-only` o `#encoder-decoder` |
| Pasar a inferencia o entrenamiento | Interruptor arriba a la derecha, o la dirección con `-entrenamiento` al final, por ejemplo `#decoder-only-entrenamiento` |
| Elegir el token que mira | Clic en un token durante los pasos de atención |

## Origen de los valores

Los números del ejemplo siguen las diapositivas de la clase *Arquitectura de Transformers* de la materia. Lo que las diapositivas no traen se calcula en el navegador con pesos fijos, y el simulador lo indica con un cartel de valores ilustrativos.

| Parte | Origen |
|---|---|
| Tokens, IDs, embeddings (d = 3) y encoding posicional | Diapositivas. El decoder-only usa otro vocabulario, con sus propios IDs |
| Matrices W<sub>Q</sub>, W<sub>K</sub> y W<sub>V</sub> y tabla de Q, K y V | Diapositivas |
| Self-attention, Add & Norm y salida de la feed-forward de "Cuenta" en la primera capa | Diapositivas |
| Self-attention de los demás tokens | Misma fórmula, calculada en el navegador |
| Plantilla de chat del decoder-only: tokens de rol, sus IDs y embeddings, y la respuesta | Ilustrativos. La plantilla es la de Phi-3, simplificada |
| Probabilidades del token siguiente en el decoder-only | Ilustrativas. Los logits se calculan como ln p, de modo que softmax devuelve esas probabilidades |
| Pesos de la feed-forward, capas 2 a N, decoder del encoder-decoder y cross-attention | Ilustrativos |
| Entrenamiento: embedding de [MASK], probabilidades antes y después del ajuste y gradiente de W<sub>Q</sub>, W<sub>K</sub> y W<sub>V</sub> | Ilustrativos. La pérdida de cada posición y su promedio se calculan con esas probabilidades |

En la primera capa del encoder, el sesgo b<sub>2</sub> de la feed-forward se elige para que la salida de "Cuenta" coincida con la de las diapositivas.

## Ejecución local

Todo el simulador está en `index.html`, con el HTML, el CSS y el JavaScript juntos, sin frameworks ni paso de compilación. Basta con abrirlo en un navegador moderno. La única dependencia externa es la tipografía Comfortaa de Google Fonts; sin conexión se usa una tipografía del sistema.

El código está escrito en español y organizado en secciones: datos de las diapositivas, cuentas, valores ilustrativos, escenas de cada variante, textos del panel y controles.

```
index.html   el simulador completo
imagenes/    capturas de este README
```

## Referencias

- Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł. y Polosukhin, I. (2017). Attention Is All You Need. En *Advances in Neural Information Processing Systems 30*. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)
- Devlin, J., Chang, M.-W., Lee, K. y Toutanova, K. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. En *Proceedings of NAACL-HLT 2019*. [arXiv:1810.04805](https://arxiv.org/abs/1810.04805)
