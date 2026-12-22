FROM alpine:3.25
RUN apk add --no-cache git=2.49.1-r0 openssh-client-default=10.0_p1-r12 && adduser -D -u 1000 -h /home/backup backup
COPY --chmod=0755 backup.sh /usr/local/bin/backup.sh
ENTRYPOINT ["/bin/sh", "/usr/local/bin/backup.sh"]
