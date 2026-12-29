# Calque Affiches, plugin Photopea v2.0

Modèle Stak dans Photopea : le panneau tient l'intelligence (modèles, grille,
règles Stak) et appelle les outils de Photopea un par un, calque par calque,
comme le MCP de Calque Studio appelle les outils de Stak. Aucun code visible
pour l'utilisateur : il voit l'affiche se construire étape par étape dans le
panneau (Document créé, Fond posé, Cercle focal posé, Titre posé...).

Outils nommés dans le panneau : `creerDocument`, `poserFond`, `poserCercle`,
`poserRectangle`, `poserTexte`, `aligner`, `terminer`. Chaque outil envoie son
propre ordre à Photopea et attend son accusé de réception avant le suivant.
Si Photopea ne répond pas sous 5 secondes, la construction s'arrête proprement,
les calques déjà posés restent modifiables, et le script de secours reste
disponible en un clic.

Formats : Post Instagram 1080x1080, Story 1080x1920, Flyer A5 1240x1754.
Modèles revus façon affiche pro : une idée focale, espace négatif généreux,
deux ou trois couleurs, hiérarchie nette, marge gauche stricte, titre
monumental, une seule couleur d'accent, grands chiffres.
Soirée événement (cercle accent coupé par le bord droit, date monumentale),
Promo business (prix monumental), Restaurant (éditorial serif, assiette
focale), Concert et église (cercle central, grande date).

## Fichiers

- `index.html` : le panneau complet, un seul fichier, aucun build.
- `plugin.json` : la configuration à charger dans Photopea. Remplacer
  `REMPLACER-PAR-URL-VERCEL` par la vraie adresse après déploiement.
  L'icône `icon.png` reste à ajouter (fond transparent, dessin noir, 160x160).

## Mise en ligne, étape par étape

1. Maxime crée sur GitHub un dépôt vide nommé `calque-photopea-plugin`, sans README.
2. Lucas pousse ces fichiers et déploie sur Vercel, adresse HTTPS publique.
3. Remplacer le placeholder dans `plugin.json` par l'adresse Vercel réelle.
4. Test dans Photopea : ouvrir photopea.com, menu Fenêtre, Plugins,
   Ajouter un plugin, charger le fichier `plugin.json`. Le bouton
   Calque Affiches apparaît à droite, le panneau s'ouvre.
5. Choisir format et modèle, écrire les textes, bouton Créer dans Photopea.
   Regarder la progression outil par outil, vérifier les calques nommés et
   les textes modifiables. C'est le vrai test, sur téléphone ou ordinateur.
6. Publication galerie, quand le test est bon : même chemin Fenêtre, Plugins,
   Ajouter un plugin, le JSON chargé part dans la galerie publique Photopea.

## Limites v2.0

- Pas encore testé à l'intérieur de Photopea : syntaxe des ordres générés et
  logique d'accusés validées hors Photopea, premier vrai test après déploiement.
- Le cercle est dessiné en sélection polygonale fine remplie en aplat, coupé
  proprement par le bord du document.
- Polices système communes seulement (Arial, Helvetica, Georgia), repli auto.
- Pas de photo dans l'affiche en v2.0, aucun paiement intégré pour l'instant.
