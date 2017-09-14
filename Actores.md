### Actores

Repasemos los actores que hemos mencionado hasta aquí. Utilizaremos los nombres ingles como referencia del estándar de la industria:

- **Publisher**: La aplicación que envía los mensajes.
- **Subscriber**: La aplicación que recibe los mensajes.
- **Queue**: Almacena los mensajes pendientes de procesamiento.
- **Message**: La información que se envía desde el productor hasta el suscriptor a través un Broker.
- **Broker**: Servidor de AMPQ
- **Connection**: Conexión TCP entre la aplicación y el Broker.
- **Exchange**: Recibe mensajes de los productores y los empuja a las colas en función de las reglas definidas. Con el fin de recibir mensajes, una cola necesita ser enlazada con al menos un Intercambio.
- **Binding**: Enlace entre una cola y un exchange.
- **Routing key**: La clave de enrutamiento es una clave que el exchange utiliza para decidir cómo enrutar el mensaje a las colas. Se podría decir que la clave de enrutamiento es como una dirección para el mensaje.
- **AMQP**: AMQP (Protocolo avanzado de mensajes de cola) es el protocolo utilizado para la mensajería.
- **User**: Es posible conectarse al Broker con un nombre de usuario y la contraseña proporcionada.
- **Vhost o Virtual Host**: Proporciona una manera de segregar las aplicaciones que utilizan la misma instancia del Broker
