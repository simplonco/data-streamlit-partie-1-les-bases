---
title: "Streamlit partie 1 - Les bases - Solution"
description: "Solution du challenge : une application Streamlit qui affiche une image selon l'arrondissement de récupération choisi dans le dataset taxis."
show_toc: true
parent: "Streamlit partie 1 - Les bases"
---

Voici une solution possible du challenge. Ce n'est pas la seule : si ton application se comporte comme sur les captures, ton code est tout aussi valable !

## Préparer le projet

Dans le dossier de ton projet (avec ton environnement virtuel `.venv` activé), crée :

- un fichier `app.py` ;
- un dossier `images` qui contient une image par arrondissement (`manhattan.jpg`, `brooklyn.jpg`, `queens.jpg`, `bronx.jpg`) et une image par défaut (`inconnu.png`).

Tu peux choisir les images que tu veux, et leur donner d'autres noms : il suffit d'adapter les chemins dans le code. Tu peux aussi utiliser des liens URL d'images à la place des fichiers locaux.
{:.alert-info}

Pandas est installé automatiquement avec Streamlit : tu n'as rien de plus à installer.

## Le code de l'application

```python
import streamlit as st
import pandas as pd

# Chargement du dataset taxis
url = "https://raw.githubusercontent.com/mwaskom/seaborn-data/master/taxis.csv"
df = pd.read_csv(url)

# Titre avec ton prénom
st.title("Bienvenue sur le site web de Camille")

# Liste des arrondissements de récupération (valeurs uniques de la colonne)
arrondissements = df["pickup_borough"].unique()

# Menu déroulant
choix = st.selectbox("Indique ton arrondissement de récupération", arrondissements)

st.write("Tu as choisi :", choix)

# Une image par arrondissement
images = {
    "Manhattan": "images/manhattan.jpg",
    "Brooklyn": "images/brooklyn.jpg",
    "Queens": "images/queens.jpg",
    "Bronx": "images/bronx.jpg",
}

# Si l'arrondissement n'est pas dans le dictionnaire (valeur manquante nan),
# on affiche l'image par défaut
if choix in images:
    st.image(images[choix])
else:
    st.image("images/inconnu.png")
```

Lance l'application depuis le dossier du projet :

```bash
streamlit run app.py
```

## Explications

- `df["pickup_borough"].unique()` renvoie la liste des valeurs différentes de la colonne : `Manhattan`, `Queens`, `nan`, `Bronx` et `Brooklyn`. Le `nan` correspond aux trajets dont l'arrondissement de récupération est inconnu (valeur manquante).
- `st.selectbox` affiche ces valeurs dans un menu déroulant et renvoie celle que l'utilisateur a choisie. Chaque fois qu'il change de choix, Streamlit réexécute tout le script de haut en bas : la variable `choix` contient alors la nouvelle valeur, et le message et l'image sont mis à jour.
- Le dictionnaire `images` associe chaque arrondissement au chemin de son image. Le test `choix in images` vérifie si l'arrondissement fait partie des clés du dictionnaire.
- La valeur manquante `nan` n'est pas une clé du dictionnaire : c'est donc le `else` qui s'exécute et qui affiche l'image par défaut.

Les chemins des images sont relatifs au dossier depuis lequel tu lances `streamlit run`. Lance donc la commande depuis le dossier du projet, celui qui contient `app.py` et le dossier `images`.
{:.alert-warning}
