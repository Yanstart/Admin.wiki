### Rapport de l'installation et des problèmes rencontrés

#### Objectif initial
Mettre en place un environnement pour déployer une application web avec Kubernetes sur un VPS, gérer les pages d'accueil et de login, et utiliser des outils de monitoring et d'automatisation.

### Étapes initiales et problèmes rencontrés

1. **Installation des paquets nécessaires**

   **Commandes exécutées :**

   ```sh
   sudo apt-get update
   sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
   ```

   **Problème rencontré :** 
   - `sudo: unable to resolve host thivps: Name or service not known`

   **Solution :** 
   - Ajout de l'adresse IP et du nom d'hôte dans `/etc/hosts`.

2. **Installation de Docker**

   **Commandes exécutées :**

   ```sh
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   sudo apt-get update
   sudo apt-get install docker-ce
   sudo systemctl status docker
   ```

   **Problème rencontré :** 
   - `The repository 'https://download.docker.com/linux/ubuntu buster Release' does not have a Release file.`

   **Solution :** 
   - Correction de la distribution utilisée pour Docker (utilisation de Debian au lieu d'Ubuntu).

3. **Installation de Kubernetes (Minikube)**

   **Commandes exécutées :**

   ```sh
   curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
   chmod +x minikube
   sudo mv minikube /usr/local/bin/
   ```

   **Problème rencontré :** 
   - `minikube start` échoue à cause des ressources insuffisantes et du pilote Docker non disponible (`none provider not found`).

   **Solution :** 
   - Installation des paquets manquants (`iptables`) et ajustement du PATH pour inclure `/usr/sbin`.

4. **Utilisation de Kind pour Kubernetes**

   **Commandes exécutées :**

   ```sh
   curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.14.0/kind-linux-amd64
   chmod +x ./kind
   sudo mv ./kind /usr/local/bin/kind
   ```

   **Problème rencontré :**
   - `kind create cluster` échoue à cause d'un conflit de configuration précédente de K3s.

   **Solution :**
   - Désinstallation de K3s (`sudo /usr/local/bin/k3s-uninstall.sh`).

5. **Vérification et correction des configurations Kubernetes**

   **Commandes exécutées :**

   ```sh
   kubectl config get-contexts
   kubectl config use-context kind-kind
   ```

   **Problème rencontré :**
   - `The connection to the server localhost:8080 was refused`.

   **Solution :**
   - Suppression et recréation du cluster Kind pour une configuration propre.

### Installation des logiciels nécessaires

1. **Docker**

   - Docker CE (Community Edition) est nécessaire pour créer et exécuter des conteneurs.

   ```sh
   sudo apt-get install docker-ce
   ```

2. **Kubectl**

   - Outil en ligne de commande pour interagir avec Kubernetes.

   ```sh
   curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
   chmod +x ./kubectl
   sudo mv ./kubectl /usr/local/bin/kubectl
   ```

3. **Kind (Kubernetes IN Docker)**

   - Outil pour exécuter des clusters Kubernetes locaux à l'aide de Docker.

   ```sh
   curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.14.0/kind-linux-amd64
   chmod +x ./kind
   sudo mv ./kind /usr/local/bin/kind
   ```

4. **Helm**

   - Gestionnaire de packages pour Kubernetes.

   ```sh
   curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
   ```

### Problèmes et Solutions

1. **Problème de résolution d'hôte :**

   - `sudo: unable to resolve host thivps: Name or service not known`
   - **Solution :** Ajout de l'adresse IP et du nom d'hôte dans `/etc/hosts`.

2. **Problème de dépôt Docker :**

   - `The repository 'https://download.docker.com/linux/ubuntu buster Release' does not have a Release file.`
   - **Solution :** Correction de la distribution utilisée pour Docker.

3. **Problème avec Minikube :**

   - `minikube start` échoue à cause des ressources insuffisantes et du pilote Docker non disponible.
   - **Solution :** Installation de `iptables` et utilisation de Kind pour Kubernetes.

4. **Problème de conflit de configuration Kubernetes :**

   - `kind create cluster` échoue à cause d'un conflit de configuration précédente de K3s.
   - **Solution :** Désinstallation de K3s (`sudo /usr/local/bin/k3s-uninstall.sh`).

5. **Problème de connexion au serveur Kubernetes :**

   - `The connection to the server localhost:8080 was refused`.
   - **Solution :** Suppression et recréation du cluster Kind.

### Conclusion

Après avoir surmonté les différents problèmes et installé les logiciels nécessaires, nous avons pu configurer un environnement de développement local fonctionnel avec Docker et Kubernetes. Nous avons créé et dockerisé une application web simple avec Flask et SQLite. La prochaine étape consiste à déployer cette application sur Kubernetes et à mettre en place un système de monitoring et d'automatisation.