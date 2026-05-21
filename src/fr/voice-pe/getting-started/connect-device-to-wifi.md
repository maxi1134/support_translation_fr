---
zendesk:
  article_id: 25918770371229
  name: Premiers pas avec Home Assistant Voice Preview Edition
  position: 10
  labels: voice pe, getting started
productName: "Home Assistant Voice Preview Edition"
---

<div class='videoWrapper'>
<iframe width="560" height="315" src="https://www.youtube.com/embed/ZgoaoTpIhm8?start=1940" frameborder="0" videotitle="Introducing the Home Assistant Voice Preview Edition - Voice: Chapter 8" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" controls></iframe>
</div>

## Conditions préalables

{% steps %}
{% prereq %}
{% stepContent %}

- {{ productName }}
- Câble USB-C et alimentation USB (ces éléments ne sont pas inclus dans la boîte)
- Serveur Home Assistant.
  - Le {{ productName }} n'est pas un appareil autonome. Pour fonctionner, il a besoin de se connecter à Home Assistant, qui est installé sur un appareil qui fait office de serveur, par exemple un [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais).
  - Si Home Assistant n'est pas encore installé, consultez la [documentation d'installation](https://www.home-assistant.io/installation/) (en anglais) pour obtenir les instructions.
  - Si vous disposez déjà de Home Assistant, veillez à [mettre à jour vers la version la plus récente](https://www.home-assistant.io/common-tasks/os/#updating-home-assistant) (en anglais).
  - Dans l'interface Home Assistant, vous êtes connecté avec un utilisateur disposant des droits d'administrateur sur Home Assistant.
    - Pour vérifier si un utilisateur a les droits d'administrateur, vous devez vous-même être connecté avec ces droits.
    - Allez dans [**Paramètres** > **Personnes**](https://my.home-assistant.io/redirect/people/) et vérifiez les [paramètres](https://www.home-assistant.io/integrations/person/#adding-a-person-to-home-assistant) (en anglais) de cet utilisateur.
- Le mot de passe de votre réseau Wi-Fi 2,4&nbsp;GHz
  - Certains routeurs utilisent par défaut la fréquence 5&nbsp;GHz. Dans ce cas, vous devez sélectionner spécifiquement le 2,4&nbsp;GHz.

**Note** : ce guide a été testé avec [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) sur [Home Assistant Yellow](https://www.home-assistant.io/yellow/) (en anglais) et sur [Home Assistant Green](https://www.home-assistant.io/green/) (en anglais).

### Configuration via téléphone

Utiliser votre iPhone/Android est le moyen le plus simple de connecter votre {{ productName }} à votre réseau Wi-Fi.

- Avoir l'[application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais) installée sur votre iPhone ou Android, et configurée pour se connecter à votre serveur Home Assistant.
  - L'application Home Assistant Companion est un logiciel client. Elle vous permet d'accéder à votre serveur Home Assistant et de l'utiliser depuis un appareil mobile.
  - Notez que dans la boutique d'applications, elle s'appelle **Home Assistant**. Dans l'application elle-même, elle s'appelle **Companion app**.
- Assurez-vous que la version de l'application Home Assistant Companion est à jour.
- Vous êtes connecté à l'application Home Assistant Companion avec un utilisateur disposant des droits d'administrateur sur Home Assistant.
- Sur votre téléphone, assurez-vous que le Bluetooth est activé.
- Assurez-vous que l'application Home Assistant Companion a la permission Bluetooth :
  - **Sur iPhone**, allez dans **Réglages** > **Confidentialité et sécurité** et activez le Bluetooth pour Home Assistant.
  - **Sur Android** : assurez-vous d'avoir activé les autorisations de service de localisation précise pour Home Assistant. C'est uniquement nécessaire pour la configuration ; vous pouvez le désactiver ensuite.
    - Allez dans **Paramètres** > **Applications** > **Home Assistant** > **Autorisations** et activez Localisation, **Toujours autoriser et Utiliser la localisation précise**.
    - Vous devrez peut-être aussi activer les autorisations pour **Appareils à proximité** dans les autorisations de l'application. Allez dans **Paramètres** > **Applications** > **Home Assistant** > **Autorisations** et activez Appareils à proximité en sélectionnant **Autoriser**.

### Configuration via Bluetooth

Si vous ne souhaitez pas utiliser de téléphone et que votre Home Assistant dispose du Bluetooth : utilisez soit le Bluetooth intégré, soit un appareil ESPHome configuré comme [proxy Bluetooth](https://esphome.io/projects/?type=bluetooth) (en anglais) et connecté à Home Assistant.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour connecter l'appareil à votre Wi-Fi et à Home Assistant

{% steps %}

{% step "Connecter l'appareil à la source d'alimentation" %}
{% image "/static/img/voice-pe/status_video-white-twinkle.gif" "Image montrant l'animation de scintillement blanc d'état" %}
{% stepContent %}

- Utilisez le câble USB-C pour connecter l'appareil à une source d'alimentation.
  - **Résultat** : vous devriez voir une animation de scintillement blanc chaud.
  - Si vous avez précédemment utilisé cet appareil avec un autre hub Home Assistant, [réinitialisez le {{ productName }}](/hc/fr/articles/25800178374557).
    - Le {{ productName }} stocke une clé de chiffrement liée au hub Home Assistant d'origine, même si l'appareil est retiré de ce hub. La réinitialisation supprime cette clé et une nouvelle clé sera générée lors de la configuration.

{% endstepContent %}
{% endstep %}

{% step "Ouvrir l'interface Home Assistant" %}
{% image "/static/img/voice-pe/ha_companion_app.png" "Illustration représentant l'interface Home Assistant" %}
{% stepContent %}

- Si vous utilisez votre téléphone, ouvrez l'application Home Assistant Companion.
- Si votre Home Assistant dispose du Bluetooth, ouvrez Home Assistant dans un navigateur.

{% endstepContent %}
{% endstep %}

{% step "Ajouter l'intégration" %}
{% image "/static/img/voice-pe/voice_ble_improv_discovered.png" "Capture d'écran de la découverte Bluetooth" %}
{% stepContent %}

   1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sous **Découverts**, vous devriez voir l'appareil sous la forme « home-assistant-xx Improv via BLE ».
   2. Sélectionnez **Ajouter**, puis **Soumettre**.

{% endstepContent %}
{% endstep %}

{% step "Saisir vos identifiants Wi-Fi" %}
{% image "/static/img/voice-pe/voice_enter_wi-fi_creds.png" "Capture d'écran de la boîte de dialogue Wi-Fi" %}
{% stepContent %}

   - Dans le champ SSID, saisissez le nom de votre Wi-Fi.
   - Si vous avez des noms de Wi-Fi différents pour les réseaux 2,4&nbsp;GHz et 5&nbsp;GHz, veillez à utiliser les identifiants du réseau 2,4&nbsp;GHz.

{% endstepContent %}
{% endstep %}

{% step "Autoriser votre connexion" %}
{% image "/static/img/voice-pe/voice_authorize.png" "Image montrant une main appuyant sur le bouton central" %}
{% stepContent %}

   1. Lorsque vous y êtes invité, appuyez sur le bouton central du Home Assistant Voice.
      - **Info** : cela permet de confirmer que c'est bien vous qui essayez de connecter l'appareil.
      - **Dépannage** : si vous voyez maintenant un message « Échec de la connexion », poursuivez avec les [étapes de dépannage](/hc/fr/articles/25800488193949).
      - Succès ! Votre appareil est maintenant connecté à votre Wi-Fi. Fermez.

{% endstepContent %}
{% endstep %}

{% step "Terminer la découverte de l'appareil" %}
{% image "/static/img/voice-pe/voice_add_integration_01.png" "Capture d'écran montrant comment ajouter l'intégration" %}
{% stepContent %}

   1. Sous **Découverts**, ajoutez le **Home Assistant Voice XXX**.
   2. **Nœud ESPHome découvert** : sélectionnez **Soumettre**.

{% endstepContent %}
{% endstep %}

{% step "Suivre les étapes de l'assistant" %}
{% image "/static/img/voice-pe/voice_choose_hw_for_processing.png" "Capture d'écran de l'assistant de configuration" %}
{% stepContent %}

   1. L'assistant commence à rechercher des mises à jour.
      - Suivez les instructions à l'écran.
   2. Si vous êtes connecté à Home Assistant Cloud, l'assistant Cloud est utilisé. Votre travail est terminé ici.
   3. Si vous n'êtes pas connecté à Home Assistant Cloud, vous verrez une étape « Quel matériel souhaitez-vous utiliser ? » :
      - **Option 1** : si vous choisissez Home Assistant Cloud :
        - Si vous avez déjà un compte Home Assistant Cloud, sélectionnez **Connexion** et entrez vos identifiants. Sinon, saisissez votre adresse e-mail et un mot de passe, sélectionnez **Suivant** et suivez l'assistant.
        - Si vous n'avez pas encore de compte, sélectionnez **En savoir plus**, puis **Essayer gratuitement pendant 1 mois**.
        - Pour plus d'informations, consultez le guide [Premiers pas avec Home Assistant Cloud](https://www.home-assistant.io/voice_control/voice_remote_cloud_assistant/) (en anglais).
      - **Option 2** : si vous choisissez **Faites-le vous-même** :
        - **Info** : si vous disposez d'un matériel peu puissant, cette option n'est pas recommandée. Un matériel Home Assistant moins puissant peut entraîner un traitement vocal lent.
        - Sélectionnez **Installation avec des applications**.
        - **Résultat** : les applications requises sont installées : **Whisper**, **Piper**.
   4. Sur la page des intégrations, sous **Découverts**, **Ajoutez** les intégrations **Whisper** et **Piper**.

{% endstepContent %}
{% endstep %}

{% step "Parler à Home Assistant" %}
{% image "/static/img/voice-pe/speak.png" "Bulles de dialogue" %}
{% stepContent %}

   - Commencez à contrôler Home Assistant en prononçant une [commande vocale prise en charge](https://www.home-assistant.io/voice_control/builtin_sentences/) (en anglais) :
     - Par exemple, « Quelle heure est-il », « Allume la lumière du salon », « Mets le minuteur sur 5 minutes », « La porte d'entrée est-elle verrouillée ».
       - Veillez à utiliser exactement le nom de la zone tel que vous l'avez défini dans Home Assistant.
     - **Dépannage** : l'appareil que vous souhaitez contrôler via Assist (par exemple une lumière spécifique) ne répond pas à vos commandes vocales ? Assurez-vous que l'appareil est [exposé à Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Documentation d'installation Home Assistant](https://www.home-assistant.io/installation/) (en anglais)
- [Application Home Assistant Companion](https://companion.home-assistant.io/) (en anglais)
- [Commandes vocales prises en charge](https://www.home-assistant.io/voice_control/builtin_sentences/) (en anglais)
- [Exposer des appareils à Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) (en anglais)
- [Réinitialiser le {{ productName }}](/hc/fr/articles/25800178374557)
