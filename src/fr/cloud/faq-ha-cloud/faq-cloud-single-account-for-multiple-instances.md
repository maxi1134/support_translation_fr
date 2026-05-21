---
zendesk:
  article_id: 26178633145885
  name: Puis-je utiliser un seul compte pour plusieurs installations Home Assistant ?
  position: 30
  labels: cloud
---

Non. Chaque installation Home Assistant nécessite son propre compte Nabu Casa et son propre abonnement.

L'utilisation du même compte sur plusieurs instances entraîne un comportement imprévisible — une seule instance disposera d'un service actif à la fois (généralement la dernière à se connecter), laissant vos autres installations sans accès au cloud.

## Configurer un second abonnement

Vous aurez besoin d'une adresse e-mail distincte pour le second compte. Si votre fournisseur d'e-mail prend en charge les alias — par exemple l'adressage `+` de Gmail, Apple Hide My Email ou un service d'alias dédié — cela fonctionne parfaitement. Il n'est pas nécessaire de disposer d'un compte e-mail entièrement séparé.

Notez que les e-mails utilisant des alias peuvent être rejetés par le système de détection antifraude. Si vous rencontrez des difficultés pour créer le compte, contactez le support et nous pourrons le créer manuellement pour vous.

Une fois le second compte créé, abonnez-vous sur nabucasa.com et connectez-vous à Home Assistant Cloud sur votre seconde instance avec ces identifiants.

## Existe-t-il des remises pour plusieurs abonnements ?

Non. L'abonnement est facturé au prix le plus bas possible. Home Assistant Cloud existe pour financer le développement du projet open source gratuit Home Assistant — il ne s'agit pas d'un service commercial. Il n'existe pas de remise multi-instances.

## Sujets connexes

- [Tarifs Home Assistant Cloud](https://www.nabucasa.com/pricing/)
