---
zendesk:
  article_id: 34227199207965
  name: Quelles versions de Home Assistant le cloud prend-il en charge ?
  position: 60
  labels: cloud
---

Home Assistant Cloud est un service actif qui évolue parallèlement à Home Assistant. Pour garantir une expérience fiable, certaines fonctionnalités du cloud nécessitent une version minimale de Home Assistant.

## Politique générale de version

Nous recommandons de toujours utiliser une version récente de Home Assistant pour profiter de la meilleure expérience avec Home Assistant Cloud. À titre indicatif, les services cloud sont conçus pour être compatibles avec les versions de Home Assistant publiées au cours des deux dernières années.

Les versions plus anciennes peuvent continuer à fonctionner, mais en cas de problème sur des versions situées hors de cette plage, la mise à jour de Home Assistant est la première étape recommandée.

## Accès à distance et services vocaux

L'accès à distance, les assistants vocaux (Alexa, Google Assistant), ainsi que la reconnaissance vocale et la synthèse vocale du cloud nécessitent une version de Home Assistant publiée au cours des deux dernières années. Au fur et à mesure que l'infrastructure cloud évolue, les versions plus anciennes peuvent perdre la capacité de se connecter. Si vous rencontrez des problèmes avec l'accès à distance ou les services vocaux, la mise à jour vers une version récente de Home Assistant est la première étape recommandée.

## Autres exigences de fonctionnalités

Certaines fonctionnalités du cloud ont des exigences de version minimale spécifiques :

| Fonctionnalité | Version minimale |
|---------|----------------|
| Accès à distance avec un domaine personnalisé | Home Assistant 2023.9 |
| Sauvegarde dans le cloud | Home Assistant 2025.1 |

L'exécution d'une version antérieure au minimum indiqué peut entraîner un dysfonctionnement de cette fonctionnalité.

## Pourquoi des exigences de version existent

Home Assistant Cloud connecte votre instance Home Assistant à l'infrastructure cloud maintenue par Nabu Casa. Lorsque cette infrastructure est mise à jour pour améliorer la sécurité, les performances ou les fonctionnalités, les versions plus anciennes de Home Assistant peuvent ne plus être en mesure de communiquer correctement avec elle.

Contrairement à un logiciel traditionnel qui continue de fonctionner tel quel une fois installé, le cloud est un service où les deux extrémités (votre instance Home Assistant et nos serveurs) doivent parler la même langue. Garder Home Assistant à jour garantit cette compatibilité.

## Comment mettre à jour Home Assistant

1. Accédez à **Paramètres** > **Système** > **Mises à jour**.
2. Si une mise à jour est disponible, elle s'affichera ici.
3. Avant la mise à jour, assurez-vous d'avoir une sauvegarde récente.

Pour plus d'informations, consultez la [documentation de mise à jour Home Assistant](https://www.home-assistant.io/common-tasks/general/#updating-home-assistant) (en anglais).

## Sujets connexes

- [Liste des fonctionnalités de Home Assistant Cloud](/hc/fr/articles/26260474250269)
- [Activer Home Assistant Cloud dans Home Assistant](/hc/fr/articles/25649130769949)
- [À propos de la connexion d'accès à distance à Home Assistant](/hc/fr/articles/26469707849629/)
