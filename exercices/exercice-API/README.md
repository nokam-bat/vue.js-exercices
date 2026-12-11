# Afficher les données d'une API avec Vue.js (Option API)
On va utiliser JSONPlaceholder `https://jsonplaceholder.typicode.com/?utm_source=chatgpt.com`
On va utiliser les **articles**.

# Tester l'API
1. ouvrir le navigateur
2. copier l'adresse de l'API
3. Coller dans la barre d'adresse
4. appuyer sur entrée.

exemple d'article retourné : 

```bash
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat",
  "body": "quia et suscipit..."
}
```
userId : identifiant de l'auteur
id : identifiant de l'article
title : titre de l'article
body : contenu de l'article

# Environnement
Node.js (version LTS).
Visual Studio Code ou un autre éditeur de code
Un navigateur web récent.
Un terminal.

# Créer le projet Vue
`npm create vue@latest`
Project name : api-vue-cfc
TypeScript : no
JSX : no
Vue Router : no
Pinia : no
Vitest : no
End-to-end testing : no
ESLint : no
Prettier : no

Entrer dans le dossier du projet : `cd api-vue-cfc`
Installer les dépendances : `npm install`
Démarrer le serveur de développement : `npm run dev`
`http://localhost:5173/`

# Coder
**Dans main.js** on setup le import createApp, App.vue et on créer l'app avec createApp et on la monte avec mount.
**Dans App.vue** On créer la structure HTML.
Puis on rajoute `<script>`:
`export default{}`
`data()` avec `articles` comme propriété qui contient un tableau [] vide.
On choisit un *tableau* parce que notre API va nous retourner plusieurs articles.
# Récupérer les données de l'API
on utilise `fetch()`. Cette fonction sert à envoyer une requête HTTP à une adresse et à récupérer une réponse.
**Dans App.vue** on ajoute une méthode `mounted()`:

```bash
mounted() {
    fetch("https://jsonplaceholder.typicode.com/posts")
      .then(response => response.json())
      .then(data => {
        this.articles = data
      })
```

`mounted()` est une fonction qui est exécutée lorsque le composant Vue est monté.
`fetch()` envoie une requête à l'API.
`.then(response => response.json())` transforme la réponse en JSON exploitable.
`.then(data => ...)` récupère les données obtenues.
`this.articles = data` stock les articles dans notre propriété Vue.
