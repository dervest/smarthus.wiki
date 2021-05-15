## 15. mai 2021
HomeAssistant fungerer greit, men lærer ikke så mye av den underliggende teknologien. Har en del punkter jeg vil [sjekke mer](https://github.com/dervest/smarthus/wiki/Sjekke-videre) rundt. 

Vurdere ulike teknologier

![](https://github.com/dervest/smarthus/blob/main/docs/dataflyt.png)



## 05. mai 2021
- Kjøpe inn sensorer og kontroller
- Installere [HomeAssistant](https://github.com/dervest/smarthus/wiki/HomeAssistant)
- Kobler til ConBee II adapter og booter Raspberry PI.
- La til deCONZ integrasjon for Zigbee, koblet till alle sensorer/lys, og lagte en enkel automasjon som skrur på lys dersom det er noen bevegelser i gangen.
#### Undersøke mer...
[Sjekke videre](https://github.com/dervest/smarthus/wiki/Sjekke-videre)

- Må sjekke mer rundt sikkerheten
- Kan installere en MQTT broker. Vil det si at jeg ikke kan benytte en på skyserver?
- Det er en integrasjon som starter opp en Time-Series database, InfluxDB.  Bør jeg heller benytte denne?  Installerte den og fikk putta inn data fra HomeAssistant i den.  Her må sensorene hardkodes i konfigurasjonsfila ser det ut til.
![](https://github.com/dervest/smarthus/blob/main/docs/influxdb-query.png)
- Grafana er mulig å installere. Det vil gi gode muligheter til å kjøre analyse/grafing.  Men er nok mest interessant dersom man bruker systemet i hjemmet, og ikke når dataene skal sendes ut.
- Endre litt på navngiving av sensorene... Fins det noen gode tips?
- Klarer jeg å sette en sensor ute i boden, som klarer å kommunisere inn til Raspberry-PI'en (Koordinatoren).  Ser at lyspæra er en router, som kan benyttes til å lage en mesh.  Sensorene opptrer som "End-devices".

