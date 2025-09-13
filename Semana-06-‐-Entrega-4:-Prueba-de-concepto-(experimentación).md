## Microservicios implementados 
### Tracking
_**TODO**_
### Atribución
La principal responsabilidad del microservicio Atribución es determinar qué campañas/afiliados merecen el crédito por las conversiones de los usuarios (como compras, vistas, click). Es un servicio estratégico, ya que sus cálculos impactan directamente en el retorno de inversión de las campañas y en las comisiones que se pagan a los afiliados.

#### Responsabilidades Clave
* Construir el "Viaje" del Usuario: Escucha eventos de interacciones (CLICK, VIEW) del servicio de Tracking y los almacena en su propia base de datos, reconstruyendo el historial completo de puntos de contacto (Touchpoints) de cada usuario en un Journey.
* Calcular el Valor de Conversión: Cuando recibe un evento de conversión (PURCHASE), utiliza reglas de negocio internas para calcular el valor monetario de dicha conversión.
* Aplicar Modelos de Atribución: Utiliza un modelo configurable para analizar el Journey del usuario y distribuir el crédito de la conversión entre los Touchpoints responsables.
* Publicar el Resultado: Emite un evento final y concluyente (ConversionAtribuida, tópico: eventos-atribucion) que notifica al servicio de Comisiones exactamente a qué campaña/afiliado se le atribuyó la conversión y con qué valor, para que este pueda proceder con el cálculo del pago.

#### Modelo de almacenamiento en la capa de datos.
Se implementó un modelo de almacenamiento **CRUD** para esta Prueba de Concepto (POC).El objetivo principal del servicio de Atribución es mantener el estado actual del "viaje" (Journey) de un usuario, coleccionando sus interacciones (Touchpoints). Un modelo CRUD es la forma más directa de lograr este objetivo para la entrega, permitiendo agregar (Create), leer (Read) y modificar (Update) el Journey de un usuario a medida que llegan nuevos eventos.

_Aunque Atribución es un candidato ideal para Event Sourcing a futuro (ya que un Journey es una secuencia de eventos), el modelo CRUD es suficiente para validar los escenarios de calidad requeridos en esta fase del proyecto sin añadir complejidad innecesaria._

### Comisión
**_TODO_**
# Escenarios de calidad seleccionados.
<img width="1609" height="1006" alt="image" src="https://github.com/user-attachments/assets/ef009d41-ea77-48ba-b914-7b06aaf0e89b" />
<img width="1592" height="970" alt="image" src="https://github.com/user-attachments/assets/36720909-77b2-422f-b095-79a7154bec8f" />
<img width="1601" height="964" alt="image" src="https://github.com/user-attachments/assets/470189c7-7129-46c8-b3e7-6ec37b45f988" />


**Facilidad de Modificación:** Toda la lógica de negocio para calcular el crédito de una conversión está encapsulada en el servicio de atribución. Si se necesita cambiar una regla (ej. "ofrecer una comisión bonus del 5%"), solo se modifica el código de Atribución. Los contratos de comunicación (los schemas de los eventos InteraccionRegistrada y ConversionAtribuida) no cambian, por lo que los servicios de Tracking y Comisiones no se ven afectados.

## Tipos de eventos utilizados (integración o carga de estado)
_**TODO**_: definición de los esquemas y evolución de los mismos

Se utilizan **eventos de integración con carga de estado** para maximizar la autonomía y el desacoplamiento. El evento que el microservicio de Atribución publica contiene toda la información que el microservicio de Comisiones necesita para hacer su trabajo (ID de campaña, monto atribuido, score de fraude, etc.). De igual manera, el microservicio de atribución recibe del servicio de tracking toda la información requerida para su implementación. Esto evita que los microservicios tengan que hacer una llamada síncrona de vuelta para pedir más datos, haciendo el sistema más resiliente.

## Tecnología de Esquema: Avro.
Avro provee una definición de esquema estricta, lo que garantiza el "contrato" entre servicios. Además, soporta la evolución de esquemas lo que es crucial para la facilidad de modificación (ej. añadir nuevos campos opcionales sin romper consumidores antiguos).

## Evolución: Se implementa Event Stream Versioning.
Justificación: Los esquemas se versionan en su ruta (ej. schema/v1/eventos.py). Esto permite introducir cambios no retrocompatibles en el futuro (una v2) sin afectar a los servicios que aún dependen de la v1, soportando así la disponibilidad durante las migraciones.

## Topología para la administración de datos.
Se implementó una topología de administración de datos **_descentralizada_** buscando que cada microservicio (Tracking, Atribución, Comisiones) sea el dueño de su propia base de datos y sea el único que puede escribir en ella. Esta decisión es fundamental para lograr los objetivos del proyecto como _promover la autonomía de los equipos_, reduciendo el acoplamiento y facilitando el trabajo distribuido, _aumentar la resiliencia del sistema_, así un fallo en la base de datos de un servicio no afecta directamente al resto y _permitiendo la flexibilidad tecnológica_, ya que cada servicio puede elegir la base de datos más adecuada para su lógica de negocio (ej. MongoDB, SQL, etc.).


## Descripción de actividades realizada por cada miembro.
_**TODO**_

## Plataforma de despliegue
_**TODO**_