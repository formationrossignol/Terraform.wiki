# Challenge : Initialiser un projet Terraform
```
provider "null" {}
```
## Initialisation du projet Terraform
Commande à exécuter : terraform init

---

# Challenge : Définir un provider LocalStack
```
provider "aws" {
  access_key                  = "test"
  secret_key                  = "test"
  region                      = "us-east-1"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  s3_force_path_style         = true
  endpoints {
    s3 = "http://localhost:4566"
  }
}
```
# Définition d'un bucket S3 simulé
```
resource "aws_s3_bucket" "example" {
  bucket = "my-local-bucket"
}
```
---

# Challenge : Déployer un conteneur avec Docker
```
provider "docker" {}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.latest
  name  = "nginx-server"
  ports {
    internal = 80
    external = 8080
  }
}
```
---

# Challenge : Utiliser des variables Terraform
```
variable "container_name" {
  type    = string
  default = "my-container"
}

output "container_output" {
  value = var.container_name
}
```
---

# Challenge : Explorer les datasources Terraform
```
data "docker_registry_image" "nginx" {
  name = "nginx:latest"
}

output "nginx_image_id" {
  value = data.docker_registry_image.nginx.sha256_digest
}
```
---

# Challenge : Gérer les workspaces Terraform
```
terraform {
  backend "local" {}
}

resource "null_resource" "example" {}
```
## Commandes associées :
```
terraform workspace new dev
terraform workspace select dev
```
---
# Challenge : Utiliser des modules Terraform
```
module "nginx" {
  source = "./modules/nginx"
}
```
---

# Challenge : Déployer un service avec Kubernetes
```
provider "kubernetes" {
  config_path = "~/.kube/config"
}

resource "kubernetes_pod" "nginx" {
  metadata {
    name = "nginx-pod"
  }
  spec {
    container {
      image = "nginx:latest"
      name  = "nginx"
    }
  }
}
```
---

# Challenge : Utiliser Helm pour déployer une application
```
provider "helm" {
  kubernetes {
    config_path = "~/.kube/config"
  }
}

resource "helm_release" "nginx" {
  name       = "nginx"
  chart      = "stable/nginx"
  namespace  = "default"
}
```
---

# Challenge : Configurer un serveur avec Ansible
```
resource "null_resource" "ansible_provision" {
  provisioner "local-exec" {
    command = "ansible-playbook -i inventory.ini playbook.yml"
  }
}
```
---

# Challenge : Déployer une infrastructure AWS mockée avec LocalStack
```
resource "aws_s3_bucket" "mocked" {
  bucket = "mocked-bucket"
}

resource "aws_lambda_function" "mocked_lambda" {
  function_name = "mocked_lambda"
  handler       = "index.handler"
  runtime       = "python3.8"
  filename      = "lambda.zip"
  role          = "arn:aws:iam::123456789012:role/execution_role"
}
```
---

# Challenge : Gérer des accès et utilisateurs avec Terraform
```
resource "aws_iam_user" "test_user" {
  name = "test-user"
}

resource "aws_iam_policy" "test_policy" {
  name   = "test-policy"
  policy = <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Action": "s3:ListBucket",
      "Effect": "Allow",
      "Resource": "arn:aws:s3:::my-local-bucket"
    }
  ]
}
EOF
}

resource "aws_iam_user_policy_attachment" "attach" {
  user       = aws_iam_user.test_user.name
  policy_arn = aws_iam_policy.test_policy.arn
}
```
---

# Challenge : Automatiser la gestion d'infra avec Ansible et Terraform
```
resource "null_resource" "ansible_apply" {
  provisioner "local-exec" {
    command = "ansible-playbook -i inventory.ini site.yml"
  }
}
```
---

# Challenge : Gérer le cycle de vie des ressources Terraform
```
resource "aws_s3_bucket" "lifecycle_example" {
  bucket = "lifecycle-bucket"

  lifecycle {
    prevent_destroy = true
  }
}
```
---

# Challenge : Déployer une architecture multi-containers
```
resource "docker_compose" "app" {
  config = file("docker-compose.yml")
}
```
---

# Challenge : Gérer une infrastructure full-as-code
```
module "full_stack" {
  source = "./modules/full_stack"
}
```
---

# Challenge : Simuler une infrastructure AWS complète
```
module "aws_mock" {
  source = "./modules/aws_mock"
}
```
---

# Challenge : Debugger et optimiser des configurations Terraform
```
variable "debug_mode" {
  type    = bool
  default = false
}

output "debug_status" {
  value = var.debug_mode ? "Debug mode enabled" : "Debug mode disabled"
}
```