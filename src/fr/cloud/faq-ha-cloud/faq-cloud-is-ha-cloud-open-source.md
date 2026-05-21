---
zendesk:
  article_id: 26177541625245
  name: Home Assistant Cloud est-il open source ?
  position: 10
  labels: cloud, open-source, open source
---

Nous veillons à ce que le maximum de traitements possibles soit effectué localement, dans Home Assistant. L'intégralité du code chargé du traitement local est entièrement open source et utilise des bibliothèques et des ressources open source. Cependant, nous utilisons quelques composants propriétaires pour la partie serveur, comme le logiciel utilisé pour traiter les paiements.

Pour consulter le code source de Home Assistant Cloud, reportez-vous aux dépôts suivants :

- L'accès à distance est propulsé par [notre bibliothèque snitun](https://github.com/NabuCasa/snitun)
- [Code source de la skill Alexa](https://github.com/home-assistant/home-assistant/blob/dev/homeassistant/components/alexa/smart_home.py)
- [Code source de Google Assistant](https://github.com/home-assistant/home-assistant/blob/dev/homeassistant/components/google_assistant/smart_home.py)
- [Le composant Cloud dans Home Assistant](https://github.com/home-assistant/home-assistant/blob/dev/homeassistant/components/cloud/) est propulsé par [notre bibliothèque hass-nabucasa](https://github.com/NabuCasa/hass-nabucasa)
