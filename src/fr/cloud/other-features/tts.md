---
zendesk:
  article_id: 25619386304541
  name: Synthèse vocale (TTS)
  position: 10
  labels: cloud
---

Le service de synthèse vocale (TTS) du cloud permet de faire lire du texte à voix haute avec des voix d'une qualité naturelle. Ce service est automatiquement activé lorsque vous êtes connecté à votre compte Home Assistant Cloud.

**Exemple de synthèse vocale :**

<audio src="/static/audio/tts_demo.mp3" controls></audio>

<small><i>Voix : JennyNeural (Home Assistant Cloud / anglais américain)</i></small>

Les options de langue peuvent évoluer ; si vous ne trouvez pas certaines options indiquées sur cette page, assurez-vous d'utiliser la dernière version de Home Assistant.

## Utiliser la synthèse vocale Home Assistant Cloud dans une automatisation

1. Pour essayer la synthèse vocale Home Assistant Cloud, accédez à [**Système** > **Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/).
2. Sélectionnez la langue et la voix.
3. Pour écouter un exemple, sélectionnez **Essayer**.

   <img src="/static/img/cloud/tts_settings.png" alt="Paramètres TTS">

4. Sélectionnez un lecteur multimédia compatible ou le navigateur, puis sélectionnez **Lire**.

   <img src="/static/img/cloud/tts_sample.png" alt="Exemple TTS">

5. Si vous souhaitez l'utiliser directement dans une automatisation, sélectionnez **Créer une automatisation**.
   **Résultat** : le contenu sera utilisé dans une action d'une automatisation.

   <img src="/static/img/cloud/tts_open_as_action_in_automation.png" alt="TTS ouvert comme action dans une automatisation">

   - Vous pouvez maintenant modifier le reste de l'automatisation.

## Tester le service TTS

Une autre façon de tester le service de synthèse vocale Home Assistant Cloud est de l'appeler depuis **Médias**.

1. Pour tester le service TTS, accédez à [**Médias**](https://my.home-assistant.io/redirect/media_browser/).
2. Sélectionnez **Synthèse vocale**.
   ![Sélectionner Synthèse vocale](/static/img/cloud/tts_select_media_source_01.png)
3. Sélectionnez **Cloud**.

   ![Sélectionner Cloud](/static/img/cloud/tts_select_tts_source.png)

4. Saisissez le texte que vous souhaitez entendre.
   - Sélectionnez la langue.
   - Saisissez des options, par exemple une préférence de voix.
   - En bas de la page, sélectionnez le lecteur multimédia.
     ![Saisir le texte à lire](/static/img/cloud/tts_enter_sentence_01.png)
5. Pour écouter le texte, sélectionnez **Dire**.

## Liste des langues prises en charge

Les langues prises en charge sont listées ci-dessous. Certaines disposent de plusieurs voix.

| **Voix neuronales par langue** | **Locale** |
| :---------------------------- | :--------- |

{%- for language in ttsLanguages %}
| {{ language[0] | languageDisplayName }} | {{ language[0] }} |
{%- endfor %}

---
