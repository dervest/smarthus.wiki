## Sikkerhet
- [ ] HomeAssistant bruker ikke sikker kommunikasjon: SSL/TLS
- [ ] Hva er egentlig sikkerheten i Zigbee nettverket?
- [ ] Når nettverket er satt opp, skru av mulighet for å legge til nye enheter.

## Transport til sky
- [ ] Kan installere en MQTT broker. Vil det si at jeg ikke kan benytte en på skyserver?
- [ ] Det er en integrasjon som starter opp en Time-Series database, InfluxDB.  Bør jeg heller benytte denne?  Er det mulig å sette opp replikering?
- [ ] Alternativt eksportere data til CSV og kopiere ut i skyen?

## Hva gjør jeg videre med dataene?
- <del>Grafana er mulig å installere. Det vil gi gode muligheter til å kjøre analyse/grafing.  Men er nok mest interessant dersom man bruker systemet i hjemmet, og ikke når dataene skal sendes ut. </del>  Må evt kjøre grafana hos meg.

## Sensorer
- [ ] Endre litt på navngiving av sensorene... Fins det noen gode tips?
- [ ] Klarer jeg å sette en sensor ute i boden, som klarer å kommunisere inn til Raspberry-PI'en (Koordinatoren).  Ser at lyspæra er en router, som kan benyttes til å lage en mesh.  Sensorene opptrer som "End-devices".

## Vurdere å lage egen OS installasjon
- [ ] [Installere Docker](https://linuxhint.com/install_docker_raspberry_pi-2/)
- [ ] [IOBroker](https://www.iobroker.net/#en/intro)
- [ ] [zigbee2mqtt.io](zigbee2mqtt.io)
   - [ ] [zigbee2mqtt.io on Docker](https://www.zigbee2mqtt.io/information/docker.html)

![zigbee2mqtt architecture](https://github.com/Koenkk/zigbee2mqtt/blob/master/images/architecture.png)

- [ ] [IoT Data Pipeline with MQTT, NiFi, and InfluxDB](https://www.baeldung.com/iot-data-pipeline-mqtt-nifi)
![IOT Architecture](https://www.baeldung.com/wp-content/uploads/2021/02/IoT-Architecture.jpg)

## Influx
- [ ] [zigbee: moving data from mqtt to influxdb - transforming strings to integers](https://dietrichschroff.blogspot.com/2020/12/zigbee-moving-data-from-mqtt-to.html)
- [ ] [ZigBee@Linux: Getting Data from ZigBee Devices via MQTT to InfluxDB and Grafana](https://dietrichschroff.blogspot.com/2020/11/zigbeelinux-getting-data-from-zigbee.html)
- [ ] [IoT - Home sensor data monitoring with MQTT, InfluxDB and Grafana](http://nilhcem.com/iot/home-monitoring-with-mqtt-influxdb-grafana)

## Apache Nifi
- [ ] [Setting Apache Nifi on Docker Containers](https://dzone.com/articles/setting-apache-nifi-on-docker-containers)

## Meterologisk institutt
- [Tilgjengelige datakilder](https://api.met.no/weatherapi/documentation)