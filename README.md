# Drift en montagne – Face B (album : Col du Drift)

Ancien nom : Drift King.

Jeu de drift 3D sur une route de montagne au coucher du soleil, jouable dans le navigateur.

**▶ Démo en ligne : [https://yoannservices.github.io/face-b/](https://yoannservices.github.io/face-b/)**

## Fonctionnalités

- Entrez en virage avec de la vitesse et tenez la glisse le plus longtemps possible
- Score et combo, perdu si vous touchez la glissière
- Meilleur score enregistré (`localStorage`)

## Commandes

| Touche | Action |
|---|---|
| ↑ / Z / W | Accélérer |
| ↓ / S | Freiner |
| ← → / Q D | Tourner |
| Espace | Frein à main |
| R | Replacer la voiture |
| C | Changer de vue (poursuite, éloignée, capot) |
| Clic + glisser | Tourner la caméra autour de la voiture |

## Lancer en local

Aucune installation : ouvrez `index.html` dans un navigateur, ou servez le dossier `web/` :

```bash
npx --yes http-server . -p 5180 -c-1 -o
```

puis http://localhost:5180/loisirs/drift-montagne-face-b/

## Structure

- `index.html`, `style.css`
- `js/main.js` : le jeu

## Technologies

HTML, CSS et JavaScript ; rendu 3D avec [Three.js](https://threejs.org/) r186 (chargé depuis un CDN par `assets/three-compat.js`). Sans étape de build.

---

Fait partie de [Mes Projets](https://yoannservices.github.io/) · [Portfolio](https://yoannservices.github.io/portfolio/) · par [@yoannservices](https://github.com/yoannservices)

## Fiche technique

Résumé de ce que fait le code, tenu à jour à chaque modification : le lire suffit pour vérifier une information sans relire tout le jeu.

- **Code** : un seul fichier, `js/main.js` (script classique chargé par `../../assets/three-compat.js`, Three.js r186).
- **Voiture** : `assets/models/ferrari-458.glb` (Ferrari 458 Italia 2015, Tyler_Dave, CC-BY), cadrée par `fitGLB(g, 4.53, 0)` : avant du modèle sur +Z = avant du jeu. Carrosserie = matériau `Material.001`, teinte `0x1fb5b0`. Roues : `rigWheels` (nœuds `bone_wheel_*`) puis `poseWheel` : rotation `f1·dt/0.38`, braquage `steer × 0.5` (× 0.6 au-dessus de 25 m/s).
- **Caméras (C, fonction `cam()`)** : 0 Poursuite (distance 7,2 + vitesse × 0,05, hauteur 2,6 ; roulis et champ de vision qui suivent la vitesse) ; 1 Éloignée (distance et hauteur × 1,7) ; 2 Capot (point (0 ; 1,12 ; 0,75) du repère voiture, regard vers (0 ; 0,95 ; 12), champ 70°). Clic + glisser = orbite, retour derrière la voiture après 1,5 s sans glisser.
- **Sauvegarde** : meilleur score dans `localStorage` clé `cdd_best` ; volume dans `cdd_vol` ; réglages graphiques dans `site.quality.v2` (`assets/quality.js`).
- **DA** (passe 2) : autoradio de nuit, sobre. Accueil = la scène 3D réelle, assombrie à gauche, avec une seule jaquette de cassette droite (`#menu-start`, pistes A = vue de départ, pistes B = Réglages/Commandes, bouton `#go` « Jouer »). Pause et réglages = façade d'autoradio noire, affichage ambre (`#menu-pause`). HUD = score, cadran de combo et vitesse en ambre (`#hud`). Polices : Oswald (titres, chiffres) et Barlow (interface, 14 px minimum). Palette : noir, papier crème, ambre, orange brûlé pour le seul bouton principal. Fichiers : `index.html`, `style.css`, `js/main.js`. Retirés en passe 2 : bobines et bande magnétique du HUD, afficheurs à segments, cassette dessinée, décor vectoriel.
- **Qualité** : `js/main.js` charge `assets/perf.js` (patch du renderer, avant sa création) ; Réglages écrit dans `Q` de `assets/quality.js`, puis `save()` et l'événement `gamesettings`.
- **Aide à l'écran** : `#help` dans `index.html`, visible 8 s au lancement de la partie (`goPlay`) puis masquée ; le HUD est masqué derrière les menus. Commandes listées dans le menu Commandes (Face B, ou Échap en partie).

## Crédits

Modèle de voiture : [2015 Ferrari 458 Italia](https://sketchfab.com/3d-models/2015-ferrari-458-italia-e0e86e4a9b25412badfa5c4b7e78c659) par Dave Bored (@Tyler_Dave), licence CC-BY 4.0, fichier `assets/models/ferrari-458.glb` (voir `assets/models/CREDITS.md`).


## Interface (2026-12-11)
Thème sombre et calme (bloc daté à la fin de `style.css`).
