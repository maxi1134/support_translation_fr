---
zendesk:
  article_id: 26474279202973
  name: Activer l'accès à distance à Home Assistant
  position: 20
  labels: cloud
---

L'accès à distance vous permet de vous connecter à votre instance Home Assistant depuis l'extérieur de votre réseau domestique. Vous pouvez ainsi, par exemple, démarrer l'aspirateur depuis votre téléphone pendant que vous êtes dans le train sur le trajet du quotidien.

Par défaut, l'accès à distance n'est pas activé. Pour l'activer, vous pouvez utiliser l'une des méthodes suivantes :

- [Activer l'accès à distance depuis l'intérieur de votre réseau](#to-enable-remote-access-to-home-assistant)
- [Activer l'accès à distance depuis l'extérieur de votre réseau](#to-activate-remote-access-from-outside-your-network)
- [Utiliser une automatisation pour activer ou désactiver la connexion à distance](#using-an-automation-to-enable-and-disable-the-remote-connection)

## Pour activer l'accès à distance à Home Assistant depuis l'intérieur du réseau

1. Dans Home Assistant, accédez à [**Paramètres** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/).
2. Assurez-vous d'être connecté à Home Assistant Cloud.
   - Si vous venez de vous connecter pour la première fois, le message _« Remote access is being prepared. We will notify you when it's ready. »_ peut s'afficher.
   - Dans ce cas, patientez quelques minutes et actualisez la page.
3. Sous **Accès à distance**, activez le commutateur.

   - La première fois que vous l'activez, Home Assistant Cloud devra générer et valider le certificat. Cela peut prendre jusqu'à 60 secondes.
   - Le lien affiché ici est celui que vous devrez utiliser pour vous connecter à votre instance à distance.

4. Cette URL n'est accessible que si votre instance locale est connectée au serveur d'accès à distance.

   - Par défaut, Home Assistant maintient une connexion si l'accès à distance est activé.
   - Lorsque la connexion n'est pas établie, l'URL distante n'est pas accessible.
   - Si vous souhaitez pouvoir activer l'accès à distance depuis l'extérieur de votre réseau, activez **Autoriser l'activation externe de l'accès à distance**.

   <img src="/static/img/cloud/ha-remote-access-activate-from-outside.png" alt="Capture d'écran de l'option permettant d'activer l'accès à distance depuis l'extérieur du réseau" class='img-fluid'>

5. Félicitations ! Vous pouvez maintenant accéder à votre Home Assistant depuis l'extérieur de votre réseau domestique en utilisant une URL.

## Pour activer l'accès à distance depuis l'extérieur de votre réseau

Si vous êtes loin de chez vous et souhaitez accéder à votre Home Assistant, mais que le paramètre d'accès à distance est désactivé sur votre instance (comme indiqué ci-dessous), vous pouvez activer l'accès à distance depuis votre page de compte.

<img src="/static/img/cloud/ha-remote-access-disabled.png" alt="Capture d'écran montrant l'option d'accès à distance désactivée sur l'instance Home Assistant" class='img-fluid'>

L'activation de l'accès à distance depuis l'extérieur de votre réseau ne fonctionne que si vous avez précédemment activé **Autoriser l'activation externe de l'accès à distance** dans [**Paramètres** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/) (voir les étapes ci-dessus sous _Pour activer l'accès à distance_).

1. Connectez-vous à votre [page de compte Nabu Casa](https://account.nabucasa.com).
   - Si votre instance n'est pas connectée, le **statut** sous **Accès à distance** est indiqué comme **Non connecté**.
2. Pour vous connecter à distance, sélectionnez **Connect**.

   <img src="/static/img/cloud/ha-remote-access-connect.png" alt="Capture d'écran de la section Accès à distance avec le bouton Connect" class='img-fluid'>

3. Vous pouvez maintenant vous connecter à votre Home Assistant à l'aide de l'URL **Remote address**.

## Utiliser une automatisation pour activer et désactiver l'accès à distance

Le composant cloud expose deux services permettant d'activer et de désactiver l'accès à distance dans le cadre d'une automatisation :

- `cloud.remote_connect`
- `cloud.remote_disconnect`

Vous pouvez ainsi n'activer la connexion à distance que lorsque vous quittez la maison et en avez besoin.

## Sujets connexes

- [À propos de la connexion d'accès à distance à Home Assistant](/hc/fr/articles/26469707849629/)
- [Utiliser l'accès à distance avec un domaine personnalisé pour Home Assistant](/hc/fr/articles/26497540527517/)
- [Dépanner l'accès à distance](/hc/fr/sections/26315762664861)
