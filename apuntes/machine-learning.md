# Algoritmos de Machine Learning

## Algoritmo y modelo

Un algoritmo es el método matemático utilizado para aprender patrones; el modelo es el resultado del entrenamiento.

Un esquema habitual de entrenamiento incluye:

1. **Decision Process:** generar una predicción a partir de las entradas.
2. **Error Function (Loss Function):** cuantificar el error o el objetivo que se desea minimizar.
3. **Model Optimisation:** ajustar los parámetros para mejorar el objetivo.

El ciclo puede repetirse hasta alcanzar un criterio de parada. Es un esquema simplificado: no todos los algoritmos emplean exactamente este procedimiento.

## Tipos de aprendizaje

| Tipo | Señal de aprendizaje | Objetivo | Ejemplo de ciberseguridad |
|---|---|---|---|
| Supervised | Datos etiquetados | Predecir clases o valores | Clasificar correos como phishing o legítimos |
| Unsupervised | Datos sin etiquetar | Descubrir estructuras y patrones | Detectar anomalías en tráfico de red |
| Semi-supervised | Pocos datos etiquetados y muchos sin etiquetar | Aprovechar ambos conjuntos | Clasificar alertas con pocas revisiones humanas |
| Reinforcement | Recompensas derivadas de acciones | Maximizar la recompensa acumulada | Aprender una estrategia de defensa en un entorno simulado |

### Supervised Learning

Se entrena con ejemplos que incluyen la respuesta objetivo. Puede resolver problemas de clasificación (categorías) o regresión (valores numéricos).

Ejemplo: correos previamente etiquetados como phishing o legítimos permiten entrenar un clasificador para correos nuevos.

### Unsupervised Learning

Busca patrones y relaciones en datos sin etiquetas. Puede utilizarse para agrupamiento (clustering) o detección de anomalías.

Ejemplo: analizar conexiones SSH sin clasificar para identificar grupos de comportamientos habituales y conexiones atípicas. Una anomalía no demuestra por sí sola un ataque.

### Semi-supervised Learning

Combina datos etiquetados y no etiquetados durante el aprendizaje. Resulta útil cuando el etiquetado requiere mucho trabajo manual.

Ejemplo ilustrativo: de 10.000 alertas, 500 están clasificadas por analistas y 9.500 no. El aprendizaje semisupervisado puede utilizar ambos conjuntos.

### Reinforcement Learning

Un agente aprende una estrategia de actuación mediante la interacción con un entorno y señales de recompensa. El objetivo es maximizar la recompensa acumulada, no necesariamente la recompensa inmediata.

Ejemplo ilustrativo en un firewall simulado:

| Resultado | Recompensa hipotética |
|---|---:|
| Bloquear tráfico malicioso | +10 |
| Permitir tráfico legítimo | +5 |
| Bloquear tráfico legítimo | -5 |
| Permitir tráfico malicioso | -10 |

Una función de recompensa mal diseñada puede incentivar comportamientos indeseados; se necesitan restricciones y evaluación independientes.

## Regla de repaso

- Supervisado: etiquetas.
- No supervisado: patrones sin etiquetas.
- Semisupervisado: combinación de datos.
- Por refuerzo: acciones y recompensas.

## Referencia

[TryHackMe — The Building Blocks of AI](https://tryhackme.com/room/aimlsecuritythreats). Apuntes personales, ejemplos ilustrativos y ampliaciones propias.
