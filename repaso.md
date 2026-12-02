# Preguntas de repaso

Intenta responder antes de desplegar las soluciones.

## Fundamentos de IA

### ¿Qué diferencia existe entre AI y ML?
<details><summary>Respuesta</summary>ML es una rama de AI que aprende patrones a partir de datos. No toda AI necesita ML.</details>

### ¿En qué se diferencia una regla de Wazuh de un modelo de ML?
<details><summary>Respuesta</summary>Una regla aplica condiciones explícitas; un modelo realiza predicciones a partir de patrones aprendidos. El modelo no piensa necesariamente ni aprende en tiempo real.</details>

### ¿Por qué monitorizar un modelo aunque esté bien entrenado?
<details><summary>Respuesta</summary>Los datos y las amenazas pueden cambiar después del despliegue. La monitorización permite detectar pérdidas de rendimiento y errores de clasificación.</details>

### ¿Qué es el overfitting?
<details><summary>Respuesta</summary>El modelo se ajusta demasiado a las particularidades del entrenamiento y pierde capacidad de generalizar ante nuevos datos.</details>

### ¿Por qué las restricciones de un prompt no son suficientes?
<details><summary>Respuesta</summary>Las instrucciones pueden no cumplirse de forma fiable. Se necesitan controles externos, permisos mínimos y validación de las acciones.</details>

## Caso práctico

Un detector obtiene un 99 % de aciertos en entrenamiento y un 55 % con datos nuevos. ¿Qué investigarías?

<details><summary>Respuesta</summary>El sobreajuste es una hipótesis importante. También conviene comprobar diferencias entre los conjuntos de datos y la calidad de la evaluación.</details>

## Algoritmos de Machine Learning

### Tenemos 50.000 correos etiquetados como phishing o legítimos. ¿Qué aprendizaje utilizarías para clasificarlos?
<details><summary>Respuesta</summary>Supervised Learning: los ejemplos tienen etiquetas conocidas.</details>

### Tenemos registros de red sin clasificar y queremos descubrir anomalías.
<details><summary>Respuesta</summary>Unsupervised Learning: buscamos patrones sin etiquetas.</details>

### Tenemos 20.000 muestras de malware y solo 800 están clasificadas. Queremos aprovechar ambos conjuntos.
<details><summary>Respuesta</summary>Semi-supervised Learning: se combinan muestras etiquetadas y no etiquetadas.</details>

### Un agente recibe recompensas al bloquear ataques en una red simulada.
<details><summary>Respuesta</summary>Reinforcement Learning: aprende una estrategia a partir de acciones y recompensas.</details>

### Queremos predecir precios de viviendas con datos históricos y precios conocidos.
<details><summary>Respuesta</summary>Supervised Learning, concretamente regresión si se predice un precio numérico.</details>

## Redes neuronales y Deep Learning

### ¿Qué diferencia existe entre la capa de entrada, las ocultas y la de salida?
<details><summary>Respuesta</summary>La entrada recibe los datos representados numéricamente; las capas ocultas los transforman y la salida genera el resultado.</details>

### ¿Qué es un peso y cuándo se modifica normalmente?
<details><summary>Respuesta</summary>Es un parámetro que determina la influencia de una entrada en el cálculo de una neurona. Normalmente se ajusta durante el entrenamiento y se mantiene fijo durante la inferencia.</details>

### ¿Qué es Deep Learning y necesita siempre datos etiquetados?
<details><summary>Respuesta</summary>Es ML basado en redes neuronales profundas. La necesidad de etiquetas depende del método de aprendizaje.</details>

### ¿Qué diferencia existe entre forward propagation y backpropagation?
<details><summary>Respuesta</summary>La primera calcula resultados a través de las capas; la segunda calcula gradientes de la pérdida para facilitar el ajuste de parámetros durante el entrenamiento.</details>

### ¿Qué se consiguió realmente con NEURON-1?
<details><summary>Respuesta</summary>Simular manualmente las etapas de inferencia. No se entrenó una red neuronal, no se ajustaron pesos ni se descubrieron vulnerabilidades.</details>

### Caso práctico: un correo solicita credenciales y amenaza con suspender una cuenta en 24 horas. ¿Cómo representarías las tres etapas?
<details><summary>Respuesta</summary>Entrada: características observables del correo. Capas ocultas: representación simplificada de patrones de urgencia, suplantación e ingeniería social. Salida: probable phishing, pendiente de verificar con otras evidencias.</details>
