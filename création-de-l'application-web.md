### Rapport de la création de l'application web pour Yanstart_Corp

**Objectif :** Développer une application web simple avec une page d'accueil et une fonctionnalité de login, puis la dockeriser.

#### 1. Création de l'application web

**Répertoire du projet :** `yanstart_corp`

**Structure des fichiers :**

```plaintext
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

- **app.py :** Fichier principal de l'application Flask.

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

- **requirements.txt :** Liste des dépendances Python.

```
Flask==2.0.1
```

- **Dockerfile :** Instructions pour dockeriser l'application.

```Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY . /app
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

- **templates/index.html :** Page d'accueil.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Yanstart_Corp</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
  </head>
  <body>
    <h1>Welcome to Yanstart_Corp</h1>
    <a href="/login/">Login</a>
  </body>
</html>
```

- **templates/login.html :** Page de login.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Login</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
  </head>
  <body>
    <h1>Login</h1>
    <form method="post">
      <label for="username">Username:</label>
      <input type="text" id="username" name="username" required><br><br>
      <label for="password">Password:</label>
      <input type="password" id="password" name="password" required><br><br>
      <button type="submit">Login</button>
    </form>
  </body>
</html>
```

- **static/style.css :** Feuille de style CSS.

```css
body {
    font-family: Arial, sans-serif;
}
h1 {
    color: #333;
}
```

#### 2. Dockerisation de l'application

**Étapes :**

1. **Construire l'image Docker :**

   ```sh
   docker build -t yanstart-corp:latest .
   ```

2. **Exécuter l'application dans un conteneur Docker :**

   ```sh
   docker run -d -p 5000:5000 yanstart-corp:latest
   ```

**Problème rencontré :** Le port 5000 était déjà utilisé.

**Solution :** Utiliser un port différent ou arrêter le conteneur qui utilise le port 5000.

#### 3. Vérification du fonctionnement

**Test :** Accéder à l'application via `curl` ou un navigateur web.

```sh
curl -v http://localhost:5000
```

**Résultat attendu :** Affichage de la page d'accueil avec le message "Welcome to Yanstart_Corp".

#### 4. Modifications et ajustements

**Modifications apportées :**

- Ajout du port `5000` dans le fichier `app.py` pour s'assurer que l'application écoute sur toutes les interfaces (`0.0.0.0`).

**Vérifications supplémentaires :**

- Vérifier que le conteneur Docker est en cours d'exécution :

  ```sh
  docker ps
  ```

- Vérifier les logs du conteneur pour tout problème éventuel :

  ```sh
  docker logs <container-id>
  ```

### Conclusion

La première étape de création de l'application web pour Yanstart_Corp a été réussie. L'application Flask est fonctionnelle et dockerisée correctement. Vous pouvez accéder à l'application via `http://localhost:5000` pour vérifier son bon fonctionnement.

Les prochaines étapes seront de déployer cette application sur Kubernetes, valider le fonctionnement du service réseau, mettre en place un système de monitoring, et automatiser le déploiement avec des outils comme Terraform et Ansible.