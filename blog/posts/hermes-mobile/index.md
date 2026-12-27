---
title: "Piloter Hermes Agent depuis son téléphone"
date: 2026-12-27 22:36:00 Europe/Paris
description: "Connecter l'application Hermes Agent sur iPhone au Webapp de son Mac via le réseau local ou WireGuard."
slug: hermes-mobile
type: post
tags: exploration,outils,hermes,macos,homelab
---

J'utilise Hermes Agent sur mon MacBook, surtout en CLI ou dans l'app desktop. Quand je suis loin du Mac, j'aimerais pouvoir lui poser une question ou lui confier une petite tâche depuis l'iPhone. Pour ça, j'utilise l'[application Hermes Agent pour iPhone](https://hermesagent.com/mobile) pour communiquer avec le Webapp lancé sur mon Mac.

À la maison, l'iPhone le rejoint par l'adresse LAN. À distance, je passe d'abord par WireGuard. Pas de reverse proxy ni d'exposition publique : le tunnel me ramène sur mon réseau.

## Activer l'accès réseau

Par défaut, le Webapp écoute uniquement sur `localhost`. Pour le joindre depuis le téléphone, active-le et fais-le écouter sur les interfaces réseau avec la CLI Hermes :

```bash
hermes config set webapp.enabled true
hermes config set webapp.host 0.0.0.0
hermes config set webapp.port 9120
```

`webapp.enabled` active le serveur et `webapp.port` choisit le port TCP (9120 par défaut). `webapp.host` détermine l'adresse d'écoute : `0.0.0.0` écoute sur toutes les interfaces, mais ce n'est pas l'adresse de connexion à saisir dans l'app. Dans ma configuration, je renseigne plutôt l'adresse LAN du Mac pour que le Webapp écoute uniquement sur cette interface. Choisis selon les interfaces depuis lesquelles tu veux y accéder, puis limite l'accès avec ton pare-feu. Ne redirige pas le port `9120` depuis Internet.

L'adresse à utiliser dans l'app Hermes Agent est l'adresse LAN réelle du Mac, par exemple celle renvoyée par `ipconfig getifaddr en0` si le Wi-Fi utilise `en0` : `http://<ip-locale-du-mac>:9120`.

## Ajouter une authentification

Le Webapp donne accès à tes sessions et aux outils de l'agent. Garde donc l'authentification activée, même si l'accès distant passe par WireGuard. Génère d'abord le secret :

```bash
openssl rand -hex 32
```

Ajoute ces valeurs dans `~/.hermes/.env`, en remplaçant les placeholders. Colle le résultat de la commande comme valeur de `HERMES_DASHBOARD_BASIC_AUTH_SECRET` :

```dotenv
HERMES_DASHBOARD_BASIC_AUTH_USERNAME=<nom-utilisateur>
HERMES_DASHBOARD_BASIC_AUTH_PASSWORD=<mot-de-passe>
HERMES_DASHBOARD_BASIC_AUTH_SECRET=<secret-genere>
```

Protège le fichier pour que seul ton compte puisse le lire :

```bash
chmod 600 ~/.hermes/.env
```

Ces variables sont lues par le gateway au démarrage. Le Webapp demande alors le nom d'utilisateur et le mot de passe à la connexion.

## Redémarrer et se connecter

Redémarre le gateway pour appliquer la configuration, puis vérifie que le Webapp est démarré :

```bash
hermes gateway restart
hermes webapp --status
```

Sur le Wi-Fi de la maison, connecte l'app Hermes Agent sur l'iPhone à `http://<ip-locale-du-mac>:9120`. À l'extérieur, active WireGuard puis utilise la même adresse privée, à condition que le tunnel route bien vers le Mac ou le réseau domestique.

Le Webapp reste en HTTP. WireGuard chiffre le trafic jusqu'au point où le tunnel se termine. Si le tunnel s'arrête sur le routeur, la liaison entre le routeur et le Mac reste en HTTP sur le réseau local. Ne publie pas le port `9120` sur Internet et garde l'authentification activée : HTTP ne chiffre pas les identifiants en dehors du tunnel.

Pour une question ou une petite tâche, le téléphone fait l'affaire. Le terminal et la navigation de fichiers attendront le retour au Mac.

C'est le compromis qui me convient : Hermes reste accessible quand j'en ai besoin, sans transformer son Webapp en service public.

**Ka-chow** 🚀
