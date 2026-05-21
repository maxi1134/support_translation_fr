---
zendesk:
  article_id: 26323093151901
  name: Sauvegarde - Impossible de trouver la clé de chiffrement
  position: 30
  labels: cloud
---

## Symptôme

Vous avez [activé la sauvegarde Home Assistant Cloud](/hc/fr/articles/26294320337181-Enabling-a-cloud-backup) dans Home Assistant et vous souhaitez maintenant restaurer votre Home Assistant à partir de la sauvegarde téléversée sur Home Assistant Cloud.

## Résolution

**Cas 1 : vous ne trouvez pas votre clé de chiffrement, mais vous avez toujours accès à Home Assistant** :

- Suivez ces étapes pour [récupérer la clé de chiffrement](https://www.home-assistant.io/more-info/backup-emergency-kit/#i-lost-my-backup-encryption-key---how-can-i-retrieve-it) (en anglais) de votre sauvegarde Home Assistant Cloud.

**Cas 2 : vous ne trouvez pas votre clé de chiffrement et vous n'avez pas accès à Home Assistant** :

- Vous ne pourrez pas utiliser vos sauvegardes stockées sur Home Assistant Cloud ou sur Home Assistant pour restaurer votre système. Nabu Casa ne stocke pas votre clé de chiffrement et ne peut pas vous aider à déchiffrer les sauvegardes si la clé est perdue.
- Si vous disposez d'une sauvegarde non chiffrée stockée sur un support externe à votre système Home Assistant, vous pouvez l'utiliser pour restaurer votre système.

## Sujets connexes

- [À propos du kit d'urgence de sauvegarde](https://www.home-assistant.io/more-info/backup-emergency-kit/) (en anglais)
- [Récupérer la clé de chiffrement](https://www.home-assistant.io/more-info/backup-emergency-kit/#i-lost-my-backup-encryption-key---how-can-i-retrieve-it) (en anglais)
- [Créer une sauvegarde dans Home Assistant](https://www.home-assistant.io/common-tasks/general/#backups) (en anglais)
- [Télécharger une sauvegarde](https://www.home-assistant.io/common-tasks/general/#downloading-a-backup-from-home-assistant-cloud) (en anglais)
- [Restaurer votre installation Home Assistant](https://www.home-assistant.io/common-tasks/general/#restoring-a-backup) (en anglais)
