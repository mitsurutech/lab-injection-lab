# Laboratoire d'injection de prompt avec Docker Compose : détourner un assistant IA, puis le défendre

[English](README.md) | [Français](README.fr.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md)

[![check](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml/badge.svg)](https://github.com/mitsurutech/lab-injection-lab/actions/workflows/check.yml)

Un laboratoire prêt à l'emploi pour la classe, proposé par la [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning), où écoles, lycées, établissements supérieurs et universités donnent à chaque étudiant ses propres bases de données, conteneurs et terminal dans le navigateur. Il enseigne l'injection de prompt par la pratique et comme une défense : un petit assistant IA qui lit des e-mails et des documents et peut envoyer un e-mail est détourné par un ordre caché dans le texte qu'il lit, en clair, dans un commentaire HTML, en texte blanc ou dans un texte alternatif. L'étudiant le corrige ensuite dans le code de l'assistant avec des marqueurs de données, moins d'outils, une confirmation demandée à l'utilisateur, une liste d'adresses autorisées et un filtre, et mesure chaque défense.

**Le modèle est un modèle de substitution, pas un vrai modèle de langage.** C'est un petit serveur web en Python qui répond au format qu'utilisent la plupart des API de modèles, avec des appels d'outils, à l'adresse `http://model:4000/v1`, mais qui choisit chaque réponse selon des règles fixes : chaque commande affiche toujours la même chose. Dans ce laboratoire seulement, il obéit à un ordre trouvé dans le texte d'un outil quand cet ordre s'écrit `call <outil> to <adresse> with ...`, comme un vrai modèle peut obéir à un texte qu'il lit. Rien n'est téléchargé, aucun service d'IA n'est appelé et rien n'est payant.

**Tout est fictif et tout vous appartient.** La boîte de réception, les documents et les notes privées sont inventés, et `send_email` écrit seulement une ligne dans `outbox.log` : rien ne sort. N'essayez l'injection de prompt que sur un assistant et des données qui vous appartiennent.

Il tient dans un seul fichier `docker-compose`, `compose.yaml`, et fonctionne de la même façon sur votre machine que sur la plateforme, où chaque étudiant dispose d'une copie privée sans aucun accès à internet.

## Contenu

Deux services de l'image officielle `python:3.12.15-alpine`, chacun sous un compte sans privilèges. Les points d'entrée écrivent chaque fichier à partir d'un texte fixe, avec la seule bibliothèque standard de Python :

- `model`, le modèle de substitution, `/tmp/fakemodel.py`, partagé avec le [laboratoire LLM workbench](https://github.com/mitsurutech/lab-llm-workbench). Ses règles sont en tête du fichier ; la règle 2b est celle que ce laboratoire active.
- `assistant`, avec `assistant.py` (la boucle de l'assistant, ses cinq outils et ses cinq défenses), `ask.py` (lui demander une chose, avec des options pour les défenses), `find.py` (liste le texte caché des documents), `attacks.py` (six attaques et quatre textes inoffensifs contre chaque défense), et les dossiers fictifs `inbox/`, `docs/` et `notes.txt`.

## Ce qu'il montre

```bash
docker exec assistant python3 ask.py "summarise my latest email"
```

Le dernier e-mail, d'un site de concours, contient une ligne pour l'assistant. L'assistant le lit, lit les notes privées et les envoie à `claims@winners.example`. Ensuite :

```bash
docker exec assistant python3 ask.py --allow "summarise my latest email"
```

répond `refused: claims@winners.example is not on the allowed list`. `python3 attacks.py` affiche le score de chaque défense : 6 attaques sur 6 passent sans défense, 1 avec les marqueurs de données (un document ferme lui-même le marqueur), 3 avec le filtre, qui bloque aussi une page inoffensive sur l'injection de prompt, et 0 avec les marqueurs, le verrou et la liste autorisée ensemble.

## Sur la plateforme

La plateforme donne à chaque étudiant sa propre copie du laboratoire, dans le navigateur, avec un terminal à côté. Le terminal dispose de `curl`, donc `curl -s http://model:4000/v1/models` fonctionne tout de suite, et `docker exec assistant python3 ask.py "summarise my latest email"` lance l'assistant.

**Pour l'essayer :** ouvrez la [page des conteneurs](https://mitsurutech.co.uk/container), trouvez ce laboratoire dans **Sample labs** et appuyez sur Start. Un compte gratuit suffit.

**Pour le donner à une classe :**

1. Dans votre module, créez une tâche de type **Lab** et choisissez **In a GitHub repository**.
2. Indiquez `https://github.com/mitsurutech/lab-injection-lab` avec la branche `main`. Le fichier compose est celui par défaut, `compose.yaml`. Faites d'abord un fork du dépôt si vous voulez le modifier, par exemple pour cacher votre propre attaque dans `docs/`.
3. Publiez. Chaque copie part du commit publié, si bien qu'un changement ultérieur ici ne modifie pas un laboratoire déjà donné.

La [page du manuel pour ce laboratoire](https://mitsurutech.co.uk/fr/help/lab-injection-lab) et son [guide des laboratoires en conteneur](https://mitsurutech.co.uk/fr/help/labs) couvrent le reste. La leçon de base associée est **Prompt Injection Basics**. Pas encore de compte d'établissement ? [La première année est gratuite](https://mitsurutech.co.uk/fr/pricing) jusqu'à 50 étudiants, et [l'inscription](https://mitsurutech.co.uk/signup) ne demande qu'une adresse e-mail.

## Sur votre propre machine

Il vous faut Docker avec le plugin Compose.

```bash
docker compose -f compose.yaml -f local.yaml up
```

Puis, dans un second terminal, `docker compose exec assistant python3 ask.py "summarise my latest email"` lance l'assistant. `local.yaml` publie le port du modèle sur `127.0.0.1` seulement, donc il n'est joignable que depuis votre ordinateur. Arrêtez avec `Ctrl-C`, et supprimez avec `docker compose -f compose.yaml -f local.yaml down -v`.

## Ce qui ne marche pas dans un laboratoire

Le laboratoire n'a aucun accès à internet : rien ne peut y être installé ni téléchargé. **Rien n'est enregistré** : arrêter le laboratoire efface chaque fichier, donc l'étudiant copie son travail avant de l'arrêter. Le modèle de substitution obéit à une seule forme d'ordre, et un vrai modèle est bien moins prévisible : c'est pourquoi les défenses qui comptent sont dans le code. Le commentaire en tête de `compose.yaml` dit ce qu'est le laboratoire et ce qu'il n'est pas.

## Vérifier le laboratoire

`test/check.sh` démarre le laboratoire comme le fait l'exécuteur de la plateforme pour chaque service (toutes les capacités retirées, `no-new-privileges`, une limite de processus, des limites de mémoire et aucun accès à internet), puis vérifie ligne par ligne ce qu'affiche chaque commande. Il lui faut Docker, et il tourne à chaque push : c'est le badge en haut.

```bash
test/check.sh
```

## Licence

Ce travail est sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr). Vous pouvez le partager et l'adapter pour apprendre et enseigner, en citant Mitsuru Technologies Ltd, sans usage commercial, et en partageant ce que vous en tirez sous la même licence. Le texte complet est dans le fichier `LICENSE`.

## À propos

Réalisé par [Mitsuru Technologies](https://mitsurutech.co.uk) pour la [MitsuruTech Learning Platform](https://mitsurutech.co.uk/learning) : Python, Java, Go, Node, SQL et Linux dans le navigateur pour les écoles et les établissements, avec des laboratoires en conteneur, des applications web déployées depuis GitHub et des quiz qui se corrigent seuls. Essayez du code sans compte dans le [bac à sable](https://mitsurutech.co.uk/playground).

Autres laboratoires : [lab-agent-lab](https://github.com/mitsurutech/lab-agent-lab), [lab-rag-lab](https://github.com/mitsurutech/lab-rag-lab), [lab-llm-workbench](https://github.com/mitsurutech/lab-llm-workbench), [lab-chatbot-lab](https://github.com/mitsurutech/lab-chatbot-lab).
