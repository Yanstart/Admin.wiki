### Conception et Planification du TP pour Yanstart_Corp

L'objectif est de gérer la page d'accueil de Yanstart_Corp avec une petite base de données pour un login (nom d'utilisateur et mot de passe). Nous allons utiliser des conteneurs orchestrés avec Kubernetes et intégrer les outils de provisioning et de déploiement pour automatiser le tout.

#### Structure du TP

1. **Création de l'application web**
2. **Déploiement sur Kubernetes**
3. **Validation du fonctionnement du service réseau**
4. *
*Mise en place du monitoring**
5. **Automatisation du déploiement**

### 1. Création de l'application web

**Description :** Développer une simple application web avec une page d'accueil et une fonctionnalité de login.

- **Technologies utilisées :** Python (Flask), SQLite pour la base de données.
- **Étapes :**
  - Créer un répertoire pour le projet.
  - Développer l'application Flask.
  - Créer une base de données SQLite pour stocker les informations de login.
  - Dockeriser l'application.

**Exemple de structure de fichiers :**
```
/yanstart_corp
│   Dockerfile
│   app.py
│   requirements.txt
│   /templates
│       login.html
│       index.html
│   /static
│       style.css
│   yanstart_corp.db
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

### 2. Déploiement sur Kubernetes

**Description :** Déployer l'application Dockerisée sur Kubernetes.

- **Étapes :**
  - Créer un fichier de configuration Kubernetes pour le déploiement et le service.
  - Utiliser `kubectl` pour déployer l'application sur Kubernetes.

**Exemple de fichier de configuration Kubernetes :**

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

### 3. Validation du fonctionnement du service réseau

**Description :** Vérifier que le service est bien en cours d'exécution et accessible.

- **Étapes :**
  - Utiliser `kubectl` pour vérifier le statut des pods et des services.
  - Accéder à l'application via l'IP externe ou le port redirigé.

**Commandes :**
```sh
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
kubectl get services
```

### 4. Mise en place du monitoring

**Description :** Mettre en place un système de monitoring pour surveiller le service.

- **Étapes :**
  - Déployer Prometheus et Grafana sur Kubernetes.
  - Configurer Prometheus pour surveiller les métriques du cluster.

**Commandes :**
```sh
kubectl create namespace monitoring
kubectl apply -f https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/master/bundle.yaml
kubectl port-forward svc/grafana 3000:3000 -n monitoring
```

### 5. Automatisation du déploiement

**Description :** Utiliser des outils d'automatisation pour gérer le déploiement et la configuration.

- **Provisionnement avec Terraform :**
  - Écrire des fichiers de configuration Terraform pour créer l'infrastructure nécessaire (par exemple, des instances de serveur).

**Exemple de fichier Terraform :**
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "yanstart_corp_instance" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  tags = {
    Name = "yanstart-corp-instance"
  }
}
```

- **Déploiement avec Ansible :**
  - Écrire des playbooks Ansible pour déployer et configurer l'application sur les serveurs provisionnés.

**Exemple de playbook Ansible :**
```yaml
- hosts: all
  tasks:
    - name: Install Docker
      apt:
        name: docker.io
        state: present

    - name: Start Docker service
      systemd:
        name: docker
        state: started
        enabled: yes

    - name: Deploy yanstart-corp container
      docker_container:
        name: yanstart_corp
        image: yanstart-corp:latest
        state: started
        ports:
          - "80:5000"
```
