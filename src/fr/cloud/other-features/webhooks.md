---
zendesk:
  article_id: 25619382358685
  name: Déclencher une automatisation à l'aide d'un déclencheur webhook
  position: 30
  labels: cloud
---

Les webhooks vous permettent d'envoyer des données vers votre instance Home Assistant via Home Assistant Cloud. Vous pouvez par exemple utiliser ces webhooks pour déclencher des automatisations.

## Déclencher une automatisation à l'aide d'un déclencheur webhook

Ce tutoriel vous montrera comment :

1. créer manuellement un webhook ;
1. utiliser ce webhook dans une automatisation ;
1. déclencher cette automatisation depuis n'importe où dans le monde et utiliser les données dans le déclencheur.

### Prérequis

- [Home Assistant installé](https://www.home-assistant.io/installation/) (en anglais) et opérationnel
- Disposer des droits d'administrateur sur Home Assistant
- Disposer d'un abonnement Home Assistant Cloud
- [Avoir activé Home Assistant Cloud dans Home Assistant](/hc/fr/articles/25649130769949)

### Pour créer un déclencheur webhook et l'utiliser dans une automatisation

1. Pour commencer à créer une nouvelle automatisation, accédez à [**Paramètres** > **Automatisations & scènes**](https://my.home-assistant.io/redirect/automations/).

   - Dans le coin inférieur droit, sélectionnez **Créer une automatisation**, puis **Créer une nouvelle automatisation**.

1. Sous **Déclencheur**, sélectionnez **Webhook**.

   - Sous **ID du webhook**, laissez l'ID tel quel.
   - Sélectionnez la roue dentée et assurez-vous que **Uniquement accessible depuis le réseau local** est décoché (désélectionné).
     - Cela signifie que votre webhook est désormais accessible via le cloud.
       <img src="/static/img/cloud/webhooks-01.png" alt="Capture d'écran du déclencheur webhook dans une automatisation">

1. Sous **Action**, dans le champ **Rechercher une action**, saisissez « li » et sélectionnez **Allumer la lumière** dans la liste.
   - Dans le coin inférieur droit, sélectionnez **Enregistrer**.
   - Votre automatisation est désormais créée.
1. Accédez à [**Paramètres** > **Cloud**](https://my.home-assistant.io/redirect/cloud/) et faites défiler jusqu'à la carte webhooks.
   - Vous verrez maintenant votre webhook nouvellement créé.
     <img src="/static/img/cloud/webhooks-02.png" alt="Capture d'écran de la carte webhooks dans le panneau Cloud" style="max-width: 500px;">
1. À côté du webhook, sélectionnez **Gérer**.

   - Une boîte de dialogue s'ouvre et affiche une URL unique. Vous pouvez utiliser cette URL pour déclencher votre automatisation.
   - Si vous êtes sous Linux ou Mac, vous pouvez tester avec les commandes suivantes :

   ```bash
   curl -X POST <l'URL du webhook>
   ```

   - Les données de formulaire ou JSON envoyées vers le point de terminaison du webhook seront disponibles dans les modèles de votre automatisation via `trigger.data` ou `trigger.json`.

   <img src="/static/img/cloud/webhooks-03.png" alt="Capture d'écran de la boîte de dialogue d'information sur le webhook">

### Sujets connexes

- [Documentation de l'intégration Webhook](https://www.home-assistant.io/docs/automation/trigger/#webhook-trigger) (en anglais)
- [Tarifs du compte Nabu Casa](https://www.nabucasa.com/pricing/)
- [Page de connexion au compte Nabu Casa](https://account.nabucasa.com/)
- [Activer Home Assistant Cloud dans Home Assistant](/hc/fr/articles/25649130769949)
