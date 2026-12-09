# Retour d'expérience — Atelier Git Collaboratif

## Difficulté rencontrée
Lors de la mise en place du workflow collaboratif avec GitHub, j'ai dû veiller à bien synchroniser mes branches locales avec le dépôt distant et à découper mon travail en commits atomiques plutôt que de tout envoyer en un seul bloc. La gestion de l'authentification et du suivi des branches distantes (`-u origin`) demandait également une attention particulière pour éviter les erreurs de publication.

## Méthode de résolution
J'ai structuré mon travail étape par étape en isolant l'écriture de la charte sur la branche `feature/charte-collaboration`. Après chaque ajout cohérent, j'ai vérifié mes modifications avec `git status` et `git diff` avant de valider chaque commit séparément. J'ai ensuite utilisé l'interface Pull Request de GitHub pour contrôler les changements et les fusionner proprement dans `main`, puis validé le résultat via un nouveau clone.

## Pratique DevOps retenue
La pratique clé que je retiens est l'utilisation de **branches courtes associées aux Pull Requests et aux commits atomiques**. Cette discipline garantit un historique clair, réduit les risques de conflits complexes et facilite la relecture par les pairs avant toute intégration dans la branche principale.
