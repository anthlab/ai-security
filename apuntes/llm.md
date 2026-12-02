# Large Language Models (LLM)

## Qué son y cómo generan texto

Los grandes modelos de lenguaje (LLM) son modelos de Deep Learning entrenados para procesar lenguaje. Los modelos generativos autoregresivos predicen sucesivamente el siguiente token de una secuencia, utilizando el contexto disponible.

Ejemplo: ante "The default port for SSH is", un modelo podría asignar una probabilidad alta a "22". Selecciona una continuación y repite el cálculo hasta finalizar la respuesta. Las probabilidades dependen del modelo y del contexto.

## Tokens, caracteres y parámetros

Un token puede representar una palabra, parte de una palabra, un número, un espacio o un símbolo. La tokenización depende del tokenizador utilizado. Por ejemplo, cybersecurity podría dividirse en cyber + security (división ilustrativa).

| Concepto | Qué representa |
|---|---|
| Carácter | Letra, número, espacio o símbolo. |
| Palabra | Unidad lingüística que puede contener varios caracteres. |
| Token | Unidad de representación procesada por el modelo. |
| Parámetro | Valor numérico interno aprendido durante el entrenamiento. |
| Context Window | Límite de tokens que el modelo puede manejar en su contexto. |

**4B significa aproximadamente 4.000 millones de parámetros**, no de caracteres, palabras ni tokens. Los pesos son ejemplos de parámetros. Más parámetros no garantizan mejores resultados: también importan los datos, la arquitectura y el entrenamiento.

Los parámetros codifican patrones aprendidos; no equivalen a una base de datos de respuestas, aunque los modelos pueden memorizar información.

## Pre-training (preentrenamiento)

El modelo aprende patrones a partir de grandes cantidades de datos. En el preentrenamiento autoregresivo:

1. Se tokeniza el texto.
2. El modelo predice los tokens siguientes.
3. Se calcula la pérdida comparando las predicciones con los objetivos reales.
4. Backpropagation calcula los gradientes de la pérdida.
5. Un optimizador ajusta los parámetros.
6. Se repite el proceso sobre muchos ejemplos.

Ejemplo: si el texto contiene "The default port for SSH is 22", el token objetivo se obtiene del propio texto. Si el modelo asigna una probabilidad baja al objetivo correcto, la pérdida orienta el ajuste de parámetros.

Esto es aprendizaje autosupervisado (Self-supervised Learning): las señales objetivo proceden de los propios datos, sin etiquetar manualmente cada ejemplo.

## Transformers y Attention

Transformer es una arquitectura neuronal introducida en 2017 en el artículo Attention Is All You Need. Permite procesar relaciones entre tokens y aprovechar el cálculo paralelo durante el entrenamiento.

Attention es un mecanismo que combina información de diferentes posiciones de la secuencia según puntuaciones calculadas a partir del contexto.

Ejemplo conceptual: "El administrador bloqueó al usuario porque este había intentado acceder sin permiso". La atención puede ayudar a relacionar "este" con "usuario". No garantiza una interpretación correcta ni equivale a una explicación completa de la decisión del modelo.

| Weight | Attention Score |
|---|---|
| Parámetro aprendido durante el entrenamiento. | Puntuación calculada al procesar una entrada. |
| Normalmente fijo durante la inferencia. | Depende de las representaciones y del contexto. |
| Se utiliza también durante la inferencia. | Se calcula utilizando parámetros aprendidos. |

La generación autoregresiva sigue produciendo tokens de forma sucesiva, aunque muchas operaciones internas puedan ejecutarse en paralelo.

## RLHF (Reinforcement Learning from Human Feedback)

Técnica de entrenamiento posterior que aprovecha preferencias humanas para orientar el comportamiento del modelo.

Un procedimiento habitual consiste en generar varias respuestas, pedir a evaluadores humanos que las comparen, aprender una señal de recompensa y optimizar el modelo para favorecer respuestas mejor valoradas.

Puede mejorar la utilidad, el seguimiento de instrucciones y la seguridad. No todos los modelos utilizan RLHF y no garantiza que las restricciones sean invulnerables.

## Generative AI (GenAI)

La IA generativa produce contenido como texto, imágenes, audio, vídeo o código. Los LLM generativos modernos son un ejemplo de GenAI basada en Deep Learning. Esta relación es una simplificación didáctica, no una taxonomía universal.

## Ampliación: relación con AI Security

| Riesgo | Descripción |
|---|---|
| Prompt Injection | Instrucciones introducidas en entradas o datos que alteran el comportamiento previsto. |
| Jailbreaking | Intentos de eludir restricciones de comportamiento. |
| Data Poisoning | Manipulación de datos de entrenamiento. |
| Sensitive Information Disclosure | Divulgación de información sensible. |
| Model Stealing | Obtención o reproducción no autorizada de un modelo. |
| Excessive Agency | Capacidades, permisos o autonomía excesivos. |
| Hallucination | Información incorrecta o no fundamentada; problema de fiabilidad con posibles consecuencias de seguridad. |

El entrenamiento de seguridad no sustituye controles externos como permisos mínimos, validación de acciones y supervisión.

## Conceptos clave para repasar

- Los modelos generativos predicen tokens, no necesariamente palabras completas.
- 4B describe parámetros, no capacidad de contexto.
- El preentrenamiento ajusta parámetros; la inferencia normalmente no.
- Los pesos se aprenden; las puntuaciones de atención se calculan para cada contexto.
- RLHF utiliza preferencias humanas, pero no garantiza seguridad absoluta.

## Referencia

[TryHackMe — The Building Blocks of AI](https://tryhackme.com/room/aimlsecuritythreats). Apuntes personales basados en la sección de LLM; tokenización, contexto, distinción entre pesos y atención y riesgos de seguridad son ampliaciones técnicas.
