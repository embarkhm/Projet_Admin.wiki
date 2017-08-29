Dans un dossier quelconque, créez 1 nouveaux fichiers : "Dockerfile". Copier-coller ensuite le contenu de ses fichiers se trouvant sur https://www.https://github.com/embarkhm/Projet_Admin/ et collez le dans les fichiers ad-hocs.

Dans le shell, faites la commande

sudo docker build -t dns .

et ensuite

sudo docker run -it -d -p 53:53/udp -p 53:53/tcp dns

Le DNS est maintenant lancé et vous avez accès aux sites via leur url respectif.