---
zendesk:
  article_id: 25140903526301
  name: Je n'arrive pas à accéder au Home Assistant Green via http://homeassistant.local:8123.
  position: 10
  labels: green, troubleshooting
---

1. Si [http://homeassistant.local:8123](http://homeassistant.local:8123) ne fonctionne pas, essayez [http://homeassistant:8123](http://homeassistant:8123). Si cela ne fonctionne pas non plus, vous pouvez peut-être trouver l'adresse IP du Home Assistant Green sur votre routeur. L'URL sera alors `http://<ADRESSE IP>:8123`.

2. Vérifiez que le Home Assistant Green est branché et que la LED jaune clignote selon un motif de battement de cœur. Pour plus d'informations sur les motifs des LED, consultez [LED du Home Assistant Green](https://green.home-assistant.io/documentation/green-leds/) (en anglais).

    ![Animation montrant la LED jaune clignotant selon un motif de battement de cœur](/static/img/green/green_yellow_led_heartbeat.webp)

3. Vérifiez que la LED du port Ethernet est active. Si elle ne l'est pas, essayez les solutions suivantes :

    1. Essayez d'utiliser un autre port sur votre routeur.

    2. Essayez d'utiliser un autre câble Ethernet.
