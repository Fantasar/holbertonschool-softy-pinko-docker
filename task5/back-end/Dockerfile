# Utilise l'image Ubuntu la plus récente comme base
FROM ubuntu:latest
# Met à jour la liste des paquets disponibles
RUN apt-get update
# Met à niveau tous les paquets installés
RUN apt-get upgrade -y
# Installation de Python3 et pip
RUN apt-get install -y python3 python3-pip
RUN rm -f /usr/lib/python*/EXTERNALLY-MANAGED
# Installation de Flask avec pip3
RUN pip3 install flask
# Installation de Flask cors
RUN pip3 install flask-cors
# Définir le répertoire de travail
WORKDIR /app
# Copier le fichier Python dans l'image
COPY api.py /app/api.py
# Exposer le port 5252
EXPOSE 5252
# Lancer le serveur Flask
CMD ["python3", "api.py"]