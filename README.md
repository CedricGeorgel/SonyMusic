# Sony Music Store, prototype

Prototype de la boutique Sony Music, construit à 4 : Cédric, Dragan, Quentin et Thibault.

Ce fichier explique comment on travaille ensemble sur le code. À lire avant de toucher à quoi que ce soit.

## Ce qu'il y a dans le projet

| Élément           | Rôle                                                              |
| ----------------- | ----------------------------------------------------------------- |
| `index.html`      | Le prototype. C'est le fichier qu'on modifie.                     |
| `assets/`         | Les images (pochettes, visuels) et les polices.                   |
| `fichier-unique/` | Le prototype en un seul fichier HTML, autonome.                   |
| `.github/`        | La publication automatique sur GitHub Pages. On n'y touche pas.   |

La branche `gh-pages` contient le site publié. Elle est mise à jour toute seule : on ne travaille jamais dessus.

## Les règles en bref

1. **On ne travaille jamais directement sur `main`.** `main` contient la version validée par toute l'équipe.
2. **Chacun travaille sur sa propre branche**, sur son ordinateur.
3. **On teste en local avant de pousser.** Si ça ne marche pas chez soi, on ne l'envoie pas.
4. **On pousse sa branche au moins une fois par jour**, même si le travail n'est pas fini. Un travail qui reste sur un seul ordinateur peut être perdu.
5. **On fusionne dans `main` quand l'équipe est d'accord.** Pas avant.
6. **On ne supprime et on ne modifie jamais le tag `v0-original`.** C'est la sauvegarde de la version de départ.

## Nommer sa branche

Une branche = une version. Le nom suit toujours le même modèle : `prenom-vN`.

| Personne | Version 1     | Version 2     |
| -------- | ------------- | ------------- |
| Cédric   | `cedric-v1`   | `cedric-v2`   |
| Dragan   | `dragan-v1`   | `dragan-v2`   |
| Quentin  | `quentin-v1`  | `quentin-v2`  |
| Thibault | `thibault-v1` | `thibault-v2` |

Tout en minuscules, sans accent, sans espace, sans `_`. C'est ce qui permet d'avoir une adresse web propre pour chaque version.

## Voir les versions en ligne

Chaque branche poussée est publiée automatiquement sur GitHub Pages, en 2 à 3 minutes.

| Version            | Adresse                                                  |
| ------------------ | -------------------------------------------------------- |
| Version validée    | https://cedricgeorgel.github.io/SonyMusic/               |
| Une branche        | https://cedricgeorgel.github.io/SonyMusic/versions/NOM-DE-LA-BRANCHE/ |

Exemple : la version 1 de Dragan est sur https://cedricgeorgel.github.io/SonyMusic/versions/dragan-v1/

Pour suivre la publication : onglet « Actions » du dépôt sur GitHub. Une coche verte veut dire que c'est en ligne. Quand on supprime une branche, sa version en ligne disparaît aussi.

Le dépôt est public, donc ces pages sont visibles par toute personne qui a le lien.

## La version d'origine (sauvegarde)

La toute première version du prototype est gardée sous le tag `v0-original`. Un tag est une étiquette posée une fois pour toutes sur une version précise du code. Elle ne bouge plus, même quand `main` change.

- **La voir sur GitHub** : menu des branches, onglet « Tags », puis `v0-original`.
- **La télécharger** : onglet « Releases » ou « Tags », puis « Download ZIP ».
- **Repartir de cette version** dans une nouvelle branche :

  ```bash
  git switch -c cedric-v3 v0-original
  ```

## Au quotidien

### La première fois : récupérer le projet

```bash
git clone https://github.com/CedricGeorgel/SonyMusic.git
```

```bash
cd SonyMusic
```

### Commencer une nouvelle version

On part toujours de la dernière version validée :

```bash
git switch main
```

```bash
git pull
```

```bash
git switch -c cedric-v1
```

### Tester en local

Le prototype n'a besoin d'aucune installation.

- **Pour un coup d'œil rapide** : double-cliquer sur `index.html`. Il s'ouvre dans le navigateur.
- **Pour un test identique à la version en ligne** : lancer un petit serveur dans le dossier du projet.

  ```bash
  python3 -m http.server 8000
  ```

  Puis ouvrir http://localhost:8000 dans le navigateur. Pour arrêter le serveur : `Ctrl + C` dans le Terminal.

### Enregistrer et envoyer son travail

```bash
git add .
```

```bash
git commit -m "Ce que j'ai changé, en une phrase"
```

```bash
git push -u origin cedric-v1
```

Après le premier envoi, un simple `git push` suffit.

### Récupérer ce qui a été validé dans `main`

Quand l'équipe a fusionné quelque chose dans `main`, on le récupère dans sa branche :

```bash
git pull origin main
```

### Proposer sa version pour `main`

1. Pousser sa branche.
2. Sur GitHub, ouvrir une « Pull request » de sa branche vers `main`.
3. Montrer la version en ligne à l'équipe.
4. Quand tout le monde est d'accord, on fusionne.
