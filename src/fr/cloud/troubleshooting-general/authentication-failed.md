---
zendesk:
  article_id: 25836973464733
  name: Impossible de se connecter au cloud. « Authentication failed » ou « Unexpected error - software token MFA »
  position: 60
  labels: cloud, troubleshooting, mfa
---

### Symptôme

Dans Home Assistant, lorsque vous essayez de vous connecter à Home Assistant Cloud, vous obtenez un message indiquant _« Authentication failed »_, accompagné d'un message du type _« Unexpected error - software token MFA »_. Vous ne pouvez pas vous connecter à Home Assistant Cloud.

### Cause

_« Authentication failed »_, avec _« Unexpected error - software token MFA »_ indiquent que la version logicielle de votre Home Assistant est trop ancienne pour prendre en charge MFA pour Home Assistant Cloud.

### Résolution

1. Dans Home Assistant, vérifiez si vous disposez de Home Assistant version 2025.1.0 ou ultérieure.
   - Ouvrez [**Paramètres** > **À propos**](https://my.home-assistant.io/redirect/info/).
2. Si votre version est antérieure, choisissez l'une des options suivantes :
   - **Option 1** : [Mettez à jour](https://www.home-assistant.io/common-tasks/os/#updating-home-assistant) Home Assistant (en anglais).
   - **Option 2** : [Désactivez MFA](https://support.nabucasa.com/hc/fr/articles/26198603111581) pour Home Assistant Cloud.

## Sujets connexes

- [Désactiver MFA](https://support.nabucasa.com/hc/fr/articles/26198603111581)
- [Mettre à jour Home Assistant](https://www.home-assistant.io/common-tasks/os/#updating-home-assistant) (en anglais)
