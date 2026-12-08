---
title: "De Hugging Face à Ollama : convertir et quantifier Gemma 4 en MLX"
date: 2026-12-09 00:00:00 Europe/Paris
description: "Convertir et quantifier un modèle Gemma 4 en MLX sur Apple Silicon, puis préparer son import dans Ollama."
slug: de-hugging-face-a-ollama
type: post
tags: exploration,outils,homelab,ia,ollama,mlx
---

J’utilise Open WebUI sur mon serveur personnel, relié à Ollama sur mon MacBook. Je voulais y utiliser un modèle Gemma 4 personnalisé et quantifié, plutôt que de me contenter d’un modèle déjà disponible dans Ollama.

En cherchant comment partir d’un modèle Hugging Face, le convertir en MLX et l’importer dans Ollama, je suis surtout tombé sur des approches qui ne passaient pas par MLX ou dont la provenance ne m’inspirait pas confiance. Certaines documentations indiquaient même que l’import n’était pas possible. J’ai donc rassemblé ici les étapes de mon approche, de la conversion au `Modelfile`.

Le but n’est pas de comparer les performances avec d’autres formats. Je veux surtout garder la main sur la quantification et les paramètres de mon modèle, puis l’utiliser depuis mon interface habituelle.

## Avant de commencer

Les commandes suivantes sont prévues pour un Mac Apple Silicon, avec `uv` et Ollama déjà installés. Il faut aussi suffisamment d’espace disque et de mémoire : le téléchargement, la conversion non quantifiée et la version quantifiée occupent chacun de la place. La quantité nécessaire dépend du modèle et de la machine.

L’exemple utilise `google/gemma-4-12B-it` depuis Hugging Face. Selon les conditions d’accès du dépôt, il peut être nécessaire de les accepter et de s’authentifier avant le téléchargement. Vérifie également la licence du modèle pour ton usage.

La compatibilité de la conversion et de l’import dépend des versions des outils et du modèle. **Les versions exactes, l’import du modèle quantifié et le moteur utilisé par Ollama restent à confirmer avant publication.** Le fait de créer un modèle dans Ollama ne suffit pas, à lui seul, à démontrer qu’il est exécuté avec MLX.

## Préparer l’environnement

Dans un répertoire de travail, je crée un environnement virtuel :

```bash
uv venv
```

J’utilise `fish` : son script d’activation est différent de celui de Bash ou de Zsh.

```fish
source .venv/bin/activate.fish
```

J’installe ensuite le client Hugging Face et les outils MLX pour les modèles multimodaux :

```bash
uv pip install huggingface_hub mlx-vlm
```

## Télécharger le modèle

Je télécharge les fichiers du modèle dans un répertoire local. Cette étape utilise le réseau et peut prendre du temps selon la taille du modèle et la connexion.

```bash
hf download google/gemma-4-12B-it --local-dir ./gemma-4-12B-it
```

Si le téléchargement échoue, commence par vérifier l’identifiant du dépôt et tes droits d’accès sur Hugging Face avant de relancer la commande.

## Convertir le modèle en MLX

Je commence par produire une version non quantifiée. Le paramètre `--dtype bfloat16` fixe explicitement le type de sortie : le nom du répertoire ne suffit pas à le garantir.

```bash
mlx_vlm.convert --hf-path ./gemma-4-12B-it --mlx-path ./gemma-4-12B-it-mlx-bf16 --dtype bfloat16
```

Cette étape conserve les fichiers téléchargés et crée un nouveau répertoire. Ne supprime pas les fichiers intermédiaires avant d’avoir vérifié que la suite fonctionne.

## Quantifier en 4 bits

Je repars de la version MLX pour créer une version quantifiée avec des groupes de 64 :

```bash
mlx_vlm.convert --hf-path ./gemma-4-12B-it-mlx-bf16 --mlx-path ./gemma-4-12B-it-mlx-4bit --quantize --q-bits 4 --q-group-size 64
```

La quantification cherche à réduire la taille des poids, avec un compromis possible sur la qualité des réponses. Le choix de 4 bits et de groupes de 64 correspond à cet essai, pas à une garantie que ce réglage soit le meilleur pour tous les modèles ou toutes les machines.

## Tester la version quantifiée avec MLX

Avant de passer à Ollama, je teste la génération directement avec `mlx-vlm` :

```bash
mlx_vlm.generate --model ./gemma-4-12B-it-mlx-4bit --prompt "Explain unified memory in one sentence." --max-tokens 128
```

Une réponse à cette question permet de vérifier une génération textuelle simple avec cette version du modèle. Ce test ne valide ni les autres capacités du modèle, ni son import dans Ollama.

## Préparer le modèle pour Ollama

Dans le même répertoire de travail, je prépare un fichier nommé `Modelfile` qui pointe vers le répertoire quantifié et définit les paramètres souhaités :

```modelfile
FROM ./gemma-4-12B-it-mlx-4bit

PARAMETER num_ctx 262144
PARAMETER temperature 1.0
PARAMETER top_p 0.95
PARAMETER top_k 64

SYSTEM """
You are a versatile assistant for everyday questions, programming, and infrastructure.
Respond in French by default, unless the user requests another language.
Be clear, direct, and concise, while providing enough detail to answer the question.
For technical questions, give practical steps or examples when useful.
Do not invent facts, configuration details, commands, or results. State uncertainty and ask for missing information when necessary.
For potentially destructive operations, explain the risks and suggest a safer approach or verification first.
Keep code, commands, identifiers, and code comments in English unless the user asks otherwise.
"""
```

Le message système décrit le comportement que je souhaite, notamment des réponses en français par défaut. Ce sont des instructions, pas une garantie que le modèle les respectera à chaque réponse.

Le `num_ctx` demandé ici est élevé. Sa prise en charge effective dépend du modèle et du moteur, et un contexte important peut augmenter fortement la consommation mémoire. Adapte cette valeur à ta machine et à ton usage plutôt que de la considérer comme un réglage universel.

Je demande ensuite à Ollama de créer le modèle à partir du fichier :

```bash
ollama create gemma-4-12B-it-mlx-4bit -f Modelfile
```

Puis je vérifie les informations enregistrées et le `Modelfile` associé :

```bash
ollama show gemma-4-12B-it-mlx-4bit
ollama show --modelfile gemma-4-12B-it-mlx-4bit
```

Enfin, je lance une conversation pour vérifier la génération côté Ollama :

```bash
ollama run gemma-4-12B-it-mlx-4bit
```

Ces commandes permettent de contrôler la création, la configuration et une génération, mais pas de conclure à elles seules quel moteur exécute le modèle. Ce dernier point demande une vérification complémentaire avec la version d’Ollama utilisée.

## Utiliser le modèle depuis Open WebUI

Dans mon installation, Open WebUI tourne sur le serveur personnel et se connecte à Ollama sur le MacBook. Une fois le modèle créé et testé localement, l’étape suivante est de le sélectionner dans Open WebUI et d’y lancer une requête. Le détail de cette connexion dépend de l’installation ; je ne le reproduis pas ici.

## Pour finir

Ce qui m’intéresse dans cette approche, c’est de garder la main sur le modèle, sa quantification et ses paramètres, tout en l’intégrant à mon installation existante. Pas besoin de changer d’interface pour expérimenter avec un modèle personnalisé.

À toi d’adapter la quantification et la taille du contexte à ta machine et à tes usages. Le bon réglage est celui qui te donne des réponses utiles sans mettre ton MacBook à genoux.

**Ka-chow** 🚀
