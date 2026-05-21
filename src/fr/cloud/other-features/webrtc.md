---
zendesk:
  article_id: 25619464018461
  name: Diffusion vidéo en continu améliorée avec WebRTC
  position: 40
  labels: cloud
---

WebRTC offre une diffusion vidéo de caméra plus performante et plus réactive dans Home Assistant lorsque vous êtes en déplacement.

## Activer la connexion via le serveur de relais WebRTC pour une diffusion améliorée

Si vous êtes [connecté à Home Assistant Cloud dans Home Assistant](/hc/fr/articles/25649130769949), les connexions WebRTC via nos serveurs de relais sont activées par défaut.

Si vous l'avez désactivée, suivez ces étapes pour la réactiver.

1. Dans Home Assistant, accédez à [Paramètres > Home Assistant Cloud](https://my.home-assistant.io/redirect/cloud/).
2. Sous **Connexions WebRTC**, activez le commutateur.

   <img src="/static/img/cloud/relay-toggle.png" alt="Commutateur WebRTC dans Home Assistant">

   - **Résultat** : vous pouvez maintenant regarder vos caméras avec la latence la plus faible possible, où que vous soyez.

## Qu'est-ce que WebRTC ?

[WebRTC est une norme](https://webrtc.org/) qui établit une connexion pair-à-pair pour la diffusion audio et vidéo avec une faible latence. Elle est largement utilisée sur Internet pour les appels vidéo. Home Assistant utilise WebRTC pour offrir une diffusion vidéo de caméra plus réactive et moins retardée. Lorsque vous êtes en déplacement, WebRTC tente de trouver le chemin le plus rapide et le plus direct entre votre instance Home Assistant et la caméra que vous essayez de visualiser.

## En quoi cela diffère-t-il entre les utilisateurs Cloud et les autres ?

En résumé : votre abonnement Home Assistant Cloud vous donne accès à un serveur de relais qui vous permet de regarder vos caméras avec la latence la plus faible possible, où que vous soyez.

Tous les utilisateurs de Home Assistant peuvent utiliser les connexions WebRTC, même sans abonnement Home Assistant Cloud. Cela est rendu possible par l'[Open Home Foundation](https://www.openhomefoundation.org/), qui héberge l'infrastructure réseau de négociation ([serveurs STUN](https://en.wikipedia.org/wiki/STUN)). Toutefois, il n'est parfois pas possible d'établir une connexion directe entre le client (votre navigateur ou votre application mobile) et la caméra. Dans ces situations, le flux de la caméra doit être relayé par un serveur externe. Votre abonnement [Home Assistant Cloud](https://www.home-assistant.io/cloud/) (en anglais) fournit ce serveur de relais ([serveur TURN](https://en.wikipedia.org/wiki/Traversal_Using_Relays_around_NAT)), vous permettant de vous connecter à vos caméras de la meilleure manière possible dans un plus grand nombre de situations.

## Désactiver la connexion via le serveur de relais WebRTC

 Si, pour une raison quelconque, vous souhaitez désactiver cette fonctionnalité et utiliser uniquement des connexions pair-à-pair sans la fonctionnalité de relais, ce paramètre est disponible.

1. Dans Home Assistant, accédez à [Paramètres > Home Assistant Cloud](https://my.home-assistant.io/redirect/cloud/).
2. Sous **Connexions WebRTC**, désactivez le commutateur.
   - **Résultat** : si la fonctionnalité est désactivée, lorsqu'une connexion WebRTC n'est pas possible, le système basculera sur d'autres méthodes de diffusion vidéo moins réactives.

## Sujets connexes

- [Page de connexion au compte Nabu Casa](https://account.nabucasa.com/)
- [Activer Home Assistant Cloud dans Home Assistant](/hc/fr/articles/25649130769949)
- [Tarifs du compte Nabu Casa](https://www.nabucasa.com/pricing/)
- [WebRTC est une norme](https://webrtc.org/)
- [Open Home Foundation](https://www.openhomefoundation.org/)
