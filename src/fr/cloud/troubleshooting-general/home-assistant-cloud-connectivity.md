---
zendesk:
  article_id: 25620486925085
  name: Impossible de joindre Home Assistant Cloud
  position: 20
  labels: cloud
---

Plusieurs raisons peuvent empêcher d'atteindre Home Assistant Cloud. Cette page indique comment résoudre le problème lorsque le message « Unable to reach the Home Assistant Cloud » s'affiche.

## Message : « Unable to reach the Home Assistant Cloud »

### Symptôme

Dans [**Système** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/) :

- Ce message peut s'afficher dans deux situations différentes :
  - Vous êtes connecté à Home Assistant Cloud et le **statut de la connexion cloud** est **Connexion en cours**.
  - C'est la première fois que vous essayez de vous connecter à Home Assistant Cloud.
- Un message **Unable to reach the Home Assistant Cloud** s'affiche.
  <img src="/static/img/cloud/coud_unable_to_connect_03.png" alt="Impossible de se connecter à Home Assistant Cloud">

### Cause

Cette erreur indique un problème réseau. Elle se produit souvent lorsque l'hôte Home Assistant présente une mauvaise configuration réseau IPv6. Corriger la configuration réseau ou désactiver IPv6 sur l'hôte devrait résoudre cette erreur.

### Résolution

1. Pour vérifier la connexion IPv6, ouvrez [test-ipv6.com](https://test-ipv6.com/) dans votre navigateur.
   - Essayez les étapes suggérées par le site.
2. S'il y a un problème IPv6 et que l'étape précédente n'a pas fonctionné : essayez de désactiver IPv6.
   - Dans l'interface, accédez à [**Système** > **Réseau**](https://my.home-assistant.io/redirect/network/).
   - Sous **Configurer les interfaces réseau**, développez la liste déroulante **IPv6**.
   - Choisissez l'option **désactivé** et enregistrez les modifications.
   - Pour appliquer tous les paramètres réseau depuis zéro, redémarrez l'hôte. Sélectionnez **Paramètres** > **Système** > Redémarrer Home Assistant (en haut à droite) > **Redémarrer le système**.



## Sujet connexe

- [403 Forbidden](/hc/fr/articles/26203603012509)
