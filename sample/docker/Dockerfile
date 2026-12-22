# =====================================================
# Stage 0 : base nineapache (Alpine + PHP 8.5 + Apache)
# =====================================================
FROM reg.cadoles.com/envole/nineapache:8.5 AS base

ENV COMPOSER_HOME=/tmp/composer

WORKDIR /app

# =====================================================
# Stage 1 : vendor PHP (build lors d'un changement de deps)
# =====================================================
FROM base AS vendor

WORKDIR /app

# On utilise le composer.json du sample (contexte additionnel 'app')
# pour avoir une seule source de verite des dependances.
COPY --chown=apache:apache --from=app sample/composer.json composer.json

RUN composer install \
        --no-interaction \
        --prefer-dist \
        --no-progress \
        --no-scripts \
        --ignore-platform-reqs \
        --no-security-blocking \
    && rm -rf vendor/bnine/filesbundle \
    && composer dump-autoload --no-scripts --optimize

# =====================================================
# Stage final : assemble
# =====================================================
FROM base

USER root

COPY apache/000-default.conf /etc/apache2/conf.d/nine/site.conf
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
COPY seed.sh /usr/local/bin/seed.sh

RUN chmod +x /usr/local/bin/entrypoint.sh /usr/local/bin/seed.sh \
    && mkdir -p public

# Vendor depuis stage 1
COPY --chown=apache:apache --from=vendor /app/vendor /app/vendor

# Les libs tierces (jQuery, Bootstrap, FontAwesome, Dropzone, Cropper, GLightbox)
# sont embarquées dans vendor/bnine/filesbundle/Resources/public/lib/ et seront
# publiées dans public/bundles/bninefiles/lib/ via assets:install au démarrage.

# Skeleton code app (sera écrasé par bind-mount)
COPY --chown=apache:apache --from=app sample/composer.json ./composer.json
COPY --chown=apache:apache --from=app sample/bin ./bin
COPY --chown=apache:apache --from=app sample/src ./src
COPY --chown=apache:apache --from=app sample/config ./config
COPY --chown=apache:apache --from=app sample/templates ./templates
COPY --chown=apache:apache --from=app sample/.env ./.env
COPY --chown=apache:apache --from=app sample/public/index.php ./public/index.php

USER apache

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
