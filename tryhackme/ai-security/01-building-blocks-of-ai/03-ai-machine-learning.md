# Task 3 — What is AI and Machine Learning?

## AI y ML

La inteligencia artificial (AI) permite realizar tareas normalmente asociadas a la inteligencia humana. Machine Learning (ML) es una rama de AI que aprende patrones a partir de datos sin programar explícitamente cada decisión.

No toda IA utiliza ML. Un modelo no necesita pensar como una persona para realizar predicciones.

## Programación tradicional frente a ML

Una regla de Wazuh puede alertar cuando se alcanzan cinco intentos fallidos de autenticación. Un modelo de ML podría considerar también el horario, la IP de origen, los privilegios de la cuenta y el comportamiento habitual.

El modelo podría detectar otros patrones, pero no garantiza mejores resultados que una regla tradicional.

## Machine Learning Lifecycle

1. **Define Problem:** definir el problema.
2. **Data Collection:** recopilar datos.
3. **Algorithm Selection:** seleccionar el algoritmo.
4. **Data Cleaning:** limpiar los datos.
5. **Feature Engineering:** preparar características relevantes.
6. **Model Training and Evaluation:** entrenar y evaluar con datos separados.
7. **Model Deployment:** desplegar el modelo.
8. **Model Monitoring:** supervisar su funcionamiento.

El ciclo es iterativo. Un modelo desplegado no aprende necesariamente de cada entrada nueva.

## Overfitting

El sobreajuste ocurre cuando el modelo aprende demasiado las particularidades de los datos de entrenamiento y pierde capacidad para generalizar.

Ejemplo: un detector de malware aprende a reconocer nombres como malware.exe en vez de características relevantes del archivo. Podría fallar ante un archivo malicioso llamado invoice.exe.

| Modelo (ejemplo ilustrativo) | Entrenamiento | Datos nuevos |
|---|---:|---:|
| Con sobreajuste | 99 % | 55 % |
| Buena generalización | 95 % | 94 % |

El problema no es necesariamente tener muchos datos. Una diferencia pronunciada entre entrenamiento y evaluación puede indicar sobreajuste, aunque existen otras causas.

## Model Monitoring

Incluso un modelo bien entrenado puede perder rendimiento cuando cambian los datos o las amenazas. La monitorización permite identificar falsos positivos, falsos negativos y pérdida de rendimiento.

**Data Drift:** cambios en la distribución de los datos de entrada.

## Ampliación: riesgos de seguridad

| Fase | Riesgo |
|---|---|
| Recopilación | Data Poisoning |
| Selección | Modelos comprometidos |
| Entrenamiento | Puertas traseras |
| Despliegue | Acceso no autorizado |
| Inferencia | Evasión de detecciones |

## Glosario

- **Training:** entrenamiento.
- **Inference:** utilización del modelo entrenado.
- **Generalisation:** capacidad de funcionar ante datos no vistos.
- **Overfitting:** sobreajuste.
- **Feature Engineering:** ingeniería de características.

## Preguntas de repaso

1. ¿Qué diferencia existe entre AI y ML?
2. ¿En qué se diferencia una regla de Wazuh de un modelo de ML?
3. ¿Por qué monitorizar un modelo correctamente entrenado?
4. ¿Qué es el overfitting?
5. ¿Un modelo aprende automáticamente al recibir nuevas entradas?

Referencia: [TryHackMe — The Building Blocks of AI](https://tryhackme.com/room/aimlsecuritythreats), Task 3. Apuntes personales con ejemplos propios y ampliaciones de seguridad.
