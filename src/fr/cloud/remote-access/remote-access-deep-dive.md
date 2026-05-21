---
zendesk:
  article_id: 25619268678557
  name: Accès à distance - Approfondissement
  position: 30
  labels: cloud
---

L'accès à distance Home Assistant vous permet de vous connecter à votre instance Home Assistant depuis l'extérieur de votre réseau domestique. Par défaut, l'accès à distance n'est pas activé. Vous devez l'[activer](/hc/fr/articles/26474279202973/).

Une fois activé, Home Assistant génère un certificat de sécurité pour assurer une communication sécurisée et vous fournit une URL. Vous pouvez ensuite utiliser cette URL pour accéder à votre Home Assistant lorsque vous êtes en déplacement.

## Comment cela fonctionne

Cette section approfondit les détails techniques du fonctionnement de l'accès à distance. Si vous souhaitez seulement une vue d'ensemble, consultez l'article sur l'[accès à distance à Home Assistant](/hc/fr/articles/26469707849629/).

### Communication et routage de l'accès à distance

L'accès à distance garantit une communication sécurisée entre votre navigateur et votre instance Home Assistant locale en chiffrant toutes les données. Ce chiffrement est assuré par un certificat Let's Encrypt. En coulisses, votre instance Home Assistant locale se connecte à l'un de nos serveurs proxy UI développés sur mesure. Ces serveurs fonctionnent au niveau TCP et transmettent toutes les données chiffrées entre votre navigateur/client et l'instance locale.

#### Mécanisme de routage

Le routage est géré sur le serveur proxy (Home Assistant Cloud) par l'extension [Server Name Indication (SNI)](https://en.wikipedia.org/wiki/Server_Name_Indication) lors de la négociation TLS. Cette extension précise le nom d'hôte pour lequel une requête entrante est destinée, ce qui permet au serveur proxy de transférer la requête vers l'instance locale correspondante.

Pour gérer les requêtes simultanées, toutes les données sont acheminées via un multiplexeur TCP. L'instance Home Assistant locale traite les paquets TCP entrants en suivant ces étapes :

1. Démultiplexage des paquets.
2. Déchiffrement des paquets à l'aide du certificat SSL.
3. Transfert des données déchiffrées au composant HTTP pour traitement.

## À propos des applications prenant en charge Ingress

Les applications (anciennement appelées modules complémentaires Home Assistant) qui prennent en charge Ingress sont accessibles via Home Assistant Cloud. Comme elles sont servies via l'interface utilisateur de Home Assistant, elles bénéficient du même chiffrement de bout en bout et de la même authentification locale que l'interface Home Assistant.

## Sujets connexes

- [Activer l'accès à distance à Home Assistant](/hc/fr/articles/26474279202973/)
- [À propos de la connexion d'accès à distance à Home Assistant (vue d'ensemble)](/hc/fr/articles/26469707849629/)
- [Accès à distance - aspects de sécurité](/hc/fr/articles/26508882007581/)
- [Utiliser l'accès à distance avec un domaine personnalisé pour Home Assistant](/hc/fr/articles/26497540527517/)
