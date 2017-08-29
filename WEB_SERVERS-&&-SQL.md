Dans un dossier quelconque, créez un fichier appellé "Dockerfile", un autre appellé "apache-config.conf" et un dossier "www". Dans ce dossier "www", créez 3 nouveaux dossiers : "www.obulkasim.ephec-ti.be", "intranet.obulkasim.ephec-ti.be" et "b2b.obulkasim.ephec-ti.be". Mettre dans chacun de ces dossiers les pages html voulues. Copier-coller ensuite le contenu du fichier Dockerfile et apache-config.conf se trouvant sur https://www.github.com/HE201408/projet_admin/tree/master/webv2 et collez les dans les fichiers ad-hocs.

Dans le shell, faites la commande

`sudo docker build -t apache .`

et ensuite

`sudo docker run -ti -d -p 80:80 apache`

Le serveur est maintenant lancé.