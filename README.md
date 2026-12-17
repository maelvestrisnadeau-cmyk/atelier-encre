# L'Atelier d'encre

Un petit jeu de magie dessinée dans le navigateur : trace un sceau, écris des glyphes à l'intérieur, lance le sort et regarde ce qui se passe dans l'atelier ou dans le jardin.

## Jouer

Ouvre `index.html` dans un navigateur. Tout tient dans ce fichier : pas d'installation, pas de serveur.
Avec GitHub Pages activé sur la branche principale, le jeu est jouable en ligne.

## Comment ça marche

- **Sceau** : un grand cercle fermé. Sa taille donne l'ampleur du sort.
- **Glyphes** (un seul trait chacun, ou posés avec la barre d'outils) : △ Feu, ∿ Eau, spirale Vent, □ Terre, ⚡ Foudre, ☆ Lumière.
- **Taille des glyphes** : puissance et taille des objets créés. **Glyphes répétés et points** : plus de puissance.
- **Inclinaison** : dévie le sort. **À l'envers** : Feu devient Givre, Lumière devient Ombre, et ils se mélangent aux autres éléments (Glacier, Blizzard, Éclipse, Spectres, Gouffre…).
- **Disposition** : au centre = concentré, en couronne = vaste et durable, décalé = le sort sort de ce côté.
- **Liens** : relie deux glyphes d'un trait pour fusionner leurs éléments (sinon, ce sont deux sorts séparés).
- **Trios** : trois éléments reliés donnent une fusion à trois (Phénix, Volcan, Météore, Golem de boue, Feu d'artifice, Sablier…). Quatre ou plus : le Chaos.
- **Ordre de tracé** : le premier glyphe tracé domine et donne sa version au sort combiné.
- **Modificateurs** : trait droit = jet, petit cercle = orbe, anneau intérieur = sort maintenu.
- **Encres** : bleue (intense), verte (vivifiante), dorée (scintillante), violette (persistante).
- **Enchantements** : un sceau tracé autour de la bougie, du pot ou de la fenêtre (le soleil au jardin) enchante l'objet : 24 enchantements (plante carnivore, pissenlit géant, coucher de soleil, nuit étoilée…).
- **Lieu** : atelier (air calme) ou jardin (brise, flaques qui sèchent vite).

- **Sons** : crépitement du feu, pluie, vent, tonnerre, pierres qui tombent, carillons… tous générés dans le navigateur (aucun fichier audio). Bouton « Son » pour les couper.

Le grimoire est un petit livre illustré de 81 entrées, rangé en chapitres (Éléments, Duos, Givre et Ombre, Trios, Enchantements). Il se remplit au fil des découvertes, comme les défis et les énigmes (tout est sauvegardé dans le navigateur).
