# Charte de Collaboration Git

## 1. Convention de nommage des branches
- `main` : branche principale stable.
- `feature/<nom-court>` : ajout d'une fonctionnalité ou documentation.
- `fix/<nom-court>` : correction d'une anomalie.

## 2. Règles de commits
- Créer des commits **atomiques** (une seule modification logique par commit).
- Rédiger des messages explicites décrivant l'intention du changement.
- Ne jamais versionner de fichiers temporaires, logs ou secrets.

## 3. Critères de revue (Pull Request)
- Code ou documentation lisible, structuré et sans erreur.
- Historique propre avec commits atomiques.
- Absence de données sensibles.

## 4. Traitement des conflits
- Synchroniser régulièrement la branche avec `main` avant la fusion.
- Résoudre manuellement chaque conflit en concertation avec l'auteur, tester le résultat et documenter la résolution.

## 5. Definition of Done (DoD)
- Tous les livrables attendus sont présents et vérifiés.
- La Pull Request a été relue et fusionnée dans `main` sans conflit.
