FROM debian:bullseye

RUN apt-get update && apt-get install -y nginx

COPY site/ /var/www/static/

COPY ./conf/nginx.conf /etc/nginx/nginx.conf

EXPOSE 3030

CMD ["nginx", "-g", "daemon off;"]
