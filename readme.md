# Projet de Manipulation d'Images PPM

## Description du code
Ce programme est une application de traitement d'images au format PPM (Portable Pixmap Format) qui offre plusieurs fonctionnalités de manipulation d'images. Il utilise le format PPM ASCII (P3) et permet différentes opérations sur les images comme l'éclaircissement, le découpage, ou l'application de filtres, etc...

## Membres du groupe
- NGONO Danielle Stéphanie Estelle : Création d'image (1) et Filtre médian (7)
- BELKANN Emmanuel : Découpage d'image (6) et Négatif d'image (4)
- MEGAH NYAA Cindy : Noir et blanc (3)
- OLINGA NYAYA Flamel : Éclaircissement d'image (2)
- DZELAMONYUY Claudette : Affichage taille image (5)


## Fonctionnalités
1. **Création d'image** (NGONO Danielle)
   - Génère une image PPM avec un dégradé
   - Sortie : `image.ppm`

2. **Éclaircissement** (OLINGA Flamel)
   - Augmente la luminosité des pixels
   - Entrée : image source
   - Paramètre : intensité (0-100)

3. **Noir et blanc** (MEGAH NYAA Cindy)
   - Conversion en niveaux de gris

4. **Négatif** (BELKANN Emmanuel)
   - Inverse les couleurs de l'image
   - Format d'entrée : PPM (P3)

5. **Affichage taille** (DZELAMONYUY Claudette)
   - Affiche les dimensions de l'image
   - Format supporté : PPM (P3)

6. **Découpage** (BELKANN Emmanuel)
   - Extrait une portion de l'image
   - Sortie : `cut_image.ppm`

7. **Filtre médian** (NGONO Danielle)
   - Réduit le bruit dans l'image
   - Sortie : `image_median.ppm`

## Format de fichier
- Format PPM ASCII (P3)
- RGB sur 256 niveaux (0-255)
- En-tête : `P3\n<largeur> <hauteur>\n255\n`

## Compilation et exécution
```bash
gcc main.c -o TP_PPM
./TP_PPM
```

## Menu principal
```
--Bienvenue dans la manipulation des images PPM--
1. Afficher l'image utilisée
2. Éclaircir les pixels
3. Passer en noir et blanc
4. Le négatif de l'image
5. Afficher la taille de l'image
6. Découper et Afficher une partie de l'image
7. Filtre médian
0. Quitter
```

## PLUS D'INFORMATIONS
- Le programme utilise exclusivement le format PPM ASCII (P3)
- Gestion des erreurs basiques (lecture/écriture fichiers)
- Traitement pixel par pixel
- Allocation dynamique pour le filtre médian
