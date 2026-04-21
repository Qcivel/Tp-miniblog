# Tp-miniblog
Dans le terminal à l'endrois du projet lancer la commande :
docker-compose up -d

Explication : Cette commande crée et démarre tous les conteneurs définis dans le fichier docker-compose.yml. Elle télécharge les images nécessaires, crée les volumes définis et lance les services comme décrit.

les ports :
8080: localhost (miniblog)
3306: bdd (mysql)
1025: SMTP
8025: HTTP
8081: PHPMYADMIN

Lancer le contener :
docker compose up -d

Supprimer le contener et les images:
docker compose down -v 

Exporter la bdd 
docker compose exec db mysql -u bloguser -p blogpass miniblog

Importer la bdd
docker compose exec -T db mysql -u bloguser -p miniblog < backup.sql

