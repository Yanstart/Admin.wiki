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

### Point 1: Création de l'application web

Nous allons créer une simple application web avec Flask, incluant une page d'accueil et une fonctionnalité de login. Cette application sera ensuite dockerisée pour être déployée sur Kubernetes.

#### Structure de l'application

Créez un répertoire pour votre projet, par exemple `yanstart_corp`, et placez-y les fichiers suivants :

**Structure de fichiers :**
```
/yanstart_corp
│   Dockerfile
│   app.py
│   requirements.txt
│   yanstart_corp.db
│   /templates
│       login.html
│       index.html
│   /static
│       style.css
```

**Contenu des fichiers :**

- **app.py :**
  ```python
  from flask import Flask, render_template, request, redirect, url_for
  import sqlite3

  app = Flask(__name__)

  def init_sqlite_db():
      conn = sqlite3.connect('yanstart_corp.db')
      conn.execute('CREATE TABLE IF NOT EXISTS users (username TEXT, password TEXT)')
      conn.close()

  @app.route('/')
  def home():
      return render_template('index.html')

  @app.route('/login/', methods=['GET', 'POST'])
  def login():
      if request.method == 'POST':
          username = request.form['username']
          password = request.form['password']
          conn = sqlite3.connect('yanstart_corp.db')
          cursor = conn.execute("SELECT * FROM users WHERE username=? AND password=?", (username, password))
          if cursor.fetchone():
              return redirect(url_for('home'))
          else:
              return "Invalid credentials. Please try again."
      return render_template('login.html')

  if __name__ == '__main__':
      init_sqlite_db()
      app.run(host='0.0.0.0')
  ```

- **Dockerfile :**
  ```dockerfile
  FROM python:3.9-slim
  WORKDIR /app
  COPY . /app
  RUN pip install -r requirements.txt
  CMD ["python", "app.py"]
  ```

- **requirements.txt :**
  ```
  Flask==2.0.1
  ```

- **templates/index.html :**
  ```html
  <!doctype html>
  <html lang="en">
    <head>
      <meta charset="utf-8">
      <title>Yanstart_Corp</title>
    </head>
    <body>
      <h1>Welcome to Yanstart_Corp</h1>
    </body>
  </html>
  ```

- **templates/login.html :**
  ```html
  <!doctype html>
  <html lang="en">
    <head>
      <meta charset="utf-8">
      <title>Login</title>
    </head>
    <body>
      <h1>Login</h1>
      <form method="post">
        Username: <input type="text" name="username"><br>
        Password: <input type="password" name="password"><br>
        <input type="submit" value="Login">
      </form>
    </body>
  </html>
  ```

- **static/style.css :** (facultatif, pour le style)
  ```css
  body {
      font-family: Arial, sans-serif;
  }
  h1 {
      color: #333;
  }
  ```

#### Création de la base de données SQLite

Initialisez la base de données SQLite en exécutant le script `app.py` :
```sh
python app.py
```
Cela créera le fichier `yanstart_corp.db` avec la table `users`.

#### Construction de l'image Docker

Assurez-vous d'être dans le répertoire contenant le Dockerfile et construisez l'image Docker :
```sh
docker build -t yanstart-corp:latest .
```

#### Exécution de l'application en local

Pour vérifier que tout fonctionne correctement, exécutez l'application localement avec Docker :
```sh
docker run -p 5000:5000 yanstart-corp:latest
```
Accédez à `http://localhost:5000` dans votre navigateur pour vérifier que l'application fonctionne.

### Prochaine étape : Déploiement sur Kubernetes

Maintenant que notre application est prête et dockerisée, nous allons passer à son déploiement sur Kubernetes.

#### Fichiers de configuration Kubernetes

Créez les fichiers suivants pour déployer l'application sur Kubernetes.

- **deployment.yaml :**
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

- **service.yaml :**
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

- **ingress.yaml :**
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

#### Déploiement de l'application sur Kubernetes

Assurez-vous que Minikube ou votre cluster Kubernetes est en cours d'exécution :
```sh
minikube start
```

Appliquez les fichiers de configuration Kubernetes :
```sh
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

Vérifiez que les pods et services sont en cours d'exécution :
```sh
kubectl get pods
kubectl get services
kubectl get ingress
```

### Configuration DNS

Ajoutez un enregistrement A dans votre DNS pour `yanstart.l2-5.ephec-ti.be` pointant vers l'IP externe de votre cluster Kubernetes. Si vous utilisez Minikube, vous pouvez obtenir l'IP avec :
```sh
minikube ip
```
#########################################################################################
Il semble que le package `python3-venv` n'est pas installé sur votre système. Nous allons l'installer et recréer l'environnement virtuel. Voici les étapes :

### Installation du package python3-venv

1. **Installer le package python3-venv :**
   ```sh
   sudo apt-get install python3-venv
   ```

2. **Créer l'environnement virtuel :**
   ```sh
   python3 -m venv venv
   ```

3. **Activer l'environnement virtuel :**
   ```sh
   source venv/bin/activate
   ```

4. **Installer Flask et les autres dépendances :**
   ```sh
   pip install -r requirements.txt
   ```

5. **Exécuter l'application :**
   ```sh
   python app.py
   ```

### Dockerisation et exécution de l'application en local

Après avoir vérifié que l'application fonctionne correctement dans l'environnement virtuel, nous allons dockeriser l'application et l'exécuter en local.

#### 1. Construire l'image Docker

Assurez-vous d'être dans le répertoire contenant le Dockerfile et construisez l'image Docker :
```sh
docker build -t yanstart-corp:latest .
```

#### 2. Exécuter l'application avec Docker

Pour vérifier que l'application fonctionne correctement, exécutez-la localement avec Docker :
```sh
docker run -p 5000:5000 yanstart-corp:latest
```

Accédez à `http://localhost:5000` dans votre navigateur pour vérifier que l'application fonctionne.

### Déploiement sur Kubernetes

Une fois que l'application fonctionne correctement en local, nous allons la déployer sur Kubernetes.

#### Assurez-vous que Minikube ou votre cluster Kubernetes est en cours d'exécution

Si vous utilisez Minikube :
```sh
minikube start
```

#### Appliquer les fichiers de configuration Kubernetes

Appliquez les fichiers de configuration Kubernetes :
```sh
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

#### Vérifier les pods et services

Vérifiez que les pods et services sont en cours d'exécution :
```sh
kubectl get pods
kubectl get services
kubectl get ingress
```

### Configuration DNS

Ajoutez un enregistrement A dans votre DNS pour `yanstart.l2-5.ephec-ti.be` pointant vers l'IP externe de votre cluster Kubernetes. Si vous utilisez Minikube, vous pouvez obtenir l'IP avec :
```sh
minikube ip
```

### Prochaine étape

Après avoir vérifié que l'application est déployée et accessible, nous passerons à la validation du fonctionnement du service réseau, suivi de la mise en place du monitoring.


