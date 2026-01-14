# Utilise l'image Nginx la plus récente comme base
FROM nginx:latest
# Copie la configuration du proxy
COPY proxy.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]