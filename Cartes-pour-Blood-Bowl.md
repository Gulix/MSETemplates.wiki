# Cartes pour Blood Bowl

Suite à de nombreuses demandes lors de tournois, voici comment faire pour récupérer les cartes de Champions / Primes de match pour Blood Bowl que j'avais réalisé au sein de la BN. 

Quelques liens en passant : 

- [Comment utiliser le template](http://www.gulix.fr/blog/spip.php?article229)
- [Un aperçu des cartes](http://www.gulix.fr/blog/spip.php?article227)
- [La page de téléchargement](http://www.gulix.fr/blog/spip.php?article226)
- [Pour en discuter](http://teamfrancebb.positifforum.com/t3115-mes-cartes-champions-primes-de-match)

## 1 - Installation

Commencez par installer la dernière version de **Magic Set Editor**, disponible dans la rubrique [Downloads](http://magicseteditor.sourceforge.net/download.html) du site officiel.

Il faut ensuite installer mes templates pour Blood Bowl. Direction la rubrique [Releases](https://github.com/Gulix/MSETemplates/releases) de ce site, et téléchargez le fichier `gulixtemplates.X.Y.Z.mse-installer` (téléchargez la dernière version).

Exécutez ce fichier, vous devriez obtenir un écran présentant mes différents templates, prêts à être installés : 

![](http://tof.canardpc.com/view/dbe4b0d6-1240-4c2c-8eae-367f53546dbc.jpg)

Normalement, les templates pour Blood Bowl devraient être indiqués avec un _Status_ `not installed`, et une _Action_ `install`. Validez avec le bouton OK, et l'installation des templates sera faite.

## 2 - Import des cartes

Téléchargez les packs de cartes disponibles [ici](https://www.dropbox.com/s/pagx4ugs9tpol6w/BloodBowl-Cartes.zip?dl=0). Vous y trouverez l'ensemble des primes de match (Serveuse, Sorcier, Pot de vin, ...), les cartes spéciales et les champions.

Les fichiers ont une extension `.mse-set` qui peut être ouverte directement par **Magic Set Editor** : 

![](http://tof.canardpc.com/view/bd9f30e7-5d11-4433-aaab-0443c42d1bee.jpg)

## 3 - Génération des images

Je vais passer sur l'utilisation du logiciel, ce n'est pas le but (et les liens en tête d'article vous y aideront). 

Pour générer les images de toutes ces cartes, un simple click sur `File` \ `Export` \ `All Card Images ...` suffit. Une fenêtre s'ouvre : 

![](http://tof.canardpc.com/view/7bc4cac6-7f58-42fd-a59a-3778bb56646a.jpg)

Remplacez la valeur du premier champ (Format) en `{card.card_name}.jpg`. C'est très important, le reste ne fonctionnera pas sans ça !

Cliquez sur OK, sélectionnez un répertoire où sauvegarder vos cartes, et voilà ! Toutes vos cartes sont générées sous forme de fichiers images.

## 4 - Impression

Pour l'impression, des dos de cartes reprenant le style [sont disponibles](http://www.mediafire.com/download/ll466jel2flosej/BBCards-Back.zip).

Vous pouvez ensuite passer par un imprimeur de cartes à jouer et créer ainsi vos propres decks : PrinterStudio, Artscow. Ou les imprimer vous-même, en utilisant un template sous word ou autre.