<!-- SPDX-FileCopyrightText: 2026 noesya -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Stratégie — fiche pédagogique

Ce cadre crée, dans votre AnythingLLM **local**, un espace de travail « Stratégie — Aronde » muni d'une consigne et de quatre documents de méthode. Rien ne sort de votre machine : documents, index vectoriel, réponses — tout reste chez vous.

## Ce que fait Aronde pour ce cadre

1. **Clé de l'API locale** — conservée dans le trousseau du système (jamais dans un fichier, jamais affichée). Créez-la d'abord dans l'application : Réglages → Clé d'API développeur.
2. **Espace de travail** — « Stratégie — Aronde » est créé par l'API locale ; s'il existe déjà, rien ne sera refait.
3. **Consigne** — elle fixe la posture de l'assistant : partir d'une question claire, distinguer faits/hypothèses/opinions, proposer des options contradictoires, formuler des étapes datables, dire quand il ne sait pas.
4. **Quatre méthodes en documents** — cadrer le besoin, signaux faibles et veille, scénarios et options, feuille de route. Elles sont téléversées et indexées localement : l'assistant s'y réfère plutôt qu'à sa mémoire générale. À vous de les adapter (fichiers Markdown dans le dossier du cadre, puis « Installer » dans Aronde : seules les méthodes modifiées seront retéléversées après suppression de l'ancienne version dans l'application).

## Bien poser les questions

L'assistant vaut ce que la question vaut. Exemples de départ :

- « Aidez-moi à cadrer : je veux décider avant mars si nous ouvrons une offre de conseil. Qui sont les parties prenantes, quelles contraintes ai-je oubliées ? »
- « Voici trois signaux que je surveille — lequel est du bruit, lequel est une tendance ? Comment recouper ? »
- « Construisez les trois scénarios pour 2028 et teste mon option préférée contre le scénario de rupture. »
- « Transformez cette décision en feuille de route : jalons, responsables, indicateurs, revue trimestrielle. »

## Vie privée, sobriété

- Local d'abord : ce cadre n'a pas besoin de cloud. Si votre instance AnythingLLM utilise un modèle distant, choisissez-le en connaissance de cause (modèle local pour les données sensibles).
- Le premier échange est lent : c'est l'indexation des documents.

## Vérifier, revenir en arrière

- Dans Aronde, l'état du métier s'affiche sur sa carte ; « Vérifier à nouveau » le recalcule.
- Relancer « Installer » ne refait rien de ce qui est déjà en place : seul ce qui manque est fait.
- Journal des actions : `~/.aronde/journal/`.
- Pour retirer le cadre : supprimez l'espace dans AnythingLLM, la clé d'API du trousseau (`security delete-generic-password -s aronde -a anythingllm` sur macOS) et les documents dans l'application.

## Licences

Code du moteur : EUPL-1.2. Contenus pédagogiques : CC BY-SA 4.0.
