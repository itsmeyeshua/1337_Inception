FROM debian:bullseye

RUN apt-get update && apt-get install -y \
    php7.4 \
    php7.4-mysqli \
    wget

RUN wget -O /var/www/html/adminer.php \
    https://www.adminer.org/latest.php

RUN cp /var/www/html/adminer.php /var/www/html/index.php

RUN apt-get install -y php7.4-cgi

EXPOSE 8080

CMD ["php", "-S", "0.0.0.0:8080", "-t", "/var/www/html"]
