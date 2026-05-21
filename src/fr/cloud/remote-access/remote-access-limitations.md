---
zendesk:
  article_id: 26523862491165
  name: Accès à distance - Limitations
  position: 60
  labels: cloud
---

L'adresse IP de la requête entrante n'est pas transmise. Cela signifie que vous ne pouvez pas utiliser l'accès à distance dans les scénarios réseau suivants :

- Si votre instance Home Assistant a [configuré](https://www.home-assistant.io/integrations/http/) `127.0.0.1` ou `::1` comme réseau ou proxy de confiance.
- Si vous utilisez le bannissement d'IP, la connexion à distance sera bannie dans son ensemble, et non uniquement l'adresse depuis laquelle les mots de passe incorrects ont été saisis.
  - Nous étudions actuellement une solution à ce problème.

## Sujets connexes

- [Activer l'accès à distance à Home Assistant](/hc/fr/articles/26474279202973/)
- [À propos de la connexion d'accès à distance à Home Assistant (vue d'ensemble)](/hc/fr/articles/26469707849629/)
- [Accès à distance - approfondissement](/hc/fr/articles/25619268678557/)
- [Accès à distance - aspects de sécurité](/hc/fr/articles/26508882007581/)
- [Utiliser l'accès à distance avec un domaine personnalisé pour Home Assistant](/hc/fr/articles/26497540527517/)
- [Documentation de l'intégration HTTP](https://www.home-assistant.io/integrations/http/) (en anglais)
