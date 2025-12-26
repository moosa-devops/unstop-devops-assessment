############################
# Stage 1: Builder
############################
FROM composer:2.7 AS builder

WORKDIR /app

# Copy composer files first (better caching)
COPY composer.json ./

# Install PHP dependencies optimized for production
RUN composer install \
    --no-dev \
    --no-scripts \
    --optimize-autoloader \
    --no-interaction \
    --prefer-dist

# Copy the full application source
COPY . .

############################
# Stage 2: Production
############################
FROM php:8.2-cli

ENV PHP_DEPRECATED_WARNINGS=Off
RUN echo "error_reporting = E_ALL & ~E_DEPRECATED" > /usr/local/etc/php/conf.d/no-deprecated.ini

WORKDIR /var/www

# Install system dependencies required by Laravel
RUN apt-get update && apt-get install -y \
    libzip-dev \
    zip \
    unzip \
    default-mysql-client \
    && pecl install redis \
    && docker-php-ext-enable redis \
    && docker-php-ext-install pdo pdo_mysql \
    && rm -rf /var/lib/apt/lists/*

# Copy app from builder stage
COPY --from=builder /app /var/www

# Set correct permissions
RUN chown -R www-data:www-data /var/www \
    && chmod -R 755 /var/www

# Expose port 8080 as required by assessment
EXPOSE 8080

COPY docker/start.sh /start.sh
RUN chmod +x /start.sh

# Start Laravel using PHP built-in server
ENTRYPOINT ["/start.sh"]
CMD ["php", "artisan", "serve", "--host=0.0.0.0", "--port=8000"]

