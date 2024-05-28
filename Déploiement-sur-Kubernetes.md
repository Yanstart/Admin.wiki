### Point 2: Déploiement sur Kubernetes

Maintenant que nous avons vérifié que l'application fonctionne correctement en local, nous allons procéder au déploiement sur Kubernetes. Nous allons suivre les étapes suivantes :

1. **Configurer Kubernetes**
2. **Créer et appliquer les fichiers de configuration**
3. **Vérifier le déploiement**

#### Étape 1: Configurer Kubernetes

Assurez-vous que Minikube ou votre cluster Kubernetes est en cours d'exécution. Si vous utilisez Minikube, démarrez-le avec la commande suivante :
```sh
minikube start
```

#### Étape 2: Créer et appliquer les fichiers de configuration

Nous allons créer trois fichiers de configuration : `deployment.yaml`, `service.yaml`, et `ingress.yaml`.

1. **Créer le fichier `deployment.yaml`**

   Ce fichier décrit le déploiement de notre application, y compris le nombre de réplicas et l'image Docker à utiliser.

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: yanstart-corp
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: yanstart-corp
     template:
       metadata:
         labels:
           app: yanstart-corp
       spec:
         containers:
         - name: yanstart-corp
           image: yanstart-corp:latest
           ports:
           - containerPort: 5000
   ```

2. **Créer le fichier `service.yaml`**

   Ce fichier expose notre application à l'extérieur du cluster Kubernetes.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: yanstart-corp-service
   spec:
     selector:
       app: yanstart-corp
     ports:
       - protocol: TCP
         port: 80
         targetPort: 5000
     type: LoadBalancer
   ```

3. **Créer le fichier `ingress.yaml`**

   Ce fichier configure l'Ingress pour notre application, permettant d'accéder à l'application via un nom de domaine.

   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: yanstart-ingress
     annotations:
       nginx.ingress.kubernetes.io/rewrite-target: /
   spec:
     rules:
     - host: yanstart.l2-5.ephec-ti.be
       http:
         paths:
         - path: /
           pathType: Prefix
           backend:
             service:
               name: yanstart-corp-service
               port:
                 number: 80
   ```

#### Étape 3: Appliquer les fichiers de configuration

1. **Appliquer le fichier `deployment.yaml`**

   ```sh
   kubectl apply -f deployment.yaml
   ```

2. **Appliquer le fichier `service.yaml`**

   ```sh
   kubectl apply -f service.yaml
   ```

3. **Appliquer le fichier `ingress.yaml`**

   ```sh
   kubectl apply -f ingress.yaml
   ```

#### Étape 4: Vérifier le déploiement

1. **Vérifier les pods**

   Assurez-vous que les pods sont en cours d'exécution :

   ```sh
   kubectl get pods
   ```

2. **Vérifier les services**

   Vérifiez que le service est en cours d'exécution :

   ```sh
   kubectl get services
   ```

3. **Vérifier l'Ingress**

   Assurez-vous que l'Ingress est configuré correctement :

   ```sh
   kubectl get ingress
   ```

### Configuration DNS

Ajoutez un enregistrement A dans votre DNS pour `yanstart.l2-5.ephec-ti.be` pointant vers l'IP externe de votre cluster Kubernetes. Si vous utilisez Minikube, vous pouvez obtenir l'IP avec :
```sh
minikube ip
```

### Résumé des étapes

1. **Démarrer Minikube :** `minikube start`
2. **Créer les fichiers de configuration Kubernetes :** `deployment.yaml`, `service.yaml`, `ingress.yaml`
3. **Appliquer les configurations :** `kubectl apply -f deployment.yaml`, `kubectl apply -f service.yaml`, `kubectl apply -f ingress.yaml`
4. **Vérifier les ressources Kubernetes :** `kubectl get pods`, `kubectl get services`, `kubectl get ingress`
5. **Configurer le DNS pour `yanstart.l2-5.ephec-ti.be`**

### Prochaine étape

Après avoir vérifié que l'application est déployée et accessible via le nom de domaine configuré, nous passerons à la validation du fonctionnement du service réseau, suivi de la mise en place du monitoring.