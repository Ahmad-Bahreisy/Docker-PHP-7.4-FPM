# Docker-PHP-7.4-FPM
PHP 7.4-FPM Docker image for project legacy

How to Use
1. Build the image manually (optional)

docker build -t php7-fpm .

2. Run it using Docker Compose

docker compose up -d --build

3. Configure the project volume

Open docker-compose.yml and change the volume path ./src:/var/www to match the location of your PHP project.
