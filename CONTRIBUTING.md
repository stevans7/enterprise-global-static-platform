
# Guide de contribution

## Présentation

Ce document définit les règles de contribution,
de développement, de sécurité et de qualité
applicables au projet.

## Processus de développement

1. Synchroniser la branche develop.
2. Créer une branche de travail dédiée.
3. Développer et tester les modifications.
4. Vérifier les fichiers modifiés.
5. Créer un commit respectant les conventions.
6. Envoyer la branche vers GitHub.
7. Créer une Pull Request vers develop.
8. Vérifier les résultats des tests.
9. Fusionner les modifications après validation.

## Conventions de commits

Le projet utilise la convention Conventional Commits.

| Préfixe | Description |
|---------|-------------|
| feat | Ajout d'une fonctionnalité |
| fix | Correction d'une anomalie |
| docs | Modification de la documentation |
| chore | Tâches de maintenance |
| refactor | Restructuration du code |
| test | Ajout ou modification des tests |
| ci | Modification des pipelines CI/CD |
| build | Modification du processus de compilation |
| perf | Amélioration des performances |
| style | Modification du formatage du code |

## Exemples de commits

- chore: initialiser la structure du projet
- feat: ajouter la page d'accueil
- fix: corriger la configuration Nginx
- ci: ajouter le pipeline Jenkins
- docs: documenter l'architecture
- test: ajouter les tests fonctionnels
- perf: optimiser les performances du site

## Règles de sécurité

- Ne jamais versionner de mots de passe.
- Ne jamais publier de clés privées SSH.
- Ne jamais publier de jetons d'authentification.
- Ne jamais versionner de variables sensibles.
- Ne jamais publier les fichiers Terraform State.
- Vérifier les modifications avant chaque envoi.
- Analyser les dépendances et les images Docker.
- Signaler les vulnérabilités de manière responsable.

## Qualité du code

- Respecter les règles de formatage du projet.
- Écrire un code lisible et maintenable.
- Documenter les décisions techniques importantes.
- Éviter la duplication de code.
- Vérifier le fonctionnement des tests automatisés.
- Corriger les anomalies avant la fusion.

## Gestion des branches

La branche main est réservée aux versions stables.

La branche develop est réservée à l'intégration
des fonctionnalités.

Toute nouvelle modification doit être réalisée
dans une branche de travail dédiée.

## Validation des modifications

Avant toute fusion, les modifications doivent être
vérifiées et les contrôles automatisés disponibles
doivent être exécutés avec succès.
