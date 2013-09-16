
### 1. Avant de commencer
Vous devez disposer d'un serveur LAMP (ou WAMP ou MAMP) comprenant :
* PHP5.2 ou ultérieur, avec la librairie "curl"
* MySQL5
* PhpMyAdmin
Assurez-vous d'avoir un accès au serveur MySQL ainsi qu'un compte phpMyAdmin pour la base de données, et un accès FTP pour le transfert de fichiers vers le serveur.

### 2. Installation du Robert pas à pas
* **Téléchargez** le code source du Robert, et décompactez-le dans un dossier facile à retrouver.
* Ouvrez le fichier " **common.inc** " se trouvant dans le dossier "/config".
* **modifiez la ligne 46** en remplaçant "www.exemple.com" par votre nom de domaine (attention à bien mettre les "www" si ils sont présent dans votre adresse)
* **modifiez les lignes 47 à 50** en mettant les bons codes d'accès au serveur MySQL, et le nom de la base de données, en vous inspirant de l'exemple, puis sauvegardez.
* Rendez-vous sur votre **phpMyAdmin**, créez une base de données si besoin, et entrez dedans.
* Cliquez sur l'onglet " **Importer** ", puis sur le bouton "parcourir" allez chercher le fichier " **BDD_default.sql** " se trouvant dans le dossier "/config". Vous pouvez aussi copier-coller le contenu de ce fichier dans la zone de requête de l'onglet "SQL".
* **Uploadez le code source** du Robert sur le serveur, dans le dossier racine du nom de domaine (ou sous-domaine) que vous avez choisi.
* **Connectez-vous au Robert** grâce au log/pass suivant :
> `log : root@robertmanager.org, pass: admin`


### 3. Problèmes connus
