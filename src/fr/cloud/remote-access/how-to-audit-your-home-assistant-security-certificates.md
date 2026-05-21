---
zendesk:
  article_id: 34732471944605
  name: Comment auditer les certificats de sécurité de votre Home Assistant
  position: 80
  labels: cloud
---

Home Assistant Cloud utilise la transparence des certificats. Cela permet un audit indépendant par des tiers afin de vérifier que personne d'autre n'a obtenu de certificat pour votre URL d'accès à distance. Vous pouvez [en savoir plus sur notre sécurité ici](/hc/fr/articles/26508882007581/). Voici les étapes à suivre pour vérifier vous-même vos certificats Home Assistant :

1. Rendez-vous sur la [page Home Assistant Cloud](https://my.home-assistant.io/create-link/?redirect=cloud) sur votre système Home Assistant
2. Dans la section Accès à distance, développez « Security Options » et consultez « Certificate Information »
3. Notez l'URL d'accès à distance et l'empreinte du certificat (« Certificate fingerprint »)
4. Rendez-vous ensuite sur un site de recherche de certificats comme [crt.sh](https://crt.sh/)
5. Saisissez votre URL d'accès à distance dans la recherche (elle se termine par `ui.nabu.casa`)
6. Vérifiez ensuite que l'empreinte correspond au numéro « SHA-1 » indiqué sur le dernier certificat
