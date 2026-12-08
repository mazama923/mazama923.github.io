---
title: "Utiliser SearXNG avec Open WebUI sur Proxmox VE"
date: 2026-12-09 00:00:00 Europe/Paris
description: "Installer SearXNG sur Proxmox VE pour diversifier les sources de recherche utilisées par Open WebUI."
slug: searxng
type: post
tags: exploration,outils,homelab,ia,searxng,proxmox
---

Sur mon serveur personnel, j’utilise Open WebUI pour discuter avec un modèle de langage. J’active aussi la recherche web pour lui fournir des informations qui ne sont pas forcément présentes dans ses connaissances.

Au début, j’utilisais directement DuckDuckGo, proposé dans Open WebUI. Mais je voulais diversifier les sources de recherche plutôt que de dépendre d’un seul moteur, tout en gardant la main sur le service utilisé.

J’ai donc installé SearXNG sur mon serveur personnel. C’est un métamoteur de recherche open source : il interroge plusieurs moteurs et rassemble leurs résultats. Attention, cela ne garantit pas des requêtes illimitées : les moteurs interrogés peuvent toujours appliquer leurs propres limites ou bloquer certaines requêtes.

## Installer SearXNG sur Proxmox VE

Mon serveur tourne sous Proxmox VE. Pour installer SearXNG, j’ai utilisé le [script de la communauté Proxmox VE](https://community-scripts.org/scripts/searxng). Il faut disposer d’un accès administrateur au nœud et d’une connexion Internet pour l’installation.

J’ai lancé cette commande directement sur le nœud Proxmox VE :

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/searxng.sh)"
```

Cette commande télécharge et exécute la version courante du script, sans la figer. Avant de la lancer, prends le temps de consulter son contenu et de vérifier que tu fais confiance à sa source : il sera exécuté sur ton nœud Proxmox VE avec les privilèges de ta session.

Dans mon installation, le script configure déjà la sortie JSON nécessaire à Open WebUI. Pratique !

## Activer le format JSON

Si tu utilises une autre méthode d’installation, vérifie la configuration de SearXNG. Dans mon cas, le fichier se trouve dans `/etc/searxng/settings.yml` ; son emplacement peut varier selon l’installation.

Le format `json` doit être présent dans la liste `search.formats`. Par exemple :

```yaml
search:
  formats:
    - html
    - json
```

Si la section `search` ou la liste `formats` existe déjà, modifie-la plutôt que d’ajouter une section en double, et conserve les autres formats dont tu as besoin. Après modification, redémarre SearXNG selon ta méthode d’installation pour prendre en compte la configuration.

## Vérifier l’accès et configurer Open WebUI

Pour vérifier que l’interface de SearXNG répond, ouvre `http://<SEARXNG_IP>:8888` depuis une machine autorisée, en remplaçant l’adresse et le port par ceux de ton installation. L’interface doit s’afficher. Cela vérifie l’accès au service, mais pas encore son intégration avec Open WebUI.

De mon côté, j’ai configuré le pare-feu de Proxmox VE pour n’autoriser que le conteneur LXC d’Open WebUI à accéder à SearXNG. Adapte les règles à ton réseau : Open WebUI doit pouvoir joindre le service depuis son propre conteneur, sans pour autant exposer SearXNG inutilement.

Dans les paramètres d’Open WebUI, active la recherche web, sélectionne SearXNG comme moteur et renseigne l’URL de recherche de ton instance. Vérifie le format d’URL attendu par ta version d’Open WebUI et utilise une adresse accessible depuis son conteneur.

![Configuration de SearXNG dans Open WebUI](Open_WebUI-with-searXNG.png)

Lance ensuite une recherche depuis une conversation pour vérifier l’intégration de bout en bout. Si elle échoue, commence par contrôler la connectivité entre les conteneurs, les règles de pare-feu et l’activation du format JSON.

## Conclusion

SearXNG me permet de diversifier les moteurs interrogés par Open WebUI tout en hébergeant le point d’entrée sur mon serveur. C’est un bon compromis pour mon usage, à condition de garder ses limites en tête : les moteurs en amont peuvent bloquer les requêtes, et une recherche web ne garantit pas que la réponse du modèle soit correcte. Les requêtes partent aussi vers les moteurs externes : l’auto-hébergement de SearXNG ne rend donc pas la recherche entièrement privée.

Si tu adoptes cette configuration, limite l’accès à ton instance et vérifie les sources utilisées dans les réponses avant de leur faire confiance.

**Ka-chow** 🚀
