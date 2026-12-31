THE EDGING CENTER — NEW ENGINE / PROTOTYPE 0.1

Lancement
1. Décompresser l'archive.
2. Ouvrir index.html dans un navigateur moderne (Chrome, Firefox, Safari récent).
3. Cliquer sur Importer JSON et sélectionner l'export Milovana.
4. Choisir une page puis cliquer sur Lancer la page.

Images
Le JSON exporte les références de galerie, pas les fichiers image eux-mêmes.
Dans Gestion des images, coller le locator exact (gallery:UUID/ID), choisir le fichier image local, puis cliquer Associer l'image.
Les associations sont conservées dans le stockage local du navigateur.

Pris en charge dans ce prototype
- Import du JSON et liste des pages.
- Lecture séquentielle des commandes say et image.
- Timers synchrones avec décompte et bouton de saut.
- Choix et commandes intégrées aux choix.
- Goto vers une autre page.
- Métronome BPM de test avec Web Audio.

Non pris en charge à ce stade
- Exécution des scripts eval et de l'API tease.
- Conditions if (les expressions du jeu reposent sur l'environnement Milovana).
- Timers asynchrones, notifications, modules et sauvegarde complète de l'état du jeu.
- Patterns et samples complets de SimpleBeats.

Important
Ceci est un prototype de lecture et de validation technique, pas encore un remplacement complet de Milovana. Le JSON original n'est jamais modifié. Conserver une copie de sauvegarde de tous les exports et médias.
