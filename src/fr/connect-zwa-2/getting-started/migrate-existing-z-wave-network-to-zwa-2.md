---
zendesk:
  article_id: 29529265751965
  name: Migrer un réseau Z-Wave existant vers Home Assistant Connect ZWA-2
  position: 40
  labels: connect zwa-2
---

Si vous avez déjà un réseau Z-Wave fonctionnant avec Home Assistant et un autre adaptateur Z-Wave, et que vous souhaitez migrer vers le Home Assistant Connect ZWA-2, suivez ces étapes.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zwa-2/zwa-2-connect-to-green.png" "Avec le câble USB et un Home Assistant Green" %}
{% stepContent %}

- Selon l'adaptateur que vous utilisiez avant la migration vers le Connect ZWA-2, il est recommandé de mettre à jour le firmware de l'adaptateur.

  - Si vous ne mettez pas à jour le firmware de votre ancien adaptateur, vous pourriez ne pas pouvoir migrer sans exclure tous les appareils et les réinclure sur le Connect ZWA-2.
  - Si vous migrez depuis un adaptateur série 800, mettez-le à niveau vers les versions SDK 7.19.x et plus récentes.
    - Consultez la documentation de l'adaptateur pour savoir comment mettre à niveau l'adaptateur série 800.
  - Consultez les instructions liées si vous :
    - [migrez depuis un adaptateur série 500 vers Home Assistant Connect ZWA-2](/hc/fr/articles/29689016023069)
    - ou [migrez depuis un adaptateur Nortek HUSBZB-1](/hc/fr/articles/29688968436765)

- Un hub de domotique Home Assistant avec un port USB 2.0, par exemple un Home Assistant Green.
- Un réseau Z-Wave fonctionnant sur Home Assistant.
- Home Assistant Operating System avec Home Assistant 2025.8 ou plus récent installé sur votre hub de domotique.
- Home Assistant Connect ZWA-2 avec un câble USB-C vers USB-A (inclus dans la boîte).

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour migrer votre réseau Z-Wave existant vers Home Assistant Connect ZWA-2

{% include 'connect-zwa-2/migrate-z-wave-network.md' %}

## Sujets connexes

- [Vue d'ensemble de l'appareil](/hc/fr/articles/28670192316189)
- [À propos de Home Assistant Connect ZWA-2](/hc/fr/articles/29190222644509)

### Conditions préalables

- [Trouver un emplacement d'installation](/hc/fr/articles/28670284336925)
- [Installer Home Assistant Connect ZWA-2](/hc/fr/articles/28685750450205)

### Documentation de l'intégration Z-Wave

- [Migrer votre réseau Z-Wave vers Home Assistant Connect ZWA-2](https://www.home-assistant.io/integrations/zwave_js/#migrating-a-z-wave-network-to-a-new-adapter) (en anglais)

### Migration

- [À propos de la région de fréquence radio et des niveaux de puissance d'émission](/hc/fr/articles/29081378073501)
- [Migrer depuis un adaptateur série 500 vers Home Assistant Connect ZWA-2](/hc/fr/articles/29689016023069)
- [Migrer depuis un adaptateur Nortek HUSBZB-1](/hc/fr/articles/29688968436765)
