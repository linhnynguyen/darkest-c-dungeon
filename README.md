# ⚔️ Darkest C Dungeon - RPG Tactique en C

**Darkest C Dungeon** est un jeu de rôle (RPG) tactique développé en langage C, inspiré des mécaniques de "Darkest Dungeon". Le projet met en œuvre une gestion complexe de données dynamiques pour simuler des combats au tour par tour, un inventaire d'accessoires et l'évolution de héros.

## 🎮 Fonctionnalités du Jeu
* **Système de Combat** : Affrontements tactiques contre 10 niveaux d'ennemis (du Gobelin au Dieu de la destruction).
* **Gestion du Stress** : Une mécanique centrale où les personnages accumulent du stress au combat, risquant l'épuisement s'ils atteignent 100%.
* **Équipement & Roulotte** : Achat et gestion d'accessoires (Dague, Bouclier, Talisman) impactant l'attaque, la défense, les HP et le repos.
* **Sanitarium & Taverne** : Lieux de repos permettant de soigner les points de vie ou de réduire le stress entre deux donjons.
* **Système de Sauvegarde** : Possibilité de sauvegarder et charger l'état de la partie (niveau, or, inventaire, héros) via des fichiers texte.

## 🛠️ Aspects Techniques
Ce projet démontre la maîtrise de concepts fondamentaux et avancés du langage C :
* **Listes Chaînées** : Gestion dynamique de toutes les entités (héros disponibles, équipe de combat, inventaire, objets en vente).
* **Structures de Données** : Utilisation de `struct` imbriquées pour définir les classes (Furie, Vestale, etc.), les personnages et les accessoires.
* **Gestion de la Mémoire** : Allocation dynamique (`malloc`) et libération (`free`) rigoureuse pour éviter les fuites de mémoire.
* **Pointeurs** : Manipulation complexe de pointeurs pour les déplacements de personnages entre différentes listes (ex: passage de la taverne à l'équipe).

## 💻 Compilation et Lancement
Pour compiler le projet :
```bash
clang -std=c17 -Wall Projet_darkest_c_dungeon.c -o darkest_dungeon
