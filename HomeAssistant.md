Programvaren fins her: [Lenke](https://www.home-assistant.io)

> Open source home automation that puts local control and privacy first. Powered by a worldwide community of tinkerers and DIY enthusiasts. Perfect to run on a Raspberry Pi or a local server.

## Installasjon
Jeg velger anbefalt metode: **Home Assistant Operating System**
Installasjonsguide: [Lenke](https://www.home-assistant.io/installation/raspberrypi)

Skriver operativsystem til SD-kort og booter Raspberry PI, med ConBee II koblet til.

Går til denne adressen: [http://homeassistant.local:8123](http://homeassistant.local:8123) og får denne meldingen.

![](https://github.com/dervest/smarthus/blob/main/docs/ha-install.png)

## Konfigurering
- Installerte deCONZ plugin som gir støtte for Zigbee.
- Den spurte først om å legge til lysenheter, så gjorde det. Deretter la jeg til alle de andre devicene.  Det var en enkel prosess.
- Satte opp en enkel test: Dersom det er noen bevegelser i gangen på kveldstid, så skrur ei lamp seg på i stua.


