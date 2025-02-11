## Construire l'environnement 
Lancer Localstack à partir de Docker
```bash
docker run -it -p 4566:4566 localstack/localstack
```
Vérifier le bon fonctionnement de Localstack
```bash
http://localhost:4566/_localstack/health
```
## Utilisation des services EC2 et S3
Dans un dossier terraform-localstack-ec2-s3, créez un fichier `main.tf` 
```hcl
provider "aws" {
  region                      = "us-east-2"
  access_key                  = "test"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true
  s3_use_path_style           = true

  endpoints {
    s3 = "http://localhost:4566"
    ec2 = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda = "http://localhost:4566"
  }
}

resource "aws_instance" "my_ec2" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}

output "instance_id" {
  value = aws_instance.my_ec2.id
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-local-bucket"
}

output "bucket_name" {
  value = aws_s3_bucket.my_bucket.id
}
```

Déployer l'infrastructure
```bash
terraform init
terraform plan
terraform apply -auto-approve
```

 Liste des Buckets S3 créés
```bash
aws --endpoint-url=http://localhost:4566 s3 ls
```
Voir l’instance EC2
```bash
aws --endpoint-url=http://localhost:4566 ec2 describe-instances
```
Uploader un fichier
```bash
echo "Hello World" > test.txt
aws --endpoint-url=http://localhost:4566 s3 cp test.txt s3://my-local-bucket/
```
Lister les fichiers
```bash
aws --endpoint-url=http://localhost:4566 s3 ls s3://my-local-bucket/
```
Si vous voulez supprimer l’infrastructure
```bash
terraform destroy -auto-approve
```

## Stockage et Requêtes DynamoDB
Dans un dossier terraform-localstack-dynamodb, créez un fichier `main.tf` 
```hcl
provider "aws" {
  region                      = "us-east-2"
  access_key                  = "test"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  endpoints {
    dynamodb = "http://localhost:4566"
  }
}

resource "aws_dynamodb_table" "users" {
  name         = "Users"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "user_id"

  attribute {
    name = "user_id"
    type = "S"
  }
}

output "table_name" {
  value = aws_dynamodb_table.users.name
}
```
Déployer l'infrastructure
```bash
terraform init
terraform plan
terraform apply -auto-approve
```
Ajout de données
```bash
 aws --endpoint-url=http://localhost:4566 dynamodb put-item --table-name Users --item '{""user_id"": {""S"": ""123""}, ""name"": {""S"": ""Alice""}}'
```
Attention à la région par défaut configurée, pour la retrouver
```
cat ~/.aws/config
``` 
Récupérer un utilisateur
```bash
aws --endpoint-url=http://localhost:4566 dynamodb get-item --table-name Users --key '{""user_id"": {""S"": ""123""}}'
```
Si vous voulez supprimer l’infrastructure
```bash
terraform destroy -auto-approve
```
## Utilisation du service SNS
Dans un dossier terraform-localstack-sns, créez un fichier `main.tf` 
```hcl
provider "aws" {
  region                      = "us-east-1"
  access_key                  = "test"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  endpoints {
    ec2 = "http://localhost:4566"
    sqs = "http://localhost:4566"
  }
}

resource "aws_sqs_queue" "my_queue" {
  name = "my-queue"
}

output "queue_url" {
  value = aws_sqs_queue.my_queue.url
}


```
Déployer l'infrastructure
```bash
terraform init
terraform plan
terraform apply -auto-approve
```
 Envoyer un message
```bash
aws --endpoint-url=http://localhost:4566 sqs send-message --queue-url $(terraform output -raw queue_url) --message-body "Message de test"
```
Lire les messages
```bash
aws --endpoint-url=http://localhost:4566 sqs receive-message --queue-url $(terraform output -raw queue_url)
```
Si vous voulez supprimer l’infrastructure
```bash
terraform destroy -auto-approve
```
## Poursuite (les services disponibles avec la version community)
* AWS Lambda : Prise en charge complète de la création, du déploiement et de l'invocation de fonctions Lambda.
* Amazon S3 : Support pour les opérations CRUD sur les buckets et objets.
* Amazon DynamoDB : Emulation des tables NoSQL avec support des opérations de lecture et d'écriture.
* Amazon SQS : Gestion des files de messages avec support des opérations d'envoi et de réception.
* Amazon SNS : Prise en charge des notifications et des abonnements.
* Amazon Kinesis : Support pour les flux de données en temps réel.
* AWS CloudFormation : Emulation de l'orchestration des ressources via des templates.
* Amazon API Gateway : Support pour la création et la gestion d'API REST.
* AWS Step Functions : Prise en charge des workflows d'orchestration de services.
* AWS Secrets Manager : Gestion des secrets avec support des opérations de base.




