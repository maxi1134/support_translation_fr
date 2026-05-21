---
zendesk:
  article_id: 25142896227357
  name: J'ai oublié le mot de passe propriétaire du Home Assistant Green. Comment puis-je le réinitialiser ?
  position: 20
  labels: green, troubleshooting
---

Si vous avez oublié le mot de passe du propriétaire, vous devez connecter un écran externe et un clavier au Home Assistant Green et réinitialiser le mot de passe via le terminal.

1. Connectez un écran externe et un clavier au Home Assistant Green.

   - Suivez les étapes décrites dans [Utiliser la console sur l'écran HDMI](/hc/fr/articles/25153288092829-Using-the-console-on-the-HDMI-display).

2. Réinitialisez le mot de passe via le terminal.

   - Saisissez `auth reset --interactive`. La commande affichera la liste des utilisateurs du système — sélectionnez le vôtre, puis saisissez un nouveau mot de passe lorsque vous y serez invité.

     **Info** : la ligne de commande ha ne prend pas en charge tous les caractères spéciaux.
     - Lorsque vous réinitialisez via la ligne de commande, utilisez un mot de passe court et simple, sans caractères spéciaux.
     - Une fois la réinitialisation effectuée, remplacez-le par un mot de passe complexe dans l'interface.

3. Connectez-vous avec le nouveau mot de passe.

4. Remplacez le mot de passe simple par un mot de passe complexe.

    - Accédez à votre [profil utilisateur](https://my.home-assistant.io/redirect/profile/) et, dans l'onglet **Sécurité**, mettez à jour le mot de passe avec un mot de passe plus complexe.

## Sujets connexes

- [Réinitialiser un mot de passe via la console](https://www.home-assistant.io/docs/locked_out/#to-reset-a-users-password-via-console) (en anglais)
- [Ligne de commande Home Assistant](https://www.home-assistant.io/common-tasks/os/#home-assistant-via-the-command-line) (en anglais)
- [Utiliser la console sur l'écran HDMI](/hc/fr/articles/25153288092829)
