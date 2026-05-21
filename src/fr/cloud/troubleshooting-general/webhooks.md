---
zendesk:
  article_id: 25620473014685
  name: Dépanner les codes de réponse des webhooks
  position: 40
  labels: cloud
---

L'appel d'une URL de webhook peut renvoyer divers codes de statut pour différents problèmes. Voici une liste des codes et raisons les plus courants.

| Code | Description                                                                                                                                                                                                         |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 404  | L'URL de webhook que vous avez essayée n'est pas valide. Consultez le [panneau Cloud](https://my.home-assistant.io/redirect/cloud/) pour vérifier l'URL que vous utilisez.                                                                      |
| 405  | La méthode (GET/POST/etc.) utilisée pour le webhook n'est pas autorisée. Vérifiez la configuration du déclencheur de votre [automatisation](https://my.home-assistant.io/redirect/automations/) afin de vous assurer que vous l'appelez correctement. |
| 503  | Votre instance Home Assistant n'est pas correctement connectée à nos services. Vérifiez la section [système et santé](https://my.home-assistant.io/redirect/system_health/).                                                   |
