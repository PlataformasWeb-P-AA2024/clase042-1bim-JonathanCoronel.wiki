# Couchdb
## Couchdb sistema 
### Comandos para levantar couch
**ver el estado **

sudo service couchdb status

![](https://github.com/PlataformasWeb-P-AA2024/clase042-1bim-JonathanCoronel/blob/main/imagenes/couchdbsistema.png)

**prender **

sudo service couchdb start

si todo esta bien no debe salir nada 

**apagar**

sudo service couchdb stop

si todo esta bien no debe salir nada 

## Couchdb docker
### Comandos para levantar couch

**ver estado**

sudo systemctl status docker

![](https://github.com/PlataformasWeb-P-AA2024/clase042-1bim-JonathanCoronel/blob/main/imagenes/couchdbdocker.png)


**prender **

docker-compose start

**apagar**

docker-compose stop

## Poner documentos en couchdb
### comando funcional para los dos 

Importante ubicarse en la carpeta en la que se encuentran los datos

curl -d @data.json -H "Content-type: application/json" -X POST http://127.0.0.1:5984/base-ejemplo-3/_bulk_docs
