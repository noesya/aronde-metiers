<!-- SPDX-FileCopyrightText: 2026 noesya -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# Aronde — métiers

Le savoir-faire métier d'[Aronde](https://github.com/noesya/aronde) : un dossier par métier (consigne, méthodes, règles, fiche pédagogique), et les recettes qui installent et règlent les outils d'IA correspondants.

Aronde télécharge ce dépôt au premier lancement dans `~/.aronde/metiers`, puis vérifie à chaque ouverture de l'app si `main` a bougé : **ce qui est poussé sur `main` arrive chez tout le monde au lancement suivant**, sans nouvelle version du binaire.

## Métiers

| Dossier | Outil | Ce qu'Aronde met en place |
|---|---|---|
| [`strategie/`](strategie/LISEZMOI.md) | AnythingLLM (local) | un espace avec une consigne et quatre méthodes en documents (cadrer, signaux faibles, scénarios, feuille de route) |
| [`code/`](code/LISEZMOI.md) | OpenCode | règles NIG, RGAA, RGESN, Opquast, OWASP chargées via la clé `instructions` ; Scaleway déclaré dans `opencode.json` |

## Organisation

```
<métier>/framework.toml      le cadre : outil, paramètres, consigne, liste des documents
<métier>/LISEZMOI.md         fiche pédagogique (« Découvrir » dans l'app)
<métier>/documents|rules/    contenus en Markdown
_tools/<outil>/recipe.toml   recette de l'outil : étapes vérifiables, expliquées en français
_tools/<outil>/templates/    modèles de fusion (JSON)
```

Les dossiers techniques commencent par `_` (`_tools/`) : ils ne sont jamais pris pour des métiers. Un dossier métier n'est proposé par Aronde que s'il contient un `framework.toml` : un métier en cours d'écriture peut vivre ici avec son seul `LISEZMOI.md`.

Formats et sémantique du moteur : [spécification](https://github.com/noesya/aronde/blob/main/docs/specification.md).

## Contribuer

1. Écrire ou modifier un métier (Markdown + `framework.toml`), en réutilisant une recette de `_tools/` ou en en écrivant une.
2. Tester depuis ce clone, sans rien installer :

   ```sh
   ARONDE_SOURCES=. aronde                       # l'app, sur ce clone
   ARONDE_SOURCES=. aronde list
   ARONDE_SOURCES=. aronde check <métier>
   ARONDE_SOURCES=. aronde install <métier> --dry-run
   ```

3. Pousser sur `main` quand c'est prêt : c'est la publication.

## Licences

- **Contenus des métiers** (Markdown, consignes) : CC BY-SA 4.0 ([LICENCE.md](LICENCE.md)).
- **Recettes d'outils** (`_tools/`) et fichiers `framework.toml` : EUPL-1.2, comme le moteur.
- Les outils pilotés gardent leur propre licence ; Aronde ne les redistribue pas.
