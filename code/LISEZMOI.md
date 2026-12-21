<!-- SPDX-FileCopyrightText: 2026 noesya -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Code — fiche pédagogique

Ce cadre équipe [OpenCode Desktop](https://opencode.ai/download), l'app de bureau d'OpenCode, d'un agent de code qui connaît les règles de l'art du Web public français. Il travaille **en local d'abord** ; pour les gros chantiers, il peut repartir sur **Scaleway**, un cloud souverain européen. Vos données ne quittent la machine que si vous le décidez.

## Ce que fait Aronde pour ce cadre

1. **Règles métier** — NIG, RGAA, RGESN, Opquast, OWASP sont déposées dans `~/.config/opencode/aronde/rules/`. Vous pouvez les relire, les adapter à votre métier : ce sont des fichiers Markdown, à vous.
2. **Clé « instructions »** — `opencode.json` reçoit le chemin de ces règles : OpenCode les charge comme consignes à chaque session. Votre fichier n'est pas écrasé : il est **sauvegardé** puis **fusionné**, vos réglages et l'ordre de vos clés sont conservés.
3. **Scaleway déclaré** — le fournisseur souverain est ajouté à `opencode.json` (compatible OpenAI), avec six modèles au choix (voir plus bas). La clé n'apparaît pas dans le fichier : seule une référence à la variable `SCW_SECRET_KEY` y figure.
4. **Clé Scaleway au trousseau** — votre clé d'API Scaleway vit dans le trousseau du système (service « aronde », compte « scaleway »), jamais dans un fichier ni dans l'historique du shell.
5. **Clé transmise à OpenCode** (macOS) — une ligne ajoutée à la fin de `~/.zshenv` relit la clé dans le trousseau à chaque démarrage : OpenCode la trouve dans `SCW_SECRET_KEY`. La clé elle-même n'est jamais écrite dans ce fichier. Sous Windows et Linux, ce point reste à faire à la main : définissez la variable d'environnement `SCW_SECRET_KEY` avec votre clé.

Ouvrez ensuite OpenCode avec le bouton « Ouvrir OpenCode » d'Aronde (s'il était déjà ouvert, quittez-le puis rouvrez-le) : les règles sont chargées, Scaleway est déclaré.

## Modèles Scaleway

Choisissez le modèle dans le sélecteur de modèles d'OpenCode. Tous sont servis par Scaleway en France, savent piloter les outils de l'agent (lire, modifier, lancer des commandes) et sont publiés en poids ouverts.

| Modèle | Pour quoi | Contexte / sortie |
|---|---|---|
| Qwen 3.6 35B A3B | **par défaut** : sobre et rapide (3 milliards de paramètres actifs sur 35), recommandé par Scaleway pour le code | 256k / 32k |
| Qwen 3.8 27B | petit modèle récent (août 2026), solide en raisonnement | 256k / 32k |
| Mistral Medium 3.5 | modèle **européen** (Mistral AI), quand l'origine du modèle compte | 180k / 16k |
| DeepSeek V4.1 Flash | longs chantiers à coût réduit | 256k / 32k |
| GLM 5.3 | chantiers lourds et longs : le plus fort en code à sa sortie | 256k / 24k |
| Qwen 3.5 397B A17B | très gros modèle, pour les problèmes les plus difficiles | 250k / 16k |

Commencez par le plus petit qui suffit, conformément au RGESN : un modèle plus gros consomme plus et répond plus lentement. Qwen, DeepSeek et GLM sont développés en Chine, Mistral en France ; dans tous les cas, l'hébergement et les données restent chez Scaleway. Liste établie d'après le [catalogue Scaleway](https://www.scaleway.com/en/docs/generative-apis/reference-content/supported-models/) en décembre 2026 ; les modèles retirés par Scaleway seront remplacés ici.

## Usage raisonné : la grille des trois demandes

| | Question | Retouche | Chantier |
|---|---|---|---|
| Ce que ça touche | rien | un fichier | tout le dépôt |
| Outils de l'agent | lecture seule | lecture + retouche | tous |
| Où ça tourne | local | local | Scaleway |
| Temps | secondes | une à deux minutes | quelques minutes |

Les petites demandes redirigent vers le niveau supérieur quand elles débordent. Rester au plus petit niveau est la règle, la sobriété est la vertu.

## Les cinq règles, en une ligne

- **NIG** : servir l'usage, réutiliser, rester sobre et transparent.
- **RGAA** : accessible au clavier, au lecteur d'écran, au contraste.
- **RGESN** : chaque octet compte, mesurer avant et après.
- **Opquast** : utile au visiteur, contact et contenus à jour.
- **OWASP** : refuser par défaut, échapper en sortie, secrets au trousseau.

## Vérifier, revenir en arrière

- Dans Aronde, l'état du métier s'affiche sur sa carte ; « Vérifier à nouveau » le recalcule.
- Relancer « Installer » ne refait rien de ce qui est déjà en place : seul ce qui manque est fait.
- Toute sauvegarde est un voisin du fichier modifié, suffixé `.aronde-<horodatage>`. Le journal de chaque action est dans `~/.aronde/journal/`.
- Pour retirer le cadre : supprimez `~/.config/opencode/aronde/`, la clé « instructions » et le fournisseur « scaleway » de `opencode.json`, et la clé du trousseau (`security delete-generic-password -s aronde -a scaleway`).

## Licences

Code du moteur : EUPL-1.2. Contenus pédagogiques : CC BY-SA 4.0.
