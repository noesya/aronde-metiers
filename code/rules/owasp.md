<!-- SPDX-FileCopyrightText: 2026 noesya -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# OWASP — sécurité

## À quoi ça sert

Le Top 10 de l'OWASP recense les familles de vulnérabilités les plus fréquentes des applications Web : contrôle d'accès cassé, injections, erreurs de configuration, composants vulnérables…

Référence : <https://owasp.org/Top10/>

## Règles pour l'agent

- Contrôle d'accès côté serveur, refus par défaut : l'interface ne protège rien à elle seule ; vérifier l'autorisation à chaque requête sensible.
- Aucune donnée confiée à la requête : identités et droits viennent de la session, jamais d'un champ modifiable.
- Requêtes paramétrées, toujours ; jamais de SQL, de shell ou d'expression régulière construits par concaténation.
- Sortie échappée selon le contexte (HTML, attribut, JS, URL) ; pas de HTML construit en chaîne.
- Secrets hors du code et du dépôt : variables d'environnement, trousseau du système ; ne jamais afficher ni journaliser une clé.
- Authentification : mots de passe hachés lentement (bcrypt/argon2), limitation des tentatives, sessions invalidées à la déconnexion.
- Composants : versions récentes, dépendances vivantes ; signaler toute dépendance abandonnée.
- En-têtes de sécurité de base : CSP restrictive, HSTS, pas de `Access-Control-Allow-Origin: *` sur des données privées.
- Journaliser les actions sensibles (sans données personnelles) pour permettre l'audit.
- CSRF protégé sur tout ce qui change l'état.
