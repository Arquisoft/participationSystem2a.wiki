Comandos importantes:

**Descargar kafka y primeras instrucciones:**

https://www.apache.org/dyn/closer.cgi?path=/kafka/0.10.2.0/kafka_2.11-0.10.2.0.tgz


***

**Desde el directorio kafka**

bin\windows\zookeeper-server-start.bat config\zookeeper.properties

bin\windows\kafka-server-start.bat config\server.properties


***

Desde el directorio de proyecto para desplegar sobre kafka (tarda la primera vez por las descargas)
mvn spring-boot:run

mvn test

***


**Para comprobar que está todo funcionando (con el puerto que toque)**

enviar mensajes

bin\kafka-console-producer.bat --broker-list localhost:9092 --topic exampleTest

recibir mensajes

bin\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic exampleTest --from-beginning --zookeeper localhost:2181


***


**Puertos donde se despliega**

ParticipationSystem -> localhost:8080

Dashboard -> localhost:8090