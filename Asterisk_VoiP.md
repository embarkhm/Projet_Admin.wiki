Dans un dossier quelconque, créez 5 nouveaux fichiers : "Dockerfile", "extensions.conf", "sip.conf", "users.conf" et "voicemail.conf". Copier-coller ensuite le contenu de ses fichiers se trouvant sur https://github.com/embarkhm/Projet_Admin/ et collez le dans les fichiers ad-hocs. Le fichier "start.sh" se trouvant sur github ne sert à rien et n'est là qu'en cas de refonte du fichier "Dockerfile"

Dans le shell, faites la commande

`sudo docker build -t asterisk .`

et ensuite

`sudo docker run -it -d -p 9080:80 -p 5060:5060/tcp -p 5060:5060/udp -p 11101:11102/udp -p 11103:11103/udp -p 11104:11104/udp -p 11105:11105/udp -p 11106:11106/udp -p 11107:11107/udp -p 11108:11108/udp -p 11109:11109/udp -p 11110:11110/udp -p 11111:11111/udp asterisk`

Le système de voix par IP est maintenant lancé et vous maintenant communiqué par telephone IP avec vos collègues.