---
title: "Streamlit partie 1 - Les bases"
description: "Découvre les bases de Streamlit : installation, première application, textes, entrées utilisateurs et médias."
show_toc: true
---

Dans cette ressource, nous allons explorer les bases de Streamlit. Streamlit est une bibliothèque open-source en Python conçue pour simplifier la création d'applications web interactives. Avec Streamlit, les développeurs peuvent transformer facilement leurs scripts Python en applications web dynamiques, sans avoir besoin de compétences particulières en développement web.

![](images/streamlit-intro.jpg)

## Objectifs

- ✅ Installer Streamlit.
- ✅ Savoir créer et exécuter un script Streamlit.
- ✅ Être en mesure d'ajouter des éléments de texte, des boutons, des entrées utilisateurs et des médias.

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.2 Pandas - Slicing"](https://simplonco.github.io/data-1-2-pandas-slicing/)

## Comprendre ce qu'est une application web ?

Un site web - [aussi appelé site internet par erreur 😱](https://ctrlc.fr/site-internet-ou-site-web-difference/) - est de manière concrète un fichier ayant l'extension **.html**. Le logiciel qui permet d'ouvrir ces fichiers est appelé **navigateur web**.

![](images/navigateur-web.gif)

Dans le fichier **.html** on écrit des informations à l'usage du navigateur en utilisant 3 langages :

- **HTML (HyperText Markup Language) :** C'est le langage de base de toutes les pages web. Il définit la structure et le contenu d'une page web, tels que les titres, les paragraphes, les images et les liens hypertextes...
- **CSS (Cascading Style Sheets) :** Il est utilisé pour styliser l'apparence d'une page web. Il permet de contrôler la couleur, la police, la mise en page et d'autres aspects visuels d'une page web. Il permet par exemple de rendre la page web responsive, ce qui signifie que la disposition des éléments s'adapte en fonction de la taille de l'appareil (téléphone, tablette, ordinateur...).

![](images/responsive.gif)

- **JavaScript :** C'est un langage de programmation (le seul compris par le navigateur web, le HTML et le CSS sont plutôt des langages de balisage) qui permet d'ajouter des fonctionnalités interactives à une page web. Il permet de créer des animations et de gérer les interactions avec les utilisateurs (on les appelle des événements). Si tu te rends sur le site d'[Apple](https://www.apple.com/fr/apple-vision-pro/) tu verras des animations qui apparaissent au fur et à mesure que tu scrolles. C'est grâce au JavaScript que ces éléments dynamiques sont possibles.

Celui qui maîtrise ces 3 langages est appelé [**Développeur Web Front-end**](https://anakine.io/fiches-metiers-tech/tout-savoir-sur-le-metier-de-developpeur-front-end/). Cela demande du temps.

L'avantage de Streamlit ? Streamlit lance un petit serveur Python qui affiche ton script dans le navigateur, avec un résultat propre et responsive, sans que tu aies à apprendre le HTML, le CSS et le JavaScript !!!

## Installer Streamlit

Une bonne pratique consiste à créer un environnement virtuel pour chaque projet et à y installer les bibliothèques nécessaires à sa réalisation.

````stepper
# Etape 1
Créer un dossier pour ton projet (par exemple `hello-streamlit`) et l'ouvrir dans VS Code (menu **File > Open Folder…**).
# Etape 2
Ouvrir le terminal sur VS Code (menu **Terminal > New Terminal**). Il s'ouvre dans le dossier de ton projet.
# Etape 3
Créer l'environnement virtuel du projet, dans un dossier `.venv` :
```bash
python -m venv .venv
```
Sur macOS/Linux, si la commande `python` n'existe pas, utilise `python3`.
# Etape 4
Activer l'environnement virtuel.
Sur macOS/Linux :
```bash
source .venv/bin/activate
```
Sur Windows :
```bash
.venv\Scripts\activate
```
Le nom `(.venv)` apparaît alors au début de la ligne de ton terminal.
# Etape 5
Installer streamlit dans cet environnement.
```bash
pip install streamlit
```
# Etape 6
Tester l'installation.
```bash
streamlit hello
```
````

Félicitations, tu as installé Streamlit avec succès.

## Créer et exécuter ta première application Streamlit

````stepper
# Etape 1
Dans VS Code, rester dans le dossier de ton projet (celui qui contient `.venv`).
# Etape 2
Créer un nouveau fichier Python, par exemple app.py.
# Etape 3
Ajouter le code suivant dans ton fichier :
```python
import streamlit as st
st.write("Hello World")
```
# Etape 4
Sélectionner l'interpréteur Python de ton environnement virtuel : clique sur la version de Python en bas à droite de VS Code (ou `Ctrl+Shift+P` / `Cmd+Shift+P` puis **Python: Select Interpreter**) et choisis celui de `.venv` (`./.venv/bin/python` sur macOS/Linux, `.\.venv\Scripts\python.exe` sur Windows). La liste proposée sur ta machine sera différente de la capture.
![](images/choix-interpreteur.png)
# Etape 5
Vérifier que l'environnement est toujours activé dans le terminal (`(.venv)` au début de la ligne), sinon l'activer comme lors de l'installation.
# Etape 6
Dans le terminal, taper la commande suivante (en remplaçant `nomFichier.py` par le nom de ton fichier, par exemple `app.py`) :
```bash
streamlit run nomFichier.py
```
Normalement, l'application se lancera automatiquement dans ton navigateur web.
````

Félicitations ! Tu as créé ta première application Streamlit.

## Ajouter du texte

Voici les fonctions principales qui te permettront d'ajouter du texte sur tes applications :

```python
import streamlit as st
import pandas as pd

# Titre principal de l'application (affiché en haut de la page)
st.title("The title of my page")

# Titre de section important (taille 1)
st.header("An Important Header")

# Sous-titre (taille 2), utile pour organiser le contenu par sous-sections
st.subheader("A Secondary Header")

# Affiche une ligne de texte simple (sans mise en forme particulière)
st.text("My classic text")

# Affiche du texte avec mise en forme Markdown
st.markdown(''':rainbow: :rainbow[My markdown]''')  # Ici, un effet arc-en-ciel est appliqué

# Affiche un dataframe (st.write accepte plusieurs arguments et plusieurs types de données)
st.write(
    pd.DataFrame({
            "Cards": ['Name 1', 'Name 2', 'Name 3', 'Name 4'],
            "Quantity": [0, 1, 0, 3]}
    )
)
```

![](images/rendu-texte.png)

Streamlit lit tout le script ligne par ligne et de haut en bas. Chaque fonction correspond à un élément visuel sur la page.

À chaque interaction (clic, saisie…), Streamlit réexécute tout ton script de haut en bas. Garde ce principe en tête : il explique le comportement des boutons et des entrées utilisateurs que tu vas découvrir.
{:.alert-info}

Il existe d'autres options (plus secondaires) pour écrire du texte formaté, je te laisserai les [découvrir](https://docs.streamlit.io/develop/api-reference/text#formatted-text) par toi-même si tu le souhaites.

Dans les exemples suivants, on suppose que `streamlit` est déjà importé (`import streamlit as st`) en haut de ton fichier.
{:.alert-info}

## Ajouter des entrées utilisateurs

Streamlit facilite l'ajout d'interactivité à tes applications en permettant l'intégration directe d'éléments comme des boutons, des sliders ou des champs de texte pour recueillir les saisies des utilisateurs.

**1. Les boutons**

Il existe différents types de [boutons](https://docs.streamlit.io/develop/api-reference/widgets#button-elements) dans Streamlit. Je me concentrerai uniquement sur le bouton standard pour cette explication, mais le principe reste identique pour tous les autres boutons.

La commande [st.button](https://docs.streamlit.io/develop/api-reference/widgets/st.button) te permet d'afficher un bouton. Le paramètre `label` permet de définir le contenu du bouton.  
Exemple :

```python
if st.button("Ajouter"):
    st.write("+1")
```

![](images/bouton.png)

`st.button` renvoie `True` seulement pendant l'exécution qui suit le clic : quand tu cliques, Streamlit réexécute le script, le bouton vaut `True` et « +1 » s'affiche. À la prochaine interaction, le script est réexécuté, le bouton revaut `False` et « +1 » disparaît.

**2. Les entrées utilisateurs de sélection**

Il existe différents types de ["sélecteurs"](https://docs.streamlit.io/develop/api-reference/widgets#selection-elements) dans Streamlit. Nous allons voir ensemble ces "sélecteurs".

Exemple :

```python
# La commande st.checkbox te permet d'afficher une case à cocher. Plusieurs checkbox peuvent être cochées en même temps.
st.checkbox(label = "Tu es incollable sur l'univers du Roi lion.") # label : paramètre (facultatif à écrire) qui permet d'afficher le contenu associé
st.write('___')  # Ligne de séparation pour aérer l'interface visuellement.

# La commande radio permet à l'utilisateur de choisir UNE seule réponse parmi plusieurs propositions.
st.radio("Est-ce que Le Roi lion est le meilleur Disney ?",
         ['Oui !', 'Evidemment !', 'La question ne se pose même pas.']) # Les réponses possibles sont stockées dans une liste
st.write('___')

# Un interrupteur (toggle). Il s'agit d'un bouton on/off.
st.toggle("Tu as vu Le Roi lion", value=True) # Ici, il est activé par défaut (value=True).
st.write('___')

# Un menu déroulant où l'utilisateur peut sélectionner une seule option.
st.selectbox("Qui a tué Mufasa ?",
             ['Simba', 'Scar', 'Zazu'])
st.write('___')

# Une liste à choix multiples. L'utilisateur peut sélectionner plusieurs réponses à la fois.
st.multiselect("Quels sont tes personnages favoris ?",
               ['Simba', 'Mufasa', 'Scar', 'Nala'])
st.write('___')

# Un curseur avec des valeurs textuelles. L'utilisateur choisit son appréciation du film.
st.select_slider("Donne ton appréciation sur Le Roi lion",
                 ['Mauvais', 'Bon', 'Excellent'],
                 value='Excellent') # Paramètre permettant de positionner le curseur par défaut sur "Excellent"
```

![](images/selecteurs.png)

**3. Les champs textuels**

Il existe principalement deux types de [champs textuels](https://docs.streamlit.io/develop/api-reference/widgets#text-input-elements) dans Streamlit : [st.text_input](https://docs.streamlit.io/develop/api-reference/widgets/st.text_input) et [st.text_area](https://docs.streamlit.io/develop/api-reference/widgets/st.text_area), ces derniers permettent à l'utilisateur de rentrer du texte. La seule différence réside dans le fait que `st.text_input` est un champ monoligne, tandis que `st.text_area` permet la saisie de texte sur plusieurs lignes. À ce stade, plus besoin d'expliquer l'utilisation du paramètre `label` 😄.  
Exemple :

```python
st.text_input("Quel est le titre de ton film favori ?", "Le Roi lion :D")

st.text_area("Peux-tu expliquer pourquoi c'est ton film favori")
```

![](images/champs-textuels.png)

**4. Les entrées utilisateurs numériques**

Il existe deux types de [champs numériques](https://docs.streamlit.io/develop/api-reference/widgets#numeric-input-elements) dans Streamlit : [st.number_input](https://docs.streamlit.io/develop/api-reference/widgets/st.number_input) et [st.slider](https://docs.streamlit.io/develop/api-reference/widgets/st.slider).

La commande `st.number_input` permet à l'utilisateur de rentrer une valeur numérique. De plus, deux boutons sont ajoutés permettant d'augmenter ou de diminuer directement la valeur. Il est possible de définir les bornes minimales et maximales en utilisant respectivement les paramètres `min_value` et `max_value`. Le paramètre `step` permet de changer l'intervalle entre les valeurs.

La commande `st.slider` fonctionne comme `st.select_slider` sauf qu'elle n'accepte que les types : `int`, `float`, `date`, `time` et `datetime`.  
Exemple :

```python
from datetime import date

st.number_input("Tu en possèdes :", min_value=0)
st.slider("Sélectionne la plage de dates :",
           min_value=1923,
           max_value=date.today().year,
           value=(1923, date.today().year)
          )
```

![](images/entrees-numeriques.png)

**5. Les entrées utilisateurs Date et Time**

Il existe deux types de [champs temporels](https://docs.streamlit.io/develop/api-reference/widgets#date-and-time-input-elements) dans Streamlit : [st.date_input](https://docs.streamlit.io/develop/api-reference/widgets/st.date_input) et [st.time_input](https://docs.streamlit.io/develop/api-reference/widgets/st.time_input). Ces derniers fonctionnent comme une `st.selectbox` sauf qu'ils proposent respectivement un calendrier et une heure.  
Exemple :

```python
from datetime import time

st.date_input("Sélectionne ta date de naissance")

st.time_input("Configure une alarme à ", time(7, 30))
```

![](images/date-et-heure.png)

**6. La récupération des données entrées utilisateurs**

Streamlit permet de collecter et de traiter les entrées utilisateurs à l'aide de variables. Tu peux ainsi stocker ces données et les réutiliser dans le reste de ton script Streamlit.  
Exemple :

```python
st.text('TODO list')
task1 = st.checkbox("Lire un livre")
task2 = st.checkbox("Développer mes projets")
task3 = st.checkbox("Me promener")

st.write("\n\n")

if task1 and task2 and task3:
    st.write("Bravo, tu as réalisé tous tes objectifs du moment. :sunglasses:")
elif task1 or task2 or task3:
    st.write("Tu es sur la bonne voie, continue comme ça. :smile:")
else:
    st.write("Tu dois revoir tes priorités, "
             "tu n'as encore réalisé aucune de tes tâches. :pleading_face:")
```

![](images/todo-list.png)

Il existe d'autres entrées utilisateurs, je te laisserai les [découvrir](https://docs.streamlit.io/develop/api-reference/widgets#other-input-elements) par toi-même si tu le souhaites.

## Ajouter des médias

Il est facile d'intégrer des images, des vidéos et des fichiers audios directement dans tes applications Streamlit.

**1. Les images**

La commande [st.image](https://docs.streamlit.io/develop/api-reference/media/st.image) te permet d'afficher une image ou une liste d'images. Le chemin de l'image peut être relatif (en local sur ton ordinateur) ou un lien URL.  
Exemple :

```python
st.image("logo.png")
```

![](images/image.jpg)

**2. Les vidéos**

La commande [st.video](https://docs.streamlit.io/develop/api-reference/media/st.video) te permet d'afficher un lecteur vidéo. Le chemin de la vidéo peut être relatif (en local sur ton ordinateur) ou un lien URL.  
Exemple :

```python
st.video("video.mp4")
```

![](images/video.png)

**3. Les fichiers audios**

La commande [st.audio](https://docs.streamlit.io/develop/api-reference/media/st.audio) te permet d'afficher un lecteur audio. Tu peux lui passer directement le chemin du fichier (ou un lien URL), ou lui passer les octets du fichier.  
Exemple :

```python
st.audio("music.mp3")
```

![](images/audio.png)

## Challenge

Crée une application Streamlit qui ressemblera aux images ci-dessous :

![](images/challenge-1.png)

![](images/challenge-2.png)

![](images/challenge-3.png)

![](images/challenge-4.png)

- Remplace **PRENOM** dans le titre par ton prénom.
- Tu utiliseras le dataset [**taxis**](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/taxis.csv).
- L'utilisateur pourra choisir un arrondissement de récupération. La colonne à utiliser est `pickup_borough`. En fonction du choix de l'arrondissement, l'image se modifiera (les images peuvent être différentes de l'exemple).
- Pour obtenir la liste des arrondissements à proposer, utilise `df['pickup_borough'].unique()` : cette méthode renvoie les valeurs distinctes d'une colonne.
- La colonne `pickup_borough` contient des valeurs manquantes (affichées `nan`) : prévois une image par défaut.

### Critères de réussite

- L'application se lance avec `streamlit run` et reproduit le comportement des captures (titre, menu déroulant des arrondissements, message, image qui change, cas des valeurs manquantes).

---

[Voir la solution](solution){:.alert-info}
