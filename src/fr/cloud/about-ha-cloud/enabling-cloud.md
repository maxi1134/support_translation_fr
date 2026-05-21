---
zendesk:
  article_id: 25649130769949
  name: Activer Home Assistant Cloud
  position: 20
  labels: cloud
---

Avant de pouvoir utiliser les [fonctionnalités proposées par Home Assistant Cloud](/hc/fr/articles/26260474250269/), vous devez activer Home Assistant Cloud dans Home Assistant.

## Pour activer Home Assistant Cloud

{% steps %}
{% step "Ouvrir la page Home Assistant Cloud" %}
{% image "/static/img/cloud/ha-settings-panel.png" "Panneau Paramètres de Home Assistant" %}
{% stepContent %}

- Dans Home Assistant, accédez à [**Paramètres** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/).

- **Dépannage** : si **Home Assistant Cloud** ne s'affiche pas sous **Paramètres**, il se peut que vous ayez supprimé l'intégration [`default_config`](https://www.home-assistant.io/integrations/default_config/) (en anglais) de votre fichier `configuration.yaml`.
Ajoutez `cloud:` au fichier `configuration.yaml`.

```yaml
# configuration.yaml entry to enable the cloud integration
cloud:
```

{% endstepContent %}
{% endstep %}

{% step "Se connecter à Home Assistant Cloud" %}
{% image "/static/img/cloud/ha-cloud-register-01.png" "Page de connexion à Home Assistant Cloud" %}
{% stepContent %}

1. Si vous avez déjà un compte, connectez-vous.
   - Le nom de compte est sensible à la casse.
2. Si vous n'avez pas encore de compte, démarrez une période d'essai :
   - Sélectionnez **Démarrer votre essai gratuit d'un mois**.
   - Pour créer un compte, saisissez l'**Adresse e-mail** et le **Mot de passe**.
   - Sélectionnez **Démarrer l'essai**.

{% endstepContent %}
{% endstep %}

{% step "Connecté à Home Assistant Cloud" %}
{% image "/static/img/cloud/ha_cloud_connected.png" "Home Assistant Cloud connecté" %}
{% stepContent %}

1. Dans [**Paramètres** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/), vous devriez maintenant voir que vous êtes connecté à Home Assistant Cloud.

2. C'est tout. Vous êtes prêt à utiliser Home Assistant Cloud.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Tarifs du compte Nabu Casa](https://www.nabucasa.com/pricing/)
- [Page de connexion au compte Nabu Casa](https://account.nabucasa.com/)
- [Fonctionnalités proposées par Home Assistant Cloud](/hc/fr/articles/26260474250269/)
