---
zendesk:
  article_id: 26294320337181
  name: Activer une sauvegarde dans le cloud
  position: 20
  labels: cloud
---

Si votre sauvegarde fait moins de 5 Go, vous avez la possibilité de stocker une sauvegarde chiffrée sur Home Assistant Cloud.

## Prérequis

Une sauvegarde ne sera téléversée vers Home Assistant Cloud que si les conditions suivantes sont remplies :

- Vous utilisez Home Assistant 2025.1 ou ultérieur
- Les sauvegardes automatiques sont activées
- La sauvegarde fait moins de 5 Go

## Pour configurer une sauvegarde Home Assistant Cloud

**_Remarque_** : Home Assistant Cloud ne stocke qu'une seule sauvegarde à la fois sur Home Assistant Cloud. Il conserve toujours votre dernière sauvegarde chiffrée.

<div class='videoWrapper'>
<iframe width="560" height="315" src="https://www.youtube.com/embed/nSSkMVBqChM" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

1. Pour configurer une sauvegarde Home Assistant Cloud, suivez les étapes décrites dans [Configurer une sauvegarde automatique](https://www.home-assistant.io/common-tasks/general/#setting-up-an-automatic-backup-process) (en anglais).
2. À l'étape de définition de l'emplacement de la sauvegarde, activez **Home Assistant Cloud**.
   - **Dépannage** : si **Home Assistant Cloud** ne figure pas dans la liste, c'est que [Home Assistant Cloud n'est pas activé](/hc/fr/articles/25649130769949).

## Sujets connexes

- [À propos de la sauvegarde Home Assistant Cloud](/hc/fr/articles/25619338169501-About-the-Home-Assistant-Cloud-backup)
- [Créer une sauvegarde dans Home Assistant](https://www.home-assistant.io/common-tasks/general/#backups) (en anglais)
- [Page du compte Nabu Casa](https://account.nabucasa.com/)
- [Télécharger une sauvegarde](/hc/fr/articles/26294370569245/)
