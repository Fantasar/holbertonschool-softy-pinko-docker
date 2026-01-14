# Utilise l'image Ubuntu la plus récente comme base
FROM ubuntu:latest
# Met à jour la liste des paquets disponibles
RUN apt-get update
# Met à niveau tous les paquets installés
RUN apt-get upgrade -y
# Installation de Nginx (serveur web)
RUN apt-get install -y nginx
# Copie TOUT le contenu de front-end/ vers /var/www/html/softy-pinko-front-end
COPY . /var/www/html/softy-pinko-front-end
# Copie le fichier de configuration Nginx
COPY softy-pinko-front-end.conf /etc/nginx/conf.d/default.conf
# Expose le port 9000 (celui défini dans le .conf)
EXPOSE 9000
# Lance Nginx en mode foreground
CMD ["nginx", "-g", "daemon off;"]