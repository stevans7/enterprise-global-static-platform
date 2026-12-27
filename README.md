# enterprise-global-static-platform
Enterprise-grade static website delivery platform with automated CI/CD, Infrastructure as Code, security, and observability.



# Enterprise Global Static Platform

## Présentation du projet

Ce projet DevOps a pour objectif de concevoir, sécuriser,
automatiser, déployer et superviser une plateforme de
distribution de sites web statiques, en s'appuyant sur
les bonnes pratiques DevOps.

L'infrastructure est initialement hébergée dans un
environnement entièrement local sous Windows 11,
WSL2 et Ubuntu.

## État du projet

Projet en cours de développement.

## Objectifs du projet

- Concevoir un site web statique moderne.
- Mettre en place des pipelines CI/CD automatisés.
- Provisionner l'infrastructure avec Terraform.
- Conteneuriser les applications avec Docker.
- Automatiser les tests fonctionnels et techniques.
- Analyser la qualité et la sécurité du code.
- Sécuriser l'infrastructure et les applications.
- Mettre en place la supervision et les alertes.
- Automatiser les déploiements et les retours arrière.
- Documenter l'architecture et les procédures
  d'exploitation.

## Technologies prévues

| Catégorie | Technologies |
|-----------|--------------|
| Système d'exploitation | Ubuntu / WSL2 |
| Gestion de versions | Git / GitHub |
| Développement | Astro / TypeScript |
| Conteneurisation | Docker / Docker Compose |
| Serveur web | Nginx |
| Intégration et déploiement continus | Jenkins |
| Infrastructure en tant que code | Terraform |
| Stockage objet | MinIO |
| Qualité du code | SonarQube |
| Analyse de sécurité | Trivy |
| Pare-feu applicatif | ModSecurity |
| Supervision | Prometheus |
| Visualisation des métriques | Grafana |
| Gestion des alertes | Alertmanager |
| Tests automatisés | Vitest / Playwright |
| Automatisation | Bash |

## Environnements

Le projet repose sur trois environnements distincts :

- Développement (dev) : développement et tests initiaux.
- Préproduction (staging) : validation avant déploiement.
- Production (production) : simulation d'un environnement
  de production stable et sécurisé.

Tous les environnements sont hébergés localement
dans le cadre de ce projet.

## Organisation du projet

- application/ : code source de l'application.
- docker/ : configurations Docker et Nginx.
- jenkins/ : configuration du serveur Jenkins.
- ci-cd/ : scripts d'intégration et de déploiement.
- infrastructure/ : infrastructure Terraform.
- tests/ : tests automatisés.
- monitoring/ : supervision et gestion des alertes.
- security/ : configurations de sécurité.
- scripts/ : scripts d'administration et d'automatisation.
- docs/ : documentation technique du projet.

## Stratégie de branches Git

- main : versions stables du projet.
- develop : intégration des nouvelles fonctionnalités.
- feature/* : développement de nouvelles fonctionnalités.
- fix/* : correction des anomalies.
- hotfix/* : correction urgente des anomalies critiques.

Les modifications sont intégrées à travers des
Pull Requests après vérification et validation.

## Feuille de route

### Préparation du laboratoire

- [x] Configuration de Windows et WSL2.
- [x] Préparation de l'environnement Ubuntu.
- [x] Configuration de Git et SSH.
- [x] Création du dépôt GitHub.
- [x] Création de l'arborescence du projet.
- [x] Mise en place de la stratégie de branches Git.
- [ ] Installation de Node.js et npm.
- [ ] Configuration de Docker.
- [ ] Installation de Terraform.

### Développement et automatisation

- [ ] Développement du site web statique.
- [ ] Conteneurisation de l'application.
- [ ] Mise en place des tests automatisés.
- [ ] Installation et configuration de Jenkins.
- [ ] Création des pipelines CI/CD.
- [ ] Analyse de la qualité du code.
- [ ] Analyse des vulnérabilités.

### Infrastructure et sécurité

- [ ] Provisionnement de l'infrastructure locale.
- [ ] Configuration du stockage objet.
- [ ] Configuration des certificats TLS.
- [ ] Mise en place du pare-feu applicatif.
- [ ] Sécurisation des accès et des permissions.

### Exploitation et supervision

- [ ] Configuration de Prometheus.
- [ ] Création des tableaux de bord Grafana.
- [ ] Configuration des alertes.
- [ ] Automatisation des déploiements.
- [ ] Mise en place des procédures de retour arrière.
- [ ] Réalisation des tests de performance.
- [ ] Simulation et résolution des incidents.
- [ ] Finalisation de la documentation technique.

## Coût de l'infrastructure

Le projet est réalisé dans un environnement local
sans dépendance à un provider.

L'objectif est de reproduire les pratiques DevOps
professionnelles sans frais d'hébergement.

## Licence

Ce projet est distribué sous licence MIT.
