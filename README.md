# L'Atelier d'encre

Un petit jeu de magie dessinée dans le navigateur : trace un sceau, écris des glyphes à l'intérieur, lance le sort et regarde ce qui se passe dans l'atelier ou dans le jardin.

## Jouer

Ouvre `index.html` dans un navigateur. Tout tient dans ce fichier : pas d'installation, pas de serveur.
Avec GitHub Pages activé sur la branche principale, le jeu est jouable en ligne.

## Comment ça marche

- **Sceau** : un grand cercle fermé. Sa taille donne l'ampleur du sort.
- **Glyphes** (un seul trait chacun, ou posés avec la barre d'outils) : △ Feu, ∿ Eau, spirale Vent, □ Terre, ⚡ Foudre, ☆ Lumière, ♡ Vie, ∞ Temps.
- **Taille des glyphes** : puissance et taille des objets créés. **Glyphes répétés et points** : plus de puissance.
- **Inclinaison** : dévie le sort. **À l'envers** : Feu devient Givre, Lumière devient Ombre, et ils se mélangent aux autres éléments (Glacier, Blizzard, Éclipse, Spectres, Gouffre…).
- **Disposition** : au centre = concentré, en couronne = vaste et durable, décalé = le sort sort de ce côté.
- **Liens** : relie deux glyphes d'un trait pour fusionner leurs éléments (sinon, ce sont deux sorts séparés).
- **Vie et Temps** : la Vie fait naître (salamandres, grenouilles, papillons, arbre, bonhomme de neige…), le Temps fige ou remonte le cours des choses (flamme figée, pluie à l'envers, ruines anciennes, écho du passé…).
- **Trios** : trois éléments reliés donnent une fusion à trois (Phénix, Volcan, Météore, Golem de boue, Feu d'artifice, Sablier…) ; sans fusion connue, deux fusionnent et le troisième part à côté (sort combiné).
- **Quatuors** : quatre éléments reliés (Esprits élémentaires, Cataclysme, Galaxie, Ère glaciaire…), sinon un double sort. Le Chaos commence à cinq éléments.
- **Formations** : des glyphes pareils en couronne, pointes vers le centre, donnent un grand sort (Boule de feu géante, Sphère d'eau, Trou noir, Arbre-monde, Arrêt du temps…). Feu ou Lumière pointés vers l'extérieur : Zéro absolu ou Trou noir. Trois glyphes pareils alignés : le sort part en rideau.
- **Objets créés** : arbres, pierres, bonhommes de neige, glace, ambre… réagissent aux sorts (le feu fait fondre, la foudre frappe les objets hauts, la vie fait fleurir). Trace le sceau sur un objet pour le viser.
- **Ordre de tracé** : le premier glyphe tracé domine et donne sa version au sort combiné.
- **Modificateurs** : trait droit = jet, petit cercle = orbe, anneau intérieur = sort maintenu.
- **Encres** : bleue (intense), verte (vivifiante), dorée (scintillante), violette (persistante).
- **Enchantements** : un sceau tracé autour de la bougie, du pot ou de la fenêtre (le soleil au jardin) enchante l'objet : 24 enchantements (plante carnivore, pissenlit géant, coucher de soleil, nuit étoilée…).
- **Lieux** : atelier, jardin, grotte, plage, jardin de nuit, jardin en hiver. Chacun change les sorts : écho et chute de pierres dans la grotte (la Lumière y réveille les cristaux), vague et verre de foudre sur la plage, Lumière renforcée la nuit avec ses lucioles, eau qui gèle et neige qui fond en hiver.
- **Encrier, le chat d'encre** : il se promène, dort au soleil ou près de la bougie, joue avec les bulles et les lucioles et fuit le feu. Un sceau tracé sur lui le transforme : grenouille (Eau + Vie), chauve-souris (Ombre + Vie), chaton (Temps), statue (Terre), chat doré (Lumière), chat géant (grand sort)…
- **Créatures sauvages** : feux follets, gelées d'encre et esprits (des feuilles, des neiges, de l'écume, de lune) passent selon le lieu. Chaque élément les change ou les fait fuir ; le bon élément les apprivoise, et ils suivent alors Encrier.

- **Sons** : crépitement du feu, pluie, vent, tonnerre, pierres qui tombent, carillons… tous générés dans le navigateur (aucun fichier audio). Bouton « Son » pour les couper.

Le grimoire est un petit livre illustré de 118 entrées, rangé en chapitres (Éléments, Duos, Givre et Ombre, Vie et Temps, Trios, Grands sorts, Quatuors, Enchantements). Il y a aussi 35 défis et 10 énigmes. Il se remplit au fil des découvertes, comme les défis et les énigmes (tout est sauvegardé dans le navigateur).
