FROM debian:bullseye

RUN apt-get update && apt-get install -y redis-server

RUN sed -i "s/bind 127.0.0.1/bind 0.0.0.0/" /etc/redis/redis.conf
RUN sed -i 's/^daemonize yes/daemonize no/' /etc/redis/redis.conf

EXPOSE 6379

ENTRYPOINT ["redis-server"]
CMD ["/etc/redis/redis.conf"]
