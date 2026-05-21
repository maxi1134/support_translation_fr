---
zendesk:
  article_id: 26205061961373
  name: L'accès à distance est en cours de préparation
  position: 20
  labels: cloud
---

## Symptôme

Dans [**Système** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/), **Connexion distante**, le message suivant s'affiche :

**L'accès à distance est en cours de préparation. Nous vous notifierons lorsqu'il sera prêt**.

## Description

Ce message indique qu'il y a un problème lors de la génération du certificat SSL utilisé pour créer une connexion chiffrée entre votre instance Home Assistant et Nabu&nbsp;Casa&nbsp;Cloud.

## Résolution

Avant toute chose, redémarrez le système hôte de votre Home Assistant (et pas seulement Home Assistant lui-même).
Cela garantit que tous les composants réseau, comme les interfaces Ethernet, la résolution DNS et les services gérés par Supervisor, sont entièrement redémarrés.

- Depuis l'interface : accédez à Paramètres → menu à 3 points en haut à droite → Redémarrer Home Assistant → Développer les options avancées → Redémarrer le système.
- Patientez quelques minutes pour que le système redémarre et se reconnecte au Nabu Casa Cloud.


Si le statut reste inchangé après un redémarrage, différentes étapes peuvent être tentées pour résoudre ce problème.

1. Patientez 5 minutes. La génération du certificat peut prendre un certain temps.
2. Vérifiez s'il y a un problème de réseau général.

Si aucun des points ci-dessus ne s'applique, vérifiez s'il y a un problème lié à IPv6.

1. Pour vérifier la connexion IPv6, ouvrez [test-ipv6.com](https://test-ipv6.com/) dans votre navigateur.

   - Essayez les étapes suggérées par le site.

2. Si le test IPv6 a révélé un problème IPv6 et si vous n'exécutez pas Home Assistant sur une VM, essayez de désactiver IPv6 :
   - Dans l'interface, accédez à [**Système** > **Réseau**](https://my.home-assistant.io/redirect/network/).
   - Sous **Configurer les interfaces réseau**, développez la liste déroulante **IPv6**.
   - Choisissez l'option **désactivé** et enregistrez les modifications.
   - Pour appliquer tous les paramètres réseau depuis zéro, redémarrez l'hôte. Sélectionnez **Paramètres** > **Système** > **Redémarrer Home Assistant** (en haut à droite) > Développer les options avancées > **Redémarrer le système**.

Si le problème persiste, essayez de réinitialiser vos données Home Assistant Cloud et de demander un nouveau certificat :

1. Ouvrez [**Paramètres** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/).
2. Sélectionnez le **menu à trois points** (⋮) en haut à droite.
3. Sélectionnez **Réinitialiser les données cloud**.
4. Redémarrez Home Assistant :
   - Accédez à **Paramètres** > **Système** > **Redémarrer Home Assistant** (en haut à droite).
   - Sélectionnez **Redémarrer le système**.
5. Une fois Home Assistant redémarré, retournez sur la page **Home Assistant Cloud** et connectez-vous avec vos identifiants Nabu Casa.
6. Patientez quelques minutes pendant que Home Assistant tente de demander et de télécharger un nouveau certificat SSL pour votre URL distante.

Si la réinitialisation des données cloud n'a pas résolu le problème, ne la recommencez pas. Procédez plutôt comme suit :

1. Téléchargez et joignez le fichier du package de support à l'aide du menu à 3 points en haut à droite de la page Home Assistant Cloud ([**Paramètres** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/)).
2. Utilisez le bouton **Soumettre un ticket** sur cette page et incluez le fichier téléchargé dans votre demande.
   - Ce fichier aidera à identifier la cause racine de votre problème.
