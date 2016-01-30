### 1. Avant de commencer
Vous devez disposer d'un serveur LAMP (ou WAMP ou MAMP) comprenant :
* PHP5.2 ou ultérieur, avec la librairie "curl"
* MySQL5
* PhpMyAdmin
Assurez-vous d'avoir un accès au serveur MySQL ainsi qu'un compte phpMyAdmin pour la base de données, et un accès FTP pour le transfert de fichiers vers le serveur.

### 2. Installation du Robert pas à pas
* **Téléchargez** le code source du Robert, et décompactez-le dans un dossier facile à retrouver.
* Ouvrez le fichier " **common.inc** " se trouvant dans le dossier "/config".
* **modifiez les lignes 40 à 43** en mettant les bons codes d'accès au serveur MySQL, et le nom de la base de données, en vous inspirant de l'exemple, puis sauvegardez.
* Rendez-vous sur votre **phpMyAdmin**, créez une base de données si besoin, et entrez dedans.
* Cliquez sur l'onglet " **Importer** ", puis sur le bouton "parcourir" allez chercher le fichier " **BDD_default.sql** " se trouvant dans le dossier "/config". Vous pouvez aussi copier-coller le contenu de ce fichier dans la zone de requête de l'onglet "SQL".
* **Uploadez le code source** du Robert sur le serveur, dans le dossier racine du nom de domaine (ou sous-domaine) que vous avez choisi.
* **Connectez-vous au Robert** grâce au log/pass suivant :
> `log : root@robertmanager.org, pass: admin`


### 3. Problèmes connus

### 4. Cas d'installation portable sous windows avec ùWamp
Cette procédure permet d'installer un environnement pour utiliser Robert sous windows. Cette installation ne permet qu'un accès depuis une machine physique aux données.

* [Télécharger ùWamp](http://www.uwamp.com/file/UwAmp.zip), décompresser l'archive et ouvrir un explorateur de fichier dans ce répertoire 
* [Télécharger Robert](https://github.com/RobertManager/robert/archive/master.zip)
* Décompresser Robert dans le répertoire "**www**" de ùWamp

Création et configuration de la base de donnée.
* Revenir dans le dossier parent de ùWamp où se trouve le programme serveur **uwamp.exe** et l’exécuter.
* Cliquer sur le bouton **PHPMyAdmin**, une fenêtre de navigation s'ouvre permettant de créer la base de donnée
* Dans cette fenêtre, entrez le nom d'utilisateur 'root' et le mot de passe 'root'. 
* Cliquer sur le menu '**Base de données**' en haut de la page.
* Entrer '**robert**' ( en minuscule ) et choisir l'interclassement '**utf8_general_ci**'. La liste est longue, Il est vers la fin de celle ci. Cliquer sur 'Créer'.
La base de donnée est maintenant crée, il faut maintenant l'initialiser sa structure.
* Sur la gauche de la fenêtre apparaît la liste des base de données. Cliquer sur 'robert'. Puis dans le menu en haut de la fenêtre vous verrez un bouton '****Importer****'. Cliquer sur celui ci. Puis, une fois la page chargée sur 'Parcourir'.
* Il faut maintenant choisir le fichier qui se trouve dans <chemin de uWamp>\www\rober-master\config\BDD_default.sql. Une fois le fichier sélectionné, il faut cliquer sur le bouton exécuter en bas de la page.La base de donnée est maintenant créée et configurée ! 

Configurer Robert:
* Il faut avant toute chose **éditer le fichier** <chemin de uWamp>\www\rober-master\config\common.inc ( vous pouvez l'ouvrir avec notepad ) et **changer la ligne 42** en `define ("PASS", "root");` 
(attention le point virgule à la fin est obligatoire). Enregistrez et fermez le fichier.	

Utiliser Robert
* Dans le programme uWamp, cliquez sur le bouton 'www Site'. Celui ci ouvre un navigateur affichant la page qui liste les sites installés. Sur celle ci vous trouverez 'robert-master'. Il suffit de cliquer sur le lien pour utiliser Robert et vous connecter grâce au log/pass suivant :
> `log : root@robertmanager.org, pass: admin`

A chaque démarrage de votre ordinateur vous devrez lancer uWamp pour accéder à la page.
