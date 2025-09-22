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
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ef009d41-ea77-48ba-b914-7b06aaf0e89b" />
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/36720909-77b2-422f-b095-79a7154bec8f" />
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/470189c7-7129-46c8-b3e7-6ec37b45f988" />


**Facilidad de Modificación:** Toda la lógica de negocio para calcular el crédito de una conversión está encapsulada en el servicio de atribución. Si se necesita cambiar una regla (ej. "ofrecer una comisión bonus del 5%"), solo se modifica el código de Atribución. Los contratos de comunicación (los schemas de los eventos InteraccionRegistrada y ConversionAtribuida) no cambian, por lo que los servicios de Tracking y Comisiones no se ven afectados.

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
