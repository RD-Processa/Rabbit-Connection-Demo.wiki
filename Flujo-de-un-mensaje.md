## Flujo de un mensaje

1. El productor o **publisher** publica un mensaje a un intercambio o **exchange**.
2. El intercambio o exchange recibe el mensaje y ahora es responsable del enrutamiento del mensaje.
3. El intercambio o **exchange** extrae las claves de enrutamiento o **routing key** definidos en el mensaje como atributos del mismo.
4. Los mensajes permanecen en la cola hasta que sean entregados a un suscriptor o **subscriber**.
5. El suscriptor o subscriber procesa el mensaje y genera una respuesta en caso de ser necesario.

![Flujo de un mensaje](https://github.com/RD-Processa/Rabbit-Connection-Demo/blob/master/BrokerView.PNG)