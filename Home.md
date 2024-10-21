Commandes importantes


docker pull <image> -> Récupérer une image sur internet

docker ps -a -> Voir toutes les instances lancées (-aq pour ne voir que les id)

docker rm $(docker ps -aq) -> Supprimer toutes les instances de Docker en fonctionnement 

docker run -it <image> -> Lancer l'image (docker run -it alpine:3.20 par exemple nous lance le terminal alpine)

apk add <pkg> -> Ajouter un paquet

docker run -it -p 1234:80 --rm --name demo_etu alpine