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
