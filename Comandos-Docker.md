correr el paquete de mongo db 

.yml
version: "3"

services:
 db:
   container_name: mean-db
   image: mongo:8.0.1
   volumes:
     - ./mongo:/data/db
   ports:
    - 27017:27017
   restart: always

   correr mediante la terminal 
- docker compose up -d

