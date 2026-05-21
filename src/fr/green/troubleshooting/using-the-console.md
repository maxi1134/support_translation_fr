---
zendesk:
  article_id: 25153288092829
  name: Se connecter au Home Assistant Green via la console
  position: 100
  labels: green, troubleshooting
---

La connexion au Home Assistant Green via la console peut être nécessaire pour certaines opérations de dépannage, comme la réinitialisation du mot de passe propriétaire en cas de verrouillage.

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/green/green_yellow_heartbeat.webp" "Image montrant le Home Assistant Green avec un battement de cœur jaune" %}
{% stepContent %}

- Home Assistant Green connecté
- Clavier USB externe
- Câble HDMI et écran externe

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour utiliser la console sur l'écran HDMI

{% steps %}
{% step "Connecter un écran via HDMI" %}
{% image "/static/img/green/icons/hdmi-monitor.png" "Écran HDMI connecté au Home Assistant Green" %}
{% stepContent %}

- Connectez un écran via HDMI au Home Assistant Green.

{% endstepContent %}
{% endstep %}

{% step "Connecter un clavier USB" %}
{% image "/static/img/green/icons/usb_keyboard.png" "Clavier USB connecté au Home Assistant Green" %}
{% stepContent %}

- Connectez un clavier USB au Home Assistant Green.
- La console devrait s'ouvrir automatiquement et s'afficher sur l'écran.

{% endstepContent %}
{% endstep %}

{% step "Vérifier la console" %}
{% image "/static/img/green/home-assistant-cli.webp" "Animation montrant l'utilisation de la ligne de commande Home Assistant" %}
{% stepContent %}

1. Dans la ligne de commande Home Assistant, vous pouvez maintenant saisir une [commande](https://www.home-assistant.io/common-tasks/os/#home-assistant-via-the-command-line) (en anglais).
   - Par exemple, si vous êtes verrouillé, vous pouvez changer votre mot de passe :

      ```shell
      auth reset --username 'existing_user' --password 'new_password'
      ```

2. Connectez-vous avec le nouveau mot de passe.
3. Accédez à votre [profil utilisateur](https://my.home-assistant.io/redirect/profile/) et, dans l'onglet **Sécurité**, remplacez le mot de passe simple par un mot de passe complexe.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Réinitialiser un mot de passe via la console](https://www.home-assistant.io/docs/locked_out/#to-reset-a-users-password-via-console) (en anglais)
- [Ligne de commande Home Assistant](https://www.home-assistant.io/common-tasks/os/#home-assistant-via-the-command-line) (en anglais)
