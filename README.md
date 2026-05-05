# StarsGallery - Application Android Java

## Description du projet

StarsGallery est une application mobile Android développée en Java.

Elle permet d'afficher une galerie de stars sous forme de liste verticale. Chaque star possède une image, un nom et une note affichée avec une barre d'évaluation sous forme d'étoiles.

L'application contient aussi un écran de démarrage animé, une recherche dynamique, un menu de partage et une fenêtre popup permettant de modifier la note d'une star.

## Fonctionnalités principales

- Écran de démarrage animé.
- Affichage d'une liste de stars.
- Utilisation de RecyclerView.
- Images circulaires avec CircleImageView.
- Affichage des notes avec RatingBar.
- Recherche dynamique avec SearchView.
- Menu de partage de l'application.
- Popup personnalisé pour modifier la note.
- Architecture organisée avec plusieurs packages.

## Technologies utilisées

- Java
- Android Studio
- XML
- RecyclerView
- CardView
- CircleImageView
- Glide
- AppCompat
- ConstraintLayout

## Structure du projet

    StarsGallery
    └── app
        └── src
            └── main
                ├── java
                │   └── com.example.starsgallery
                │       ├── adapter
                │       │   └── StarAdapter.java
                │       ├── beans
                │       │   └── Star.java
                │       ├── dao
                │       │   └── IDao.java
                │       ├── service
                │       │   └── StarService.java
                │       ├── ui
                │       │   ├── SplashActivity.java
                │       │   └── ListActivity.java
                │       └── MainActivity.java
                │
                ├── res
                │   ├── drawable
                │   │   ├── img1.png
                │   │   ├── img2.png
                │   │   ├── img3.png
                │   │   ├── img4.png
                │   │   ├── img5.png
                │   │   └── img6.png
                │   │
                │   ├── layout
                │   │   ├── activity_main.xml
                │   │   ├── activity_splash.xml
                │   │   ├── activity_list.xml
                │   │   ├── star_item.xml
                │   │   └── star_edit_item.xml
                │   │
                │   ├── menu
                │   │   └── menu.xml
                │   │
                │   └── values
                │       ├── colors.xml
                │       ├── strings.xml
                │       └── themes.xml
                │
                └── AndroidManifest.xml

## Emplacement des images de stars

Les images utilisées dans l'application doivent être placées ici :

    app/src/main/res/drawable/

Les images utilisées sont :

    app/src/main/res/drawable/img1.png  : image de Vin Diesel
    app/src/main/res/drawable/img2.png  : image de Dwayne Johnson
    app/src/main/res/drawable/img3.png  : image de Paul Walker
    app/src/main/res/drawable/img4.png  : image de Sandra Bullock
    app/src/main/res/drawable/img5.png  : image de Scarlett Johansson
    app/src/main/res/drawable/img6.png  : image de Gal Gadot

Important : les noms des images doivent être en minuscules, sans espace et sans tiret.

Exemples corrects :

    img1.png
    img2.png
    img3.png

Exemples incorrects :

    Img1.png
    img 1.png
    img-1.png

Dans le code Java, les images sont appelées sans l'extension .png.

Exemple :

    android.resource://com.example.starsgallery/drawable/img1

## Emplacement des captures d'écran du README

Pour afficher les captures d'écran sur GitHub, créer un dossier à la racine du projet :

    screenshots/

Placer les captures comme ceci :

    screenshots/liste_stars.png
    screenshots/popup_vin_diesel.png
    screenshots/popup_sandra.png

## Aperçu de l'application

### Liste principale

<img width="393" height="729" alt="image" src="https://github.com/user-attachments/assets/aa5764e9-6f7e-4702-8b3e-74c098969faf" />


### Popup de modification de la note

<img width="392" height="720" alt="image" src="https://github.com/user-attachments/assets/8ad67845-c11e-4d66-a6e5-a254d1cc1e93" />


### Autre exemple de popup

<img width="393" height="727" alt="image" src="https://github.com/user-attachments/assets/f6c70566-5675-41ad-a557-16a4f3abba68" />


## Explication des principales classes

## Star.java

La classe Star représente le modèle de données d'une star.

Elle contient :

- un identifiant ;
- un nom ;
- une image ;
- une note.

Cette classe permet de stocker les informations de chaque acteur ou actrice affiché dans la liste.

## IDao.java

IDao est une interface générique qui définit les méthodes CRUD utilisées dans l'application.

Elle contient les méthodes suivantes :

- create
- update
- delete
- findById
- findAll

Cette interface permet de séparer la logique de gestion des données du reste de l'application.

## StarService.java

StarService représente la couche service de l'application.

Elle permet de :

- créer une liste de stars ;
- ajouter les stars au démarrage ;
- modifier une note ;
- rechercher une star par identifiant ;
- retourner toute la liste des stars.

Cette classe implémente l'interface IDao avec le type Star.

## StarAdapter.java

StarAdapter est l'adapter du RecyclerView.

Il permet de relier les données de StarService avec l'affichage graphique.

Il gère :

- l'affichage de l'image ;
- l'affichage du nom ;
- l'affichage de la note ;
- le filtrage avec la recherche ;
- le clic sur une star ;
- l'ouverture du popup de modification.

## SplashActivity.java

SplashActivity est l'écran de démarrage de l'application.

Elle affiche une image au lancement et applique plusieurs animations :

- rotation ;
- zoom ;
- translation ;
- disparition progressive.

Après quelques secondes, l'application ouvre automatiquement ListActivity.

## ListActivity.java

ListActivity est l'écran principal de l'application.

Elle initialise :

- le RecyclerView ;
- le LinearLayoutManager ;
- le StarAdapter ;
- le menu de recherche ;
- le menu de partage.

## Fichiers XML importants

## activity_splash.xml

Ce fichier contient l'interface de l'écran de démarrage.

Il affiche une image au centre de l'écran.

## activity_list.xml

Ce fichier contient le RecyclerView qui affiche la liste des stars.

## star_item.xml

Ce fichier représente le design d'un élément de la liste.

Chaque élément contient :

- une image circulaire ;
- le nom de la star ;
- une barre de notation.

## star_edit_item.xml

Ce fichier représente le design du popup de modification.

Il contient :

- l'image de la star sélectionnée ;
- une RatingBar modifiable.

## menu.xml

Ce fichier contient le menu de l'application.

Il contient deux actions principales :

- recherche ;
- partage.

## Dépendances utilisées

Les principales dépendances utilisées sont :

    implementation("androidx.recyclerview:recyclerview:1.3.2")
    implementation("androidx.cardview:cardview:1.0.0")
    implementation("de.hdodenhof:circleimageview:3.1.0")
    implementation("com.github.bumptech.glide:glide:4.16.0")
    annotationProcessor("com.github.bumptech.glide:compiler:4.16.0")

## Lancement du projet

Pour exécuter le projet :

1. Ouvrir Android Studio.
2. Ouvrir le projet StarsGallery.
3. Vérifier que les images img1.png à img6.png sont dans :

       app/src/main/res/drawable/

4. Synchroniser Gradle.
5. Lancer l'application sur un émulateur ou un téléphone Android.
6. Tester les fonctionnalités.

## Résultat attendu

Au lancement, l'application affiche un écran animé, puis une liste de stars.

L'utilisateur peut :

- consulter les stars ;
- voir leurs notes ;
- rechercher une star ;
- partager l'application ;
- modifier la note d'une star avec un popup.

## Auteur

Projet réalisé dans le cadre d'un lab Android Java.
