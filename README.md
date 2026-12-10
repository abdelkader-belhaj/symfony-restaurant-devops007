# Délices Resto : application Symfony déployée sur AWS (Docker, Ansible, Jenkins, Kubernetes/EKS)

Application web de gestion de restaurant (menus, commandes, réservations, administration) développée avec **Symfony 7.3** et **MySQL**, puis déployée de façon automatisée sur **AWS** : conteneurisation Docker, infrastructure provisionnée avec **Ansible**, pipeline **CI/CD Jenkins**, orchestration **Kubernetes (Amazon EKS)**, HTTPS et supervision **Prometheus / Grafana**.

> Projet réalisé lors d'un stage DevOps & Cloud chez PROVESTA Software (ESPRIT, cycle ingénieur Cloud Computing).
> Démo : https://delicieux-devops-symfony.dev (le cluster EKS est détruit entre les sessions pour maîtriser les coûts, le site peut donc être indisponible).

---

## Sommaire

1. [Architecture](#architecture)
2. [Stack technique](#stack-technique)
3. [Structure du dépôt](#structure-du-dépôt)
4. [Docker](#docker)
5. [Infrastructure AWS avec Ansible](#infrastructure-aws-avec-ansible)
6. [Pipeline CI/CD Jenkins](#pipeline-cicd-jenkins)
7. [Déploiement Kubernetes et rollback](#déploiement-kubernetes-et-rollback)
8. [Sécurité](#sécurité)
9. [Supervision](#supervision)
10. [Maîtrise des coûts](#maîtrise-des-coûts)
11. [Difficultés rencontrées](#difficultés-rencontrées)
12. [Limites et perspectives](#limites-et-perspectives)

---

## Architecture

À chaque `git push` sur la branche principale, un webhook GitHub déclenche Jenkins. Jenkins construit l'image Docker, la pousse sur Amazon ECR, puis déploie la nouvelle version sur Amazon EKS.

```mermaid
flowchart LR
    Dev[Développeur<br/>git push] --> GH[GitHub]
    GH -- webhook --> J[Jenkins<br/>EC2]
    J -- docker build --> IMG[Image Docker<br/>multi-stage]
    IMG -- push --> ECR[Amazon ECR]
    J -- kubectl apply --> EKS
    ECR -- pull image --> EKS
    subgraph EKS[Amazon EKS]
        P1[Pod nginx + php-fpm]
        P2[Pod nginx + php-fpm]
    end
    EKS --> RDS[(Amazon RDS<br/>MySQL 8)]
    EKS --> S3[(Amazon S3<br/>images)]
    U[Utilisateurs<br/>HTTPS] --> ALB[ALB + ACM] --> EKS
```

## Stack technique

| Domaine | Technologies |
|---|---|
| Application | Symfony 7.3, PHP 8.2, Twig, Bootstrap, AssetMapper |
| Base de données | MySQL 8.0 (Amazon RDS) |
| Conteneurisation | Docker (Dockerfile multi-stage), Docker Compose |
| Infrastructure as Code | Ansible (VPC, ECR, EC2, RDS, EKS) |
| CI/CD | Jenkins (plugins Docker Pipeline, Amazon ECR, Kubernetes CLI), webhook GitHub |
| Orchestration | Kubernetes sur Amazon EKS, Ingress + AWS Load Balancer Controller (Helm) |
| Sécurité | Credentials Jenkins, Secret/ConfigMap Kubernetes, ACM, redirection HTTP vers HTTPS |
| Supervision | Prometheus, Grafana (namespace `monitoring`) |
| Stockage | Amazon S3 (images téléversées) |

## Structure du dépôt

> À adapter aux noms exacts des dossiers du dépôt.

```
.
├── Dockerfile                 # image PHP-FPM multi-stage
├── docker-compose.yml         # php, nginx, db (MySQL) pour le développement local
├── docker/entrypoint.sh       # script d'entrée du conteneur
├── Jenkinsfile                # pipeline CI/CD
├── ansible/
│   ├── inventory/hosts.yml    # localhost (API AWS) + serveur Jenkins (SSH)
│   └── playbooks/             # réseau, ECR, EC2, RDS (rds-start.yml), Jenkins (04-jenkins-install.yml)
├── eks.sh                     # création / destruction du cluster EKS éphémère (up / down)
├── k8s/                       # manifestes Kubernetes (Deployment, Service, Ingress, ConfigMap/Secret en template)
└── src/, templates/, ...      # code Symfony
```

---

## Docker

- **Image PHP** (`Dockerfile`) : build en deux étapes.
  1. Étape `composer` : installation des dépendances (`composer install --no-dev --optimize-autoloader`).
  2. Étape runtime : base `php:8.2-fpm`, extensions `pdo_mysql`, `intl`, `zip`, `gd`, `opcache`, copie du dossier `vendor` depuis la première étape, compilation du cache Symfony et des assets en `prod`.
- Pendant le build, un fichier `.env` **temporaire** est créé pour permettre `cache:warmup`, puis supprimé : aucune valeur sensible ne reste dans l'image.
- `docker-compose.yml` définit les services `php`, `nginx` et `db` (MySQL). Le code est monté en volume `.:/var/www/symfony`.

> **Attention** : le montage du volume écrase le contenu copié dans l'image (notamment `vendor/`). Utilisez un `.dockerignore` ou exécutez `composer install` en local si nécessaire.

### Commandes de test

```bash
# 1. Construire l'image PHP
docker compose -f docker-compose.yml build php

# 2. Vérifier une variable d'environnement
docker run --rm -e APP_ENV=prod symfony-restaurant-devops007-php php -r "echo getenv('APP_ENV');"

# 3. Tester bin/console dans l'image
docker run --rm -e APP_ENV=prod \
  -e DATABASE_URL="mysql://app:app@db:3306/symfresto07?serverVersion=8.0.32&charset=utf8mb4" \
  symfony-restaurant-devops007-php php bin/console cache:warmup --env=prod --no-debug

# 4. Lancer uniquement le service php
docker compose -f docker-compose.yml up --build php

# 5. Lancer toute la stack
docker compose -f docker-compose.yml up --build
```

> Les identifiants de la base ci-dessus sont des valeurs **de développement local** uniquement.

### Compte administrateur

Aucun mot de passe n'est fourni dans ce dépôt. Créez le compte administrateur en local (commande ou fixtures du projet), puis attribuez-lui le rôle `ROLE_ADMIN`.

---

## Infrastructure AWS avec Ansible

L'infrastructure est créée par des playbooks Ansible exécutés depuis un poste local (WSL2/Ubuntu) avec un utilisateur IAM dédié (`ansible-provisioner`).

- **Inventaire** (`inventory/hosts.yml`) : `localhost` en connexion locale pour les appels à l'API AWS, et le groupe `jenkins` (instance EC2, SSH avec clé dédiée).
- **Playbooks** : réseau (VPC, sous-réseaux, Internet Gateway), registre ECR, instance EC2 Jenkins, base RDS.
- **Installation de Jenkins** (`04-jenkins-install.yml`) : dépôt officiel, OpenJDK 17, Docker, ajout de l'utilisateur `jenkins` au groupe `docker`, Temurin 21 avec surcharge systemd, attente que Jenkins réponde en HTTP.
- **Base RDS** (`rds-start.yml`) : démarre l'instance arrêtée entre les sessions et affiche le point de terminaison.
- **Cluster EKS éphémère** (`./eks.sh up` / `./eks.sh down`) : crée le cluster (2 nœuds `t3.small`), met à jour le kubeconfig, attend que les nœuds soient `Ready` et crée le namespace `symfony-restaurant`.

## Pipeline CI/CD Jenkins

Le `Jenkinsfile` enchaîne les étapes suivantes :

1. **Checkout SCM** : récupération du code.
2. **Cleanup Disk Space** : nettoyage préventif de Docker sur l'instance.
3. **Build Docker Image** : image taguée avec le numéro de build et `latest`.
4. **Push to ECR** : publication dans le registre privé Amazon ECR.
5. **Deploy to EKS** : application des manifestes Kubernetes et mise à jour de l'image.

Déclenchement automatique par webhook GitHub à chaque push sur la branche principale. Les secrets (clés AWS, mot de passe RDS, secret applicatif, identifiants OAuth Google) sont stockés dans les **credentials Jenkins**.

## Déploiement Kubernetes et rollback

- **ConfigMap** et **Secret** générés au déploiement à partir d'un template, sans valeur en clair dans le dépôt.
- **Deployment** avec un **pattern sidecar** : un conteneur `nginx` et un conteneur `php-fpm` partagent les fichiers statiques via un volume `emptyDir` alimenté par un `initContainer`.
- **Service** (ClusterIP) et **Ingress** : l'AWS Load Balancer Controller (installé avec Helm) crée un Application Load Balancer, avec certificat **ACM** et redirection HTTP vers HTTPS.

### Rollback

Lors d'une mise à jour, les nouveaux pods remplacent progressivement les anciens. Le déploiement n'est considéré comme réussi que si les nouveaux pods deviennent prêts. En cas d'échec, `kubectl rollout undo` rétablit la version précédente, pendant que les anciens pods continuent de répondre.

**Test réalisé** : un déploiement volontairement défectueux (pod en `ImagePullBackOff`) a été lancé, puis le retour à la version stable a été déclenché. Pendant le test, l'application est restée accessible, avec des réponses HTTP 200 continues vérifiées par des requêtes `curl` en boucle.

## Sécurité

- Aucun secret dans le dépôt : credentials Jenkins, Secret Kubernetes généré au déploiement, `.env` temporaire supprimé pendant le build Docker.
- Accès public aux images S3 géré par une **bucket policy** explicite (et non par des ACL d'objets).
- Certificat SSL émis par **AWS Certificate Manager** et redirection automatique vers HTTPS.
- Authentification Symfony avec rôles `ROLE_ADMIN` / `ROLE_USER`, plus connexion Google (OAuth).

## Supervision

**Prometheus** et **Grafana** sont déployés dans le namespace `monitoring` du cluster EKS. Prometheus découvre les pods à superviser grâce à un `ServiceAccount` et une configuration **RBAC** dédiés. L'accès aux interfaces se fait par `kubectl port-forward` (Prometheus : 9090, Grafana : 3000).

## Maîtrise des coûts

Le budget était limité à un crédit de 100 $ (GitHub Student Developer Pack).

| Ressource | Mode d'exploitation |
|---|---|
| Cluster EKS (plan de contrôle + 2 nœuds) | Créé et détruit à chaque session (≈ 0,14 $/h) |
| Base RDS | Arrêtée entre les sessions, redémarrée par playbook |
| Instance Jenkins (EC2) | `t3.small` |
| ECR et S3 | Maintenus (coût marginal) |

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Connexions réseau instables | MTU par défaut (9001) incompatible avec certains flux | MTU fixé à 1500 via Netplan |
| Builds Jenkins bloqués | Instance sous-dimensionnée | `t3.micro` vers `t3.small`, disque 20 Go, nettoyage préventif |
| Pods en `CrashLoopBackOff` | Ordre des variables dans `entrypoint.sh` | Correction du script |
| Assets (CSS/JS) en 404 | nginx et php-fpm ne partagent pas de fichiers | Volume `emptyDir` + `initContainer` |
| Échec d'upload S3 | ACL incompatible avec la politique du bucket | Suppression de l'ACL, bucket policy |

## Limites et perspectives

- Autoscaling horizontal (HPA) prévu mais non finalisé.
- Tests automatisés encore limités : ajouter des tests unitaires et d'intégration dans la pipeline.
- Alertes automatiques (Alertmanager) et tableaux de bord Grafana plus détaillés.
- Environnement de préproduction distinct.
- Stratégies de déploiement progressives (blue-green, canary, par exemple avec Argo Rollouts).

---

## Auteur

**Abdelkader Belhaj**, étudiant ingénieur Cloud Computing à l'ESPRIT.
GitHub : [abdelkader-belhaj](https://github.com/abdelkader-belhaj) · LinkedIn : [abdelkader-belhaj](https://linkedin.com/in/abdelkader-belhaj)
