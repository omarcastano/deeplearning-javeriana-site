# Sitio del curso Aprendizaje Profundo

Generado automáticamente desde el repositorio privado del curso. No editar a mano: los cambios se sobrescriben en cada commit.

**Panel interactivo:** https://omarcastano.github.io/deeplearning-javeriana-site/

---


# Mapa del curso: Redes neuronales

Unidades y secciones. Los cambios de cada sección se anotan en index.html.

**Esta es la propuesta de modificación del curso.** Todas las secciones están listas para revisión.

## Uso de IA: cómo la usan los estudiantes en las Evaluaciones

**Para quien revisa la propuesta, dos puntos:**

- **Qué significa «uso de IA»:** el estudiante usa la IA de manera **responsable** y **documenta cómo la usó**.
- **A quién se refiere:** al uso que harán los **estudiantes** al desarrollar sus actividades (no al uso que hizo el docente para preparar el material).

**Enfoque: aprender por uno mismo y luego validar con una IA.** Lo más responsable es que la IA no reemplace el aprendizaje, sino que lo revise:

1. **Resolver sin IA.** El estudiante (o el grupo) resuelve cada punto por su cuenta, con la guía de la Acción y el libro.
2. **Contrastar con una IA.** Le muestra su solución a la IA de su preferencia (Claude, Gemini, ChatGPT u otra) y le pide que la *revise*: errores, decisiones discutibles y alternativas. No le pide que la resuelva.
3. **Verificar.** La IA puede equivocarse: cada respuesta se comprueba con el código, las curvas o el libro antes de cambiar algo.
4. **Decidir y justificar.** Se anota en qué coincidían, en qué diferían y qué se decidió y por qué.

**Cómo se documenta y dónde está:** las cuatro Evaluaciones nuevas (M1 U1, M1 U2, M2 U1 y M2 U2) traen en la página el bloque «Uso de IA generativa» y, al final del notebook, la sección «Validación con IA»: IA usada, qué se le pidió, qué respondió, comparación, decisión por numeral y una declaración de uso (quien no usó IA, lo declara). Es parte de la entrega y no cambia los porcentajes. Lo que se revisa no es que la IA dé la razón, sino que el estudiante entienda y pueda justificar cada decisión. En cada sección, el cambio aparece como «Uso de IA generativa (nuevo)».

## Cambios generales

### 1. Cambiar de TensorFlow (y Keras) a PyTorch

PyTorch es un framework más usado que TensorFlow para deep learning, especialmente en LLMs, una de las mayores aplicaciones de hoy.

#### Por qué

- **La investigación ya usa PyTorch.** En 2026, cerca del 85 % de los artículos usan PyTorch y cerca del 15 %, TensorFlow.
- **La comunidad y la industria lo adoptaron.** PyTorch tiene más descargas y más modelos publicados (ver tabla).
- **TensorFlow pierde soporte.** Hugging Face dejó a PyTorch como único backend de su librería Transformers desde la versión 5 y retiró el soporte de TensorFlow y Flax. Google enfoca TensorFlow en seguridad y errores, y pone su trabajo de IA generativa en JAX y PyTorch.
- **Empresas grandes trabajan con PyTorch.** OpenAI, Meta, Tesla y Hugging Face usan PyTorch como base de buena parte de su trabajo.

#### Artículos de investigación (2018 a 2026)

*(Gráfica disponible en [index.html](https://omarcastano.github.io/deeplearning-javeriana-site/index.html))*

2024 usa el punto medio de los rangos (PyTorch 69 %, TensorFlow 8,5 %).

#### Uso actual

| Fuente | PyTorch | TensorFlow |
| --- | --- | --- |
| Descargas PyPI (ago 2026) | 86,2 M/mes | 16,7 M/mes (5,2:1) |
| Modelos en Hugging Face (oct 2026) | 242.652 | 17.479 (14:1) |

### 2. Unificar términos y notación con un glosario único

Todas las páginas, presentaciones y notebooks de la versión nueva usan los mismos términos y la misma notación. El glosario está en `GLOSARIO.md`.

#### Qué se unificó

- **Términos en inglés** donde la traducción sonaba rara: backpropagation, forward pass, backward pass, step, learning rate, loss, accuracy, test, dataset, overfitting y underfitting, early stopping, data augmentation, transfer learning, pretrained, fine-tuning, padding, feature map, flatten, gate (forget, input, output, update y reset gate), time step, batch y minibatch, learning rate scheduler, gradient clipping, dropout, batch normalization, stride, pooling y kernel. Antes se mezclaban con «pérdida», «exactitud», «prueba», «base de datos», «sobreajuste», «compuerta», «aplanar», «tasa de aprendizaje», «lote», «minilote», «parada temprana», «recorte del gradiente», etc.
- **Términos en español**: época, descenso por gradiente, muestra (en vez de «ejemplo» o «instancia»), neurona (en vez de «unidad»), peso, parámetro y sesgo. SGD es el descenso por gradiente con minibatches; con un dato a la vez, «SGD puro».
- **Notación**: sesgo w0 (el repaso de regresión lineal usaba b), pesos w (transfer learning usaba θ), gradiente ∇wL, capa con [l] (las RNN usaban (ℓ)), horizonte Ty (antes H, que es el alto de la imagen), y ncapas, n, nclases para contar capas, neuronas y clases (la presentación de CNN usaba L, M y S). También quedaron fijos η para el learning rate, N para las muestras, m para el tamaño del minibatch, d para las variables de entrada, H, W y C para el alto, el ancho y los canales de una imagen (salida oh, ow) y K, f, s y p para los filtros, su tamaño, el stride y el padding.
- **Trato**: nosotros al explicar, tú en las instrucciones individuales y ustedes en las tareas de grupo; se quitó el «usted» de la Evaluación de M1 U1 (individual, en tú) y los notebooks de las Evaluaciones en grupo (M1 U2, M2 U1 y M2 U2) hablan de ustedes («qué deben resolver»).
- **Encabezados** de las presentaciones con el mismo formato: «Módulo N · Unidad M · nombre de la unidad · sección». Antes, las de M2 U1 decían «Unidad 1 · Componentes fundamentales» (el nombre de M1 U1) y la de preguntas de M1 U1 decía «Experiencia 3», aunque está en la Reflexión.

Quedan dos puntos por decidir, anotados en `GLOSARIO.md`: «paso» como forma corta de time step en M2 U2 y el separador decimal (coma en el texto, punto en el código). Los valores de `data-antes` (lo que decía la versión anterior) y las carpetas `anterior/` no se tocaron. `scripts/verificar_terminologia.py` avisa en cada commit si reaparece un término viejo.

### 3. Notebooks con un formato común

Los notebooks de la versión nueva son de dos tipos y cada tipo abre y cierra siempre igual, para que el estudiante sepa desde el inicio qué hará y qué se espera de él.

#### Notebooks de aprendizaje (Experiencia, Acción y Material Complementario)

- **Al inicio:** una tabla «Etapas y qué vas a aprender» con cada etapa, qué se hace en ella y qué se aprende, y el aviso de que el notebook no se entrega ni se califica.
- **Al final:** siempre un **Resumen** de lo aprendido (antes algunos no lo tenían: el repaso de regresión lineal sí; el de la CNN básica, los de RNN, LSTM y GRU y el de arquitecturas, no) y, si hay ejercicios, una sección «Ejercicios (opcionales)» con la nota de que no se entregan ni se califican.
- Las etapas de los notebooks de configuración de redes profundas y de optimizadores, que estaban numeradas como secciones, se llaman ahora «Etapa N», como en los demás.
- **El entrenamiento va en una clase** (con métodos como `train_epoch`, `evaluate` y `fit`) y el texto explica solo lo nuevo de cada notebook; lo que ya se vio queda en código con comentarios breves. La excepción es el repaso de regresión lineal, que arma el ciclo paso a paso.
- **Cada notebook es independiente:** descarga sus datos por su cuenta y se puede ejecutar en Jupyter o en Google Colaboratory.

#### Notebooks evaluativos (Evaluación)

- **Al inicio:** «Qué deben resolver, qué deben hacer y qué se revisa» (en la Evaluación de M1 U1, que es individual, «qué debes…»): tabla con los puntos a resolver (y en qué etapa), lo que hay que hacer y los criterios con que se revisa. Las Evaluaciones se entregan y se califican; las de M1 U2, M2 U1 y M2 U2 son en grupos de tres personas.
- **Al final:** sin resumen y sin ejercicios adicionales: termina en lo último que pide el enunciado y en la sección «Validación con IA» (ver «Uso de IA», al inicio de esta página).

### 4. Un solo libro guía: Géron, edición con PyTorch

La lectura de cada unidad pasa a un solo libro: *Hands-On Machine Learning with Scikit-Learn and PyTorch*, de Aurélien Géron.

- **Antes:** M1 U1 leía a Chollet (*Deep Learning with Python*), y M1 U2, M2 U1 y M2 U2 usaban la edición de Géron con Keras y TensorFlow (y, en M2 U2, a Murphy), con pasos para entrar por EBSCO.
- **Ahora:** la lectura obligatoria está en el Contexto de cada unidad: capítulo 4 (Linear Regression y Gradient Descent) y capítulos 9 y 10 en M1 U1, capítulo 11 en M1 U2, capítulo 12 en M2 U1 y capítulo 13 en M2 U2. En la Experiencia, cada presentación cita las secciones del libro como lectura complementaria, sin botón.

### 5. Presentaciones interactivas propias en lugar de Genially y videos

Los Genially y varios videos de YouTube se reemplazan por 13 presentaciones HTML con actividades para explorar, y cada una va con su notebook.

- **Qué sale:** los Genially de regresión lineal y funciones de activación (M1 U1), de dificultades de las redes (M1 U2), de convolución (M2 U1) y de redes recurrentes (M2 U2), y los videos sobre regularización (M1 U2) y motivaciones de las redes recurrentes (M2 U2). Se conservan los videos de aplicaciones (M1 U1) y de motivaciones de las convolucionales (M2 U1).
- **Qué entra:** 2 presentaciones en M1 U1, 4 en M1 U2, 3 en M2 U1 y 4 en M2 U2, y en las cuatro unidades una presentación de preguntas para la Reflexión.
- **Temas nuevos:** introducción al backpropagation (M1 U1); optimizadores, learning rate schedulers y datos desde disco (M1 U2); Hugging Face y data augmentation como práctica propia (M2 U1); la LSTM y la GRU con sus gates y las cuatro arquitecturas, centradas en pronóstico de series de tiempo (M2 U2).
- **Temas que salen:** las GANs (M2 U1) y la capa Attention y el Transformer para traducción (M2 U2).

### 6. Reflexión, Acción y Evaluación con el mismo esquema en las cuatro unidades

Cada unidad cierra igual: primero se consolida con preguntas, luego se hace un ejemplo guiado y al final se aplica lo mismo a un problema nuevo.

- **Reflexión:** antes, una lista de preguntas abiertas (M1 U1), una tabla comparativa (M1 U2) o una hipótesis en grupo (M2 U1 y M2 U2); ahora, preguntas de selección múltiple en una presentación interactiva (7 en M1 U1 y 9 en cada una de las otras unidades), con retroalimentación inmediata. No se entrega ni se califica.
- **Acción:** es individual y no se entrega. En M1 U1, la red inicial de dígitos y su mejora; en M1 U2, M2 U1 y M2 U2, un ejemplo guiado con una sola red que aplica todo lo de la unidad (MNIST, Flowers102 y alquileres de bicicletas); en esas tres, antes eran scripts incompletos o una comparación de optimizadores, en grupo. Es la referencia para resolver la Evaluación.
- **Evaluación:** el mismo procedimiento de la Acción con un problema nuevo: Fashion-MNIST (M1 U1, individual), el bosón de Higgs (M1 U2), imágenes satelitales EuroSAT (M2 U1) y contaminación del aire de Pekín (M2 U2), estas tres en grupos de tres personas y con seis numerales. Se entrega el notebook ejecutado y vale el 100 %.
- **Qué sale:** los debates «Consolidación del aprendizaje», los foros con nota y los documentos de hipótesis y bitácora. En M1 U2, M2 U1 y M2 U2 la nota se repartía antes entre la implementación (70 %) y la hipótesis, el foro o el debate.
- **Uso de IA:** cada Evaluación incluye la validación con IA (ver el punto 7).

### 7. Uso responsable de la IA en las Evaluaciones

Los estudiantes primero resuelven por su cuenta y después contrastan con una IA de su preferencia (Claude, Gemini, ChatGPT u otra) para validar, no para resolver; y documentan cómo la usaron. Se refiere al uso de los estudiantes, no al del docente.

- **Enfoque:** resolver sin IA, contrastar con una IA que *revise* la solución (errores, decisiones discutibles y alternativas), verificar cada respuesta con el código, las curvas o el libro, y decidir y justificar.
- **Dónde está:** las cuatro Evaluaciones nuevas (M1 U1, M1 U2, M2 U1 y M2 U2) traen en la página el bloque «Uso de IA generativa» y, al final del notebook, la sección «Validación con IA»: IA usada, qué se le pidió, qué respondió, comparación, decisión por numeral y una declaración de uso (quien no usó IA, lo declara).
- **Cómo se califica:** es parte de la entrega y no cambia los porcentajes. Se revisa que el estudiante entienda y pueda justificar cada decisión, no que la IA le dé la razón.
- La explicación para quien revisa está en «Uso de IA», al inicio de esta página, y en cada Evaluación el cambio aparece como «Uso de IA generativa (nuevo)».

### 8. Material Complementario en PyTorch

De los 9 notebooks de Keras, 6 pasan a PyTorch y 3 se quitan porque ya se explican en las unidades (early stopping, dropout con búsqueda de hiperparámetros y carga de datos masivos). El de modelos secuenciales queda solo con la red bidireccional. Cada uno conserva su versión anterior; ver el apartado «Material Complementario», después del Módulo 2.

## Módulo 1: Conceptos básicos y buenas prácticas dentro del aprendizaje profundo

## Unidad 1: Componentes fundamentales de las redes neuronales

1. Introducción  
   **Introducción: de un texto breve a una presentación de la unidad**  
   **Archivos que cambian:**
   - Ninguno: la introducción no tiene archivos adjuntos.
   **Textos que cambian en la Introducción:**
   - **Introducción (reescrita):** antes decía que se estudiarían la definición, las componentes y las aplicaciones de una red neuronal profunda; ahora parte de lo que el estudiante ya conoce del aprendizaje de máquina tradicional (ajustar un modelo como la regresión lineal), explica qué aporta una red neuronal (muchas neuronas, cada una una regresión lineal con función de activación, organizadas en capas) y dice que al final construiremos, entrenaremos y evaluaremos una red totalmente conectada en PyTorch.
   - **¿Cómo está organizada la unidad? (nuevo):** párrafo y lista con lo que se hace en cada momento (Contexto, Experiencia, Reflexión, Acción y Evaluación).
   - **Objetivo (ajustado):** el mismo objetivo, pero ahora habla de evaluar y de PyTorch.
   - **Sin cambios:** el título y las fechas de inicio y finalización.
   **Formato:** la página nueva marca los textos modificados y nuevos para los revisores (se ven con el modo revisión al abrirla desde este panel).
2. Contexto  
   **Recurso 1: del libro de Chollet al libro de Géron (PyTorch)**  
   **Archivos que cambian:**
   - Libro guía: antes ["Deep Learning with Python"](https://www.manning.com/books/deep-learning-with-python) (Chollet, 2017); ahora [*Hands-On Machine Learning with Scikit-Learn and PyTorch*](https://oreilly.com/library/view/hands-on-machine-learning/9798341607972/) (Aurélien Géron). El botón cambia de nombre y de destino.
   **Textos que cambian en el Contexto:**
   - Párrafo de invitación a la lectura: reescrito; antes pedía el capítulo 1 del libro de Chollet, ahora presenta el libro de Géron con PyTorch e indica la lectura obligatoria: capítulo 4 ("Linear Regression" y "Gradient Descent") y capítulos 9 y 10.
   - Recurso 2 (video de aplicaciones): el párrafo que lo presenta ahora empieza con «Observaremos el siguiente video…»; antes decía «Además, observaremos el siguiente video…».
   - Primer párrafo (éxito del aprendizaje profundo) y nota de acceso: sin cambios.
   **Formato:** la página nueva marca los textos y botones modificados para los revisores (se ven con el modo revisión al abrirla desde este panel).
3. Experiencia  
   **Recurso 1: del Genially de regresión lineal a la presentación interactiva y al notebook de repaso**  
   **Archivos que cambian:**
   - Presentación: se reemplaza el [Genially de regresión lineal](https://view.genially.com/641392da9b752f001850191d) por [`linear_regression.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_1/3_experiencia/nueva/linear_regression.html) (20 diapositivas en 8 etapas y un solo ciclo: el dataset; el modelo, una recta con dos parámetros; la loss, desde el error de una muestra hasta un solo número para todo el conjunto, con n variables de entrada y la superficie de la loss; el gradiente; el step y el learning rate; el ciclo de entrenamiento y cuándo termina, con una actividad para practicarlo; época, batch y minibatch; y la comparación de tres tamaños de batch, con otra actividad; cierra con un resumen de las ocho preguntas y preguntas para repasar).
   - Notebook nuevo: [`repaso_regresion_lineal.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_1/3_experiencia/nueva/repaso_regresion_lineal.ipynb), como complemento de la presentación.
   **Textos que cambian en la Experiencia:**
   - Párrafo nuevo antes del botón "Repaso de regresión lineal", que invita a ejecutar el notebook.
   - Párrafo de la presentación de regresión lineal: reescrito; antes decía «función de costo», parámetros, derivada y descenso por gradiente, con la frase «En este sentido, vamos a estudiar…»; ahora dice «función de loss», empieza directo con «Vamos a estudiar…» y menciona además batch, minibatch, step y época.
   - Los demás párrafos de este recurso: sin cambios.
   **Recurso 1: del Genially de funciones de activación a la presentación interactiva**  
   **Archivos que cambian:**
   - Presentación: se reemplaza el [Genially de funciones de activación](https://view.genially.com/641392cabe6bed0018eebd1a) por [`redes_neuronales.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_1/3_experiencia/nueva/redes_neuronales.html): de la regresión lineal a la red neuronal (neurona, capas, activación, red profunda y salida), el entrenamiento con un recuerdo del ciclo de la recta y una introducción intuitiva al backpropagation (qué es, sus cuatro pasos y por qué hace falta), y un laboratorio.
   **Textos que cambian en la Experiencia:**
   - Párrafo de la presentación de redes neuronales: reescrito; antes solo anunciaba la utilidad y los ejemplos de las funciones de activación más comunes, ahora cuenta que la presentación va de la regresión lineal como una neurona a capas y redes profundas, e incluye activaciones, capa de salida, pérdida, gradiente y optimizador.
   - Sin cambios: los videos, el párrafo de parámetros e hiperparámetros y el enlace al playground.
   **Formato:** las dos presentaciones se muestran dentro de una sola página de Experiencia, con las marcas de revisión (nuevo / modificado) para los revisores.
4. Reflexión  
   **Recurso 1: de la lista de preguntas a una presentación interactiva**  
   **Archivos que cambian:**
   - Presentación nueva: [`preguntas_redes_neuronales.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_1/4_reflexion/nueva/preguntas_redes_neuronales.html), que reemplaza la lista de tres preguntas abiertas (causas del éxito del aprendizaje profundo, aplicaciones distintas a las del video de Contexto y por qué se necesitan activaciones no lineales). Son siete preguntas de **selección múltiple** (cuatro opciones), con retroalimentación inmediata: la opción elegida se marca correcta o incorrecta y se explica por qué; cada pregunta se responde observando su actividad (el enunciado dice qué mover y qué mirar). Evalúan lo visto en la Experiencia: (1) la neurona como recta (peso y sesgo); (2) por qué apilar capas lineales no basta (la actividad dibuja la cadena de neuronas, de 2 a 10 capas, con el peso, el sesgo y la salida de cada una, y la recta equivalente); (3) qué cambia con la función de activación; (4) saturación y gradiente con sigmoide frente a ReLU; (5) capa de salida (tabla de neuronas, activación y loss, y por qué softmax o sigmoide); (6) qué se mantiene y qué cambia al entrenar una red profunda (forward, loss, backward, step); (7) laboratorio de capas ocultas y minibatch.
   **Textos que cambian en la Reflexión:**
   - Párrafo de introducción: reescrito; antes pedía resolver "los siguientes ítems", ahora remite a las preguntas de selección múltiple de la presentación y avisa que cada una indica al instante si la respuesta es correcta.
   - Nota ("esta actividad no representa una entrega y no es calificable"): sin cambios.
   **Formato:** la página nueva tiene margen centrado y marcas de revisión (nuevo / modificado) para los revisores.
5. Acción  
   **Recurso 1: de Keras/TensorFlow a PyTorch**  
   **Archivos que cambian:**
   - Notebook: sale [`Script1M1U1.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_1/5_accion/anterior/Script1M1U1.ipynb) (Keras/TensorFlow); llega [`Script1M1U1_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_1/5_accion/nueva/Script1M1U1_pytorch.ipynb) (PyTorch). El botón "Red Neuronal Inicial" abre el nuevo.
   - Botones de la nota: "TensorFlow" y "Keras" pasan a [Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) y [Build the Neural Network](https://docs.pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html) (tutoriales de PyTorch).
   **Textos que cambian en la Acción:**
   - Párrafo del script: reescrito; antes decía que construye una red de 3 capas con Keras, ahora con PyTorch.
   - Nota: reescrita; antes "Usaremos la librería Keras sobre TensorFlow…", ahora "Usaremos PyTorch, con el módulo `torch.nn`…".
   - Las dos modificaciones por hacer (más capas con accuracy mayor a 90 % y curvas de loss y accuracy): las mismas tareas con otros términos; «conjunto de prueba» pasa a «conjunto de test» y «función de costo» a «función de loss».
   - Sin cambios: el párrafo de Jupyter/Colab.
   - Se quita: el párrafo del debate «Consolidación del aprendizaje» con su enlace al LMS. La Acción se hace de forma individual y autónoma, sin publicar nada en ningún foro.
   **Formato:** la página nueva tiene margen centrado y marcas de revisión (nuevo / modificado) para los revisores.
6. Evaluación  
   **Recurso 1: de Keras/TensorFlow a PyTorch y nuevo enunciado**  
   **Archivos que cambian:**
   - Notebook: sale [`Script2M1U1.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_1/6_evaluacion/anterior/Script2M1U1.ipynb) (Keras/TensorFlow); llega [`Script2M1U1_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_1/6_evaluacion/nueva/Script2M1U1_pytorch.ipynb) (PyTorch). El botón "Actividad: Redes Neuronales" abre el nuevo.
   **Textos que cambian en la Evaluación:**
   - Criterio 1: antes pedía la API funcional de Keras; ahora una red densa en PyTorch con `nn.Sequential` o una clase que herede de `nn.Module`.
   - Criterio 2: antes fijaba `batch_size`; ahora el tamaño del batch es el número de instancias de entrenamiento (full-batch).
   - Criterio 3: antes pedía una búsqueda de hiperparámetros (capas, unidades y funciones de activación) maximizando el accuracy; ahora pide probar **al menos 3 configuraciones diferentes**, con al menos una variación en el número de capas y en las neuronas por capa (la activación es ReLU en todas, como en la guía; antes se variaban también las funciones de activación), para ver si se nota algún cambio en las métricas. La mejor se elige con el conjunto de **validación** (antes, con prueba) y debe superar 78 % de accuracy en prueba. El notebook cambia igual (sección 3.3 «Comparación de configuraciones»).
   - Criterio 4: las gráficas son para entrenamiento y **validación** (antes, entrenamiento y prueba), y se reporta el accuracy en prueba al final.
   - Redacción de los criterios: pasa de la tercera persona («debe realizarse», «añada», «obtenga») al tuteo («debes probar», «añade», «obtén»); «función de costo» pasa a «función de loss» y «conjunto de prueba» a «conjunto de test». En el criterio 4, «(no realizar búsqueda de hiperparámetros)» pasa a «(sin probar otras configuraciones)».
   - Sin cambios: el entregable (100 %) y los enlaces al LMS.
   **Uso de IA generativa (nuevo): primero se resuelve y después se contrasta con una IA**  
   **Archivos que cambian**
   - Notebook: [`Script2M1U1_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_1/6_evaluacion/nueva/Script2M1U1_pytorch.ipynb) termina ahora con la sección «Validación con IA» (nueva): una tabla con un renglón por punto para anotar qué se le pidió a la IA, qué respondió, en qué coincidía o difería la solución y qué se decidió, y una declaración de uso. En la introducción hay un paso y un criterio nuevos que explican el orden: primero se resuelve, después se contrasta.
   **Textos que cambian en la Evaluación**
   - **Uso de IA generativa (nuevo):** antes la página no decía nada sobre la IA; ahora explica en cuatro pasos cómo la usa el estudiante: resolver sin IA, contrastar con la IA de su preferencia (Claude, Gemini, ChatGPT u otra) pidiéndole que *revise* y no que resuelva, verificar lo que responde y decidir con justificación; y dónde se documenta.
   - **Entregable (modificado):** además de la implementación, la sección «Validación con IA» es parte de la entrega; sin ella la entrega queda incompleta. No cambian los porcentajes.
   **Formato:** la página nueva tiene margen centrado y marcas de revisión (nuevo / modificado) para los revisores.

## Unidad 2: Buenas prácticas para la construcción de modelos de aprendizaje profundo

1. Introducción  
   **Introducción: de «ajustar bien los componentes» a reconocer y corregir los problemas del entrenamiento**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Introducción**
   - **Introducción (reescrita):** antes decía que el funcionamiento de las redes depende del correcto ajuste de sus componentes y que, al finalizar, se podrían implementar metodologías para obtener resultados favorables de forma sistemática; ahora parte de la unidad anterior (que el entrenamiento termine no garantiza que la red acierte con datos que nunca vio), cuenta qué puede pasar (underfitting, overfitting, gradientes que explotan o se desvanecen, entrenamiento lento y datos que no caben en la memoria), anuncia las herramientas del libro guía que se estudian (funciones de activación e inicialización de pesos, Batch Normalization, gradient clipping, optimizadores y learning rate schedulers, regularización, dropout y early stopping) y termina en que podremos implementar metodologías que le permitan a una red profunda obtener resultados favorables de forma sistemática, usando PyTorch.
   **¿Cómo está organizada la unidad? (nuevo)**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Introducción**
   - **Subtítulo, párrafo y lista (nuevos):** describen los cinco momentos de la unidad (Contexto, Experiencia, Reflexión, Acción y Evaluación) con lo que se hace en cada uno: la lectura del capítulo 11 y la presentación sencilla del Contexto; los cuatro temas de la Experiencia (underfitting y overfitting, gradientes inestables, optimizadores y learning rate schedulers, y datos desde disco); las preguntas interactivas de la Reflexión; el notebook guiado con MNIST de la Acción; y la actividad en grupo con el bosón de Higgs de la Evaluación. La versión anterior no tenía este bloque.
   **Objetivo: de «procesos que potencian» a reconocer y corregir problemas en PyTorch**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Introducción**
   - **Objetivo (modificado):** antes hablaba de comprender los procesos que potencian el funcionamiento de las redes neuronales profundas a través del ajuste de sus componentes; ahora dice «procesos que mejoran», agrega entre paréntesis reconocer el underfitting, el overfitting y los gradientes inestables, y corregirlos, y termina en «de forma sistemática en PyTorch».
   - **Sin cambios:** el título de la unidad y las fechas de inicio (28 de abril) y finalización (11 de mayo).
   **Formato:** la página nueva marca los textos modificados y nuevos para los revisores (se ven con el modo revisión al abrirla desde este panel).
2. Contexto  
   **Recurso 1 · Entrenamiento de redes profundas: introducción y libro guía**  
   **Archivos que cambian**
   - **Lectura (nueva):** botón «Hands-On Machine Learning with Scikit-Learn and PyTorch» al libro guía en [O'Reilly](https://oreilly.com/library/view/hands-on-machine-learning/9798341607972/); lectura obligatoria de la unidad: el capítulo 11, *Training Deep Neural Networks*.
   **Textos que cambian en el Contexto**
   - **Título del recurso (modificado):** antes «Dificultad de las redes neuronales»; ahora «Entrenamiento de redes profundas», como el capítulo 11 del libro guía.
   - **Párrafos (reescritos):** antes decían que «una incorrecta sintonización» de los componentes lleva a sobreajuste, subajuste, «gradientes explosivos (exploiding gradients)» y gradientes que se desvanecen, e invitaban al Genially. Ahora presentan la unidad como en el Contexto de M2 U2: que el entrenamiento termine no garantiza que la red sirva, lo que se busca es que acierte con datos que nunca vio, qué es cada uno de los cuatro problemas en una frase y por qué importa reconocerlos; luego recomiendan el libro guía y el capítulo 11.
   - **Nota (nueva):** la del inicio de sesión con el usuario de Javeriana Cali.
   **Recurso 2 · Qué puede salir mal al entrenar una red: del Genially a una presentación sencilla (nuevo)**  
   **Archivos que cambian**
   - **Presentación nueva:** [`entrenar_red_profunda.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_2/2_contexto/nueva/entrenar_red_profunda.html) (6 diapositivas, sin ecuaciones). Reemplaza al Genially «Dificultades de las redes neuronales» como introducción: que el entrenamiento termine no basta (la red debe servir con datos nuevos); poco, lo justo o demasiado (tres gráficas: underfitting, ajuste adecuado y overfitting); un repaso de cómo aprende cada capa (la red predice, mide el error y el gradiente corrige los pesos de la salida hacia la entrada); qué pasa cuando hay muchas capas (actividad con desplegables: cada capa multiplica el gradiente por un número y se ve cómo crece o se encoge hasta la capa 1); y los cuatro problemas en una tabla. El estudio a fondo de cada problema pasa a la Experiencia.
   **Textos que cambian en el Contexto**
   - **Título del recurso (nuevo):** «Qué puede salir mal al entrenar una red».
   - **Párrafo (nuevo):** invita a la presentación antes de estudiar cada problema a fondo en la Experiencia.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes). La presentación se muestra en un recuadro de 800×450 (el Genially era de 560×315).
3. Experiencia  
   **Recurso 1 · Underfitting y overfitting: del video de YouTube a una presentación propia y un notebook**  
   **Archivos que cambian**
   - **Presentación nueva:** [`subajuste_sobreajuste.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_2/3_experiencia/nueva/subajuste_sobreajuste.html) (15 diapositivas en 3 etapas: Medir el aprendizaje, Underfitting y overfitting, Diagnóstico). Reemplaza al video de YouTube «Regularizacion dropout earlyStopping». Trae: la separación de los datos en entrenamiento, validación y test; cómo se leen las curvas de loss de entrenamiento y validación (retomadas de la unidad anterior); qué son el patrón y el ruido; la actividad «¿Cuánto debe doblarse el modelo?» (botones −/+ y desplegable con el número de parámetros; curva del modelo, patrón y losses de entrenamiento y validación); por qué importa ajustar bien el modelo (debe servir con datos nuevos); una diapositiva por caso (underfitting, ajuste adecuado, overfitting) con las curvas etiquetadas, una línea de referencia de loss (un valor de ejemplo: lo que más dice es la tendencia) y por qué cada curva tiene esa forma; qué hacer contra el underfitting (más capas, más neuronas, más épocas y, si se pueden conseguir, más o mejores características de entrada, también en la guía de diagnóstico) y contra el overfitting (regularización, dropout, early stopping, red más simple), con una diapositiva con actividad para dos de ellas: la regularización L2 (un modelo de 10 parámetros con 14 muestras y un desplegable de λ: curva, loss de entrenamiento y de validación y tamaño de los pesos Σw², del overfitting a la regularización que funciona y al underfitting por demasiado castigo) y el dropout (una red de dos capas ocultas de 6 neuronas con desplegables de p y de modo, y el botón «Otro step»: neuronas activas, net.train() frente a net.eval() y el factor 1/(1−p)), con la advertencia de que todo depende de los datos (más parámetros piden más datos; muchos parámetros y pocos datos es una causa frecuente de overfitting, y conseguir más datos suele ser lo que más ayuda); una guía de diagnóstico y un resumen.
   - Notebook nuevo: [`subajuste_sobreajuste_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/3_experiencia/nueva/subajuste_sobreajuste_pytorch.ipynb) (PyTorch), después de la presentación, con el botón nuevo «Underfitting y overfitting en PyTorch». Antes no había notebook en este recurso.
   - **Botón nuevo:** «Underfitting y overfitting en PyTorch», después de la presentación.
   **Textos que cambian en la Experiencia**
   - **Lectura complementaria (nueva):** párrafo «Para complementar la presentación…», sin botón (el libro guía ya se enlaza en el Contexto), justo después de la presentación; remite a la sección «Learning Curves» del capítulo 4 (cómo leer las curvas de loss) y a «Avoiding Overfitting Through Regularization» del capítulo 11 (regularización y dropout). Antes este recurso no tenía lectura.
   - **Párrafo del notebook (nuevo):** «En el siguiente notebook entrenaremos tres redes sobre los mismos datos…»; anuncia el underfitting, el ajuste adecuado y el overfitting en las curvas de loss, y su corrección con más datos, early stopping, regularización L2 y dropout, viendo cómo se escribe cada una en PyTorch.
   - **Título del recurso (modificado):** antes «Regularizacion dropout earlyStopping»; ahora «Underfitting y overfitting».
   - **Párrafo (reescrito):** antes invitaba a «estudiar algunas técnicas para minimizar el impacto del sobre y sub-ajuste» con un video; ahora dice que se estudian a fondo: cómo reconocerlos en las curvas de loss, por qué ocurren, por qué dependen de la cantidad de datos y qué hacer en cada caso, y presenta la actividad. El primer enunciado («Ya tuvimos un primer acercamiento…») se conserva con otras palabras.
   **Recurso 2 · Gradientes inestables: presentación y notebook nuevos, con la lectura como complemento**  
   **Archivos que cambian**
   - **Presentación nueva:** [`gradientes_inestables.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_2/3_experiencia/nueva/gradientes_inestables.html) (34 diapositivas en 5 etapas, inspiradas en la sección «The Vanishing/Exploding Gradients Problems» del capítulo 11 de Géron, cada una con su problema seguido de su solución): 1) el problema: recuerdo del ciclo de la regresión lineal, qué es el backpropagation y cómo pasa el gradiente de una capa a la anterior (un solo salto: el gradiente se multiplica por el factor de la capa), qué decide el tamaño de cada factor (la pendiente, con una sigmoide que muestra cuánto mueve la salida un cambio en z, y el peso, que achica o agranda ese cambio) y por qué el forward decide el backward, cómo los factores se multiplican hasta la capa 1 (regla de la cadena) y una actividad con desplegables de factor y número de capas que muestra cómo el producto se apaga o explota; gradientes que se desvanecen y que explotan (simulaciones por capa) y su historia en una línea de tiempo; 2) los pesos iniciales: el problema en tres pasos (qué son los pesos iniciales y la campana de desviación 1 de la que salían; con muchas entradas la suma z se dispara, con desplegable del número de entradas; un z grande cae en la zona plana de la sigmoide y el gradiente casi no pasa), la inicialización de Glorot (Glorot y Bengio, 2010) y una actividad «¿Glorot arregla la receta de la época?» con desplegables de activación (sigmoide o tanh), pesos iniciales (desviación 1 o Glorot) y número de capas; 3) la activación: la sigmoide se satura, la ReLU, la inicialización de He (He y colegas, 2015), una segunda actividad, «¿Qué pesos iniciales necesita la ReLU?» (desviación 1, Glorot o He), Leaky ReLU (desplegable de α), ELU, SELU y qué activación usar; 4) Batch Normalization (Ioffe y Szegedy, 2015): el problema (sobre la sigmoide, los z de una neurona (un punto por muestra del minibatch y su campana) se corren hacia la zona plana a medida que avanza el entrenamiento, con desplegable del momento, animación ▶ de step 0 a 5000, indicadores de % de z en zona plana y pendiente media, y puntos que se tocan para ver la pendiente de la sigmoide en ese z), dónde va BN en la red (esquema de una red de 4 capas ocultas con las capas BN y una lupa sobre una capa: cada neurona llega con su campana corrida y sale centrada, antes de la activación; desplegables para ponerla en cada capa oculta, cada 2 capas o también en la entrada, y para elegir la capa ampliada), qué hace BN con los z de una neurona (cuatro pasos con botones, cada uno con su ecuación: μB, σB, ẑ = (z − μB)/σB y γẑ + β, y los puntos de las muestras moviéndose), por qué funciona (sin BN y con BN lado a lado durante el entrenamiento, con animación, % de z en zona plana y pendiente media) y entrenar frente a predecir; 5) Gradient Clipping (Pascanu y colegas, 2013): qué es el clipping (el ciclo forward → loss → backward → clipping → step, la regla del step y la del umbral τ, con desplegables de gradiente y umbral que muestran la recta numérica y el step sin y con clipping), por qué hacer clipping (dos descensos animados sobre una loss con un acantilado, sin y con clipping, narrados en tres fases que se resaltan: bajan juntas, el acantilado, el resultado), con dos parámetros el gradiente es una flecha (plano para arrastrarla, con sus partes ∇w₁L y ∇w₀L, la norma como su largo y la dirección como la proporción en que se mueven los parámetros) y clipping por valor o por norma (plano interactivo con el cuadrado y el círculo del umbral, tabla con el gradiente y su dirección: por valor puede girar, por norma la conserva); y un resumen. Cada actividad responde una sola pregunta; cada capa es una barra que sale de la franja de tamaño útil: verde si está dentro, roja hacia arriba o hacia abajo si es demasiado grande o pequeña, con un diagnóstico ✔/✖ del forward y del backward y una conclusión.
   - Notebook nuevo: [`configurar_red_profunda_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/3_experiencia/nueva/configurar_red_profunda_pytorch.ipynb) (PyTorch), con el botón nuevo «Configurar una red profunda en PyTorch», después de la presentación. Antes no había notebook en este recurso.
   - **Botón nuevo:** «Configurar una red profunda en PyTorch», después de la presentación.
   - **Lectura (modificada):** antes, botón «The Vanishing/Exploding Gradients Problems» a la 3.ª edición de Keras y TensorFlow en EBSCO, al final del recurso; ahora, sin botón (el libro guía ya se enlaza en el Contexto), como lectura complementaria justo después de la presentación. La sección a leer es la misma: «The Vanishing/Exploding Gradients Problems» del capítulo 11.
   **Textos que cambian en la Experiencia**
   - **Párrafo de la presentación (nuevo):** «Como segundo elemento, veremos por qué en una red con muchas capas el gradiente puede explotar o desvanecerse…».
   - **Párrafo de la lectura (modificado):** ahora empieza con «Para complementar la presentación…» (antes «Como segundo elemento…»), remite al libro guía sin repetir su nombre ni su enlace, dice «gradientes que explotan / que se desvanecen» en lugar de «gradiente explosivo y/o el gradiente que desaparece» y añade qué se explica en la sección (inicialización, activación, Batch Normalization y gradient clipping).
   - **Pasos de EBSCO (eliminados):** salen los cinco pasos para encontrar el libro en EBSCOHost (código 1348103565), que eran de la edición anterior.
   - **Párrafo del notebook (nuevo):** «En el siguiente notebook pondremos en práctica lo aprendido…»; presenta la construcción por etapas de una red para MNIST (activaciones, inicialización, Batch Normalization y gradient clipping) y la red propia al final.
   - **Sin cambios:** el título del recurso. La nota de inicio de sesión del libro se quita de la Experiencia (sigue en el Contexto).
   **Recurso 2 (continuación) · Optimizadores más rápidos: presentación y notebook nuevos**  
   **Archivos que cambian**
   - **Presentación nueva:** [`optimizadores.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_2/3_experiencia/nueva/optimizadores.html) (27 diapositivas en 5 etapas, basadas en la sección «Faster Optimizers» del capítulo 11 de Géron). El hilo es la comparación con el descenso por gradiente: cada optimizador tiene una diapositiva de idea (quién lo propuso, su ecuación y una ilustración) y otra de **comparación con el descenso por gradiente**, siempre con la misma estructura (qué le falla al descenso por gradiente, qué aporta el optimizador, por qué llega antes) y una carrera animada en el mismo tazón alargado, con el descenso por gradiente con su mejor η (0,95: necesita 157 iteraciones) como referencia en gris; «llegar» es entrar a un círculo verde alrededor del mínimo y quedarse (allí el punto se detiene), y los indicadores dicen en qué iteración llega cada uno: momentum 62, Nesterov 36 (momentum 62 con la misma η), AdaGrad 25, RMSProp 57 (AdaGrad no llega con la misma η) y Adam 43 (RMSProp 128, rebotando). 1) El problema: el descenso por gradiente y sus limitaciones; el tazón alargado (curvas de nivel y flechas del step); actividad con desplegable de η (arrastre por el valle, zigzag y divergencia, con aviso cuando el punto sale de la gráfica); «Por qué el descenso por gradiente no basta»: los dos problemas (rebota en la pared, se arrastra por el valle) y qué le agregan los optimizadores (memoria, una tasa por peso o las dos). 2) Momentum (Polyak, 1964): la velocidad v y β, el step que crece hasta 10 veces, lo que se repite acelera y lo que cambia de signo se cancela, momentum frente al descenso por gradiente, actividad con desplegable de β, Nesterov (1983) con un step ampliado y Nesterov frente a momentum (se pasa menos del mínimo). 3) Tasa adaptativa: AdaGrad (Duchi y colegas, 2011) con el tamaño del primer step en cada dirección (descenso por gradiente frente a AdaGrad), AdaGrad frente al descenso por gradiente, por qué AdaGrad frena (el step cae como 1/√t), RMSProp (Hinton y Tieleman, 2012) como promedio que olvida y RMSProp frente a AdaGrad (no frena, pero rebota cerca del mínimo). 4) Adam (Kingma y Ba, 2014): sus tres líneas con la corrección inicial, Adam frente a RMSProp (llega y se queda), variantes Nadam, AdaMax y AdamW con la advertencia de que los adaptativos a veces generalizan peor, tabla de qué le agrega cada uno al descenso por gradiente con la calificación de velocidad y calidad del libro, una **carrera final** animada con los seis optimizadores a la vez (colores por lo que le agregan al descenso por gradiente: memoria, una tasa por peso o las dos; tabla con el puesto y la iteración de llegada de cada uno) y un laboratorio que pone a competir dos optimizadores escogidos con su η. 5) Learning rate schedulers: curvas de loss con tasas fijas frente a una que empieza grande y baja, y los cinco schedulers (por potencia, exponencial, constante por tramos, por desempeño y 1cycle, con su nombre en PyTorch) en un desplegable, y la **Actividad 3, «Un scheduler en acción»**: dos descensos por gradiente con el mismo ruido de minibatch en un tazón redondo, uno con η fija (baila alrededor del mínimo) y otro con el scheduler escogido (se asienta), con la gráfica de η avanzando y la loss media de cada uno. Cierra con un resumen. Antes no había presentación sobre optimizadores.
   - Notebook nuevo: [`optimizadores_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/3_experiencia/nueva/optimizadores_pytorch.ipynb) (PyTorch), con el botón «Optimizadores y learning rate schedulers en PyTorch», después de la presentación. Antes no había notebook sobre optimizadores.
   **Textos que cambian en la Experiencia**
   - **Párrafo de la presentación (nuevo):** «El entrenamiento también se puede acelerar mucho cambiando el optimizador…»; va después del notebook de gradientes inestables y nombra la sección «Faster Optimizers» del capítulo 11 del libro guía.
   - **Lectura complementaria (nueva):** párrafo «Para complementar la presentación…», sin botón, justo después de la presentación; remite a las secciones «Faster Optimizers» y «Learning Rate Scheduling» del capítulo 11.
   - **Párrafo y botón del notebook (nuevos):** «En el siguiente notebook aprenderemos a usar en PyTorch lo visto en la presentación…», con el botón «Optimizadores y learning rate schedulers en PyTorch»; van justo después de la presentación.
   **Recurso 2 (continuación) · Datos desde disco: notebook nuevo con un `Dataset` propio que lee del disco**  
   **Archivos que cambian**
   - Notebook: sale [`Batch_MiniBatch_Stochastic_GradientDescent.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/3_experiencia/anterior/Batch_MiniBatch_Stochastic_GradientDescent.ipynb) (Keras); llega [`datasets_dataloaders_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/3_experiencia/nueva/datasets_dataloaders_pytorch.ipynb) (PyTorch).
   - **Botón (modificado):** antes «Gradiente Estocástico y Gradiente por Mini Lotes»; ahora «Datos desde disco con Dataset y DataLoader».
   **Textos que cambian en la Experiencia**
   - **Párrafo del notebook (reescrito):** antes decía que el gradiente por lotes no sirve con muchos datos y anunciaba un script sobre el gradiente estocástico y el de mini-lotes; ahora explica que con datos reales los datos se quedan en el disco y en cada step se lee solo el batch, y anuncia el notebook: un `Dataset` propio que lee cada imagen de MNIST desde el disco, usado con el `DataLoader` de la Unidad 1.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes). El segundo recurso tenía repetido el identificador `recurso_1`; ahora es `recurso_2`. Las cuatro presentaciones se muestran en un recuadro de 800×450 (el video era de 560×315).
4. Reflexión  
   **Recurso 1 · De una tabla de curvas para diagnosticar a preguntas de profundización interactivas**  
   **Archivos que cambian**
   - **Documento anterior (se quita):** [`M1U2_reflexión-archivoeditable-tablacomparativa.docx`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/4_reflexion/anterior/M1U2_reflexi%C3%B3n-archivoeditable-tablacomparativa.docx), una tabla con casos de curvas de aprendizaje para escribir el diagnóstico y las posibles soluciones de cada uno.
   - **Presentación nueva:** [Preguntas sobre cómo entrenar redes profundas](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_1/unidad_2/4_reflexion/nueva/preguntas_entrenar_redes_profundas.html), incrustada en la página como en la Reflexión de la Unidad 1. Nueve preguntas de selección múltiple, de cuatro opciones, con retroalimentación inmediata (correcta o incorrecta y por qué), cada una con una actividad para explorar antes de responder: (1) diagnosticar underfitting, ajuste adecuado o overfitting en tres pares de curvas de loss; (2) cómo el gradiente se desvanece o explota al pasar de capa en capa (número de capas y factor por capa); (3) cada activación con su inicialización (sigmoide, tanh y ReLU con Normal(0, 1), Glorot y He en una red de 10 capas); (4) qué hace Batch Normalization con un batch, para qué sirven γ y β y qué usa al predecir; (5) gradient clipping por valor o por norma; (6) descenso por gradiente, momentum y Adam en un valle alargado; (7) learning rate schedulers (por potencia, exponencial, constante por tramos, por desempeño y 1cycle); (8) dropout en entrenamiento y en predicción, y regularización L2; (9) early stopping con distintas paciencias.
   **Textos que cambian en la Reflexión**
   - **Título del recurso (modificado):** antes "Tabla comparativa"; ahora "Preguntas de profundización", como en la Unidad 1.
   - **Párrafo de introducción (reescrito):** antes pedía analizar un documento con situaciones al entrenar una red profunda y proponer soluciones a cada una; ahora pide resolver, de forma individual, las preguntas de selección múltiple de la presentación interactiva sobre lo que puede salir mal al entrenar una red profunda y las herramientas para evitarlo.
   - **Nota (reescrita):** antes decía que la actividad no se entregaba y que era insumo para la "Bitácora de resultados" de la Evaluación; ahora dice que no es calificable y que las respuestas sirven para tomar las decisiones de la red que se construye en la Acción.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes).
5. Acción  
   **Recurso 1 · De comparar tres optimizadores con make_moons (TensorFlow) a un ejemplo guiado: una red profunda con MNIST y todo lo de la unidad (PyTorch)**  
   **Archivos que cambian**
   - **Botón (modificado):** antes "Algoritmo de Optimización"; ahora "Una red profunda con MNIST".
   - Notebook: sale [`Script1M1U2.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/5_accion/anterior/Script1M1U2.ipynb) (TensorFlow); llega [`Script1M1U2_mnist_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/5_accion/nueva/Script1M1U2_mnist_pytorch.ipynb) (PyTorch).
   **Textos que cambian en la Acción**
   - **Título del recurso (modificado):** antes "Optimizadores"; ahora "Una red profunda con MNIST".
   - **Párrafo de introducción (reescrito):** antes explicaba los grupos y pedía ejecutar un script que entrenaba una red con distintos optimizadores para analizar las ventajas y desventajas de cada uno; ahora pide ejecutar, de forma individual, el notebook guiado, recuerda que en la Unidad 1 se clasificó MNIST con una red de 3 capas y anuncia una sola red que aplica todo lo de la unidad.
   - **Lista de herramientas (nueva):** en viñetas, lo que se pone en práctica: lectura de los datos desde el disco, función de activación e inicialización de pesos, Batch Normalization, gradient clipping, optimizadores y learning rate scheduler, regularización L2, dropout y early stopping.
   - **Párrafo del ejemplo guiado (nuevo):** dice que el notebook trae el código escrito y explica qué se decide en cada etapa y por qué, que no se comparan redes ni se entrega nada, y que sirve de referencia para la Evaluación.
   - **Nota (nueva):** usar Google Colaboratory con GPU; los datos de MNIST se descargan solos.
   - **Se quitan:** el párrafo del debate «Optimizadores» (compartir el análisis de los tres optimizadores y comentar a dos grupos) y el de los grupos de tres personas, que pasa a la Evaluación.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes).
6. Evaluación  
   **Recurso 1 · De una bitácora de regularización con IMDB a detectar el bosón de Higgs en grupo**  
   **Archivos que cambian**
   - Notebook: sale [`Script2M1U2.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/6_evaluacion/anterior/Script2M1U2.ipynb) (Keras) con su botón "Actividad Sobre ajuste"; llega [`Script2M1U2_higgs_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/6_evaluacion/nueva/Script2M1U2_higgs_pytorch.ipynb) (PyTorch), con el botón nuevo «Actividad: Detectar el bosón de Higgs».
   **Textos que cambian en la Evaluación**
   - **Título del recurso (modificado):** antes "Bitácora de resultados"; ahora "Detectar el bosón de Higgs".
   - **Párrafo de introducción (reescrito):** antes proponía entrenar la red del script y construir una bitácora; ahora presenta el bosón de Higgs pero siempre como lo que es: un problema de clasificación de dos clases (señal o fondo) a partir de 28 números, explicado para estudiantes de cualquier área, parecida a decidir si un correo es spam; con una lista de los datos (11 millones de choques medidos con 28 números), lo que debe predecir la red (1 señal o 0 fondo) y con qué se compara (la regresión logística, 63.9 %); trabajo en grupos de tres personas y con el notebook de la Acción como guía. El notebook repite la misma explicación y trae una tabla con las 28 variables de entrada, agrupadas y descritas en una frase, y deja claro qué entra a la red (28 números) y qué debe predecir (la etiqueta: 1 señal, 0 fondo).
   - **"Qué debe contener el notebook" (reescrito):** antes, dos puntos: los elementos para verificar el sobreajuste y cuatro variaciones (sin cambios, con L2, con dropout y con ambas); ahora, una lista con las técnicas de la unidad que debe aplicar la red (datos desde el disco, activación e inicialización, Batch Normalization, dropout, gradient clipping, optimizador y scheduler, L2 y early stopping) y otra, con subviñetas, que dice qué se espera en cada uno de los 6 numerales, con la etapa de la Acción de cada uno.
   - **Grupos y entrega (reescritos):** un solo párrafo con el enlace para conformar los grupos (antes en la Acción) y el enlace al buzón de la actividad "Detectar el bosón de Higgs" (el mismo de la bitácora).
   **Recurso 2 · Entregables: de 70 % bitácora y 30 % foro a 100 % notebook**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Evaluación**
   - **Título (modificado):** antes "Entregables"; ahora "Entregable", como en las otras unidades.
   - **Primer entregable (modificado):** antes "Bitácora de resultados - 70%"; ahora "Implementación de la red para detectar el bosón de Higgs - 100%", con el mismo enlace a la lista de chequeo (hay que actualizarla en el LMS).
   - **Participación en foro (se quita):** antes "Participación en foro - 30%"; ahora la actividad vale el 100 %, sin foro ni debate.
   **Uso de IA generativa (nuevo): primero se resuelve y después se contrasta con una IA**  
   **Archivos que cambian**
   - Notebook: [`Script2M1U2_higgs_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_1/unidad_2/6_evaluacion/nueva/Script2M1U2_higgs_pytorch.ipynb) termina ahora con la sección «Validación con IA» (nueva): una tabla con un renglón por numeral para anotar qué se le pidió a la IA, qué respondió, en qué coincidía o difería la solución y qué se decidió, y una declaración de uso. En la introducción hay una regla nueva que explican el orden: primero se resuelve, después se contrasta.
   **Textos que cambian en la Evaluación**
   - **Uso de IA generativa (nuevo):** antes la página no decía nada sobre la IA; ahora explica en cuatro pasos cómo la usa cada grupo: resolver sin IA, contrastar con la IA de su preferencia (Claude, Gemini, ChatGPT u otra) pidiéndole que *revise* y no que resuelva, verificar lo que responde y decidir con justificación; y dónde se documenta.
   - **Entregable (modificado):** además de la implementación, la sección «Validación con IA» es parte de la entrega; sin ella la entrega queda incompleta. No cambian los porcentajes.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes).

## Módulo 2: Aplicaciones a partir de las redes convolucionales y recurrentes con sus principales variaciones

## Unidad 1: Redes neuronales convolucionales

1. Introducción  
   **Introducción: de un texto breve a una presentación de la unidad**  
   **Archivos que cambian:**
   - Ninguno: la introducción no tiene archivos adjuntos.
   **Textos que cambian en la Introducción:**
   - **Introducción (reescrita):** antes decía que se comprenderían los conceptos de las redes convolucionales y su aporte a la visión por computador, y que se elegiría la arquitectura más adecuada; ahora parte del Módulo 1 (imágenes en una red totalmente conectada, sin noción de vecindad y con muchos parámetros), explica qué aportan las capas convolucionales y de pooling, nombra lo que se estudia (arquitecturas conocidas y transfer learning, y el data augmentation en un notebook al final de la Experiencia) y dice que al final se elegirá, construirá y entrenará la red en PyTorch.
   - **¿Cómo está organizada la unidad? (nuevo):** párrafo y lista con lo que se hace en cada momento (Contexto, Experiencia, Reflexión, Acción y Evaluación).
   - **Objetivo (ajustado):** el mismo objetivo, pero ahora menciona transfer learning, data augmentation y PyTorch.
   - **Sin cambios:** el título y las fechas de inicio y finalización.
   **Formato:** la página nueva se muestra centrada y marca los textos modificados y nuevos para los revisores (se ven con el modo revisión al abrirla desde este panel).
2. Contexto  
   **Recurso 1 · Redes convolucionales y libro guía (nuevo)**  
   **Archivos que cambian**
   - **Lectura (nueva):** botón «Hands-On Machine Learning with Scikit-Learn and PyTorch» al libro guía en [O'Reilly](https://oreilly.com/library/view/hands-on-machine-learning/9798341607972/); lectura obligatoria de la unidad: el capítulo 12, *Deep Computer Vision Using Convolutional Neural Networks*.
   **Textos que cambian en el Contexto**
   - **Título del recurso (nuevo):** «Redes convolucionales y libro guía».
   - **Párrafo (nuevo):** recuerda que la red totalmente conectada del Módulo 1 trata cada píxel por separado, presenta las redes convolucionales y recomienda el libro guía y el capítulo 12.
   - **Lista (nueva):** dónde está cada tema en el libro: capas convolucionales y de pooling (*Convolutional Layers*, *Pooling Layers*), arquitecturas conocidas (*CNN Architectures*) y transfer learning (*Using TorchVision's Pretrained Models*, *Pretrained Models for Transfer Learning* y, en el capítulo 11, *Reusing Pretrained Layers*).
   - **Aclaración (nueva):** Hugging Face no está en el libro y se ve en la Experiencia; detección de objetos y segmentación son opcionales.
   - **Nota (nueva):** la del inicio de sesión con el usuario de Javeriana Cali.
   **Recurso 2 · Redes convolucionales: el video**  
   **Archivos que cambian**
   - Ninguno: el video de las motivaciones para el desarrollo de las redes convolucionales es el mismo, ahora en el segundo recurso.
   **Textos que cambian en el Contexto**
   - **Párrafo (ajustado):** antes abría con «Bienvenidos. En este primer momento los invito a que observemos…»; ahora, como la bienvenida pasa al recurso del libro, dice «Observaremos el siguiente video…».
   **Formato:** la página nueva se muestra centrada (860 px) y marca los textos nuevos y modificados para los revisores (se ven con el modo revisión al abrirla desde este panel).
3. Experiencia  
   **Recurso 1 · Funcionamiento de las capas convolucionales y de pooling**  
   **Archivos que cambian**
   - **Presentación:** se reemplaza el Genially ["Convolución"](https://view.genially.com/6422e7f9c4f1900012d62ea0) (13 diapositivas) por [`redes_convolucionales.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_1/3_experiencia/nueva/redes_convolucionales.html) (38 diapositivas en 8 etapas: los datos y por qué una red densa no es buena para imágenes; el filtro, desde detectar bordes hasta filtros que se aprenden; de la convolución a la neurona y a la capa convolucional; padding y stride, con el tamaño de la salida; la capa convolucional con varios filtros; pooling; la arquitectura completa, desde apilar capas hasta el clasificador final; y cuántos parámetros tiene una capa y cómo se aprenden; cierra con un resumen de las ocho preguntas).
   - **Notebook:** sale [`3_Script1_M2_U1.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/3_experiencia/anterior/3_Script1_M2_U1.ipynb) (Keras); llega [`3_Script1_M2_U1_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/3_experiencia/nueva/3_Script1_M2_U1_pytorch.ipynb) (PyTorch), con el mismo problema (Fashion MNIST).
   **Textos que cambian en Experiencia**
   - Sin cambios: el título y los dos párrafos son los mismos.
   **Recurso 2 · de "Redes VGG, GooLeNet y ResNet" a "Transfer Learning"**  
   **Archivos que cambian**
   - **Presentación nueva:** [`transfer_learning.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_1/3_experiencia/nueva/transfer_learning.html) (15 diapositivas: la idea de transfer learning, AlexNet, VGG, GoogLeNet y ResNet, y cuándo congelar o descongelar capas). Antes el recurso empezaba con la lectura del libro.
   - **Lectura:** pasa a ser complementaria, después de la presentación, y ya no lleva botón ni nota (el libro está enlazado en el Contexto); antes era el botón "CNN Architectures" al capítulo 14 de la edición Keras y TensorFlow, ahora se cita el capítulo 12 de la edición con PyTorch.
   - **Notebooks:** sale [`4_Script2_M2_U1.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/3_experiencia/anterior/4_Script2_M2_U1.ipynb) (Keras; transferencia y aumento de datos juntos); llega [`4_Script2_M2_U1_transfer_learning_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/3_experiencia/nueva/4_Script2_M2_U1_transfer_learning_pytorch.ipynb) (PyTorch) en la Experiencia, y el de data augmentation pasa a un recurso aparte al final (Recurso 4).
   **Textos que cambian en Experiencia**
   - **Título del recurso:** "Redes VGG, GooLeNet y ResNet" pasa a "Transfer Learning".
   - **Primer párrafo (reescrito):** ahora incluye AlexNet, dice que estas redes se pueden descargar ya entrenadas, define *transfer learning* e invita a ver la presentación, en lugar de invitar a estudiar VGG, GoogLeNet y ResNet con la lectura del capítulo 14.
   - **Párrafo nuevo** después de la presentación: lectura complementaria del capítulo 12 del libro guía, con las secciones *CNN Architectures*, *Using TorchVision's Pretrained Models* y *Pretrained Models for Transfer Learning*.
   - **Último párrafo (reescrito):** incluye AlexNet, remite al transfer learning "que acabamos de ver" como la práctica para usar estas redes con pocos datos y recursos, y habla de un script en PyTorch (antes mencionaba el aumento de datos y la transferencia del aprendizaje juntos).
   - **Botón y nota del libro (quitados):** el botón "CNN Architectures", la nota de acceso con el usuario de Javeriana Cali y el párrafo de la Biblioteca CRAI con el enlace de acceso al capítulo ya no están en la Experiencia.
   - **Botones:** el botón "Transferencia del Aprendizaje y Aumento de Datos" pasa a "Transfer learning" (PyTorch).
   **Recurso 3 · de "Deep Convolutional Generative Adversarial Network" a "Transfer Learning con Hugging Face"**  
   **Archivos que cambian**
   - **Presentación nueva:** [`huggingface.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_1/3_experiencia/nueva/huggingface.html) (10 diapositivas: qué es el Hub de Hugging Face, por qué es el mayor repositorio de modelos abiertos de visión, texto, audio y multimodales, ejemplos de modelos de visión listos para usar y cómo cargarlos).
   - **Notebook nuevo:** [`4_Script2_M2_U1_transfer_learning_huggingface.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/3_experiencia/nueva/4_Script2_M2_U1_transfer_learning_huggingface.ipynb) (PyTorch).
   - **Se elimina** el tutorial de GANs de TensorFlow (generación de imágenes); el tema sale de la unidad.
   - **Se elimina** el tutorial de GANs de TensorFlow (generación de imágenes); el tema sale de la unidad.
   **Textos que cambian en Experiencia**
   - **Título del recurso:** pasa a "Transfer Learning con Hugging Face".
   - **Textos nuevos:** un párrafo que presenta Hugging Face y otro que conecta con el notebook de gatos y perros. El texto sobre GANs desaparece.
   **Recurso 4 · Data augmentation (nuevo)**  
   **Archivos que cambian**
   - **Notebook nuevo:** [`4_Script2_M2_U1_data_augmentation_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/3_experiencia/nueva/4_Script2_M2_U1_data_augmentation_pytorch.ipynb) (PyTorch), que reemplaza la parte de aumento de datos de 4_Script2_M2_U1.ipynb.
   **Textos que cambian en Experiencia**
   - **Título del recurso (nuevo):** «Data augmentation».
   - **Párrafo y botón (nuevos):** cierran la Experiencia con otra práctica para entrenar con pocos datos y piden revisar y ejecutar el notebook.
   **Formato de la página:** la Experiencia nueva se muestra en una columna centrada de 860 px (la anterior ocupaba todo el ancho) y las presentaciones incrustadas son más grandes (800×450 en lugar de 560×315). **Para revisar:** al abrir la Experiencia nueva desde este panel, cada texto, botón o presentación nuevo o modificado aparece marcado (recuadro punteado y etiqueta "Nuevo" o "Modificado"; al hacer clic en la etiqueta se ve cómo decía antes), con un botón arriba a la izquierda para ocultar las marcas.
4. Reflexión  
   **Recurso 1 · de «Captcha» a «Preguntas de profundización»**  
   **Archivos que cambian**
   - **Presentación nueva:** [`preguntas_redes_convolucionales.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_1/4_reflexion/nueva/preguntas_redes_convolucionales.html), con 9 preguntas de selección múltiple y una actividad para explorar en cada una (respuesta inmediata con su explicación): 1) una capa densa frente a una convolucional (parámetros según el tamaño de la imagen), 2) el tamaño de la salida (kernel, padding y stride), 3) los parámetros de una capa convolucional, 4) el pooling, 5) qué detecta cada filtro, 6) la conexión residual de ResNet, 7) qué se congela y qué se entrena en el transfer learning, 8) el data augmentation y la etiqueta, 9) un modelo del Hub de Hugging Face.
   - **Documento de hipótesis (se quita):** antes, en grupos, se redactaba un documento con la solución del reconocimiento de captchas y se entregaba en la actividad «Hipótesis».
   **Textos que cambian en la Reflexión**
   - **Título del recurso (modificado):** antes «Captcha»; ahora «Preguntas de profundización».
   - **Párrafo (reescrito):** antes presentaba el problema de los captchas y pedía la hipótesis en grupo con tres preguntas guía (datos, red y configuración); ahora introduce las preguntas interactivas, que se resuelven de forma individual.
   - **Nota (nueva):** la actividad no es una entrega ni se califica, y las respuestas sirven para decidir la red de la Acción.
   - **Se quitan:** el enlace al ejemplo de captcha, la imagen y la lista del problema en concreto, las tres preguntas de la hipótesis y el enlace a la actividad «Hipótesis».
   **Formato de la página:** la Reflexión nueva se muestra en una columna centrada de 860 px (la anterior ocupaba todo el ancho). **Para revisar:** al abrir la Reflexión nueva desde este panel, cada texto, botón o presentación nuevo o modificado aparece marcado (recuadro punteado y etiqueta "Nuevo" o "Modificado"; al hacer clic en la etiqueta se ve cómo decía antes), con un botón arriba a la izquierda para ocultar las marcas.
5. Acción  
   **Recurso 1 · de «Actividad: Reconocimiento de Captcha» a «Una red convolucional con Flowers102»**  
   **Archivos que cambian**
   - **Notebook:** sale [`5_Script3_M2_U1.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/5_accion/anterior/5_Script3_M2_U1.ipynb) (Keras); llega [`Script1M2U1_flores_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/5_accion/nueva/Script1M2U1_flores_pytorch.ipynb) (PyTorch).
   - **Botón:** «Actividad: Reconocimiento de Captcha» pasa a «Una red convolucional con Flowers102» y abre el notebook nuevo.
   **Textos que cambian en la Acción**
   - **Título del recurso (modificado):** antes «Actividad: Reconocimiento de Captcha».
   - **Párrafo (reescrito):** antes decía que el script traía una base de datos de captchas y estaba incompleto a propósito, para completarlo con la solución de la Reflexión; ahora dice que se ejecuta de forma individual, en Jupyter o Colab con GPU, y presenta el problema de las flores.
   - **Lista (nueva):** las ocho piezas que aplica la red.
   - **Párrafo (nuevo):** es un ejemplo guiado, se compara con un modelo de Hugging Face y no se entrega: sirve de referencia para la Evaluación.
   - **Nota (nueva):** usar Colab con GPU; los datos se descargan solos.
   **Formato de la página:** la Acción nueva se muestra en una columna centrada de 860 px (la anterior ocupaba todo el ancho). **Para revisar:** al abrir la Acción nueva desde este panel, cada texto, botón o presentación nuevo o modificado aparece marcado (recuadro punteado y etiqueta "Nuevo" o "Modificado"; al hacer clic en la etiqueta se ve cómo decía antes), con un botón arriba a la izquierda para ocultar las marcas.
6. Evaluación  
   **Recurso 1 y Entregable · de «Reconocimiento de Captcha» a «Clasificar imágenes satelitales»**  
   **Archivos que cambian**
   - **Notebook nuevo:** [`Script2M2U1_eurosat_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/6_evaluacion/nueva/Script2M2U1_eurosat_pytorch.ipynb) (PyTorch). Antes la Evaluación no tenía notebook propio.
   - **Entrega:** se sube el notebook ejecutado, en formato `.ipynb` y con las salidas a la vista, en la actividad del LMS (un solo envío por grupo).
   **Textos que cambian en la Evaluación**
   - **Título del recurso (modificado):** antes «Reconocimiento de Captcha».
   - **Párrafo de apertura (reescrito):** antes decía que se completaba el script de la Acción, se compartía en la actividad y se comentaban las conclusiones en el debate «Consolidación del aprendizaje», con el enlace al debate; ahora plantea el problema nuevo en grupos de tres personas y ya no hay debate.
   - **Lista de datos, clases y referencia (nueva)** y párrafo de guía con el notebook de la Acción.
   - **Lista de lo que debe aplicar la red (nueva)** y los **seis numerales** con lo que se espera en cada uno y la etapa de la Acción que sirve de guía (nuevos).
   - **Grupos (nuevo):** grupos de tres personas, que se conforman en la ventana «Grupos» de la plataforma.
   - **Entrega (reescrita):** el párrafo con los enlaces a la actividad y al debate pasa a explicar cómo se entrega el notebook, con el enlace a la actividad.
   - **Entregable (reescrito):** antes «Implementación - 70 %», «Formulación de la hipótesis - 15 %» y «Participación en el debate - 15 %»; ahora «Implementación - 100 %», repartido en los seis numerales (10, 15, 15, 20, 20 y 20 %), con accuracy de test mínimo de 85 % para la red propia y de 90 % para el modelo de Hugging Face. Cada numeral suma solo si cumple todo lo que se pide. Ya no hay hipótesis ni participación en debates, y se quitan los enlaces a las listas de chequeo del LMS de los tres entregables (hay que crear la del nuevo entregable en el LMS).
   **Uso de IA generativa (nuevo): primero se resuelve y después se contrasta con una IA**  
   **Archivos que cambian**
   - Notebook: [`Script2M2U1_eurosat_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_1/6_evaluacion/nueva/Script2M2U1_eurosat_pytorch.ipynb) termina ahora con la sección «Validación con IA» (nueva): una tabla con un renglón por numeral para anotar qué se le pidió a la IA, qué respondió, en qué coincidía o difería la solución y qué se decidió, y una declaración de uso. En la introducción hay una regla nueva que explican el orden: primero se resuelve, después se contrasta.
   **Textos que cambian en la Evaluación**
   - **Uso de IA generativa (nuevo):** antes la página no decía nada sobre la IA; ahora explica en cuatro pasos cómo la usa cada grupo: resolver sin IA, contrastar con la IA de su preferencia (Claude, Gemini, ChatGPT u otra) pidiéndole que *revise* y no que resuelva, verificar lo que responde y decidir con justificación; y dónde se documenta.
   - **Entregable (modificado):** además de la implementación, la sección «Validación con IA» es parte de la entrega; sin ella la entrega queda incompleta. No cambian los porcentajes.
   **Formato de la página:** la Evaluación nueva se muestra en una columna centrada de 860 px (la anterior ocupaba todo el ancho). **Para revisar:** al abrir la Evaluación nueva desde este panel, cada texto, botón o presentación nuevo o modificado aparece marcado (recuadro punteado y etiqueta "Nuevo" o "Modificado"; al hacer clic en la etiqueta se ve cómo decía antes), con un botón arriba a la izquierda para ocultar las marcas.

## Unidad 2: Redes neuronales recurrentes

**Decisiones de la unidad**

- **1. Toda la unidad se enfoca en redes recurrentes para series de tiempo.** Antes la unidad mezclaba redes recurrentes, procesamiento de texto (clasificación de spam en la Experiencia y de reseñas de películas de IMDB en la Acción) y la capa Attention con la arquitectura Transformer. Ahora todo gira en torno a un solo tema: cómo funcionan las redes recurrentes (simples, LSTM y GRU), sus arquitecturas (secuencia → vector, secuencia → secuencia, vector → secuencia y codificador–decodificador) y su uso en pronóstico (forecasting) de series de tiempo, con ejemplos y ejercicios que van de punta a punta.
- **2. Sale el tema de texto.** El procesamiento de texto es un tema extenso: necesita tokenización, vocabularios, embeddings y modelos de lenguaje, y cada uno requiere su propia profundidad. En la versión anterior aparecía dentro de la unidad, pero de forma muy superficial: no se explicaba y no tenía la dedicación que necesita. Era mejor quitarlo que dejarlo a medias.
- **3. Sale el tema de Attention y Transformers.** Estaba mal diseñado: se reducía a lecturas sueltas sobre traducción automática, sin una explicación que las conectara con el resto de la unidad ni con ejercicios. Ese tema tampoco se puede ver bien en un espacio tan corto.
- **4. Ya existe una asignatura de Procesamiento de Lenguaje Natural (NLP).** Allí se estudian con la profundidad necesaria el texto, los embeddings, Attention y los Transformers. Mantenerlos aquí repetiría ese contenido sin el espacio para enseñarlo bien.

1. Introducción  
   **Párrafo de introducción: de una frase a la historia de la unidad**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Introducción**
   - **Introducción (reescrita):** antes eran dos frases (estudiaremos las redes recurrentes y sus variaciones y al final elegiremos la arquitectura para un problema de clasificación de texto); ahora explica por qué los datos en orden (series de tiempo) necesitan una red que lea un dato a la vez y recuerde, qué veremos (neurona recurrente, LSTM y GRU con sus gates, las cuatro arquitecturas) y termina en que podremos elegir, construir y entrenar la red recurrente más adecuada para un problema de pronóstico de series de tiempo, en PyTorch.
   **¿Cómo está organizada la unidad? (nuevo)**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Introducción**
   - **Subtítulo, párrafo y lista (nuevos):** describen los cinco momentos de la unidad (Contexto, Experiencia, Reflexión, Acción y Evaluación) con lo que se hace en cada uno, como en las demás unidades. La versión anterior no tenía este bloque.
   **Objetivo: de procesamiento de lenguaje natural a pronóstico en PyTorch**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Introducción**
   - **Objetivo (modificado):** antes terminaba en "para la solución de problemas de procesamiento de lenguaje natural"; ahora menciona las variaciones (LSTM, GRU y las cuatro arquitecturas) y termina en "problemas de pronóstico de series de tiempo en PyTorch".
   - **Sin cambios:** el título de la unidad y las fechas de inicio (2 de junio) y finalización (22 de junio).
   **Formato:** la página nueva marca los textos modificados y nuevos para los revisores (se ven con el modo revisión al abrirla desde este panel).
2. Contexto  
   **Recurso 1 · Redes recurrentes: del video a la lectura del libro guía**  
   **Archivos que cambian**
   - **Lectura (nueva):** botón "Hands-On Machine Learning with Scikit-Learn and PyTorch", al libro guía del curso de Aurélien Géron en [O'Reilly](https://oreilly.com/library/view/hands-on-machine-learning/9798341607972/); lectura obligatoria: capítulo 13, sobre el procesamiento de secuencias con redes recurrentes, con el mismo ejemplo del metro de Chicago que se usa en la Experiencia. Antes no había lectura.
   - **Video:** sale el video de YouTube sobre las motivaciones de las redes recurrentes; su lugar lo toma la presentación del recurso 2.
   **Textos que cambian en el Contexto**
   - **Párrafo (reescrito):** antes daba la bienvenida e invitaba a ver "el siguiente video acerca de las motivaciones para el desarrollo de las redes recurrentes"; ahora explica qué son los datos que llegan en orden (temperatura por hora, ventas o pasajeros por día, palabras de una frase), qué hacen las redes recurrentes y dónde se usan, e invita a estudiar el capítulo 13 del libro guía (como en el Contexto de M1 U1).
   - **Nota (nueva):** la de inicio de sesión con el usuario de Javeriana Cali y el navegador recomendado.
   - **Sin cambios:** el título del recurso "Redes recurrentes".
   **Recurso 2 · Historia y aplicaciones de las redes recurrentes (nuevo)**  
   **Archivos que cambian**
   - **Presentación nueva:** [`redes_recurrentes_historia.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_2/2_contexto/nueva/redes_recurrentes_historia.html) (11 diapositivas en 3 etapas, sin ecuaciones, ilustrativa: qué tienen de especial los datos en orden, con la actividad «Si se pierde el orden, se pierde el patrón» (mezclar los días de una serie de pasajeros); la idea de leer en orden y recordar; una línea de tiempo interactiva de 1982 a hoy (Hopfield, Jordan y Elman, la memoria corta, LSTM, GRU y secuencia a secuencia, voz y traducción, el Transformer y los modelos recientes que retoman la idea recurrente); la época dorada 2009–2018; y una actividad de aplicaciones (energía, transporte, clima, comercio, salud, industria, voz y texto) que muestra qué lee la red y qué entrega). Reemplaza al video de YouTube.
   **Textos que cambian en el Contexto**
   - **Título del recurso (nuevo):** "Historia y aplicaciones de las redes recurrentes".
   - **Párrafo (nuevo):** invita a la presentación antes de estudiar cómo funcionan estas redes por dentro.
   Formato: la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes). La presentación se muestra en un recuadro de 800×450 (el video era de 560×315).
3. Experiencia  
   **Recurso 1 · Párrafo de presentación del recurso**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian en la Experiencia**
   - **Primer párrafo (reescrito):** antes anunciaba que se estudiaría el funcionamiento de las RNN, sus problemas, la GRU y la LSTM, y las redes bidireccionales y profundas; ahora anuncia lo mismo con series de tiempo y describe qué cubre cada una de las tres presentaciones, y que después de las dos primeras hay un notebook.
   - **Sin cambios:** el título del recurso, "Redes neuronales recurrentes (RNN) y sus principales variaciones".
   **Recurso 1 · Presentación parte 1: del Genially a «La red recurrente»**  
   **Archivos que cambian**
   - **Presentación (parte 1):** el Genially de redes recurrentes se reemplaza por [`redes_recurrentes.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_2/3_experiencia/nueva/redes_recurrentes.html) (17 diapositivas en 3 etapas, centradas en series de tiempo y sin procesamiento de texto: qué es una serie de tiempo, cómo se arma el dataset con ventanas, por qué no basta una red densa, la neurona recurrente frente a la neurona densa y su ecuación, una capa con varias neuronas y varias capas apiladas (con zoom dentro de cada capa y notación en negrilla para el vector de cada capa y sin negrilla para el número de cada neurona), y cómo se entrena (BPTT); actividades interactivas, entre ellas «Arma tu red recurrente», donde se hace clic en cada capa para ver sus conexiones).
   **Textos que cambian en la Experiencia**
   - **Subtítulo (nuevo):** "Parte 1 · La red recurrente".
   **Recurso 1 · Notebook 1: de spam en Keras a la red recurrente simple en PyTorch**  
   **Archivos que cambian**
   - **Notebook 1 (después de la parte 1):** sale [`Red_Recurrente_Basica.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/3_experiencia/anterior/Red_Recurrente_Basica.ipynb) (Keras); llega [`3_Script1a_M2_U2_rnn_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/3_experiencia/nueva/3_Script1a_M2_U2_rnn_pytorch.ipynb) (PyTorch). El botón "Redes Neuronales Recurrentes" pasa a "Red recurrente simple".
   **Textos que cambian en la Experiencia**
   - **Párrafo del primer notebook (reescrito):** antes decía que era hora de definir y entrenar "nuestra primera red recurrente" e invitaba a ejecutar el código; ahora dice lo mismo y cuenta qué se hace en el notebook (metro de Chicago, ventanas, la neurona comprobada a mano, la capa y el entrenamiento).
   **Recurso 1 · Presentación parte 2: LSTM y GRU (nueva)**  
   **Archivos que cambian**
   - **Presentación nueva (parte 2):** [`redes_recurrentes_lstm_gru.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_2/3_experiencia/nueva/redes_recurrentes_lstm_gru.html) (20 diapositivas en 3 etapas: lo que ya sabemos de la red recurrente; por qué olvida rápido, con una animación de cuánto cuenta el primer dato en la memoria (ht escrita como suma de los datos), la regla “x1 cuenta wht−1” y por qué importa para la predicción, en una actividad animada y por qué ningún wh sirve; cómo se arregla la memoria en tres ideas (quitar el factor que borra, un control para borrar y otro para escribir, con actividades donde se eligen ft e it) que llevan a la LSTM y sus gates; la GRU, cuántos parámetros tiene cada celda y cuál usar).
   **Textos que cambian en la Experiencia**
   - **Subtítulo y párrafo (nuevos):** "Parte 2 · Memoria de largo plazo: LSTM y GRU", con un párrafo corto: la neurona recurrente simple olvida rápido y la LSTM y la GRU deciden qué recordar y qué olvidar.
   **Recurso 1 · Notebook 2: LSTM y GRU frente a la RNN (nuevo)**  
   **Archivos que cambian**
   - **Notebook 2 (nuevo, después de la parte 2):** botón "LSTM y GRU", que abre [`3_Script1b_M2_U2_lstm_gru_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/3_experiencia/nueva/3_Script1b_M2_U2_lstm_gru_pytorch.ipynb) (PyTorch).
   **Textos que cambian en la Experiencia**
   - **Párrafo del segundo notebook (nuevo):** la comparación de RNN, LSTM y GRU en un problema que exige memoria de largo plazo (la temperatura dentro de 12 horas), qué cambia al programarlas y cómo se comparan sus errores.
   **Recurso 1 · Presentación parte 3: arquitecturas (nueva)**  
   **Archivos que cambian**
   - **Presentación nueva (parte 3):** [`redes_recurrentes_arquitecturas.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_2/3_experiencia/nueva/redes_recurrentes_arquitecturas.html) (17 diapositivas en 2 etapas: tipos de arquitectura; para cada una de las cuatro arquitecturas (secuencia → vector, secuencia → secuencia, vector → secuencia y codificador–decodificador), una diapositiva que la explica y otra interactiva de aplicaciones, con seis casos reales de pronóstico y su gráfica animada de lo que entra y lo que sale; cómo pronosticar varios días (forma directa con secuencia → vector o forma autorregresiva) y una actividad que compara las dos; una actividad que muestra el límite del codificador–decodificador (cuánto del primer valor llega al contexto); redes con varias capas y varias neuronas (simples, LSTM o GRU) y su uso en PyTorch, y cómo armar una red recurrente). Se centra en series de tiempo numéricas: una diapositiva presenta los cuatro tipos de arquitectura lado a lado (qué entra, qué sale y un ejemplo de pronóstico) y luego hay una diapositiva por arquitectura (secuencia → vector, secuencia → secuencia, vector → secuencia y codificador–decodificador), cada una con qué entra, qué sale, cómo funciona, un ejemplo concreto de pronóstico y otros usos de pronóstico. Todos los ejemplos y aplicaciones son de pronóstico (forecasting) de series de tiempo.
   **Textos que cambian en la Experiencia**
   - **Subtítulo y párrafo (nuevos):** "Parte 3 · Arquitecturas", con un párrafo corto: cómo se conectan las entradas y salidas según el problema, dónde se usan estas redes y qué decisiones hay que tomar para armar una.
   **Recurso 2 · Arquitecturas para pronosticar (nuevo)**  
   **Archivos que cambian**
   - **Notebook nuevo:** botón "Arquitecturas para pronosticar", que abre [`4_Script2_M2_U2_arquitecturas_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/3_experiencia/nueva/4_Script2_M2_U2_arquitecturas_pytorch.ipynb) (PyTorch).
   **Textos que cambian en la Experiencia**
   - **Título del recurso (nuevo):** "Arquitecturas para pronosticar".
   - **Párrafo (nuevo):** las dos preguntas (mañana y 14 días), qué hace cada arquitectura y el pronóstico autorregresivo, y la comparación final de errores.
   **Recurso "Capa Attention y arquitectura Transformer" (sale)**  
   **Archivos que cambian**
   - **Lecturas:** salen las de *Attention Mechanisms* y *An Avalanche of Transformer Models* (Géron, edición Keras/TensorFlow, cap. 16) y las secciones 15.4 y 15.5 de Murphy, centradas en traducción y texto. La lectura de la unidad (capítulo 13 del libro guía con PyTorch) está ahora en el Contexto.
   **Textos que cambian en la Experiencia**
   - **Título, párrafo y notas del recurso:** salen completos (presentaban Attention y Transformer para traducción automática, con los enlaces a EBSCO).
   Formato: la página se muestra centrada (860 px). Cada presentación se muestra en un recuadro de 800×450 (el Genially era de 560×315). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes).
4. Reflexión  
   **Recurso 1 · De la hipótesis en grupo (análisis de sentimientos) a preguntas de profundización interactivas**  
   **Archivos que cambian**
   - **Presentación nueva:** [`preguntas_redes_recurrentes.html`](https://omarcastano.github.io/deeplearning-javeriana-site/modulo_2/unidad_2/4_reflexion/nueva/preguntas_redes_recurrentes.html). Reemplaza el documento de hipótesis que se entregaba en grupo en la actividad "Hipótesis". Son nueve preguntas de **selección múltiple** (cuatro opciones) con retroalimentación inmediata; cada una trae una actividad para explorar y evalúa lo visto en la Experiencia: (1) cuántas ventanas salen de una serie, (2) la hora del día como un reloj, (3) parámetros de una RNN, una GRU y una LSTM (no dependen de T), (4) cuánto cuenta un dato viejo en la red simple, (5) los gates de la LSTM, (6) formas de `outputs` y `h_n` en PyTorch, (7) las cuatro arquitecturas, (8) qué poner en cada variable de la fila de la hora siguiente al pronosticar de forma autorregresiva y (9) el gradient clipping.
   **Textos que cambian**
   - **Título del recurso (modificado):** antes "Análisis de sentimientos"; ahora "Preguntas de profundización".
   - **Párrafo de introducción (reescrito):** antes planteaba un problema de análisis de sentimientos en comentarios de películas y pedía un documento de hipótesis en grupo; ahora pide resolver, de forma individual, las preguntas de la presentación.
   - **Lista de aspectos de la hipótesis (eliminada):** usar solo lo visto en el curso, definir la información de las bases de datos y definir la red. Ya no hay hipótesis ni actividad "Hipótesis".
   - **Nota (nueva):** la actividad no se entrega ni se califica y sus respuestas sirven para las decisiones de la Acción.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes).
5. Acción  
   **Recurso 1 · De un script incompleto de análisis de sentimientos a un ejemplo guiado con alquileres de bicicletas**  
   **Archivos que cambian**
   - **Notebook:** sale [`4_Script2_M2_U2.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/5_accion/anterior/4_Script2_M2_U2.ipynb) (Keras); llega [`Script1M2U2_bicicletas_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/5_accion/nueva/Script1M2U2_bicicletas_pytorch.ipynb) (PyTorch).
   **Textos que cambian**
   - **Título del recurso y botón (modificados):** antes "Actividad: Análisis de Sentimientos"; ahora "Una red recurrente con los alquileres de bicicletas".
   - **Párrafo (reescrito):** antes decía que el script estaba incompleto y había que completarlo con la solución de la Reflexión; ahora cuenta que es un ejemplo guiado, qué pronostica y qué piezas del curso aplica.
   - **Lista de piezas y nota (nuevas):** la lista de lo que aplica la red y la nota sobre la descarga de los datos.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes).
6. Evaluación  
   **Recurso 1 · De análisis de sentimientos con debate a pronosticar la contaminación del aire en grupo**  
   **Archivos que cambian**
   - **Notebook nuevo:** botón "Actividad: Pronosticar la contaminación del aire", que abre [`Script2M2U2_pm25_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/6_evaluacion/nueva/Script2M2U2_pm25_pytorch.ipynb) (PyTorch). Antes la Evaluación no tenía notebook propio.
   **Textos que cambian**
   - **Título del recurso y botón (modificados):** antes "Análisis de Sentimientos", con enlace a la actividad del LMS; ahora "Pronosticar la contaminación del aire".
   - **Párrafo (reescrito):** antes pedía compartir el script completado y comentar conclusiones en el debate "Consolidación de aprendizaje"; ahora presenta el problema nuevo, los datos y el punto de comparación, la lista de lo que debe aplicar la red y qué se espera en cada uno de los 6 numerales. Ya no hay debate.
   - **Entrega (modificada):** un solo envío por grupo, con el notebook ejecutado, en la actividad "Pronosticar la contaminación del aire" del LMS.
   **Recurso 2 · Entregables: de 70 % implementación, 15 % hipótesis y 15 % debate a 100 % notebook**  
   **Archivos que cambian**
   - Sin archivos.
   **Textos que cambian**
   - **Lista de calificación (modificada):** antes "Implementación del sistema de análisis de sentimientos - 70 %", "Formulación de la hipótesis - 15 %" y "Participación en el debate - 15 %"; ahora "Implementación de la red para pronosticar la contaminación del aire - 100 %", con un porcentaje por numeral (15, 15, 15, 20, 15 y 20 %). Cada numeral suma si cumple todo lo que se pide en él. Se quitan los enlaces a las listas de chequeo del LMS de la hipótesis y del debate (hay que actualizar la del entregable en el LMS).
   **Uso de IA generativa (nuevo): primero se resuelve y después se contrasta con una IA**  
   **Archivos que cambian**
   - Notebook: [`Script2M2U2_pm25_pytorch.ipynb`](https://github.com/omarcastano/deeplearning-javeriana-site/blob/main/modulo_2/unidad_2/6_evaluacion/nueva/Script2M2U2_pm25_pytorch.ipynb) termina ahora con la sección «Validación con IA» (nueva): una tabla con un renglón por numeral para anotar qué se le pidió a la IA, qué respondió, en qué coincidía o difería la solución y qué se decidió, y una declaración de uso. En la introducción hay una regla nueva que explican el orden: primero se resuelve, después se contrasta.
   **Textos que cambian en la Evaluación**
   - **Uso de IA generativa (nuevo):** antes la página no decía nada sobre la IA; ahora explica en cuatro pasos cómo la usa cada grupo: resolver sin IA, contrastar con la IA de su preferencia (Claude, Gemini, ChatGPT u otra) pidiéndole que *revise* y no que resuelva, verificar lo que responde y decidir con justificación; y dónde se documenta.
   - **Entregable (modificado):** además de la implementación, la sección «Validación con IA» es parte de la entrega; sin ella la entrega queda incompleta. No cambian los porcentajes.
   **Formato:** la página se muestra centrada (860 px). Los cambios están marcados para los revisores (recuadro punteado con la etiqueta "Nuevo" o "Modificado"; clic para ver cómo decía antes).
