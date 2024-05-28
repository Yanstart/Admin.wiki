# installation et mise à jour de tous les outils que nous souhaitons utiliser

### Étapes pour corriger la résolution de nom

1. **Éditez le fichier `/etc/hosts` pour ajouter une entrée pour le hostname :**
   ```sh
   sudo nano /etc/hosts
   ```

2. **Ajoutez la ligne suivante dans le fichier** (remplacez `thivps` par votre hostname si nécessaire) :
   ```
   127.0.1.1   thivps
   ```

3. **Enregistrez et fermez l'éditeur** (Ctrl+O pour enregistrer, puis Ctrl+X pour quitter).

### Vérification de la correction
Pour vérifier que le problème de résolution de nom est corrigé, exécutez à nouveau une commande avec `sudo` :
```sh
sudo apt-get update
```
Si l'erreur de résolution de nom ne se produit plus, nous pouvons continuer avec les étapes d'installation.

### Installation de Docker sur Debian

#### 1. Mise à jour des paquets
```sh
sudo apt-get update
```

#### 2. Installation des paquets nécessaires
```sh
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
```

#### 3. Ajout de la clé GPG officielle de Docker
```sh
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
```

#### 4. Ajout du dépôt Docker aux sources APT
```sh
echo "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
```

#### 5. Installation de Docker
```sh
sudo apt-get update
sudo apt-get install docker-ce
```

#### 6. Vérification de l'installation
```sh
sudo systemctl status docker
```
Utilisez `q` pour quitter l'affichage du statut si nécessaire.

#### 7. Commande de test
Pour tester si Docker fonctionne correctement, exécutez une image de test :
```sh
sudo docker run hello-world
```

### Prochaines étapes : Installation de Minikube et kubectl

#### Installation de Minikube
```sh
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
chmod +x minikube
sudo mv minikube /usr/local/bin/
```

#### Installation de kubectl
```sh
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

### Vérification des installations

#### Minikube
```sh
minikube version
# Commande de test
minikube start
```

#### kubectl
```sh
kubectl version --client
# Commande de test
kubectl cluster-info
```



