Welcome to the ddd-food-delivery wiki!

**Nivel 1 - Modelado**

Proyecto basado en un enfoque DDD (Diseño orientado a Dominio) donde el dominio refleja los requisitos de la aplicación.

**Nivel 2 - Comunicación**

Para establecer notificaciones en tiempo real a las aplicaciones se puede establecer un sistema distribuido de mensajes mediante colas como RabbitMq o Apache Kafka, entre otras, que permite publicar eventos asíncronos de la posición de los vehículos y/o pedidos a los clientes suscritos. 
Otra posibilidad consiste en utilizar la librería SignalR de ASP.NET para notificar cambios a las aplicaciones cliente en tiempo real.

**Nivel 3 - Escalabilidad**

Para garantizar una situación óptima en un escenario escalar de información y llamadas, se proponen estrategias basadas en caché de datos que permitan reducir acceso a la base de datos a favor de la memoria, sistemas no relacionales de datos (NoSQL) para manejar mucha información, integrar un enfoque devops basado en contenedores y orquestadores (docker y kubernetes) que permita escalar los servicios de aplicación, y también, apoyarse en ingeniería en la nube (aws, azure, google cloud) para configurar balances de carga.
Todo esto pasa por considerar un sistema donde la arquitectura sea adecuada a los requisitos, la consultas a base de datos sean óptimas, y disponer de herramientas de monitorización que permitan analizar el rendimiento.