

## 1. Pour commencer
### Terminologie
Vous trouverez ici la description de tout les termes propres à Robert et ce qu'ils représentent. Robert à été créé à la base pour une association et nous avons reproduit leur vocabulaire dans l'interface.

**Les utilisateurs** sont les personnes autorisées à se connecter à Robert selon 3 niveaux (voir/créer/administrer). Ils peuvent être associés à un technicien (un 'gen' dans l'interface).

**Les gens** sont vos techniciens, les personnes qui peuvent être assignées à des plans.

**Les bénéficiaires** sont la liste des structures et interlocuteurs associés.

**Une structure** est un organisme (entreprise, association) à qui vous louez du matériel.

**Les interlocuteurs** sont des personnes rattachées à une structure (contacts technique/artistique/...).

### Organisation de la navigation

Dans les menus Matériel, Gens et Bénéficiaires l'interface contient un sous menu et une zone de liste pour l'édition. 
Le sous menu est en haut de la page et permet de voir les actions disponibles pour chaque groupe. Par exemple dans le menu matériel il y à une icône pour le matériel au détail et une icône pour le matériel en pack.


### Les menus
**Menu Calendrier**

* Permet une vue des évènements sur une frise
* Permet de créer un évènement
* Un système de notes pour la communication interne

**Menu Matériel**

En haut de l'interface l'icône représentant un câble ![](http://robertdemo.polosson.com/gfx/icones/menu/mini-matosDetail.png) enroulé symbolise la gestion du matériel.

L'icône symbolisant un fly-case ![icone-pack-matos](http://robertdemo.polosson.com/gfx/icones/menu/mini-materiel.png) symbolise les packs matériel. Les packs sont des entités qui regroupent plusieurs matériels par exemple un pack peut contenir 1 micro, un pied de micro et 3 câbles micros. C'est un raccourci pour ajouter du matériel lors de la création d'évènements.

**Menu Gens** (regroupe vos techniciens et vos utilisateurs)
* Les techniciens peuvent être ajoutés à des évènements. Dans ce cas, ils apparaitrons dans la fiche récapitulative de l'évènement avec leurs coordonnées, servirons à calculer le prix d'un devis en fonction de leur taux horaire.
* Les utilisateurs sont les personnes qui ont un accès à Robert. Ils sont différenciés selon 3 niveaux:
    * Consultant : ils peuvent voir les évènements en cours mais ne peuvent pas en créer
    * Utilisateur : Ajoute au niveau consultant la possibilité de créer des évènements, du matériel, des structures...

    * Administrateur : Un administrateur dispose de tous les droits. Il a de plus accès à deux menus supplémentaires:
           * Renseigner les informations de la structure utilisant Robert ( raison sociale, adresse ... )
           * Sauvegarder et importer la base de donnée.

**Menu Bénéficiaires**

Sur cette page vous créez et listez les structures (entreprises/associations/...) à qui vous louez votre matériel, facturez des prestations. Un fois une structure ajoutée, vous pouvez ajouter des interlocuteurs à celle-ci. Pour cela, cliquez sur le nom de la structure dans la vue liste et un menu vous listera les interlocuteurs et vous proposera d'en ajouter.


**Menu Infos** (administrateurs seulement)
Sur cette page vous modifiez les informations de votre structure. Ces informations apparaitrons sur les devis/factures. Vous devez disposer d'un compte utilisateur avec l'habilitation administrateur pour voir ce menu.


**Menu Sauvegarde** (administrateurs seulement)
Sur cette page vous pouvez sauvegarder votre base de donnée, en entier ou seulement certaines tables. Vous pouvez également restaurer une sauvegarde précédente, ou la télécharger. Vous devez disposer d'un compte utilisateur avec l'habilitation administrateur pour voir ce menu.

## 2. Création des informations.

## 3. Workflow création d'un évènement.

Pour ajouter un évènement dans le calendrier, cliquez sur le menu Calendrier et choisir "Ajouter un évènement". Vous vous déplacez dans les différentes étapes de la création avec les boutons "Précédent" et "Suivant" en haut de l'interface.
### Etape I, informations générales
Les champs sont simple à comprendre. Le champ Bénéficiaire peut ne pas encore exister dans votre base. Si c'est le cas en changeant d'étape vous avez 2 possibilités :
* Créer la structure à la volée, pour ce faire entrez le nom du Bénéficiaire et une fois les autres champs remplis cliquez sur suivant. Une fenêtre vous propose la création.
* Ne pas créer la structure. Pas de problèmes mais il faut garder en tête que pour créer un devis ce champs devra être correctement relié à une structure

### Etape II, Choix des techniciens
Dans cette étapes s'affiche la liste des techniciens enregistrés. Vous pouvez filtrer la liste par compétences en cliquant sur une ou plusieurs icônes de filtre : 

![filtre-tek-lumiere](http://robertdemo.polosson.com/gfx/icones/categ-lumiere.png) Lumière / ![filtre-tek-son](http://robertdemo.polosson.com/gfx/icones/categ-son.png) Son / ![filtre-tek-polyvalent](http://robertdemo.polosson.com/gfx/icones/categ-polyvalent.png) Polyvalent / ![filtre-tek-regie](http://robertdemo.polosson.com/gfx/icones/categ-regisseur.png) Régisseur / ![filtre-tek-roady](http://robertdemo.polosson.com/gfx/icones/categ-roadie.png) Roadie

A droite du nom de technicien 3 icônes vous informe de leur disponibilité :

![tek-dispo-full](http://robertdemo.polosson.com/gfx/icones/icon-dispo.png) Disponible l'intégralité des jours de l'évènement

![tek-dispo-partiel](http://robertdemo.polosson.com/gfx/icones/icon-partiel.png) Disponible partiellement. Le technicien est déjà assigné sur un autre évènement mais est disponible certains jour.

![tek-dispo-none](http://robertdemo.polosson.com/gfx/icones/icon-busy.png) Indisponible. 

![tek-dispo-maybe](http://robertdemo.polosson.com/gfx/icones/icon-option.png) Un évènement attend une confirmation. Le technicien est assigné à cet évènement. Tant que l'évènement n'est pas confirmé sont status est variable.

Robert n'a pas pour but de vous empêcher d'assigner des techniciens qui ne serait pas disponibles. Souvent l'organisation d'un évènement est soumise à de multiples changements et aléas. Aussi pour être le plus flexible la décision d'assigner est prise par un humain en toute connaissance de cause.

Vous verrez sur l'étape 4 qu'il est possible d'ajouter ou de supprimer des techniciens sur certaines journées lors d' évènements sur plusieurs jours.




## 3. Pour contribuer

