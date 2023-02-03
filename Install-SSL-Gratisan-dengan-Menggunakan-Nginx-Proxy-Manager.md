# Install SSL Gratisan dengan Menggunakan Nginx Proxy Manager 


[![N|Solid](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)

[![N|Solid](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#)

## Video Tutorial Lengkap di Channel Yutube Raden Febri
[![N|Solid](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@RadenFebri)

Pada tutorial ini saya melakukan installasi SSL dari Zero SSL dengan menggunakan Nginx Proxy Manger, penerapan kombinasi dengan Docker. Berikut adalah langkah-langkah installasinya:


## Membuat Folder Seperti Sekema Berikut
Untuk sekema folder berikut ini yakni bersifat opsional, kalian bisa taruh di bagian mana saja.

```
🏠 /home/radenfebri/
├───📂 laravel
│    ├──📄 docker-compose.yaml
│    └──📄 Dockerfile
│    ├── 📂 nginx
│    │    └──📄 default.conf
│    ├───📂 mysql
│    ├───📂 src
│    │    └──📄 ...
│    └───📂 proxy-manager
│         └──📄 docker-compose.yaml
```

Berkut langkah-langkah membuat folder dan file nya:
masuk sebagau super user / root
```
sudo su
```
masuk kedalam direktori /home/radenfebri/
```
cd /home/radenfebri
```
membuat folder dengan nama laravel
```
mkdir laravel
```
masuk kedalam folder laravel yang sudah di buat
```
cd laravel
```
kemudian didalam folder laravel (/home/radenfebri/laravel/) buatlah folder seperti di bawah ini:
```
mkdir nginx
mkdir mysql
mkdir src
```
## Membuat File dalam Folder laravel (docker-compose.yaml)
Perintah di bawah ini yakni membuat file sekaligus edit file yang baru dibuat
```
nano docker-compose.yaml
```

Kemudian isikan kode berikut pada bagian dalam file docker-compose.yaml
```
version: '3.9'

networks:
  laravel:

services:
  nginx:
    container_name: nginx
    image: nginx
    ports:
      - "8081:8081"
      #- "443:443"
    volumes:
      - ./src:/home/radenfebri/laravel
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    networks:
      - laravel

  php:
    container_name: php
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "9000:9000"
    volumes:
      - ./src:/home/radenfebri/laravel
    networks:
      - laravel

  mysql:
    container_name: mysql
    image: mysql:5.7
    ports:
      - "3306:3306"
    volumes:
      - ./mysql:/var/lib/mysql
    environment:
      MYSQL_DATABASE: laravel
      MYSQL_PASSWORD: password
      MYSQL_ROOT_PASSWORD: password
    networks:
      - laravel

  phpmyadmin:
    container_name: phpmyadmin
    image: phpmyadmin
    restart: always
    ports:
      - 8080:80
    environment:
      - PMA_ARBITRARY=1

volumes:
  mysql:
```
Apabila sudah selesai kemudian lakukan save pada file tersebut

## Membuat File dalam Folder laravel (Dockerfile)
Dockerfile ini berfungsi untuk menentukan bagaimana sebuah image Docker harus dibangun. Ia menyimpan instruksi seperti apa yang harus diinstal, bagaimana konfigurasi sistem harus diatur, dan bagaimana aplikasi harus dijalankan ketika container dijalankan.
```
nano Dockerfile
```
Kemudian isikan baris kode berikut ini dalam file Dockerfile ini
```
FROM php:8.1-fpm-alpine
RUN docker-php-ext-install pdo pdo_mysql
```
Apabila sudah selesai kemudian lakukan save pada file tersebut

## Membuat File dalam Folder nginx (default.conf)
Pertama masuk kedalam direktori nginx terlebih dahulu
```
cd /home/radenfebri/laravel/nginx
```
membuat folder default.conf
```
nano default.conf
```
Kemudian isikan kode berikut ini dalam file default.conf
```
server {
    listen 8081;
    index index.php index.html;
    server_name localhost;
    root /home/radenfebri/laravel/public;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```
Apabila sudah selesai kemudian lakukan save pada file tersebut

## Membuat Website dari Framework Laravel
Masuk terlebih dahulu dalam folder laravel
```
cd /home/radenfebri/laravel
```
Kemudian jalankan perintah berikut ini untuk menginstall dependensi dan package yang dibutuhkan dalam pembuatan website dari framework laravel ini. --prefer-dist disini yang berarti, nantinya laravel akan di install di dalam folder src
```
composer create-project --prefer-dist laravel/laravel src
```
## Menjalankan File docker-compose.yaml
Berikut cara menjalankan file docker-compose.yaml & pastikan sekarang sudah berada di dalam direktori (/home/radenfebri/laravel)
```
docker-compose up -d
```
## Memberiakan Hak akses kedalam DIrektori
Tuajuannya agar file berikut ini bisa diakses oleh public
```
chmod 777 -R /home/radenfebri/laravel/src/storage
chmod 777 -R /home/radenfebri/laravel/src/public
```
## Mencoba Migrate data ke Database

Lakukan perintah migrate untuk mencoba mengirimkan data ke dalam database yang sudah kita buat sebelumnya dnegan menggunakan Docker Container. masuk ke direktori /home/radenfebri/laravel/
```
docker-compose exec php php /home/radenfebri/laravel/artisan migrate
```

## Membuat Direktori Proxy Manager

Pertama kita masuk kedalam direktori /home/radenfebri/laravel/
```
mkdir docker-compose.yaml
```

Berikut isi dari file docker-compose.yaml yang ada di dalam direktori /home/radenfebri/laravel/proxy-manager
```
version: "3"
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80' # Public HTTP Port
      - '443:443' # Public HTTPS Port
      - '81:81' # Admin Web Port
    environment:
      DB_MYSQL_HOST: "db"
      DB_MYSQL_PORT: 3306
      DB_MYSQL_USER: "npm"
      DB_MYSQL_PASSWORD: "npm"
      DB_MYSQL_NAME: "npm"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    depends_on:
      - db

  app2:
    image: 'httpd:latest'
    restart: unless-stopped

  db:
    image: 'jc21/mariadb-aria:latest'
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: 'npm'
      MYSQL_DATABASE: 'npm'
      MYSQL_USER: 'npm'
      MYSQL_PASSWORD: 'npm'
    volumes:
      - ./data/mysql:/var/lib/mysql

networks:
  default:
      name: proxy_manager
```

## Generate SSL pada Zero SSL (https://zerossl.com/)

Langkah 1:
![image](https://user-images.githubusercontent.com/56567941/216721110-08fad710-8d54-4f7c-a35d-1a80f03890b4.png)

Langkah 2:
![image](https://user-images.githubusercontent.com/56567941/216721167-c6bc16e7-74f6-43f7-aac6-72f1cfa9c018.png)

Langkah 3:
![image](https://user-images.githubusercontent.com/56567941/216721208-e230f9bb-5c3d-441c-81ce-690c4a33477e.png)

Langkah 4:
![image](https://user-images.githubusercontent.com/56567941/216721267-541f9abd-6a20-4983-abff-766a05b89108.png)

Langkah 5:
![image](https://user-images.githubusercontent.com/56567941/216721561-dc357a74-20f6-4de1-925f-09c52ab96f61.png)

Langkah 6: 
![image](https://user-images.githubusercontent.com/56567941/216721634-922d4a27-7a53-4bc5-9ab8-840c37c39ffa.png)

Langkah 7:
![image](https://user-images.githubusercontent.com/56567941/216721794-9858873a-3a28-42aa-9ff8-693b7fec2e45.png)

Langkah 8:
![image](https://user-images.githubusercontent.com/56567941/216721879-b6185a5b-f81d-4d25-9bde-51785f8cf373.png)

Langkah 9:
![image](https://user-images.githubusercontent.com/56567941/216721940-af478a93-c070-40c7-b005-e8fec8f297db.png)

Langkah 10:
![image](https://user-images.githubusercontent.com/56567941/216722033-618d35da-48f8-4280-b944-32063b9c8681.png)

## Konfigurasi dalam Aplikasi Nginx Proxy Manger
Pertama akses url dengan port 81:
![image](https://user-images.githubusercontent.com/56567941/216722717-b568fff8-af2e-4e0c-915d-d3854ab9797b.png)

Default Admin User:
Email:    admin@example.com
Password: changeme 

Menambahkan file SSL yang sebelumnya sudah di generate di zero ssl, dengan pilih menu custom pada nginx proxy manager
![image](https://user-images.githubusercontent.com/56567941/216722911-bff46444-ae1b-4a55-a73e-ff277cecb890.png)

![image](https://user-images.githubusercontent.com/56567941/216723267-ec002098-a46b-4def-85c3-fe8084a6dad4.png)

Menambahkan Proxy Host:
![image](https://user-images.githubusercontent.com/56567941/216723373-8742373e-c2a9-4f01-8df1-dda00faf3354.png)
![image](https://user-images.githubusercontent.com/56567941/216723408-bf604d6e-7535-4ecf-bcaa-7d8365bfa24a.png)

## Konfigurasi Menambhakn Sub Domain
![image](https://user-images.githubusercontent.com/56567941/216723513-5f5d3341-31f9-48b6-ab9d-5251f2042318.png)
![image](https://user-images.githubusercontent.com/56567941/216723548-ea1c36c4-cbe1-4822-be3f-a909ee11859e.png)

## Hasil Dari Percobaan
![image](https://user-images.githubusercontent.com/56567941/216723669-cd91f554-27d7-47e4-b566-66e62e42ce33.png)
![image](https://user-images.githubusercontent.com/56567941/216723718-7f223cd3-ad59-499c-b8e6-f420ca0de038.png)
![image](https://user-images.githubusercontent.com/56567941/216723759-6dd010e0-3452-48a8-abdb-eec760f55c9b.png)














> Catatan: `Apabila pada documentasi ini ada kesalahan, silahkan bantu untuk membenarkan kalian bisa langsung melakukan pull request` Saya ucapkan Terimakasih.

