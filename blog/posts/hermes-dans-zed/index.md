---
title: "Utiliser Hermes Agent dans Zed"
date: 2026-12-27 22:08:00 Europe/Paris
description: "Intégrer Hermes Agent dans l'éditeur Zed via le protocole ACP pour exécuter des agents directement depuis l'IDE."
slug: hermes-dans-zed
type: post
tags: exploration,outils,hermes,zed,macos
---

J'ai migré de VS Code à Neovim, puis de Neovim à Zed. À chaque fois, je cherchais un éditeur rapide, économe en ressources, et qui ne mette pas trois plombes à démarrer. Zed a fini par l'emporter : la vitesse est bluffante, l'édition du texte est intuitive et l'interface est propre. Son écosystème d'extensions n'est pas celui de VS Code, mais Zed propose aussi des intégrations via des protocoles standardisés.

Le protocole ACP (Agent Client Protocol) permet à un IDE de communiquer avec un agent IA externe : l'IDE envoie des instructions, l'agent exécute les actions et renvoie le résultat. Claude Code et Codex CLI l'utilisent déjà. Hermes Agent aussi. Et Zed prend ACP en charge nativement.

L'idée ? Pouvoir demander à Hermes de modifier du code, de lancer des commandes ou d'explorer mon codebase sans quitter l'éditeur.

## Vérifier la disponibilité d'ACP

Hermes expose un serveur ACP via la sous-commande `hermes acp`. Avant de configurer Zed, vérifie que le serveur est fonctionnel :

```bash
hermes acp --check
```

Si Hermes te demande des dépendances ACP, installe-les depuis son répertoire d'installation :

```bash
cd ~/.hermes/hermes-agent
python -c "import pm; pm.sync_venv(['acp'], explicit=True)"
```

Une fois les dépendances synchronisées, relance `hermes acp --check`. Si tout est vert, passe à la suite.

## Configurer Zed

Zed lit sa configuration dans `~/.config/zed/settings.json`. Pour ajouter un serveur ACP, déclare un agent dans la section `agent_servers` :

```json
"agent_servers": {
  "hermes-agent": {
    "type": "custom",
    "command": "hermes",
    "args": ["acp"]
  }
}
```

Ce JSON s'insère dans le bloc `agent_servers` existant. Si tu as déjà un autre agent (Claude Code, Codex), ajoute simplement l'entrée `hermes-agent` à côté, sans remplacer les autres.

Une fois le fichier sauvegardé, Zed détecte automatiquement le nouveau serveur. Ouvre le panneau Agent (⌘K ⌘A par défaut), et tu devrais voir `hermes-agent` dans la liste des agents disponibles.

## Choisir son modèle

Avant de lancer un premier thread, configure le modèle que Hermes utilisera pour les tâches ACP. La commande `hermes model` lance un configurateur interactif :

```bash
hermes model
```

Tu peux choisir n'importe quel fournisseur de modèles pris en charge par Hermes : un modèle local via `llama-swap` sur ton MacBook, ou un modèle cloud via OpenRouter, Anthropic, etc. Le choix dépend de ta sensibilité au temps de réponse et à la confidentialité des données traitées.

## Utiliser l'agent dans Zed

Une fois configuré, ouvre le panneau Agent dans Zed, sélectionne `hermes-agent` et lance une nouvelle conversation. Tu peux lui demander de refactoriser du code, d'écrire des tests, de rechercher un bug ou d'expliquer une partie de ta base de code. Il peut aussi lire et modifier des fichiers ou lancer des commandes, comme depuis la CLI, mais directement dans le panneau Agent.

Le panneau affiche le résultat et l'historique des étapes. Tu peux suivre l'avancement, intervenir si besoin ou laisser faire.

Pas de révolution, donc, juste un petit branchement pratique si tu utilises déjà Hermes et Zed. Et si ça t'évite de jongler avec les fenêtres, c'est déjà une victoire.

**Ka-chow** 🚀
