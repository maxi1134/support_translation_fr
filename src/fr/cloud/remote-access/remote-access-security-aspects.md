---
zendesk:
  article_id: 26508882007581
  name: Accès à distance - Aspects de sécurité
  position: 50
  labels: cloud
---

L'accès à distance est sécurisé par un chiffrement de bout en bout ; vos données restent chiffrées depuis votre instance Home Assistant jusqu'à votre appareil, même lorsqu'elles transitent par nos serveurs. Cela empêche nous-mêmes ou d'autres parties de voir vos données.

Home Assistant utilise un processus automatisé pour demander des certificats de sécurité auprès d'un tiers de confiance. Ce certificat sécurisé est émis par [Let's Encrypt](https://letsencrypt.org/about/) et n'est partagé qu'avec vous. Cette clé privée n'est stockée que sur votre système Home Assistant. C'est pourquoi, si vous perdez l'accès, même Nabu Casa ne peut pas restaurer l'accès à votre système (consultez nos conseils pour [récupérer l'accès à votre système](/hc/fr/articles/33070434152221)).

Vous n'avez pas à nous croire sur parole ; le code permettant d'obtenir le certificat est open source, et les services de transparence des certificats permettent un audit indépendant par des tiers afin de vérifier que personne d'autre n'a obtenu de certificat pour votre URL d'accès à distance.

## Mises en garde sur la sécurité

Notre modèle de sécurité est l'une des meilleures approches disponibles pour sécuriser votre système Home Assistant. Cependant, il serait naïf de prétendre qu'un système est parfait, et ce guide vous aide à comprendre quelques étapes supplémentaires que vous pouvez mettre en place pour vous assurer que votre système est sécurisé.

### Mesures contre les attaques man-in-the-middle

Chaque fois que vous faites confiance à un service (VPN, tunnel sécurisé ou connexion à distance, y compris Home Assistant Cloud) pour transporter le trafic d'un appareil à un autre, un vecteur d'attaque spécifique peut se présenter. Il s'agit de l'[attaque de l'homme du milieu (MITM)](https://en.wikipedia.org/wiki/Man-in-the-middle_attack), où une partie non digne de confiance peut créer de faux certificats de chiffrement pour s'introduire et consulter les données qu'elle est censée transporter. Bien qu'il soit complexe pour un acteur malveillant d'y parvenir, cela reste possible.

Pour vous permettre de vérifier si vous êtes ciblé par une attaque man-in-the-middle, nous utilisons une norme de sécurité Internet appelée [Certificate Transparency (CT)](https://en.wikipedia.org/wiki/Certificate_Transparency). Cette norme crée un système de journaux publics qui enregistrent tous les certificats émis. En tant qu'utilisateur Home Assistant Cloud, vous pouvez [auditer ces certificats](/hc/fr/articles/34732471944605) et vérifier qu'ils correspondent à ceux utilisés par votre système. À l'avenir, nous souhaiterions automatiser ce processus afin de pouvoir alerter quiconque en cas d'altération de ses certificats.

### Mesures contre les attaques par force brute

Lorsque vous utilisez Home Assistant Cloud, votre système Home Assistant est exposé à l'Internet global. La page de connexion de Home Assistant est robuste et a été auditée par des professionnels de la sécurité, mais il reste possible pour un acteur malveillant de « [forcer](https://en.wikipedia.org/wiki/Brute-force_attack) » votre mot de passe avec suffisamment de temps et d'efforts.

Deux conseils permettent de rendre les attaques par force brute pratiquement impossibles :

1. **Utilisez un mot de passe fort** composé de caractères et de symboles variés (vous pouvez en [générer un sur ce site](https://bitwarden.com/password-generator/#password-generator)).
2. **Configurez l'[authentification à deux facteurs](https://my.home-assistant.io/create-link/?redirect=profile_security)** dans Home Assistant pour tous les comptes utilisateur.

## Versions non sécurisées

Dans les rares cas où des versions de Home Assistant sont connues pour présenter des problèmes de sécurité, nous bloquons leur connexion à la fonctionnalité d'accès à distance de Home Assistant Cloud. Cela contribue à sécuriser votre instance Home Assistant.

Mettre à jour votre instance Home Assistant vers une version sécurisée la rendra à nouveau accessible via l'accès à distance. Si vous ne pouvez pas mettre à jour vers la dernière version de Home Assistant pour le moment et êtes certain que votre instance est sûre, vous pouvez désactiver cette protection. Vous le faites à vos propres risques\ ! Vous pouvez gérer cela depuis votre [page de compte Nabu Casa](https://account.nabucasa.com/).

Notez qu'un tel blocage n'affecte que la fonctionnalité d'accès à distance. Toutes les autres fonctionnalités Cloud continueront de fonctionner normalement. Amazon Alexa, Google Assistant, TTS et les webhooks continueront de fonctionner pendant un blocage de sécurité.

Si cette protection a été désactivée manuellement et que l'équipe Home Assistant identifie une nouvelle version non sécurisée, elle réactivera automatiquement la protection. Cela garantit que vous êtes protégé le plus rapidement possible si de nouveaux problèmes de sécurité sont découverts à l'avenir.

Nous recommandons toujours de maintenir votre système Home Assistant à jour. Notez également que si votre système utilise une version de Home Assistant de plus de 2 ans, elle peut continuer à fonctionner, [mais elle n'est plus prise en charge](/hc/fr/articles/34227199207965).

**Versions de Home Assistant actuellement bloquées :**

- Home Assistant Core 2021.1.4 et antérieures. [Plus d'informations](https://www.home-assistant.io/blog/2021/01/23/security-disclosure2/) (en anglais).

## Sujets connexes

- [Activer l'accès à distance à Home Assistant](/hc/fr/articles/26474279202973/)
- [Accès à distance - Approfondissement](/hc/fr/articles/25619268678557/)
