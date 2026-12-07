
# Portfolio - Hary Tahiana ANDRIATORAKA

Portfolio personnel présentant mon parcours, mes compétences
et mes projets en systèmes embarqués.

Diplômé d'un Master 2 Systèmes embarqués et systèmes intégrés
à l'Université Bretagne Sud, j'ai réalisé ma deuxième année
en alternance au Lab-STICC.

## Domaines techniques

- Développement C/C++
- Linux embarqué
- ROS 2
- NVIDIA Jetson
- IA embarquée et vision stéréo
- STM32 et FreeRTOS

## Structure du projet

- `index.html` présente le profil et les cartes des projets.
- `projects/` contient les fiches détaillées. `projects/pong-fpga.html` sert de référence.
- `css/styles.css` définit les styles généraux, dont la navigation, la palette et les polices.
- `css/projects.css` fournit les composants partagés des cartes et des fiches projets.
- `assets/img/` contient les visuels communs. `assets/projects/` contient les visuels propres à chaque projet.
- `js/` contient les scripts du site.

## Ajouter une fiche projet

1. Créer une page `projects/nom-du-projet.html` à partir de la structure de Pong, avec un nom court en minuscules séparé par des tirets.
2. Relier la page à `../css/styles.css` et `../css/projects.css`. Garder les sections utiles au projet et s’en tenir aux informations vérifiables.
3. Placer les visuels approuvés dans `assets/projects/nom-du-projet/` et les référencer avec des chemins relatifs. Conserver les rapports, les sources privées et les documents de travail hors du dépôt.
4. Ajouter un lien vers la fiche dans la carte de `index.html`, puis tester les deux pages sur ordinateur et mobile.

## Exécution locale

Ouvrir `index.html` dans un navigateur ou servir la racine du dépôt avec un serveur HTTP local, par exemple Live Server dans VS Code.

## Branches Git

`develop` sert aux changements et à leur vérification. `main` contient la version stable publiée par GitHub Pages. Les changements passent de `develop` à `main` après la revue du contenu, des visuels et du rendu.

## Portfolio en ligne

https://hary-t.github.io/Portfolio/
