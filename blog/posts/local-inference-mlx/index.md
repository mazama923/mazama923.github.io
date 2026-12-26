---
title: "Inférence locale multimodale sur Apple Silicon avec vllm-mlx et llama-swap"
date: 2026-12-26 14:30:00 Europe/Paris
description: "Comment j'ai fait tourner cinq modèles IA sur un MacBook Pro M2 Max de 32 Go grâce à llama-swap : ce qui marche, ce qui swappe, et la magie du chargement automatique."
slug: local-inference-mlx
type: post
tags: mlx,inference,macos,ai,homelab
---

J'ai récemment quitté [Open WebUI](https://openwebui.com) pour [Hermes Agent](https://nousresearch.com).

Cette migration n'est pas anodine. Mes besoins ont dépassé le simple chat : j'avais besoin d'un outil capable de piloter mon ordinateur, de modifier en direct mes serveurs, et de disposer d'une véritable mémoire avec un apprentissage continu. Open WebUI faisait très bien son travail pour l'interface, mais il ne pouvait pas aller jusqu'à cette étape suivante.

Mon infrastructure domestique est particulière. La seule machine assez puissante pour faire tourner un modèle d'IA, c'est mon MacBook Pro M2 Max. J'ai donc hébergé Ollama dessus, l'ai exposé à Open WebUI, puis à Hermes par la suite. Mais Ollama n'offrait pas tout ce dont j'avais besoin.

J'ai migré Ollama vers `llama-swap` et `vllm-mlx`. Je voulais la sécurité d'une API avec clé d'authentification, le basculement automatique des modèles selon mes besoins (chat, vision, audio), et surtout profiter pleinement de la puce Apple Silicon avec les outils MLX natifs.

Dans cet article, je ne vais pas vous expliquer comment installer Hermes Agent sur ma machine. Une simple ligne de commande et c'est réglé. Je vais plutôt vous montrer comment configurer `llama-swap` pour faire cohabiter plusieurs alias (chat, vision, audio, image) sur une seule machine, en partageant intelligemment les ressources limitées du MacBook.

## ~/ml-inference : le QG des modèles

J'ai tout centralisé dans `~/ml-inference`. C'est le répertoire racine où chaque outil vit dans son propre sous-répertoire, avec son propre environnement Python. Voici ce qu'il contient :

```
~/ml-inference/
├── .venv/              # Environnement Python unique (uv, Python 3.14)
├── llama-swap-config.yaml  # Configuration de l'orchestrateur
├── mflux_openai_server.py  # Serveur API pour FLUX.1-schnell
├── logs/                 # Journaux des serveurs
└── upgrade.sh            # Script de mise à jour des packages
```

### Le `.venv` : un environnement basé sur Hermes Agent

Le répertoire `.venv` est créé avec [`uv`](https://github.com/astral-sh/uv), le gestionnaire de paquets Python ultra-rapide. Sa particularité ? Il est basé sur l'interpréteur Python fourni par Hermes Agent lui-même (Python 3.14), et non sur un Python système.

Chaque outil principal (`vllm-mlx`, `mlx-audio`, `mflux`) est installé dans ce même `.venv`. Le script `upgrade.sh` ne fait qu'une chose :

```bash
uv pip install --python ~/ml-inference/.venv/bin/python -U vllm-mlx mlx-audio mflux
pkill -f llama-swap
```

Un seul script pour tout mettre à jour et redémarrer. Simple et efficace.

### Les modèles : stockage dans le cache Hugging Face

Tous les modèles résident dans le cache Hugging Face (`~/.cache/huggingface/hub/`). C'est là que les outils téléchargent automatiquement les poids des modèles à la première utilisation. Ce cache contient **12 dépôts** pour un total de **32 Go**, stockés dans `blobs/` (les fichiers binaires réels).

`mlx-audio` et `vllm-mlx` résolvent les noms de modèles (ex. `mlx-community/Kokoro-82M-bf16`) via `huggingface_hub.snapshot_download()`, qui télécharge automatiquement les fichiers dans le cache. Plus besoin de dossier `models/` séparé.

### Comment les modèles sont téléchargés

Les modèles sont téléchargés via la bibliothèque [`huggingface_hub`](https://github.com/huggingface/huggingface_hub), installée dans le `.venv`.

**Téléchargement automatique** : quand `vllm-mlx` ou `mlx-audio` voit un nom de modèle (ex. `unsloth/Qwen3.6-35B-A3B-UD-MLX-3bit`), il appelle `huggingface_hub.snapshot_download()` pour récupérer tous les fichiers du dépôt dans le cache. C'est transparent : vous n'avez rien à faire.

**Téléchargement manuel** : pour forcer un re-téléchargement ou précharger un modèle, j'utilise la CLI :

```bash
huggingface-cli download mlx-community/Kokoro-82M-bf16
```

Sans option `--local-dir`, les fichiers vont uniquement dans le cache Hugging Face. Avec `--local-dir`, une copie est faite dans le répertoire spécifié (utile pour les sauvegardes).

J'ai 5 modèles actifs (Qwen3.6-35B, Qwen3-VL-8B, Whisper large-v3-turbo, Kokoro-82M, FLUX.1-schnell) et quelques anciennes versions de test. Le cache grossit au fur et à mesure que j'expérimente — c'est pour ça que je surveille son espace.

## Cinq alias, un seul moteur à la fois

Pour partager les cinq alias entre mes deux instances Hermes (celle sur le Mac et celle sur l'LXC Proxmox), `llama-swap` gère le basculement automatique.

| Alias | Moteur | Modèle | TTL | Concurrency |
|---|---|---|---:|---:|
| `agent-main` | vllm-mlx | `unsloth/Qwen3.6-35B-A3B-UD-MLX-3bit` | 180 s | 1 |
| `agent-vision` | vllm-mlx | `mlx-community/Qwen3-VL-8B-Instruct-4bit` | 60 s | 2 |
| `agent-image` | mflux | FLUX.1-schnell Q4 | 60 s | 1 |
| `agent-stt` | mlx-audio | Whisper large-v3-turbo | 60 s | 1 |
| `agent-tts` | mlx-audio | Kokoro-82M-bf16 | 60 s | 1 |

Le TTL (Time To Live) définit combien de secondes le modèle reste en mémoire après la dernière requête. Au-delà, il est déchargé proprement.

## Installation et démarrage de llama-swap

### Installation via Homebrew

`llama-swap` est installé via Homebrew, depuis un tap communautaire :

```bash
brew install mostlygeek/llama-swap/llama-swap
```

Le binaire se trouve à `/opt/homebrew/bin/llama-swap`.

### Le LaunchAgent : `com.mazama.llama-swap.plist`

Pour que `llama-swap` se lance automatiquement à l'ouverture de session, j'utilise un LaunchAgent macOS. Le fichier `~/Library/LaunchAgents/com.mazama.llama-swap.plist` contient :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.mazama.llama-swap</string>
    <key>ProgramArguments</key>
    <array>
        <string>/opt/homebrew/bin/llama-swap</string>
        <string>--config</string>
        <string>/Users/mazama/ml-inference/llama-swap-config.yaml</string>
        <string>--listen</string>
        <string>ip-lan:8080</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

Deux clés importantes :
- **`RunAtLoad`** : lance le processus dès l'ouverture de session.
- **`KeepAlive`** : redémarre automatiquement le processus s'il se plante.

Le proxy écoute sur **`ip-lan:8080`** (adresse LAN de mon Mac, à adapter selon votre réseau). C'est cette adresse que mes deux instances Hermes (locale et LXC) pointent.

### Le fichier de configuration

Le cœur du système, c'est `~/ml-inference/llama-swap-config.yaml`. Voici sa structure complète :

```yaml
healthCheckTimeout: 300
apiKeys:
- <api-key>

models:
  agent-main:
    useModelName: unsloth/Qwen3.6-35B-A3B-UD-MLX-3bit
    cmd: nice -n 15 /Users/mazama/ml-inference/.venv/bin/vllm-mlx serve unsloth/Qwen3.6-35B-A3B-UD-MLX-3bit \
      --host 127.0.0.1 --port ${PORT} \
      --continuous-batching --prefill-step-size 256 \
      --max-num-seqs 1 --enable-auto-tool-choice \
      --tool-call-parser qwen3.5 --reasoning-parser qwen3 \
      --use-paged-cache --cache-memory-percent 0.06 \
      --mllm-prefill-step-size 256 \
      --max-request-tokens 8192 --max-tokens 4096
    filters:
      setParams:
        temperature: 0.6
        top_p: 0.95
        top_k: 20
    ttl: 180
    concurrencyLimit: 1

  agent-vision:
    useModelName: mlx-community/Qwen3-VL-8B-Instruct-4bit
    cmd: nice -n 15 /Users/mazama/ml-inference/.venv/bin/vllm-mlx serve mlx-community/Qwen3-VL-8B-Instruct-4bit \
      --host 127.0.0.1 --port ${PORT} \
      --continuous-batching --use-paged-cache \
      --cache-memory-percent 0.15 \
      --prefill-step-size 256 --mllm-prefill-step-size 256 \
      --max-num-seqs 2 --max-request-tokens 16384 \
      --max-tokens 4096
    ttl: 60
    concurrencyLimit: 2

  agent-stt:
    useModelName: mlx-community/whisper-large-v3-turbo
    cmd: nice -n 15 /Users/mazama/ml-inference/.venv/bin/python -m mlx_audio.server \
      --host 127.0.0.1 --port ${PORT} \
      --log-dir /Users/mazama/ml-inference/logs
    ttl: 60
    checkEndpoint: /v1/models
    concurrencyLimit: 1

  agent-tts:
    useModelName: mlx-community/Kokoro-82M-bf16
    cmd: nice -n 15 /Users/mazama/ml-inference/.venv/bin/python -m mlx_audio.server \
      --host 127.0.0.1 --port ${PORT} \
      --log-dir /Users/mazama/ml-inference/logs
    ttl: 60
    checkEndpoint: /v1/models
    concurrencyLimit: 1

  agent-image:
    cmd: nice -n 15 /Users/mazama/ml-inference/.venv/bin/python \
      /Users/mazama/ml-inference/mflux_openai_server.py \
      --port ${PORT}
    checkEndpoint: /health
    ttl: 60
    concurrencyLimit: 1

routing:
  router:
    use: group
    settings:
      groups:
        heavy:
          swap: true
          exclusive: true
          members:
            - agent-main
            - agent-vision
            - agent-image
        small:
          swap: false
          exclusive: false
          members:
            - agent-stt
            - agent-tts
```

Quatre points clés dans cette configuration :

1. **`nice -n 15`** : chaque modèle démarre avec une priorité réduite pour ne pas étouffer le système.
2. **`cache-memory-percent`** : fraction de la RAM unifiée allouée au cache MLX. 0.06 (6 %) pour le 35B, 0.15 (15 %) pour le 8B vision.
3. **`checkEndpoint`** : `llama-swap` interroge cette URL pour savoir si un modèle est prêt avant de router une requête.
4. **`concurrencyLimit`** : le nombre maximal de requêtes simultanées. Le 35B est limité à 1, le vision à 2.

## La magie de llama-swap : le chargement automatique

Le groupe **`heavy`** (défini dans la section précédente) est strict : **un seul membre à la fois** (`exclusive: true`). Si vous parlez au chat (`agent-main`), les modèles de vision et d'image sont déchargés. Dès que vous arrêtez de parler pendant 3 minutes (le TTL de 180 s), le modèle se décharge proprement pour libérer de la place.

Le groupe **`small`** est flexible : `agent-stt` et `agent-tts` peuvent coexister. La transcription vocale et la synthèse vocale étant très légères (quelques centaines de Mo), elles n'entrent jamais en conflit.

C'est cette gestion automatique qui fait la différence. Avant, charger un modèle en signifiait décharger un autre manuellement. Aujourd'hui, c'est le système qui gère le flux.

## Chat et Vision : les réglages du 35B

Pour le modèle principal (`unsloth/Qwen3.6-35B-A3B-UD-MLX-3bit`), j'utilise ces options avec `vllm-mlx` pour optimiser la mémoire :

```text
--continuous-batching
--use-paged-cache
--cache-memory-percent 0.06
--prefill-step-size 256
--mllm-prefill-step-size 256
--max-num-seqs 1
--max-tokens 4096
--max-request-tokens 8192
--enable-auto-tool-choice
--tool-call-parser qwen3.5
--reasoning-parser qwen3
```

Quelques explications :

- **`--cache-memory-percent 0.06`** : 6 % des 32 Go (= ~1,9 Go) réservés au cache KV. C'est peu, mais suffisant pour un usage mono-utilisateur.
- **`--max-request-tokens 8192`** : un plafond pour les réponses générées, pas la limite de contexte. Au-delà, le modèle s'arrête proprement.
- **`--enable-auto-tool-choice`** : active la détection automatique des outils dans les réponses.
- **`--tool-call-parser qwen3.5`** et **`--reasoning-parser qwen3`** : parsers spécifiques à la famille Qwen.

Côté configuration Hermes, voici où j'en suis :

| Paramètre | Valeur | Pourquoi |
|---|---|---|
| Contexte | **65 536** tokens | Assez large pour les conversations longues sans gaspiller la RAM |
| Raisonnement | `none` | Évite les surcoûts inutiles de calcul |
| Vision | Alias dédié | Cache mémoire à 0.15, `max-request-tokens` à 16384 |

En pratique, le chat met environ **15 secondes** à se réveiller après un déchargement complet. C'est long, mais c'est le prix à payer pour faire tourner un 35B paramètre sur 32 Go de RAM unifiée.

## Génération d'images : mflux

Pour les images, j'utilise un wrapper Python personnalisé (`mflux_openai_server.py`) qui écoute en local et implémente l'API OpenAI `images/generations`. Il charge `FLUX.1-schnell` à la demande.

Le serveur est une application FastAPI qui :

1. Vérifie la disponibilité du pipeline via `/health`.
2. Charge le modèle MLX au premier appel (avec un lock threading pour éviter les conflits).
3. Génère l'image en **4 étapes** (`num_inference_steps=4`), en 512×512.
4. Retourne le résultat en base64 + des métriques de performance.

```python
# Configuration mémoire dans mflux_openai_server.py
mx.set_cache_limit(256 * 1024**2)      # 256 Mo de cache MLX
mx.set_memory_limit(11_500_000_000)     # ~11,5 Go de RAM max
```

- **Résultat** : PNG 512×512 en 4 étapes.
- **Performance** : environ **15 à 17 secondes** à froid (modèle déchargé).
- **Mémoire** : le pic monte vers **11,8 Go** côté MLX.

Le plugin Hermes `local-ml` récupère le résultat et le stocke pour que le client (mon iPhone ou mon PC) puisse l'afficher, même si le fichier reste physiquement sur le Mac.

## Audio : Whisper et Kokoro

Pour la voix, j'utilise `mlx-audio` avec deux serveurs :

### Speech-to-Text (STT)

Whisper `large-v3-turbo` via l'alias `agent-stt`. Le serveur `mlx_audio.server` écoute en local et transcrit l'audio entrant en texte.

### Text-to-Speech (TTS)

Kokoro `82M-bf16` via l'alias `agent-tts`. Le même serveur `mlx_audio.server` gère la synthèse vocale en mode TTS.

J'ai testé la chaîne complète : le Mac écoute (Whisper), pense (Qwen), et répond (Kokoro). Le résultat est correct, mais attention : charger Whisper *après* le chat a fait exploser l'utilisation du swap (de 345 Mo à 2,5 Go). La leçon ? L'audio lourd, c'est mieux quand le chat est déchargé.

## Réseau et sécurité

Tout ceci tourne en local, sur mon réseau privé.

- **Accès** : le proxy `llama-swap` est accessible sur le LAN du Mac à `ip-lan:8080` (à adapter selon votre réseau).
- **Sécurité** : aucun port n'est ouvert sur Internet. Les jetons API restent confidentiels. Pour l'utilisation en dehors de chez moi, j'utilise un tunnel Wireguard vers mon LAN.
- **Authentification** : la clé API `llama-swap` est configurée dans le fichier YAML. Chaque requête doit la fournir dans l'en-tête `Authorization: Bearer <clé>`.
- **Clients** : mon iPhone et mes autres machines parlent au gateway local. Rien ne sort du réseau privé, sauf via le tunnel Wireguard.

## Conclusion

C'est un système qui marche, mais qui demande de la discipline. 32 Go, c'est peu pour du LLM. Mais avec `llama-swap` pour gérer le déchargement automatique et le chargement à la demande, on obtient une machine polyvalente capable de discuter, voir, générer des images et parler.

Le swap est là, il est visible dans les métriques, mais tant que la machine ne rame pas, c'est un compromis acceptable. Et puis, avoir son propre assistant IA qui tourne sur son propre matériel, qui comprend vos outils, qui se souvient de vos conversations, ça vaut bien quelques secondes de chargement.

La clé du succès ? Ne pas tout charger en même temps. Laissez `llama-swap` faire son travail, et la machine vous remerciera.

**Ka-chow** 🚀
