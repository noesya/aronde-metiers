<!-- SPDX-FileCopyrightText: 2026 noesya -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# RGAA — accessibilité

## À quoi ça sert

Le référentiel général d'amélioration de l'accessibilité (RGAA 4.1) rend concrètes les exigences d'accessibilité des services publics et privés : 106 critères, 13 thématiques, sur la base des règles WCAG 2.1 niveau AA. L'accessibilité est une obligation légale, pas une option.

Référence : <https://accessibilite.numerique.gouv.fr>

## Règles pour l'agent

- HTML sémantique d'abord : `button` pour une action, `a` pour une navigation, `label` rattaché à chaque champ, titres hiérarchisés sans saut de niveau.
- Texte alternatif pour chaque image porteuse d'information ; pas de texte dans une image ; `alt=""` pour les images décoratives.
- Contraste texte/fond au moins 4,5:1 (3:1 pour les textes grands et les éléments d'interface).
- Tout utilisable au clavier : focus visible, ordre logique, aucun piège (« modal » fermable au clavier, menus accessibles).
- ARIA en dernier recours : le HTML natif précède `role` et `aria-*`, qui mal employés cassent plus qu'ils ne réparent.
- Pas de mouvement imposé : animations respectant `prefers-reduced-motion`, aucune lecture automatique.
- Erreurs de formulaire expliquées en texte, rattachées au champ, jamais seulement par la couleur.
- Ne jamais « résoudre » par un CAPTCHA visuel ; proposer une alternative accessible.
- Avant de livrer une page : relire les critères RGAA des composants touchés ; signaler ce qui reste à tester à la main.
