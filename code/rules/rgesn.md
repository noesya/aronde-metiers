<!-- SPDX-FileCopyrightText: 2026 noesya -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# RGESN — écoconception

## À quoi ça sert

Le référentiel général d'écoconception des services numériques (RGESN) décrit, critère par critère (78 critères), comment réduire l'empreinte environnementale d'un service : conception, contenus, front-end, hébergement, algorithmes.

Référence : <https://ecodesignnumerique.fr>

## Règles pour l'agent

- Poids des pages : viser le juste nécessaire ; mesurer avant/après chaque chantier (`curl -so /dev/null -w '%{size_download}' …`).
- Le meilleur code est celui qu'on n'écrit pas : supprimer avant d'ajouter, réutiliser les composants existants.
- CSS et JavaScript minimaux ; pas de bibliothèque pour un besoin qu'une poignée de lignes couvre ; charger paresseusement ce qui est hors écran.
- Images : format le plus léger qui convient (SVG, AVIF/WebP), dimensions réelles, `loading="lazy"` hors premier écran.
- Polices : préférer les polices système ; sinon, sous-ensembles et `font-display: swap`.
- Requêtes HTTP comptées : chaque appel a un coût ; regrouper, mettre en cache, tolérer le hors-ligne quand c'est possible.
- Contenus : textes courts et datés, pas d'autoplay vidéo, pas de contenu dupliqué.
- Hébergement : privilégier un hébergeur sobre et localisé (Europe), documenter le choix.
- Durée de vie : concevoir maintenable (lisibilité, tests, dépendances vivantes) plutôt qu'optimisé à l'extrême et jetable.
