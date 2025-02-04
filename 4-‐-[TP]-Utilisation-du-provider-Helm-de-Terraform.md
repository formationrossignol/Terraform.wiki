## Préparer l'environnement

Créez un répertoire pour votre projet Terraform :
```bash
mkdir terraform-helm-tp && cd terraform-helm-tp
```

Initialisez un fichier `main.tf` et ajoutez le provider Helm et Kubernetes.

## Configuration de base

Ajoutez le contenu suivant dans `main.tf`

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.20"
    }

    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.8"
    }
  }

  required_version = ">= 1.5.0"
}

provider "kubernetes" {
  config_path = "~/.kube/config"
}

provider "helm" {
  kubernetes {
    config_path = "~/.kube/config"
  }
}
```

## Ajouter un chart Helm

Ajoutez une ressource pour déployer un chart Helm (par exemple, Nginx depuis le dépôt Bitnami)

```hcl
resource "helm_release" "nginx" {
  name       = "nginx-release"
  chart      = "bitnami/nginx"
  namespace  = "default"
  repository = "https://charts.bitnami.com/bitnami"
  version    = "latest"

  set {
    name  = "replicaCount"
    value = "2"
  }

  set {
    name  = "service.type"
    value = "LoadBalancer"
  }
}
```

## Initialiser et appliquer Terraform

Initialisez Terraform
```bash
terraform init
```

Vérifiez le plan
```bash
terraform plan
```

Appliquez la configuration
```bash
terraform apply
```

Une fois le déploiement terminé, vérifiez que les ressources Kubernetes sont créées
```bash
kubectl get all
```

## Modifier les paramètres

Ajoutez une autre valeur pour personnaliser le chart. Par exemple, ajoutez une annotation à la ressource `helm_release`

```hcl
set {
  name  = "service.annotations.prometheus\.io/scrape"
  value = "true"
}
```

Exécutez à nouveau
```bash
terraform apply
```

Vérifiez que les annotations sont ajoutées
```bash
kubectl describe service nginx-release
```

## Supprimer la release

Pour supprimer la release Helm via Terraform, utilisez
```bash
terraform destroy
```

Confirmez la suppression et vérifiez que les ressources sont supprimées
```bash
kubectl get all
```

## Utilisation d'un fichier `values.yaml`

Créez un fichier `values.yaml` pour personnaliser les paramètres du chart

```yaml
replicaCount: 3

service:
  type: NodePort
```

Modifiez la ressource `helm_release` pour utiliser ce fichier

```hcl
resource "helm_release" "nginx" {
  name       = "nginx-release"
  chart      = "bitnami/nginx"
  namespace  = "default"
  repository = "https://charts.bitnami.com/bitnami"
  version    = "15.1.0"

  values = [file("values.yaml")]
}
```

Appliquez les changements
```bash
terraform apply
```

Vérifiez que les paramètres du fichier ont été pris en compte
```bash
kubectl get pods
kubectl describe service nginx-release
```

## Export des logs

Pour exporter les logs Helm avec Terraform, utilisez
```bash
terraform output
```