---
zendesk:
  article_id: 25619338169501
  name: À propos de la sauvegarde Home Assistant Cloud
  position: 10
  labels: cloud
---

Vous avez la possibilité de stocker une [sauvegarde Home Assistant](https://www.home-assistant.io/common-tasks/general/#backups) (en anglais) chiffrée sur Home Assistant Cloud.

L'option de sauvegarde Home Assistant Cloud est disponible si vous disposez d'un abonnement Home Assistant Cloud, sans frais supplémentaires.

- Si la sauvegarde Home Assistant Cloud est activée dans Home Assistant, 1 fichier de sauvegarde chiffré est stocké sur Home Assistant Cloud.
- Home Assistant Cloud ne conserve que la dernière sauvegarde. Les versions antérieures sont supprimées automatiquement.
- Le fichier de sauvegarde doit faire moins de 5 Go. Les fichiers plus volumineux ne peuvent pas être stockés sur Home Assistant Cloud.
  - Si le fichier de sauvegarde est plus volumineux, vous serez [notifié pour effectuer une réparation](/hc/fr/articles/26323079049245-Backup-is-too-large).
- La sauvegarde sur Home Assistant Cloud est toujours [chiffrée](#encrypted-and-private).
  - La clé nécessaire pour déchiffrer la sauvegarde est stockée dans le [kit d'urgence de sauvegarde](https://www.home-assistant.io/more-info/backup-emergency-kit/) (en anglais).
- Nabu Casa n'a pas accès à vos données ni à la clé de chiffrement nécessaire pour déchiffrer votre sauvegarde.

## Pourquoi stocker une sauvegarde sur Home Assistant Cloud ?

Vous pouvez utiliser Home Assistant Cloud dans le cadre de votre [stratégie de sauvegarde 3-2-1](https://www.home-assistant.io/blog/2025/01/03/3-2-1-backup/) (en anglais) afin de minimiser le temps d'indisponibilité de votre maison intelligente.

### Le cloud comme emplacement de sauvegarde hors site

Stocker votre dernière [sauvegarde Home Assistant](https://www.home-assistant.io/common-tasks/general/#backups) (en anglais) sur le cloud vous permet de restaurer votre système après des pannes matérielles, des corruptions de données et des sinistres imprévus affectant votre système local. Étant stockée en dehors de votre système et hors site, cette sauvegarde Home Assistant restera disponible même si votre système Home Assistant local est touché.

### Chiffré et privé

Home Assistant Cloud est le cloud qui place la confidentialité au premier plan. Nabu Casa utilise Cloudflare comme fournisseur de stockage pour héberger les sauvegardes sur Home Assistant Cloud. Plus précisément, Nabu Casa utilise les serveurs Europe de l'Ouest de Cloudflare en raison de leurs normes élevées de confidentialité par rapport aux autres régions.

Pour préserver la sécurité et la confidentialité de votre maison intelligente, les sauvegardes stockées sur Home Assistant Cloud sont toujours chiffrées à l'aide d'[AES-128](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard). Le chiffrement est une méthode qui consiste à convertir les données dans un format codé afin qu'elles ne puissent être lues qu'avec la clé de chiffrement. Cela garantit que les données concernant votre maison restent privées. Ainsi, même si quelqu'un d'autre disposait d'une copie de votre sauvegarde Home Assistant, elle lui serait illisible sans la clé de chiffrement.

Nabu Casa n'a pas accès à la [clé de chiffrement](https://www.home-assistant.io/more-info/backup-emergency-kit/) (en anglais).

**_Remarque_** : ni votre mot de passe de compte Home Assistant ni votre mot de passe de compte Nabu Casa ne servent de clé de chiffrement. Il s'agit d'un mot de passe distinct qui doit être stocké en sécurité aux côtés de ceux-là.

## Sujets connexes

- [À propos du kit d'urgence de sauvegarde](https://www.home-assistant.io/more-info/backup-emergency-kit/) (en anglais)
- [Créer une sauvegarde dans Home Assistant](https://www.home-assistant.io/common-tasks/general/#backups) (en anglais)
- [Page du compte Nabu Casa](https://account.nabucasa.com/)
- [Restaurer votre installation Home Assistant](https://www.home-assistant.io/common-tasks/general/#restoring-a-backup) (en anglais)
- [Dépannage : la sauvegarde est trop volumineuse](/hc/fr/articles/26323079049245)
- [Dépannage : impossible de trouver la clé de chiffrement](/hc/fr/articles/26323093151901)
