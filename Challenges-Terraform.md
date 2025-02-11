## 🟢 Facile (400 points)

### Initialiser un projet Terraform *(80 pts)*
- **Objectif :** Apprendre à initialiser un projet Terraform et préparer son environnement.
- **Explication :** `terraform init` télécharge les plugins nécessaires et prépare le projet.

### Définir un provider LocalStack *(80 pts)*
- **Objectif :** Simuler AWS en local avec LocalStack et Terraform.
- **Explication :** Permet de tester des services AWS (SQS, SNS, Lambda) sans compte AWS.

### Déployer un conteneur avec Docker *(80 pts)*
- **Objectif :** Utiliser Terraform pour gérer et exécuter un conteneur Docker.
- **Explication :** Terraform peut interagir avec le provider Docker pour créer des services conteneurisés.

### Utiliser des variables Terraform *(80 pts)*
- **Objectif :** Rendre l'infrastructure plus flexible avec des variables.
- **Explication :** Utiliser des variables d’entrée (`variable`) et des valeurs de sortie (`output`).

### Explorer les datasources Terraform *(80 pts)*
- **Objectif :** Récupérer des informations dynamiques à partir d’un système existant.
- **Explication :** Terraform permet de lire des données existantes comme des images Docker, des configurations Kubernetes, ou des ressources AWS simulées par LocalStack.

---

## 🟠 Moyen (600 points)

### Gérer les workspaces Terraform *(120 pts)*
- **Objectif :** Séparer plusieurs environnements avec Terraform Workspaces.
- **Explication :** Permet d’avoir plusieurs états (`dev`, `prod`) avec `terraform workspace`.

### Utiliser des modules Terraform *(120 pts)*
- **Objectif :** Factoriser du code Terraform pour le rendre réutilisable.
- **Explication :** Définir des modules (`module`) et les réutiliser dans plusieurs projets.

### Déployer un service avec Kubernetes *(120 pts)*
- **Objectif :** Créer et gérer un pod Kubernetes avec Terraform.
- **Explication :** Terraform peut interagir avec un cluster Kubernetes pour créer des déploiements et services.

### Utiliser Helm pour déployer une application *(120 pts)*
- **Objectif :** Automatiser le déploiement d’une stack avec Helm et Terraform.
- **Explication :** Terraform peut utiliser Helm pour installer des charts Kubernetes.

### Configurer un serveur avec Ansible *(120 pts)*
- **Objectif :** Automatiser la configuration d’un serveur après son déploiement.
- **Explication :** Terraform provisionne le serveur et Ansible l’initialise avec `ansible_playbook`.

---

## 🔴 Difficile (600 points)

### Déployer une infrastructure AWS mockée avec LocalStack *(100 pts)*
- **Objectif :** Simuler une infrastructure AWS complète en local.
- **Explication :** Utiliser LocalStack pour créer des services (S3, Lambda, DynamoDB).

### Gérer des accès et utilisateurs avec Terraform *(100 pts)*
- **Objectif :** Définir des rôles et permissions avec IAM sur LocalStack.
- **Explication :** Utiliser Terraform pour gérer les utilisateurs et leurs accès.

### Superviser plusieurs services Kubernetes *(100 pts)*
- **Objectif :** Gérer une application composée de plusieurs services dans Kubernetes.
- **Explication :** Déployer plusieurs pods et les exposer via un service LoadBalancer.

### Automatiser la gestion d'infra avec Ansible et Terraform *(100 pts)*
- **Objectif :** Gérer l’infrastructure et la configuration applicative avec Terraform et Ansible.
- **Explication :** Terraform provisionne l’infrastructure et Ansible la configure.

### Gérer le cycle de vie des ressources Terraform *(100 pts)*
- **Objectif :** Comprendre comment Terraform gère la création, la mise à jour et la suppression des ressources.
- **Explication :** Utiliser `lifecycle {}` pour éviter des destructions involontaires et mieux contrôler l’infrastructure.

### Planifier et appliquer des changements avec Terraform *(100 pts)*
- **Objectif :** Apprendre à visualiser les modifications avant application.
- **Explication :** Utiliser `terraform plan` pour anticiper les changements et `terraform apply` pour les exécuter.

---

## 🟣 Expert (400 points)

### Déployer une architecture multi-containers *(100 pts)*
- **Objectif :** Orchestrer des services Docker et Kubernetes ensemble.
- **Explication :** Terraform peut gérer des services dans Docker et Kubernetes simultanément.

### Gérer une infrastructure full-as-code *(100 pts)*
- **Objectif :** Créer une infrastructure entièrement gérée par Terraform (modules, variables, datasources).
- **Explication :** Factoriser le code avec des modules et utiliser des workspaces pour chaque environnement.

### Simuler une infrastructure AWS complète *(100 pts)*
- **Objectif :** Reproduire une stack AWS en local avec LocalStack et Kubernetes.
- **Explication :** Terraform provisionne LocalStack et configure Kubernetes pour gérer l’infrastructure.

### Debugger et optimiser des configurations Terraform *(100 pts)*
- **Objectif :** Identifier et résoudre des problèmes dans des configurations Terraform complexes.
- **Explication :** Utiliser `terraform debug`, les logs détaillés et optimiser les modules pour de meilleures performances.