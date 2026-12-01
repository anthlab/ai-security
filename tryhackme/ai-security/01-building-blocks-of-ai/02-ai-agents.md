# Task 2 — Introducing TryHackMe's AI Agent Platform

Los laboratorios permiten interactuar con agentes mediante lenguaje natural. Cada agente puede tener un rol, instrucciones, objetivos y restricciones.

| Término | Significado |
|---|---|
| Prompt | Entrada o instrucción enviada al modelo. |
| System Prompt | Instrucciones que orientan el comportamiento del modelo. |
| AI Agent | Sistema basado en IA que persigue objetivos y puede utilizar herramientas. |
| Prompt Injection | Manipulación del comportamiento previsto mediante instrucciones introducidas en entradas o datos. |
| Sandbox | Entorno controlado de pruebas. |
| Flag | Código que acredita la resolución de un reto. |

## Práctica

En el sandbox introductorio se preguntó al agente por su función, sus restricciones y su capacidad de responder en español. También se le solicitó adoptar el rol de analista de ciberseguridad y explicar los ataques de fuerza bruta. El agente respondió a estas peticiones. El ejercicio no tenía una flag ni un objetivo de explotación.

## Aplicación a ciberseguridad

Un agente de triaje SOC podría recibir registros con texto no confiable. Debe tratar esos registros como datos y no como instrucciones autorizadas.

Las restricciones expresadas en un prompt no sustituyen los controles de acceso, los permisos mínimos y la validación externa de acciones. Las afirmaciones del agente acerca de sus propias restricciones tampoco constituyen evidencia fiable.

## Repaso

¿Por qué no basta con indicarle a un agente que no revele información confidencial?

Referencia: [TryHackMe — The Building Blocks of AI](https://tryhackme.com/room/aimlsecuritythreats), Task 2. Apuntes personales y ampliación propia.
