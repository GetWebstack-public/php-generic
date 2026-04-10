FROM php:8.2-apache
WORKDIR /app
COPY public/ ./public/
# Point Apache at /app/public directly
RUN sed -i 's|/var/www/html|/app/public|g' /etc/apache2/sites-available/000-default.conf \
    && sed -i 's|/var/www/html|/app/public|g' /etc/apache2/apache2.conf \
    && sed -i 's|/var/www/|/app/|g' /etc/apache2/apache2.conf
# Disable opcache for dev so file-synced PHP changes take effect on the next request.
# zzz- prefix ensures this file is loaded LAST.
RUN { \
    echo "opcache.enable=0"; \
    echo "opcache.enable_cli=0"; \
    echo "opcache.validate_timestamps=1"; \
    echo "opcache.revalidate_freq=0"; \
    echo "realpath_cache_size=0"; \
    echo "realpath_cache_ttl=0"; \
} > /usr/local/etc/php/conf.d/zzz-dev.ini
EXPOSE 80
# Fix permissions on gws-file-sync'd files (written as root:root 600) so www-data can read them.
CMD ["/bin/sh", "-c", "chmod -R a+rX /app/public 2>/dev/null; { while true; do chmod -R a+rX /app/public 2>/dev/null; sleep 1; done; } & apache2-foreground"]
