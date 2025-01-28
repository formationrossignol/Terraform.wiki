## Rechercher un chart
Helm dispose de dépôts publics contenant des charts prêts à l'emploi.
Ajouter un dépôt (par exemple, Bitnami)
```bash
helm repo add bitnami
helm repo update
```
## Rechercher un chart spécifique
```bash
helm search repo nginx
```
## Installer un chart
Pour déployer une application via Helm, utilisez la commande suivante
```bash
helm install <release-name> <chart-name>
```
Exemple : Installer un serveur Nginx
```bash
helm install my-nginx bitnami/nginx
```
**Par défaut, Helm déploie l'application dans le namespace default.**

### Configurer les valeurs
Vous pouvez personnaliser un chart avec des paramètres spécifiques.
Définir des paramètres directement dans la commande
```bash
helm install my-nginx bitnami/nginx --set replicaCount=2
```
### Utiliser un fichier YAML pour les valeurs
Créez un fichier values.yaml
```yaml
replicaCount: 2
service:
type: LoadBalancer
```
Puis installez le chart en utilisant ce fichier
```bash
helm install my-nginx bitnami/nginx -f values.yaml
```
## Lister les releases
Pour voir les releases installées 
```bash
helm list
```
## Mettre à jour une release
Pour appliquer des modifications (comme de nouvelles valeurs) :
```bash
helm upgrade <release-name> <chart-name> --set <key>=<value>
```
Exemple
```bash
helm upgrade my-nginx bitnami/nginx --set replicaCount=3
```
## Supprimer une release
Pour supprimer une application déployée par Helm :
```bash
helm uninstall <release-name>
```
Exemple
```bash
helm uninstall my-nginx
```
## Développer vos propres charts

Pour créer un chart personnalisé
```bash
helm create my-chart
```
Cela génère une structure de base
```
my-chart/

├── Chart.yaml        # Métadonnées du chart

├── values.yaml       # Valeurs par défaut

├── templates/        # Modèles Kubernetes (fichiers YAML)

    ├── deployment.yaml

    ├── service.yaml

    └── ...
```
Modifiez les fichiers dans templates/ pour adapter les ressources Kubernetes à vos besoins.

## Déployer des charts locaux
Pour déployer un chart local (par exemple, my-chart) :
```bash
helm install my-release ./my-chart
```