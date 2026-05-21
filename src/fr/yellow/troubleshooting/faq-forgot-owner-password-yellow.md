---
zendesk:
  article_id: 25455301907997
  name: J'ai oublié le mot de passe propriétaire du Home Assistant Yellow. Comment le réinitialiser ?
  position: 130
  labels: yellow, troubleshooting
---


Si vous avez oublié le mot de passe du propriétaire, vous devez le réinitialiser via un terminal.

1. Pour connecter un terminal avec un ordinateur Windows, suivez les étapes pour [utiliser la console série pour le débogage (Windows)](/hc/fr/articles/25454894609693) jusqu'à l'étape 9 (incluse).
2. Pour connecter un terminal avec un Mac ou un ordinateur Linux, suivez les étapes pour [utiliser la console série pour le débogage (Linux/macOS)](/hc/fr/articles/25454972435357) jusqu'à l'étape 9 (incluse).
3. Pour réinitialiser le mot de passe, saisissez `auth reset --interactive`. Vous verrez une liste des utilisateurs du système — sélectionnez le vôtre, puis saisissez un nouveau mot de passe lorsque cela vous est demandé.
   - **Info** : la ligne de commande ha ne prend pas en charge tous les caractères spéciaux.
     - Lors de la réinitialisation en ligne de commande, utilisez un mot de passe court et simple, sans caractères spéciaux.
     - Une fois réinitialisé, remplacez-le par un mot de passe complexe dans l'interface.

4. Connectez-vous avec le nouveau mot de passe.
5. Allez dans votre [profil utilisateur](https://my.home-assistant.io/redirect/profile/) et, dans l'onglet **Sécurité**, mettez à jour le mot de passe vers quelque chose de plus complexe.

## Sujets connexes

- [Réinitialiser un mot de passe via la console](https://www.home-assistant.io/docs/locked_out/#to-reset-a-users-password-via-console) (en anglais)
- [Ligne de commande Home Assistant](https://www.home-assistant.io/common-tasks/os/#home-assistant-via-the-command-line) (en anglais)
- [Utiliser la console série pour le débogage (Windows)](/hc/fr/articles/25454894609693)
- [Utiliser la console série pour le débogage (Linux/macOS)](/hc/fr/articles/25454972435357)
