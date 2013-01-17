
### 1. Versionning, dépôt GIT et GitHub

Le code source de Robert utilise le [logiciel de versionning "Git"](http://fr.wikipedia.org/wiki/Git). Vous pouvez créer un clone du dépôt grâce à la commande :

	git clone git://github.com/RobertManager/robert.git

Ou bien, si vous avez un compte gitHub, grâce au [bouton "Fork"](https://github.com/RobertManager/robert/fork_select) (en haut de page), vous pourrez cloner le dépôt gitHub sur votre propre compte gitHub.  
Lorsque vous avez modifié le code source, pour ajouter une fonctionnalité ou corriger un bug, vous pouvez faire un ["Pull Request"](https://github.com/RobertManager/robert/pull/new/master). Ceci nous préviendra qu'une nouvelle version du Robert est disponible, afin que nous puissions fusionner votre version à la version officielle (faire un "merge").




### 2. Règles de base de présentation du code

Ceci peut paraître trivial, mais il est important pour la lisibilité du code que l'on soit tous sur la même longueur d'onde en ce qui concerne la présentation...

* **indentation** : merci d'indenter correctement votre code, avec des tabulations.
* **nom des variables** : la première lettre doit être en minuscule. Merci d'utiliser des noms de variables compréhensibles, qui ont un rapport avec leurs valeurs.  
Ex : `$nomDeLaVar`, ou `$nom_de_la_var`
* **accolades** : laisser celle d'ouverture sur la ligne de déclaration, et celle de fermeture sur une ligne seule.

Par exemple :

	if ($var == 'string') {  
		do something  
	}  
	else {  
		do something else  
	}

* Inspirez-vous du code existant pour la présentation.




### 3. La structure du Robert expliquée

* **Présentation de la structure des dossiers :**  
`/BFLogs`    :  Log des connections au site  
`/bugHunter` :  Ancien système de track des bugs   
`/classes`   :  Les définitions de classes php  
`/config`    :  Les paramètres pour accéder aux BDD et les infos de votre structure  
`/css`       :  hum hum ;)  
`/debug`     :  interfaces pour tester certaines classes.  
`/fct`       :  Les fichiers de fonctions   
`/font`      :  Polices perso  
`/gfx`       :  Les graphismes  
`/inc`       :  Classes d'initialisation ( chemins par défaut / connections / header HTML)  
`/js`        :  Bibliothèques JS ( upload de fichiers, JQUERY ... )  
`/modals`    :  Fenêtres modales de pages  
`/pages `    :  Pages principales du site   
  
  
* **Le système des "pages" Ajax**  
  
  

Dans le dossier **/fct/** vous trouverez les fonctions.  
Chaque module comprend au moins un fichier **\*_actions.php** et **\*_Ajax.js**.  
Ainsi les fichiers en rapport avec la section 'matos' du site seront :  
 
`matos_Ajax.js`  => Traitement des formulaires, Gestions des éléments de l'interface, Appels Ajax au fichier php   

`matos_actions.php`  =>  Récupère les données et appelle les traitements, retourne le status en JSON à la page appelante  
  
`matos_tri_sousCat.php` =>  Des fonctions supplémentaires  uniquement pour gérer les sous catégories de matériel. Ces fonctions sont donc rassemblées dans un fichier extérieur à matos_actions.php  
 


![structure php ajax bdd](http://www.robert.polosson.com/gfx/dev-tuto/structure_robert.jpg)


* **Structure de donnée & Base de Donnée**  


* **Détails concernant...**  
Les fichiers `initInclude.php` : *TODO*  


### 4. Liste des classes et leur utilisation  
* `Calendar.class.php`  
* `Connecting.class.php`  
* `Devis.class.php`  
* `FPDF.class.php`  
* `Infos.class.php`  
* `Interlocuteur.class.php`  
* `Liste.class.php`  
* `Matos.class.php`  
* `PDF_Devisfacture.class.php`  
* `Pack.class.php`  
* `Plan.class.php`  
* `SortiePDF.class.php`  
* `Structure.class.php`  
* `Tekos.class.php`  
* `Users.class.php`  

