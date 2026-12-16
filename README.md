# Turbo GP

Jeu de course 3D pour mobile et ordinateur, en un seul fichier (`index.html`, three.js).

**Jouer :** https://harrysonf0rd.github.io/Quizz/

## Contenu
- 5 circuits : Vallée, Coucher de soleil, Canyon du désert, Néon de nuit, Autoroute
- 4 voitures avec des stats différentes, 6 couleurs
- Solo contre 1, 3 ou 5 pilotes IA (3 niveaux), 1/3/5 tours
- Cadeaux : missile, banane, turbo
- Dérapage avec mini-turbo (Maj ou bouton DRIFT)
- Multijoueur en ligne jusqu'à 6 joueurs (PeerJS, sans serveur) : un joueur crée une salle, les autres entrent le code à 4 lettres

## Commandes
- Clavier : ← → pour tourner, ↓ frein puis marche arrière, E ou Espace pour l'objet, Maj pour déraper
- Mobile : joystick à droite (ou flèches), bouton d'objet et bouton DRIFT à gauche, mode paysage pris en charge

## Notes
- Le multijoueur utilise le courtier public de PeerJS et WebRTC : il peut échouer sur certains réseaux mobiles très restrictifs.
- Ajoute `#low` à l'adresse (`.../Quizz/#low`) pour un préréglage graphique léger.
