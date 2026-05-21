---
zendesk:
  article_id: 26497540527517
  name: Utiliser l'accès à distance avec un domaine personnalisé pour Home Assistant
  position: 40
  labels: cloud
---

Si vous possédez votre propre domaine (comme `example.com`), vous pouvez souhaiter utiliser un sous-domaine de ce nom de domaine (comme `home.example.com`) pour disposer d'une URL familière permettant d'accéder à Home Assistant, en plus de celle fournie par défaut lorsque vous [activez l'accès à distance Home Assistant](/hc/fr/articles/26474279202973/).

## Prérequis

- Home Assistant 2023.9.0 ou ultérieur.

## Pour utiliser un domaine personnalisé avec l'accès à distance de Home Assistant

1. Pour utiliser votre propre nom de domaine, connectez-vous d'abord à la [page de compte Nabu Casa](https://account.nabucasa.com).
2. Repérez la carte **Add a custom domain**.
3. Dans la carte **Add a custom domain**, saisissez le nom du sous-domaine que vous souhaitez utiliser (par exemple `home.example.com`).
4. Pour lancer le processus, sélectionnez **Next**. La page affiche désormais deux enregistrements DNS CNAME que vous devez créer chez votre registrar de domaine ou votre fournisseur DNS.
5. Dans un nouvel onglet de navigateur, ajoutez les deux enregistrements **CNAME** à votre domaine via votre fournisseur. Pour chacun, utilisez les valeurs `Name` et `Value` affichées sur la page Nabu Casa.
   - **Name / Host** : utilisez uniquement la partie du sous-domaine (par exemple `home` et `_acme-challenge.home` si votre adresse complète souhaitée est `home.example.com`).
        Dans la plupart des cas, vous ne répétez **pas** le domaine principal (`example.com`) car votre fournisseur DNS le stocke déjà séparément.
   - **Record Type** : `CNAME`
   - **Data / Value / Target / Points to** : la valeur affichée comme cible du CNAME sur la page Nabu Casa. Copiez-la exactement telle quelle.

   Par exemple, si votre adresse souhaitée est `home.example.com`, les deux enregistrements ressembleront à ceci (vos valeurs réelles utiliseront l'UUID de votre URL distante Nabu Casa) :

   | Name / Host | Type | Value / Target |
   |---|---|---|
   | `home` | CNAME | `abcd1234-ef56-7890-abcd-ef1234567890.ui.nabu.casa` |
   | `_acme-challenge.home` | CNAME | `_acme-challenge.abcd1234-ef56-7890-abcd-ef1234567890.ui.nabu.casa` |

   Notez que les deux enregistrements utilisent le même ID d'instance. L'enregistrement `_acme-challenge` ajoute simplement `_acme-challenge.` à la fois au nom et à la valeur.

6. Enregistrez vos modifications DNS. Cela peut prendre plusieurs minutes, voire plus, avant que les nouveaux enregistrements soient visibles sur Internet.
7. Revenez sur la page Nabu Casa et sélectionnez **Validate** jusqu'à ce que les deux enregistrements soient validés. Cela peut prendre plusieurs minutes.
8. Pour commencer à utiliser le certificat mis à jour, redémarrez Home Assistant.

## Déjà configuré ? Retrouvez les valeurs de vos enregistrements CNAME

Si vous avez déjà configuré un domaine personnalisé et avez besoin de vérifier ou de recréer vos enregistrements DNS, les valeurs se déduisent directement de votre URL distante Nabu Casa.

Retrouvez votre URL distante sur la [page de compte Nabu Casa](https://account.nabucasa.com) sous Accès à distance. Elle ressemble à `https://abcd1234-ef56-7890-abcd-ef1234567890.ui.nabu.casa`. Vos deux enregistrements CNAME utilisent cette URL — sans le préfixe `https://` — comme suit :

| Name / Host | Type | Value / Target |
|---|---|---|
| `home` | CNAME | `abcd1234-ef56-7890-abcd-ef1234567890.ui.nabu.casa` |
| `_acme-challenge.home` | CNAME | `_acme-challenge.abcd1234-ef56-7890-abcd-ef1234567890.ui.nabu.casa` |

L'enregistrement principal correspond à votre URL distante sans `https://`. L'enregistrement `_acme-challenge` reprend la même valeur en ajoutant `_acme-challenge.` au début.

## Dépannage

### La validation reste en attente alors que les enregistrements DNS semblent corrects

Les sites de vérification DNS peuvent afficher vos enregistrements comme corrects avant que Let's Encrypt — qui valide le défi ACME depuis ses propres résolveurs — ne voie la mise à jour. Si la page Nabu Casa indique toujours que l'enregistrement `_acme-challenge` n'est pas validé, patientez encore quelques minutes et réessayez. La propagation Let's Encrypt peut être en retard par rapport à ce que rapportent les vérificateurs DNS génériques.

### Utiliser Cloudflare comme fournisseur DNS

Si votre domaine est géré via Cloudflare, configurez les deux enregistrements CNAME en **DNS only** (icône nuage gris), et non en mode proxy (nuage orange). Le proxy de Cloudflare intercepte le trafic HTTPS et empêche la connexion TLS ainsi que la validation du défi ACME de fonctionner.

### DNSSEC

Si DNSSEC est activé pour votre domaine, il doit être entièrement et correctement configuré. Une configuration DNSSEC partielle ou incohérente fait échouer la validation Let's Encrypt même si les enregistrements DNS semblent corrects. Si vous n'êtes pas sûr de l'état de DNSSEC, le désactiver est le moyen le plus rapide de l'écarter.

## Sujets connexes

- [À propos de la connexion d'accès à distance à Home Assistant](/hc/fr/articles/26469707849629/)
- [Activer l'accès à distance à Home Assistant](/hc/fr/articles/26474279202973/)
