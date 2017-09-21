# ¿Cómo consumir nuestros servicios?

## Llamada a procedimiento remoto o RPC

[RPC-Remote Procedure Call](https://en.wikipedia.org/wiki/Remote_procedure_call) se trata de un  protocolo definido para que un programa o servicio pueda solicitar información a otro programa o servicio ubicado en otro equipo, probablemente en otra una red, sin tener que comprender los detalles de implementación de dicha red. 

RPC utiliza el  modelo de cliente-servidor. El programa solicitante (Publisher) hace las veces de cliente y el servicio que proporciona la respuesta (Subscriber) cumple el rol de servidor. RPC funciona como una operación sincrónica que requiere que el programa solicitante “espere” hasta se devuelva los resultados de la operación. 

AMQP puede funcionar de forma síncrona al igual que de forma asíncrona. Para ilustrar cómo implementar un servicio RPC supongamos el siguiente escenario: Se desea obtener la información del saldo de una cuenta a partir del número de identificación del titular. ¿Cómo sería el flujo de mensajes para esa operación?

1. El Publisher crea una clase que representa los datos de la solicitud (una clase Request con una propiedad DocNumber).
2. El Publisher crea una instancia de la clase Request y establece el valor de la propiedad DocNumber.
3. El Publisher con los datos suministrados se conecta al servidor de AMQP (usuario, clave, vhost).
4. El Publisher crea una cola de callback o cola de devolución de llamada, que se utilizará exclusivamente por el Broker para entregar a través de esta la respuesta generada por el Subscriber.
5. El Publisher envía el mensaje (Request) agregando dos propiedades al mismo: **reply_to**,  que corresponde al nombre de la cola de callback del punto anterior y **correlation_id**, que corresponde con un valor único que se utilizar para identificar cada petición. Los datos del mensaje (Request) se envian serializados en formato `JSON`.
6. El mensaje se envía a una cola de tipo **rpc_queue **(crear esta cola es responsabilidad del Subscriber).
7. El Subscriber está a la espera de peticiones en esa cola. Cuando llega una petición, realiza la tarea (obtiene el saldo) y envía un mensaje con el resultado de nuevo al cliente, utilizando la cola de definida en el campo **reply_to** del mensaje con la solicitud.
8. El Publisher espera en la cola de callback o de devolución de llamada por la respuesta. Cuando llega un mensaje, comprueba el valor de la propiedad **correlation_id** para verificar que coincide con el valor de la petición inicial de tal manera que puede estar seguro que se trata de la respuesta a su solicitud. Los datos se devuelven serializados en formato `JSON`.

Este escenario corresponde con el [código de ejemplo](https://github.com/RD-Processa/Rabbit-Connection-Demo/blob/master/README.md) modificado algunos nombres:
- DummyRequest representa los datos de la solicitud.
- DummyResponse representa los datos de la respuesta.
- RabbitClient implementa una conexión básica y sin control de excepciones contra el servidor de AMQP.
- ConnectionFactory es la clase del [SDK de RabbitMQ](https://www.rabbitmq.com/clients.html) que permite la conexión con el Broker.

> :heavy_exclamation_mark: NOTA: Los servicios expuestos en estos ejemplos establecen el valor de la propiedad **_Type_** en el encabezado del mensaje al valor del routingKey suministrado en los datos de conexión. Si utiliza otras librerías de conexión, **_asegúrese de especificar este valor_**. De lo contrario obtendrá un error de Timeout en la conexión. 
