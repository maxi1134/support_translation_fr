---
zendesk:
  article_id: 26203603012509
  name: Impossible de joindre Home Assistant Cloud - 403 Forbidden
  position: 30
  labels: cloud
---

Plusieurs raisons peuvent empêcher d'atteindre Home Assistant Cloud. Cette page fournit des instructions pour résoudre le problème lorsque le message « 403 Forbidden » s'affiche.

## Message : 403 Forbidden

### Symptôme

Vous utilisez la fonctionnalité d'[accès à distance](/hc/fr/articles/25619268678557). Au lieu de l'interface utilisateur de Home Assistant, le navigateur affiche un message _403 Forbidden_.

### Cause

_403 Forbidden_ indique qu'un bannissement d'IP a été configuré dans votre fichier `configuration.yaml` et que le bannissement a été déclenché.

```yaml
# Example configuration.yaml entry
http:
  trusted_proxies:
    - 10.0.0.200
    - 172.30.33.0/24
  ip_ban_enabled: true
  login_attempts_threshold: 5
```

### Résolution

1. Ouvrez votre fichier [`configuration.yaml`](https://www.home-assistant.io/docs/configuration/) (en anglais).
2. Si `ip_ban_enabled` est défini sur `true` :

   - Dans le dossier de configuration, vous devriez voir un fichier `ip_bans.yaml`.
   - Dans le fichier `ip_bans.yaml`, supprimez l'entrée `127.0.0.1`.

     ```yaml
     127.0.0.1:
       banned_at: "2023-07-17T14:20:03"
     ```

3. Pour appliquer les modifications, enregistrez le fichier `ip_bans.yaml` et redémarrez Home Assistant.

## Sujets connexes

- [Impossible de joindre Home Assistant Cloud](/hc/fr/articles/25620486925085)
