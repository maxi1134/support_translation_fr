---
zendesk:
  article_id: 29718084245149
  name: Reconnaissance vocale (STT)
  position: 20
  labels: cloud
---

Le service de reconnaissance vocale (STT) de Home Assistant Cloud permet à Home Assistant de convertir votre voix en texte. Vous pouvez ensuite l'utiliser, par exemple, pour [piloter vos appareils en parlant à Assist ou pour lui poser des questions](https://www.home-assistant.io/voice_control/builtin_sentences/) (en anglais).

La reconnaissance vocale est automatiquement activée lorsque vous êtes connecté à votre compte Home Assistant Cloud.

## Choisir la langue de la reconnaissance vocale

Vous pouvez définir la langue que vous utilisez pour parler à Assist lors de la [configuration d'un assistant vocal Home Assistant Cloud](https://www.home-assistant.io/voice_control/voice_remote_cloud_assistant/) (en anglais).

Si vous souhaitez parler à Assist dans plusieurs langues, configurez un assistant pour chaque langue.

  ![Sélecteur de langue STT dans la boîte de dialogue de l'assistant vocal](/static/img/cloud/ha-cloud-stt.png)

## Liste des langues disponibles pour la reconnaissance vocale

Les options de langue peuvent évoluer ; si vous ne trouvez pas certaines options indiquées sur cette page, assurez-vous d'utiliser la [dernière version de Home Assistant](https://www.home-assistant.io/latest-release-notes/) (en anglais).

Certaines variantes peuvent fonctionner mieux que d'autres.

| **Langue et région** | **Locale** |
| :---------------------- | :--------- |

{%- for language in sttLanguages %}
| {{ language | languageDisplayName }} | {{ language }} |
{%- endfor %}

---

## Sujets connexes

- [Assist : phrases prises en charge](https://www.home-assistant.io/voice_control/builtin_sentences/) (en anglais)
- [Configurer un assistant vocal Home Assistant Cloud](https://www.home-assistant.io/voice_control/voice_remote_cloud_assistant/) (en anglais)
- [Synthèse vocale Home Assistant Cloud (TTS)](/hc/fr/articles/25619386304541)
