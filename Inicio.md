# Conceptos básicos

El estándar [AMQP](https://en.wikipedia.org/wiki/Advanced_Message_Queuing_Protocol) (Advanced Message Queuing Protocol) es un [protocolo abierto](https://www.amqp.org) en la capa de aplicaciones de un sistema de comunicación. Las características que definen al protocolo AMQP son la orientación a mensajes, encolamiento ("queuing"), enrutamiento (tanto punto-a-punto como publicación-subscripción), exactitud y seguridad.

AMQP define el comportamiento tanto del servidor que provee los mensajes como del cliente de la mensajería hasta el punto de que las implementaciones de diferentes proveedores son interoperables, de la misma manera que los protocolos SMTP, HTTP, FTP y análogos han creado sistemas interoperables.

[RabbitMQ](https://www.rabbitmq.com) es un software de gestión de colas de mensajes AMQP denominado intermediario de mensajes o gestor de colas. En otras palabras, es un software en el que se puede definir colas AMQP, las aplicaciones pueden conectarse a esas colas y luego transferir datos entre ellas.

Un mensaje puede incluir cualquier tipo de información, desde simple texto hasta datos en binario. La arquitectura básica de una cola de mensajes es simple. Existen aplicaciones cliente llamadas “**Publishers**” que crean mensajes y los entregan al servidor de cola de mensajes “**Broker**”. Otras aplicaciones, llamadas “**Subscribers**”, se conectan a esas colas y se suscriben a los mensajes para ser procesados.

![](https://github.com/RD-Processa/Rabbit-Connection-Demo/blob/master/BasicView.PNG)

Los mensajes no se publican directamente a una cola, en su lugar, el “Publisher” envía los mensajes a un “**exchange**”. Este intercambio o exchange, es el responsable del enrutamiento de los mensajes a las diferentes colas. Un intercambio o exchange acepta la solicitud del “publisher” y la enruta a las colas de mensajes con la ayuda de enlaces o “**bindings**” y claves de enrutamiento o “**routing keys**”. Un enlace o “binding” es la definición de conexión entre una cola o “**queue**” y un intercambio o “exchange”.

![](https://github.com/RD-Processa/Rabbit-Connection-Demo/blob/master/BrokerView.PNG)