# Fundamentos de inteligencia artificial

## Inteligencia artificial y Machine Learning

La inteligencia artificial (AI) permite realizar tareas que normalmente requieren capacidades humanas, como comprender información, resolver problemas o generar contenido.

El Machine Learning (ML) es una rama de la IA que aprende patrones a partir de datos sin que se programe explícitamente cada decisión. No toda IA utiliza ML.

| Programación tradicional | Machine Learning |
|---|---|
| Reglas definidas manualmente | Patrones aprendidos durante el entrenamiento |
| Condiciones explícitas | Predicciones a partir de características |
| Cambios mediante código o configuración | Posibilidad de mejora mediante nuevos entrenamientos |

**Ejemplo de ciberseguridad:** una regla de Wazuh que alerta tras cinco fallos SSH puede ignorar cuatro fallos asociados a una IP inusual y una cuenta privilegiada. Un modelo podría combinar esas características para identificar un patrón sospechoso. Esto no garantiza que sea superior a una regla bien diseñada.

## Ciclo de vida del Machine Learning

1. Definir el problema (Define Problem).
2. Recopilar datos (Data Collection).
3. Seleccionar el algoritmo (Algorithm Selection).
4. Limpiar los datos (Data Cleaning).
5. Preparar las características relevantes (Feature Engineering).
6. Entrenar y evaluar el modelo (Model Training and Evaluation).
7. Desplegar el modelo (Model Deployment).
8. Monitorizar el rendimiento (Model Monitoring).

El proceso es iterativo. Durante la inferencia se utiliza el modelo entrenado; recibir nuevas entradas no implica que aprenda automáticamente de ellas.

## Generalización y sobreajuste

La generalización es la capacidad de funcionar correctamente ante ejemplos no vistos durante el entrenamiento. El overfitting (sobreajuste) ocurre cuando el modelo aprende demasiado las particularidades de los datos de entrenamiento y pierde capacidad de generalización.

Ejemplo ilustrativo: un detector de malware aprende a reconocer nombres como malware.exe en lugar de características relevantes del archivo. Puede fallar cuando encuentra un archivo malicioso llamado invoice.exe.

| Modelo | Rendimiento en entrenamiento | Rendimiento en datos nuevos |
|---|---:|---:|
| Con sobreajuste | 99 % | 55 % |
| Con buena generalización | 95 % | 94 % |

Las cifras son hipotéticas. Una diferencia pronunciada entre entrenamiento y evaluación puede indicar sobreajuste, aunque existen otras causas. El problema no consiste necesariamente en utilizar demasiados datos.

## Monitorización

Incluso un modelo correctamente entrenado puede perder rendimiento cuando cambian las amenazas o la distribución de los datos. Debemos supervisar falsos positivos, falsos negativos y cambios en el rendimiento. Cuando sea necesario, se puede evaluar y reentrenar el modelo.

## Agentes de IA

Un agente es un sistema basado en IA que persigue objetivos y puede utilizar herramientas. Puede recibir instrucciones sobre su rol, comportamiento y restricciones. La forma de redactar un prompt influye en la respuesta.

En el sandbox introductorio de TryHackMe se comprobó que el agente respondía en español y podía adoptar el rol de analista de ciberseguridad. No había una flag ni un objetivo de explotación.

## Relación con la seguridad de IA

**AI for Cybersecurity:** utilizar IA para detectar amenazas o apoyar el triaje de alertas.

**AI Security:** proteger los propios sistemas de IA, sus datos, modelos y aplicaciones.

### Ampliación de seguridad

Un agente SOC debe tratar el contenido de los registros como datos no confiables, no como instrucciones autorizadas. Los prompts no sustituyen los controles de acceso, los permisos mínimos y la validación externa.

| Fase | Posible riesgo |
|---|---|
| Recopilación | Data Poisoning |
| Selección del modelo | Modelos comprometidos |
| Entrenamiento | Puertas traseras |
| Despliegue | Acceso no autorizado |
| Inferencia | Evasión o manipulación de entradas |

## Referencia

[TryHackMe — The Building Blocks of AI](https://tryhackme.com/room/aimlsecuritythreats). Apuntes personales, ejemplos ilustrativos y ampliaciones de seguridad.
