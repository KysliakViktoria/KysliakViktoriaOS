C:\wordpress-kysliak>echo .env > .dockerignore
C:\wordpress-kysliak>echo .git >> .dockerignore
C:\wordpress-kysliak>echo docker-compose.yml >> .dockerignore
C:\wordpress-kysliak>echo .dockerignore >> .dockerignore
C:\wordpress-kysliak>


C:\wordpress-kysliak>type .dockerignore
.env
.git
docker-compose.yml
.dockerignore

C:\wordpress-kysliak>notepad docker-compose.yml

MYSQL_DATABASE=wordpress_kysliak
MYSQL_ROOT_PASSWORD=123
MYSQL_USER=wp_kysliakviktoria
MYSQL_PASSWORD=wd_123


services:
  db-kysliak:
    image: mysql:8.0
    container_name: db-kysliak 
    restart: unless-stopped  
    env_file: . env 
    environment:
     MYSQL_DATABASE: wordpress_db
     MYSQL_USER: wp_user
     MYSQL_PASSWORD: "123"
     MYSQL_ROOT_PASSWORD: "123"
    volumes:
      - dbdata:/var/lib/mysql
    command: '--default-authentication-plugin=mysql_native_password' 
    networks:
      - app-network

  wordpress-kysliak: 
    depends_on:
      - db-kysliak
    image: wordpress:5.1.1-fpm-alpine 
    container_name: wordpress-kysliak 
    restart: unless-stopped 
    env_file: . env 
    environment:
      WORDPRESS_DB_HOST: db-kysliak:3306
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: "123"
      WORDPRESS_DB _NAME: wordpress_db 
    volumes:
      - wordpress:/var/www/html 
    networks:
﻿﻿      - app-network

webserver-kysliak: 
  depend_on:
    - wordpress-kysliak 
  image: nginx:1.15.12-alpine 
  container_name: webserver-kysliak 
  restart: unless-stopped 
  ports:
    - ﻿﻿"80:80"
    - ﻿﻿"443:443" 
  volumes:
    - ﻿﻿wordpress:/var/www/html
﻿﻿    - ./nginx-conf:/etc/nginx/conf.d 
  networks:
﻿﻿    - app-network
volumes: 
  wordpress: 
  dbdata:

networks: 
  app-network:
    driver: bridge




