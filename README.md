# Réalité Augmentée sur Smartphone

## Lien du github

https://github.com/AntoineMamou/TP_AR

## Concept du Jeu (Scénario Final)

Le joueur doit survivre aussi longtemps que possible sur un plateau de jeu virtuel placé sur une surface du monde réel. Des lasers traversent constamment le plateau.

Pour esquiver les lasers, le joueur utilise une image physique (marqueur imprimé: image du campus de Nantes) déplacée à la main dans le monde réel. Le personnage sur le plateau suit la position du marqueur en temps réel, afin d'utiliser ce marqueur comme joystick physique.


## Phases d'Implémentation

### Partie 2 — Suivi d'Image

- **Bibliothèque d'Images de Référence** : Créer une bibliothèque contenant l'image cible avec une taille physique spécifiée (mètres) pour correction de profondeur
- **ARTrackedImageManager** : Configurer sur XR Origin pour détecter les images et instancier automatiquement un modèle de curseur/joystick 3D

### Partie 3 — Détection de Plan & Placement (Tap-to-place)

- **Composants AR** : Utiliser ARPlaneManager (détection horizontale uniquement) et ARRaycastManager
- **Système d'Entrée** : Implémenter le package New Input System avec Enhanced Touch API
- **BoardPlacement.cs** : Détecte le premier toucher, effectue un Raycast (TrackableType.PlaneWithinPolygon) et instancie/déplace le plateau de jeu

### Partie 4 — Interactions Basiques

- **CharacterMovement.cs** : Le personnage suit activement le marqueur via Tag
- **Mouvement** : S'orienter et se déplacer vers le marqueur en temps réel

### Partie 5 — Scénario de Gameplay

- **LaserManager.cs** : Générer procéduralement des lasers jaunes qui parcourt le plateau d'un bord à l'autre. 
- **Collision** : Utiliser BoxCollider (mode Is Trigger) et OnTriggerEnter pour gérer les collisions entre le personnage et les lasers.


## Architecture des Scripts

| Script | Objectif |
|--------|----------|
| `BoardPlacement.cs` | Placement par Raycast, instanciation GameBoard |
| `CharacterMovement.cs` | Suivi du marqueur en coordonnées locales, limitation des déplacements aux bords du plateau, gestion des collisions |
| `LaserManager.cs` | Génération de lasers à des positions aléatoires sur les bords du plateau |
| `Laser.cs` | Mouvement des lasers et nettoyage (destructions des lasers quand ils sortent du plateau) |



### Gameplay :
1. Numériser une surface plane bien éclairée
2. Appuyer sur la surface blanche pour générer le plateau de jeu
3. Positionner le marqueur pour contrôler le personnage (approcher le marqueur de la caméra puis le reculer pour bien activer la reconnaissance).
4. Déplacer le marqueur pour faire esquiver les lasers au personnage.

