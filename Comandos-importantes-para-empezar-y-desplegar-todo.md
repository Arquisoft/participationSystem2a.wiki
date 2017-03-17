Comandos importantes:

Descargar kafka y primeras instrucciones:

https://www.apache.org/dyn/closer.cgi?path=/kafka/0.10.2.0/kafka_2.11-0.10.2.0.tgz


Desde el directorio kafka

bin\windows\zookeeper-server-start.bat config\zookeeper.properties

bin\windows\kafka-server-start.bat config\server.properties

Desde el directorio de proyecto para desplegar sobre kafka (tarda la primera vez por las descargas)
mvn spring-boot:run

mvn test