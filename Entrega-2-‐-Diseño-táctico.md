# Identificación de requerimientos de calidad


| Atributo de calidad       | Prioridad | Justificación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Escalabilidad             | H         | **Crítico para el crecimiento del negocio**: El sistema actualmente procesa 80,000 transacciones por minuto y maneja 500,000 afiliados con 2,500 marcas activas. Con el IPO planeado y el crecimiento continuo esperado, debe soportar incrementos significativos en volumen. Los eventos de temporada alta pueden generar picos de 300-500% del tráfico normal, y el sistema actual monolítico ya presenta limitaciones de escalabilidad que impactan la satisfacción del cliente y los ingresos.          |
| Disponibilidad            | H         | **Esencial para mantener la confianza**: Actualmente, un solo servicio puede afectar negativamente al resto, causando incidentes que impactan toda la plataforma. La falta de aislamiento de fallos genera frustración en clientes y ejecutivos por interrupciones del servicio. Con la dependencia crítica del negocio en la plataforma, cualquier tiempo de inactividad representa pérdidas significativas en ingresos y reputación. El sistema debe garantizar el cumplimiento de los SLAs comprometidos |
| Facilidad de modificación | M         | **Fundamental para acelerar el desarrollo y reducir el time-to-market**: Los tiempos actuales de 3-4 horas para desplegar una funcionalidad y 1-3 semanas en QA son inaceptables para un entorno competitivo. La arquitectura debe promover autonomía de equipos, permitir tecnologías heterogéneas según las necesidades de cada producto, y facilitar desarrollo paralelo sin conflictos para soportar la innovación continua requerida.                                                                  |


# Punto de vista de contexto

![ContextDiagram drawio](https://github.com/user-attachments/assets/0ee471b7-e129-441d-a6f5-12f209c1f61b)

## Consideraciones del punto de vista de contexto

La vista de contexto muestra una visión general del sistema, donde se propone un estilo de arquitectura orientada a eventos con microservicios definidos para soportar las capacidades del sistema.

Estos microservicios puede escalar de forma horizontal e independiente, ajustándose a la demanda requerida. Ante picos de alta demanda el sistema puede aumentar su capacidad de forma temporal. Así se busca mejorar la **escalabilidad** del sistema

Al mantener microservicios independientes y comunicación asíncrona entre los mismos, se pueden aplicar estrategias para el aislamiento y tolerancia fallos, de manera que el fallo en un servicio no impacte en el funcionamiento de los otros. De esta manera se favorece la **disponibilidad** del sistema

Cada microservicio puede ser desarrollado, desplegado y mantenido por equipos autónomos, utilizando la tecnología más apropiada para cada caso. De esta forma es posible mejorar la **facilidad de modificación**.

Se han identificado dos tipos de usuarios, los usuarios de marca y los usuarios partners, cada uno con acceso un conjunto de funcionalidades diferenciadas. 

## Puntos de sensibilidad
TODO

## Puntos de trade-off
TODO
