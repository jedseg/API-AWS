FROM nginx:alpine

# Copiamos el HTML, CSS y JS directo a la carpeta pública de Nginx
COPY . /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
