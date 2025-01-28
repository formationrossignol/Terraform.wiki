### Pré-requis

Cluster Kubernetes fonctionnel : Utilisez Minikube, Kind, ou un cluster réel.

Helm installé : Installation de Helm.

kubectl installé : Installation de kubectl.

## Configuration initiale

Vérifiez l'accès à votre cluster Kubernetes avec kubectl :

kubectl cluster-info

Installez Helm et vérifiez la version :

helm version

Ajoutez un dépôt Helm, par exemple Bitnami :

helm repo add bitnami https://charts.bitnami.com/bitnami

helm repo update

## Installation d'un chart Helm

Installez l'application Nginx à partir du dépôt Bitnami :

helm install my-nginx bitnami/nginx –namespace nginx --create-namespace

Vérifiez que l'application est déployée :

kubectl get pods –namespace nginx

kubectl get services –namespace nginx

Listez les releases Helm installées :

helm list

Question : Quelle est la différence entre un pod et une release Helm ?

## Personnalisation d'une installation

Consultez les valeurs par défaut du chart Nginx :

helm show values bitnami/nginx > nginx-default-values.yaml

Modifiez quelques paramètres : Créez un fichier custom-values.yaml avec le contenu suivant :

replicaCount: 2

service:

type: LoadBalancer

Mettez à jour votre release avec ces valeurs :

helm upgrade my-nginx bitnami/nginx -f custom-values.yaml

Vérifiez que les modifications ont été appliquées :

kubectl get pods –namespace nginx

kubectl get services –namespace nginx

## Rollback d'une version

Revenez à une version précédente :

helm rollback my-nginx 1

Vérifiez l'état des pods après le rollback :

kubectl get pods –namespace nginx

## Supprimer une release

Supprimez la release déployée :

helm uninstall my-nginx

Vérifiez que les ressources associées ont été supprimées :

kubectl get all –namespace nginx