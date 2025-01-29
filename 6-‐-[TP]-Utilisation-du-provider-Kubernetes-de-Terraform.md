## Préparer l'environnement Terraform

Créez un répertoire pour le projet Terraform
```bash
mkdir terraform-kubernetes-tp
cd terraform-kubernetes-tp
```

Créez un fichier `main.tf` pour la configuration Terraform et ajoutez le code suivant pour initialiser le provider Kubernetes.

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.20"
    }
  }

  required_version = ">= 1.5.0"
}

provider "kubernetes" {
  config_path = "~/.kube/config" # Chemin vers votre configuration kubectl
}
```

## Créer un namespace

Ajoutez une ressource `kubernetes_namespace` pour organiser vos ressources :

```hcl
resource "kubernetes_namespace" "demo" {
  metadata {
    name = "demo-namespace"
  }
}
```

Appliquez la configuration
```bash
terraform init
terraform apply
```

Vérifiez que le namespace a été créé
```bash
kubectl get namespaces
```

## Créer un secret

Ajoutez une ressource `kubernetes_secret` pour stocker des informations sensibles.

```hcl
resource "kubernetes_secret" "demo-secret" {
  metadata {
    name      = "my-secret"
    namespace = kubernetes_namespace.demo.metadata[0].name
  }

  data = {
    username = base64encode("admin")
    password = base64encode("P@ssw0rd")
  }

  type = "Opaque"
}
```

Appliquez et vérifiez le secret
```bash
terraform apply
kubectl get secret -n demo-namespace
```

Décoder les données pour vérifier
```bash
kubectl get secret my-secret -n demo-namespace -o yaml
```

## Déployer un Pod

Ajoutez une ressource `kubernetes_pod` pour exécuter un conteneur simple

```hcl
resource "kubernetes_pod" "demo-pod" {
  metadata {
    name      = "nginx-pod"
    namespace = kubernetes_namespace.demo.metadata[0].name

    labels = {
      app = "nginx"
    }
  }

  spec {
    container {
      name  = "nginx"
      image = "nginx:1.21"

      ports {
        container_port = 80
      }
    }
  }
}
```

Appliquez et vérifiez que le pod est créé
```bash
terraform apply
kubectl get pods -n demo-namespace
```

## Créer un Deployment

Ajoutez un déploiement pour gérer automatiquement plusieurs répliques de pods

```hcl
resource "kubernetes_deployment" "demo-deployment" {
  metadata {
    name      = "nginx-deployment"
    namespace = kubernetes_namespace.demo.metadata[0].name
  }

  spec {
    replicas = 3

    selector {
      match_labels = {
        app = "nginx"
      }
    }

    template {
      metadata {
        labels = {
          app = "nginx"
        }
      }

      spec {
        container {
          name  = "nginx"
          image = "nginx:1.21"

          ports {
            container_port = 80
          }
        }
      }
    }
  }
}
```

Appliquez et vérifiez
```bash
terraform apply
kubectl get deployments -n demo-namespace
kubectl get pods -n demo-namespace
```

## Exposer le déploiement avec un Service

Ajoutez une ressource `kubernetes_service` pour exposer l'application

```hcl
resource "kubernetes_service" "demo-service" {
  metadata {
    name      = "nginx-service"
    namespace = kubernetes_namespace.demo.metadata[0].name
  }

  spec {
    selector = {
      app = "nginx"
    }

    type = "NodePort"

    port {
      port        = 80
      target_port = 80
    }
  }
}
```

Appliquez et obtenez le détail du service
```bash
terraform apply
kubectl get services -n demo-namespace
```

Pour accéder au service
```bash
kubectl port-forward service/nginx-service 8080:80 -n demo-namespace
curl http://localhost:8080
```

## Supprimer les ressources

Une fois terminé, supprimez toutes les ressources en utilisant :
```bash
terraform destroy
```
