# Utilisation de Kubernetes in Docker (Kind):

## Créer un cluster
```bash
kind create cluster --name <nom_du_cluster>
```
## Lister les clusters
```bash
kind get clusters
```
## Récupérer des informations sur un cluster
```bash
kubectl cluster-info --context kind-<nom_du_cluster>
```
## Lister les noeuds
```bash
kubectl get nodes
```
## Supprimer un cluster
```bash
kind delete cluster --name <nom_du_cluster>
```