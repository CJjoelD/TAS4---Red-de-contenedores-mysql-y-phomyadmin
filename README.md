# Práctica Docker: MySQL y phpMyAdmin

## Objetivo
Crear dos contenedores y conectarlos mediante una red.

## Paso 1: Crear red
docker network create red_mysql

## Paso 2: Contenedor MySQL
docker run -d \
--name mysql_db \
--network red_mysql \
-e MYSQL_ROOT_PASSWORD=1234 \
-e MYSQL_DATABASE=prueba_db \
-p 3306:3306 \
mysql

## Que hacen
--name mysql_db → nombre del contenedor
--network red_mysql → lo conectamos a la red
MYSQL_ROOT_PASSWORD=1234 → contraseña root
MYSQL_DATABASE=prueba_db → base inicial
-p 3306:3306 → puerto 

## Paso 3: Contenedor phpMyAdmin
docker run -d \
--name phpmyadmin \
--network red_mysql \
-e PMA_HOST=mysql_db \
-e MYSQL_ROOT_PASSWORD=1234 \
-p 8080:80 \
phpmyadmin/phpmyadmin

## clave importante
PMA_HOST=mysql_db → usa el nombre del contenedor MySQL (no IP)

## Paso 4: Conexión
Se utilizó PMA_HOST=mysql_db para conectar los servicios.

## Paso 5: Prueba
Se accedió a http://localhost:8080 y se creó la base de datos test_db.

## Conclusión
Se logró conectar correctamente phpMyAdmin con MySQL usando Docker.