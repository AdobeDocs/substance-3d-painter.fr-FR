---
helpx_url: "https://helpx.adobe.com/fr/substance-3d-painter/release-notes/know-issues.html"
breadcrumb-title: ""
description: Passez en revue les problèmes connus pour que Substance 3D Painter reste informé des limitations actuelles et des solutions de contournement dans la dernière version.
helpx_creative_field: ""
helpx_description: Substance 3D Painter
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Problèmes connus
user-guide-description: ""
user-guide-title: ""
source-git-commit: b3f1628354631ca5297217cac7895b242f8b9392
workflow-type: tm+mt
source-wordcount: '1010'
ht-degree: 0%
---

# Problèmes connus

Cette page répertorie tous les problèmes connus actifs présents dans la version 12.2.0 de Substance 3D Painter :

* `[Baking]` AO incorrect sur les cubes simples
* `[Baking]` L&#39;interprétation du suffixe de correspondance par nom est incorrecte
* `[Baking]` seams Uv n&#39;apparaissent pas après la réimportation de mes
* `[Baking]` artefacts de type Grille avec certains paramètres
* `[Baking]` trous de géométrie de Cage lors de la peinture sur un Îlot UV
* La Cage `[Baking]` disparaît lors du passage du mode cage de Peinture au mode Automatique

* `[Engine]` Erreur lors de l&#39;utilisation des Matériaux adaptables si le Jeu de textures n&#39;a pas de vignette 1001
* `[Engine]` Peindre avec l&#39;outil Clone dans des couleurs de décalage de couche normales de manière incorrecte
* Le masque de géométrie `[Engine]` affiche des artefacts aux bordures de l&#39;UV avec des calques instanciés
* Périphérique GPU `[Engine]` perdu lors du recalcul de piles de calques spécifiques
* `[Engine]` problèmes de couleur avec les couches utilisateur utilisées dans les filtres personnalisés à l’aide du point d’ancrage

* `[Substance]` plusieurs fautes d&#39;orthographe dans les ressources
* `[Substance]` condition d&#39;espace vide pour la visibilité
* Le chargement des paramètres prédéfinis `[Substance]` pour certains matériaux prend trop de temps
* `[Substance]` ne peut pas importer une ressource avec des utilisations mixtes

* `[Color Management]` liaisons incompatibles avec le générateur non utilisé dans le masque
* La sortie du filtre `[Color Management]` n&#39;est pas correctement prise en compte
* `[Color Management]` les conversions de l’espace colorimétrique HDR avec ACE sous Linux produisent des couleurs condensées

* `[Mac]` `[OpenPBR]` artefacts de Texture dans le viewport avec des valeurs d&#39;échelle de rayon de sous-surface spécifiques
* `[Mac]` `[Baking]` Problème de performances lors du viewport en mode baking avec la peinture à la cage
* Le biais de Mipmap `[Mac]` du filtrage de Texture dans les paramètres d&#39;affichage n&#39;a aucun effet

* Les ressources `[Shelf]` sont utilisées de manière incorrecte si elles sont placées dans un dossier portant un nom spécifique
* `[Shelf]` `[Substance]` Données utilisateur non prises en compte pour la génération des vignettes d&#39;étagère

* Le paramètre « caméra_vp_matrix_inverse » `[Shader]` n&#39;est pas reconnu
* Le canal `[Shader]` user0 ne peut toujours pas être lu en tant que sRVB avec un shader spécifique

* Faute de frappe `[Scripting]` `[Javascript]` « Désactivé » lors de la spécification du paramètre dithering dans les fonctions d&#39;exportation
* `[Scripting]` `[Python]` diverses fautes de frappe dans le module substance_painter.project

* `[Export]` exportations GLTF de taille incorrecte
* `[Export]` Sbsar exporté à partir d&#39;un projet à l&#39;aide de l&#39;OpenPBR avec des utilisations ASM

* L&#39;Height `[Path]` fusionnant de nombreux tracés peut provoquer des artefacts
* Problème de visibilité de la sélection carrée bleue `[Path]`

* Le projet `[Single Channel View]` enregistré en mode base color semble plus sombre après la mise à jour de la version de Painter
* Le projet `[Single Channel View]` enregistré en mode base color semble plus sombre après la mise à jour de la version de Painter

* Décalage du curseur `[Viewport]` en bas du viewport du mode baking
* `[Viewport]` Le glissement de la sélection de remplissage polygone d&#39;une fenêtre à une autre peut entraîner des décalages de viewport

* `[Python]` Certaines fonctions obsolètes génèrent un avertissement mais ne disent pas qui elles sont
* `[Python]` `[Documentation]` noms de canaux incorrects répertoriés dans la classe OpenPBR 11

* `[gltf]` Impossible d&#39;ouvrir les fichiers exportés via Babylon Exporteur
* `[Displacement]` Problème lors de la peinture
* `[Polygon Fill Tool]` Sélection incorrecte avec la symétrie
* Les traits `[2D view]` n’apparaissent pas toujours lorsque vous peignez
* `[Console]` symboles associés à raccourci ne peuvent pas être écrits
* Le message d&#39;erreur `[LOG]` est incorrect lors de l&#39;échec de l&#39;exportation
* Le Pochoir `[3D View]` ne fonctionne pas sur les objets dupliqués
* `[Resource updater]` Les différentes ressources de l&#39;étagère portant le même nom sont lues comme une seule ressource
* `[Sample]` caméra rompue dans l’exemple d’aperçu
* `[Instancing]` `[Projection]` Lors de la sélection d&#39;une instance dans proj planaire, un autre proj planaire est sélectionné sur un autre jeu de textures
* `[Slider]` entrées numériques désélectionnées lorsque le curseur quitte la fenêtre
* `[Anchor point]` références rompues lors de la copie et du collage du contenu du masque
* `[Mesh export]` Ne pas prendre en compte les nouveaux noms de jeu de textures
* `[Anchor Points]` couleur incorrecte lors de l&#39;utilisation dans le générateur
* Le baker Map id `[Bakers]` ne prend pas en compte le Matériau physique 3ds Max 2021
* `[UV Tiles]` Aucun message d&#39;erreur lors du chevauchement d&#39;espaces d&#39;UV avec un maillage spécifique
* `[GLTF]` `[Crash]` La création d&#39;un projet avec un fichier gltf compressé provoque un crash
* Les mappages de position `[UV Tile sequence]` ne sont pas importés correctement
* Le masque de combinaison d&#39;Heights `[UVTiles]` n&#39;est pas actualisé avec le masque de Tuile UV
* `[Import]` Impossible d&#39;importer un fichier obj avec des valeurs « nan »
* Le nom `[Texture Set]` peut être vide
* `[Layer stack]` Copier dans le masque basculer vers le mode de matériau
* Faute de frappe `[UI]` dans les paramètres du créateur de pinceaux
* `[Texture Set Settings]` Nom d&#39;instance de shader incorrect après un renommage
* `[Blending]` Les modes de fusion Couleur et Saturation modifient également la luminosité
* `[Librairies]` Largeur des recherches enregistrées et des fenêtres de filtrage par chemin d&#39;accès non enregistrées lorsque modifiées
* `[Geometry mask]` Problème lors de la réimportation du maillage et du calque d’instance
* Espace colorimétrique `[Color management]` introuvable lorsque la mosaïque 1001 est manquante
* displacement `[Export mesh]` non exporté avec des UV définis
* `[RedHat]` problèmes de sélecteur de couleurs
* Le menu contextuel `[Regression]` `[UI]` est trop petit sur l&#39;écran HD
* `[Resources]` maps de maillage importées sont ignorées par la mise à jour automatique
* L&#39;aperçu de l&#39;espace de mélange de couleurs `[User Channels]` est incorrect
* La sélection de géométrie `[Mask]` est toujours active après le passage en mode baking
* Les icônes `[Sonoma]` n&#39;apparaissent pas dans les menus
* `[USD]` attribution usda incorrecte dans certains cas
* `[Polygon Fill]` La modification de l&#39;espace colorimétrique de la base color ne met pas à jour le sélecteur de couleurs
* `[UV Padding]` artefacts lors de la mise à l&#39;échelle de la texture de 4k à 8k lors de l&#39;exportation
* Problèmes d’échelle `[FBX]`
* `[Texture set list]` Tuiles UV peuvent être sélectionnées en même temps qu&#39;un jeu de textures
* `[Paint Properties]` Le clic droit dans la fenêtre Propriétés de la peinture n&#39;ouvre pas le menu contextuel des paramètres prédéfinis
* La fenêtre contextuelle Enregistrer `[Project]` apparaît à la fermeture même lorsque le projet n’a pas été modifié
* `[Library]` Painter peut être bloqué lors de la génération de vignettes de maps d&#39;environnement
* `[Windows]` `[Nvidia]` La génération d&#39;aperçus de pinceau et de matériau peut entraîner une TDR.
* `[Mesh import]` bitangents incorrects ne sont pas identifiés
* Les ressources non carrées sont étirées lorsqu’elles sont utilisées dans les emplacements de la couche de pinceau
* Échec du décodage de la substance
* Les UV non parfaitement superposés peuvent créer des artefacts
* Normales de maillage non valides avec certains éléments fbx
* La vue n&#39;est pas mise à jour lors de la modification du canal affecté par un niveau
* Les projets comportant un seul jeu de textures sont rouverts en mode Base color solo
* L’interface utilisateur du bouton de canal dans les propriétés de Matériau/peinture peut être rompue
* L’ordre des canaux dans Propriétés peut être rompu
* Les contours réalisés dans les versions L16F et RBG16F peuvent afficher des artefacts
* Le comportement du bouton de restauration n’interagit pas avec la clé de verrouillage dans les paramètres de caméra
* Photoshop export ignore la sélection du masque de géométrie
* La Pente de flou et le filtre de déformation dépendent de la résolution du jeu de textures
* Les mappages sans nom sont créés en dehors du dossier d’exportation
* Le pochoir n’est pas mis à jour lors de la modification du paramètre prédéfini de pinceau
* Problème de transparence sur les fichiers PSD
* Les modifications des paramètres de pinceau de la barre d’outils contextuelle n’apparaissent pas dans l’historique
* Impossible de renommer ou de supprimer les paramètres prédéfinis d’exportation si vous les avez déjà supprimés et recréés lors de cette session
* Dans certains cas, le mappage des canaux ne fonctionne pas pour l’aperçu de l’outil projection
* L’augmentation de la résolution de jeu de textures de 2k à 4k sur les projets lourds entraîne la perte des informations sur les canaux

## Stabilité

* `[Crash]` Cliquer sur la liste de Jeux de textures après la création du projet qui a échoué provoque un crash
* `[Crash]` crash d&#39;erreur critique lorsque le même projet est ouvert deux fois
* `[Crash]` Sélectionnez « Exporter le maillage » lorsque le chargement du maillage a échoué
* `[Crash]` Clic sur « Commencer à peindre » après avoir essayé d’ouvrir un ancien projet
* `[Crash]` La création de textes très longs dans le crash de la boîte à ruban
* `[Crash]` Retour au mode peinture après la perte de l&#39;appareil lors du baking
* `[Crash]` Quitter Painter après avoir annulé l&#39;exportation des mappages
* `[Crash]` L&#39;exportation d&#39;un maillage avec des symboles spéciaux dans le nom de la caméra peut entraîner un crash
* `[Crash]` Réimporter le maillage après avoir copié le contenu
