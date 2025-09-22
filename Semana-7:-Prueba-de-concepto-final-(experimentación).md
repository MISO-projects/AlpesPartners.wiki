## Video de presentación
[Enlace](https://drive.google.com/file/d/1W0t3PvGxG5PF5MAuN6rXWmX4PV32hNa4/view?usp=sharing) a showcase del experimento

## Diagramas de arquitectura

[Enlace](https://uniandes-my.sharepoint.com/:p:/g/personal/ja_penat1_uniandes_edu_co/EcCP77OmB15LkOnqHNY7Aw0BtTL_X8YPZMxYspTl24diZw?e=Xgp32Y) a diagramas y decisiones

## Microservicios implementados 

### 1. Marketing
La principal responsabilidad del microservicio Marketing es gestionar las campañas publicitarias y coordinar con otros servicios del ecosistema para mantener la coherencia del sistema. Actúa como el centro de control de la estrategia publicitaria, administrando tanto el estado de las campañas como la comunicación de cambios relevantes a otros servicios.

#### Responsabilidades Clave
* Gestión de Campañas: Administra el ciclo de vida completo de campañas publicitarias con segmentación de audiencia, exponiendo operaciones CRUD a través de su API REST.
* Coordinación del Ecosistema: Notifica a otros servicios sobre eventos críticos de campañas (creación, activación, desactivación) mediante eventos estructurados, especialmente informando al servicio de Tracking cuando las campañas se activan.
* Seguimiento de Métricas: Calcula y mantiene métricas de rendimiento en tiempo real (impresiones, clics, conversiones, CTR, CPC) procesando interacciones y emitiendo eventos de métricas actualizadas.
* Publicación de Estado: Emite eventos de cambios de estado y procesamiento de interacciones a través de múltiples tópicos para mantener informado al ecosistema sobre la actividad publicitaria.

#### Modelo de almacenamiento en la capa de datos
Se implementó un modelo de almacenamiento CRUD para esta Prueba de Concepto (POC). El objetivo principal del servicio de Marketing es mantener el estado actual de las campañas y sus métricas asociadas. Un modelo CRUD es la aproximación más directa para administrar campañas publicitarias, permitiendo operaciones de gestión y consultas de rendimiento de forma eficiente.

_Aunque Marketing podría beneficiarse de Event Sourcing para auditoría de cambios de campaña, el modelo CRUD es adecuado para los requisitos actuales de gestión de campañas y coordinación con otros servicios sin introducir complejidad adicional innecesaria._

### 2. Tracking
La principal responsabilidad del microservicio Tracking es capturar todas las interacciones de los usuarios con el contenido web y publicitario, actuando como el punto de entrada fundamental del sistema. Es el primer eslabón en la cadena de procesamiento que alimenta a los demás servicios con datos de interacciones estructurados.

#### Responsabilidades Clave
* Captura de Interacciones: Registra en tiempo real todas las acciones de los usuarios (CLICK, VIEW, PURCHASE) con información completa sobre identidad, parámetros de seguimiento publicitario y contexto de navegación.
* Publicación de Eventos: Emite eventos estructurados (InteraccionRegistrada) al ecosistema que notifican sobre nuevas interacciones, alimentando especialmente al servicio de Atribución para análisis de conversiones.
* Sincronización con Marketing: Escucha eventos de activación de campañas del servicio de Marketing para mantener coherencia del sistema y registrar actividad relacionada con campañas activas.

#### Modelo de almacenamiento en la capa de datos
Se implementó un modelo de almacenamiento CRUD para esta Prueba de Concepto (POC). El objetivo principal del servicio de Tracking es capturar y almacenar interacciones de usuarios de forma rápida y confiable. Un modelo CRUD proporciona la solución más directa para este escenario de alta frecuencia de escritura, donde cada interacción debe ser persistida inmediatamente.

_Aunque Tracking es un candidato natural para modelos append-only o Event Sourcing debido a la naturaleza inmutable de las interacciones, el modelo CRUD es suficiente para validar los flujos de captura de datos en esta fase del proyecto._

### 3. Atribución
La principal responsabilidad del microservicio Atribución es determinar qué campañas/afiliados merecen el crédito por las conversiones de los usuarios (como compras, vistas, click). Es un servicio estratégico, ya que sus cálculos impactan directamente en el retorno de inversión de las campañas y en las comisiones que se pagan a los afiliados.

#### Responsabilidades Clave
* Construir el "Viaje" del Usuario: Escucha eventos de interacciones (CLICK, VIEW) del servicio de Tracking y los almacena en su propia base de datos, reconstruyendo el historial completo de puntos de contacto (Touchpoints) de cada usuario en un Journey.
* Calcular el Valor de Conversión: Cuando recibe un evento de conversión (PURCHASE), utiliza reglas de negocio internas para calcular el valor monetario de dicha conversión.
* Aplicar Modelos de Atribución: Utiliza un modelo configurable para analizar el Journey del usuario y distribuir el crédito de la conversión entre los Touchpoints responsables.
* Publicar el Resultado: Emite un evento final y concluyente (ConversionAtribuida, tópico: eventos-atribucion) que notifica al servicio de Comisiones exactamente a qué campaña/afiliado se le atribuyó la conversión y con qué valor, para que este pueda proceder con el cálculo del pago.

#### Modelo de almacenamiento en la capa de datos
Se implementó un modelo de almacenamiento **CRUD** para esta Prueba de Concepto (POC).El objetivo principal del servicio de Atribución es mantener el estado actual del "viaje" (Journey) de un usuario, coleccionando sus interacciones (Touchpoints). Un modelo CRUD es la forma más directa de lograr este objetivo para la entrega, permitiendo agregar (Create), leer (Read) y modificar (Update) el Journey de un usuario a medida que llegan nuevos eventos.

_Aunque Atribución es un candidato ideal para Event Sourcing a futuro (ya que un Journey es una secuencia de eventos), el modelo CRUD es suficiente para validar los escenarios de calidad requeridos en esta fase del proyecto sin añadir complejidad innecesaria._

### 4. Comisión
La principal responsabilidad del microservicio Comisiones es gestionar el cálculo y procesamiento de pagos a afiliados basándose en conversiones exitosamente atribuidas. Es el último eslabón en la cadena de procesamiento y el responsable de la monetización del programa de afiliación, transformando atribuciones en transacciones financieras.

#### Responsabilidades Clave
* Procesamiento de Conversiones Atribuidas: Escucha eventos del servicio de Atribución para procesar conversiones que han sido exitosamente atribuidas a campañas/afiliados específicos y calcular las comisiones correspondientes.
* Cálculo Inteligente de Comisiones: Implementa múltiples modelos de comisión (porcentaje, monto fijo, escalonado) con límites configurables, aplicando reglas de negocio según la configuración de cada campaña.
* Gestión de Estados Financieros: Maneja el ciclo de vida completo de comisiones (RESERVADA, CONFIRMADA, REVERTIDA, CANCELADA) permitiendo control sobre el flujo de pagos.
* Sistema Anti-Fraude: Evalúa cada conversión contra políticas de detección de fraude configurables que pueden bloquear automáticamente comisiones sospechosas según scores de riesgo.
* Publicación de Estados: Emite eventos sobre cambios de estado de comisiones y procesamiento de lotes para mantener informados a sistemas externos (ej. sistemas de contabilidad y auditoría).

#### Modelo de almacenamiento en la capa de datos
Se implementó un modelo de almacenamiento CRUD para esta Prueba de Concepto (POC). El objetivo principal del servicio de Comisiones es mantener el estado financiero actual de cada comisión y facilitar operaciones de consulta para reportes y reconciliación. Un modelo CRUD proporciona la flexibilidad necesaria para actualizar estados de comisión y realizar consultas para auditoría financiera.

_Aunque Comisiones se beneficiaría de Event Sourcing para auditoría completa de transacciones financieras, el modelo CRUD es adecuado para los requisitos actuales de gestión de pagos sin introducir complejidad adicional en esta fase del proyecto._

### 5. BFF web
La principal responsabilidad del microservicio BFF_web es actuar como Backend for Frontend (BFF), proporcionando una interfaz unificada y simplificada que coordina las operaciones entre los diferentes microservicios del sistema. Funciona como una capa de abstracción que orquesta llamadas a múltiples servicios y ofrece capacidades de monitoreo en tiempo real.

#### Responsabilidades Clave

* Orquestación de APIs: Expone endpoints REST unificados (/api/v1/marketing, /api/v1/tracking, /api/v1/fraude) que abstraen la complejidad de comunicación con múltiples microservicios, permitiendo a las aplicaciones frontend realizar operaciones complejas a través de una sola interfaz.
* Publicación de Comandos: Transforma las solicitudes HTTP en comandos estructurados (ComandoCrearCampania, ComandoActivarCampania, ComandoRegistrarInteraccion) y los publica de forma asíncrona a través de Apache Pulsar para desacoplar las operaciones del frontend de los servicios backend.
* Monitoreo en Tiempo Real: Consume eventos del ecosistema (campañas creadas, campañas activadas) y los redistribuye via Server-Sent Events (SSE) para proporcionar actualizaciones en tiempo real a la interfaz web, incluyendo un dashboard de monitoreo integrado.
* Dashboard Web: Sirve una interfaz web estática (/static/index.html) que permite visualizar la actividad del sistema en tiempo real, mostrando campañas creadas y activadas.

# Escenarios de calidad seleccionados.
## Escalabilidad:
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ef009d41-ea77-48ba-b914-7b06aaf0e89b" />

### Resultado del escenario

#### Objetivo de la Prueba

El objetivo de esta prueba fue validar la capacidad del sistema para escalar y procesar un alto volumen de operaciones, simulando las condiciones de un evento de alta demanda como el "Black Friday", según lo definido en el escenario de calidad.

#### Metodología

Se realizó una prueba de carga contra el endpoint de creación de campañas. Se enviaron 4,000 peticiones en un periodo de aproximadamente 1 minuto, para simular y validar el objetivo de 4,000 operaciones por minuto. Se monitoreó el rendimiento del sistema y el tiempo de respuesta de cada petición.
<img width="950" height="533" alt="image" src="https://github.com/user-attachments/assets/e7e61b94-5c9a-4605-b215-2f0fe17eea9b" />

#### Resultados Cuantitativos
Peticiones Totales: 4,000
Peticiones Exitosas (procesadas): 4,000 (100%)
Rendimiento Promedio (Throughput): 62.07 peticiones por segundo
Tiempo de Respuesta Promedio: 1.36 segundos
Tiempo de Respuesta Máximo: 2.34 segundos
Cumplimiento del Umbral (< 2 segundos): 87% de las peticiones (3,484 de 4,000) cumplieron con el criterio.

<img width="888" height="410" alt="image" src="https://github.com/user-attachments/assets/c42cf77c-b7dc-4f37-a422-174a07854677" />
<img width="787" height="409" alt="image" src="https://github.com/user-attachments/assets/619a4d9f-3aab-48ce-81f0-6c3f46e76d27" />

#### Análisis y Conclusión

La hipótesis de diseño se cumple. El sistema demostró la capacidad de manejar la carga objetivo de 4,000 operaciones por minuto de forma exitosa.

Aunque se observó un ligero incremento en el tiempo de respuesta máximo bajo carga (2.34s), el tiempo promedio de 1.36 segundos se mantuvo muy por debajo del umbral aceptable, y un alto porcentaje de las peticiones (87%) cumplió con el objetivo de rendimiento.

Estos resultados validan las decisiones arquitectónicas tomadas:

El patrón CQRS permitió que el comando de creación de campañas se procesara de forma aislada y eficiente, sin interferir con las operaciones de consulta.

La arquitectura con un balanceador de carga y la capacidad de auto-escalado horizontal (simulada con múltiples instancias) demostró ser efectiva para distribuir el alto volumen de peticiones, manteniendo la estabilidad del sistema.

En conclusión, la arquitectura demostró ser resiliente y predecible ante picos súbitos de demanda, cumpliendo con el atributo de calidad de escalabilidad.


## Disponiblidad:
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/36720909-77b2-422f-b095-79a7154bec8f" />

### Resultado del escenario
#### Objetivo de la Prueba
Validar la capacidad del sistema para garantizar cero pérdida de eventos (0% de pérdida) durante una desconexión temporal del TrackingService, como la que ocurriría durante un despliegue, según lo definido en el escenario de calidad.

#### Metodología
La prueba se ejecutó en dos fases para simular el ciclo completo de desconexión y reconexión:
**Fase 1 (Desconexión del Servicio):** Se simuló una caída del servicio escalando a cero réplicas el pod del TrackingService. Mientras el servicio estaba desconectado, se enviaron 1,000 peticiones de creación de interacciones al sistema. Se verificó que como era esperado, no se crearon registros en la base de datos durante esta fase, confirmando que el servicio no estaba procesando.
<img width="857" height="257" alt="image" src="https://github.com/user-attachments/assets/5a2638d8-8351-425c-954b-2e742c3f23d5" />

**Fase 2 (Reconexión del Servicio):** Posteriormente, se restauró el servicio escalando las réplicas de vuelta a uno. Se monitoreó el sistema para observar si los eventos, que debieron ser encolados, eran procesados por el consumidor del servicio recién levantado.
<img width="1279" height="771" alt="image" src="https://github.com/user-attachments/assets/4d5deb2e-de3b-401d-8373-b9aeda3f7d25" />

#### Resultados Cuantitativos

Eventos enviados durante la desconexión: 1,000
Registros en BD durante la desconexión: 0 (Comportamiento esperado)
Eventos procesados tras la reconexión: 1,000 (100%)
Pérdida de eventos: 0%
<img width="990" height="589" alt="image" src="https://github.com/user-attachments/assets/f5e34b80-55e2-4ffc-8f0a-def8f1f55ec0" />


#### Análisis y Conclusión
La hipótesis de diseño se cumple. El sistema demostró una resiliencia total ante la desconexión temporal de un servicio, logrando un 0% de pérdida de eventos. La arquitectura asegura la disponibilidad y durabilidad de los datos de entrada, cumpliendo con el atributo de calidad definido.

## Facilidad de modificación:
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/470189c7-7129-46c8-b3e7-6ec37b45f988" />

### Resultado del escenario
#### Objetivo de la Prueba
Validar que una nueva regla de negocio crítica puede ser implementada en el sistema afectando a un único microservicio (AttributionService), sin requerir cambios en los servicios TrackingService o ComissionsService, cumpliendo con el escenario de calidad.

#### Metodología
Se implementó una nueva regla de negocio para "ofrecer una comisión bonus". El cambio se realizó exclusivamente en el método calcular_valor_conversion_dinamico dentro de la entidad Journey del microservicio de Atribución. No se realizaron cambios en los schemas de los eventos de integración (InteraccionRegistrada, ConversionAtribuida) ni en el código de los otros servicios. Se verificó que el cambio estuviera contenido al 100% en el Bounded Context de Atribución.

<img width="989" height="1106" alt="image" src="https://github.com/user-attachments/assets/3b7e3d4e-dfe0-44bb-b47c-b46758846614" />
<img width="700" height="1135" alt="image" src="https://github.com/user-attachments/assets/3d49a857-c514-4a48-a468-dbe8825e1d1e" />


#### Resultados Cualitativos
Esfuerzo de implementación: Bajo. El cambio se localizó en un único método dentro de un solo servicio.
Impacto en otros servicios: Nulo. No se requirieron modificaciones ni redespliegues en Tracking o Comisiones.
Contención del cambio: 100% contenido dentro del AttributionService.

#### Análisis y Conclusión
La hipótesis de diseño se cumple. La arquitectura demostró una alta facilidad de modificación.
Este resultado valida la decisión de separar las responsabilidades en Bounded Contexts bien definidos. La lógica de cómo se valora y atribuye una conversión está completamente encapsulada en el servicio de Atribución. Al mantener contratos de comunicación estables (los schemas de los eventos), los servicios pueden evolucionar su lógica interna de forma independiente sin afectar a sus colaboradores.
La arquitectura facilita la adición de nuevas reglas de negocio de forma aislada, cumpliendo con el atributo de calidad de facilidad de modificación.

## Tipos de eventos utilizados (integración o carga de estado)

Se utilizan **eventos de integración con carga de estado** para maximizar la autonomía y el desacoplamiento. El evento que el microservicio de Atribución publica contiene toda la información que el microservicio de Comisiones necesita para hacer su trabajo (ID de campaña, monto atribuido, score de fraude, etc.). De igual manera, el microservicio de atribución recibe del servicio de tracking toda la información requerida para su implementación. Esto evita que los microservicios tengan que hacer una llamada síncrona de vuelta para pedir más datos, haciendo el sistema más resiliente.

Para gestionar el registro de los flujos de negocio largos, la arquitectura utiliza el coordinado de saga, que se apoya en una clara distinción entre Comandos y Eventos:

Comandos: El coordinador de saga (localizado en el servicio de Marketing) dirige la transacción enviando Comandos (ej. RevertirComision, RevertirAtribucion, DescartarInteraccion) a cada servicio para ordenar la ejecución de un paso. Un comando es una orden directa.

Eventos con carga de estado: Una vez que un servicio completa la tarea ordenada por un comando, publica un Evento con carga de estado (ej. ComisionRevertida, AtribuciónRevertida, InteraccionamosDescartada) como notificación del hecho ocurrido.

El orquestador se suscribe a estos eventos para confirmar que cada paso fue exitoso antes de enviar el comando para el siguiente paso. Este mismo mecanismo se usa para la consistencia: si un paso falla, el orquestador inicia una cadena de comandos de compensación (ej. RevertirAtribucion) para deshacer las operaciones anteriores.

![saga drawio](https://github.com/user-attachments/assets/e7038371-b171-49f1-bbbc-215191a6f0e7)

## Tecnología de Esquema: Avro.
Avro provee una definición de esquema estricta, lo que garantiza el "contrato" entre servicios. Además, soporta la evolución de esquemas lo que es crucial para la facilidad de modificación (ej. añadir nuevos campos opcionales sin romper consumidores antiguos).

## Evolución: Se implementa Event Stream Versioning.
Los esquemas se versionan en su ruta (ej. schema/v1/eventos.py). Esto permite introducir cambios no retrocompatibles en el futuro (una v2) sin afectar a los servicios que aún dependen de la v1, soportando así la disponibilidad durante las migraciones.

## Topología para la administración de datos.
Se implementó una topología de administración de datos **_descentralizada_** buscando que cada microservicio (Tracking, Atribución, Comisiones) sea el dueño de su propia base de datos y sea el único que puede escribir en ella. Esta decisión es fundamental para lograr los objetivos del proyecto como _promover la autonomía de los equipos_, reduciendo el acoplamiento y facilitando el trabajo distribuido, _aumentar la resiliencia del sistema_, así un fallo en la base de datos de un servicio no afecta directamente al resto y _permitiendo la flexibilidad tecnológica_, ya que cada servicio puede elegir la base de datos más adecuada para su lógica de negocio (ej. MongoDB, SQL, etc.).

## Saga
Los servicios construidos se comunican de forma asíncrona utilizando coreografía, llevando a cabo una transacción larga que inicia en el momento que se realiza una interacción de tipo compra, se atribuye la conversión y se reserva la comisión. Mediante la simulación de un evento de fraude se inicia el proceso de compensación de la saga que consiste en revertir la comisión reservada, revertir la atribución y finalmente descartar las interacciones asociadas al journey. En el siguiente diagrama se observan el flujo completo, ubicando el coordinador de saga en el servicio de marketing:

![saga drawio](https://github.com/user-attachments/assets/e7038371-b171-49f1-bbbc-215191a6f0e7)


## Descripción de actividades realizada por cada miembro.

#### Romel Palomino

  - Servicio de Comisiones: Desarrollo completo del microservicio, desde la implementación inicial hasta la migración completa de FastAPI a Flask
  - Dockerización y Despliegue: Configuración completa de contenedores Docker para el servicio de comisiones con integración al ecosistema
  - Features de Comisiones: Implementación de funcionalidades básicas de cálculo y gestión de comisiones simples, desarrollo de la feature de reversión de comisiones como parte del sistema de
  compensación
  - Integración con Microservicios: Configuración de comunicación con otros servicios del ecosistema y manejo de eventos de comisiones

#### Zamir Narro

  - Servicio de Atribución: Construcción de la estructura base e implementación de la arquitectura CQRS con eventos de dominio, schemas, value objects y Dockerfile
  - Servicio BFF: Desarrollo integral del Backend for Frontend con funcionalidades de orquestación de APIs, monitoreo en tiempo real y dashboard web integrado
  - Integración de Eventos: Implementación de la cadena de eventos entre servicios (InteraccionRegistrada, InteraccionAtribuidaRecibida), consumidores de eventos para campañas y sistema Server-Sent Events (SSE)
  - Sistema de Tracking: Refactorización del mapeo de interacciones, mejoras en DTOs y deserialización JSON, implementación de registro asíncrono de interacciones y publicación de eventos a Pulsar
  - Funcionalidad de Reversión: Desarrollo del flujo RevertirAtribucion con soporte para reversión de fraude en journeys, schemas de reversión y comandos asociados

#### Andrea Villamizar

  - Servicio de Atribución: Desarrollo completo del algoritmo de atribución con cálculo de scores de fraude, determinación de montos atribuidos y lógica de asignación de afiliados a campañas
  - Integración y Testing: Creación de colecciones Postman para pruebas de todos los servicios, implementación de simulaciones de comandos y APIs de testing
  - Base de Datos y Persistencia: Configuración de MongoDB para atribución, implementación de registro de IDs de interacción, mejoras en DTOs y parámetros de base de datos
  - Funcionalidad de Eventos: Configuración de publicación de eventos de atribución con información completa de afiliados y campañas
  - Funcionalidad de Reversión: Desarrollo del flujo RevertirAtribucion con soporte para reversión de fraude en journeys, schemas de reversión y comandos asociados
  - Refinamiento de Algoritmos: Mejoras continuas en el cálculo de métricas de atribución y optimización de la lógica de detección de fraude

#### Alejandro Peña

  - Documentación: Diagramas de arquitectura y guías de configuración
  - Infraestructura y DevOps: Configuración de Kubernetes para los microservicios (atribución, comisiones, BFF), deployment de cluster Pulsar, configuración MongoDB en K8s y scripts de gestión de servicios
  - Saga Coordinator: Diseño e implementación del patrón Saga distribuido con persistencia en PostgreSQL para coordinar transacciones complejas del ecosistema
  - Arquitectura de Eventos: Configuración de la infraestructura completa de eventos con Pulsar, implementación de múltiples consumidores y gestión de correlación IDs
  - Sistema de Reversión Distribuido: Arquitectura de comandos y eventos para operaciones de compensación (DescartarInteracciones, RevertirComision, RevertirAtribucion) con orquestación via Saga
  - Separación de Microservicios: Migración y separación de Marketing y Tracking a microservicios independientes con configuración Docker
  - Optimización y Mantenimiento: Reducción de verbosidad en logs, actualización de configuraciones, manejo de merges y actualizaciones de documentación

## Plataforma de despliegue
Toda la infraestructura se despliega en un cluster de GKE Autopilot en GCP, en el repositorio del proyecto se puede encontrar la configuración de la infraestructura dentro de la carpeta [k8s](https://github.com/MISO-projects/AlpesPartners/blob/develop/k8s). Se eligió esta plataforma de despliegue por su flexibilidad, capacidad de escalado y familiaridad con la misma.

- Se utiliza un helm chart para la instalación de Pulsar. En el documento [k8s/pulsar.md](https://github.com/MISO-projects/AlpesPartners/blob/develop/k8s/pulsar.md) se puede encontrar más información de cómo se realizó la configuración del cluster de Pulsar.

- Para la base de datos se utiliza MongoDB, que para los fines de esta prueba de concepto es una única instancia compartida por todos los microservicios donde cada uno escribe solo en su propia colección. Esta instancia también es desplegada en un cluster de GKE en GCP. 

- Los microservicios de marketing, tracking, atribucion y comisiones se despliegan en el cluster de GKE en GCP. Estos microservicios se conectan a MongoDB y Pulsar utilizando el DNS interno de Kubernetes, que permite la resolución automática de nombres de servicios dentro del cluster.

- Mediante el uso de scripts auxiliares se permite la construcción de las imágenes de los microservicios y la carga en artifact registry de GCP. Para reducir costos se utilizan scripts que permiten detener y reiniciar los servicios de forma manual.
