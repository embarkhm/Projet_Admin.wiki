Dans un dossier quelconque, créez un fichier appellé "Dockerfile", un autre appellé "apache-config.conf" et un dossier "www". Dans ce dossier "www", créez 3 nouveaux dossiers : "www.obulkasim.ephec-ti.be", "intranet.obulkasim.ephec-ti.be" et "b2b.obulkasim.ephec-ti.be". Mettre dans chacun de ces dossiers les pages html voulues. Copier-coller ensuite le contenu du fichier Dockerfile et apache-config.conf se trouvant sur https://www.github.com/HE201408/projet_admin/tree/master/webv2 et collez les dans les fichiers ad-hocs.

Dans le shell, faites la commande

`sudo docker build -t webimage .`

et ensuite


Lancer le server sql
----------------------
`sudo docker run -d -e MYSQL_ROOT_PASSWORD="ephec" -p 3307:3307 mysql:latest`

Lier server sql
----------------
`sudo docker run --link container:mysql -d app-that-uses-mysql`

IN database
-----------
`docker exec -it <container id> /bin/bash`
`mysql -u root -p`
`password = ephec`

`create database toys`
`use toys`
`create table produit (npro varchar(4), libelle varchar(100), prix int, qstock int);`

`insert into produit (npro, libelle, prix, qstock) values("AR01", "lego", 150, 24),("BR01", "meccano", 111, 350),("CL01", "Rasti", 101, 350),("CR01", "megaBloks", 150, 80);`

create image from Dockerfile
-----------
`docker build --no-cache -t webimage .`

lancer le webserver 
-----------
`docker run --link hopeful_galileo:mysql -it --name mywebserver -d -p 80:80 webimage`

Le serveur est maintenant lancé en interactant le serveur sql.