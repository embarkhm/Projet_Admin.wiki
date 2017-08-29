Dans un dossier quelconque, créez 3 nouveaux fichiers : "Dockerfile", "db.obulkasim.ephec-ti.be"et "named.conf.local". Copier-coller ensuite le contenu de ses fichiers se trouvant sur https://www.github.com/embarkhm/Projet_Admin/ et collez le dans les fichiers ad-hocs.

Dans le shell, faites la commande

`sudo docker run -it -d --name datadns1 -v /etc/bind ubuntu` 

pour un data dontainer. dedans un doccier bind est crée dand /etc et mettez les "db.obulkasim.ephec-ti.be"et "named.conf.local".

ensuit
`sudo docker build -t dns .`

et ensuite

`sudo docker run -it -d -p "53:53/tcp" -p "53:53/udp" --name bind --volumes-from datadns1 ubuntu`

Le DNS est maintenant lancé et vous avez accès aux sites via leur url respectif.