## What is docker Compose?

Docker Compose is a tool for defining and running multi-container docker applications. All the instructions and commands are defined in the file call **docker-compose.yml** in the root folder, it is a YML file.

Inside this file you will find out in the first line the docker compose version.
* The next component is the _services:_  Those are the containers mysqldb, vault and zipkin-server.
* The next component is the _image:_ Here define the image's container, where define the image and the version.
* The next component is the _container_image:_  Just the name.
* The next component is the _ports:_  Here define the ports to access the container the left port is the port to access the 
 container and the right it is the container port.
* The next component is the _environment:_ These are environment variable defined inside the container.
* The next component is the _volumes:_ Here you can defined share folders in the left part is the path outside the container and the right will be the path in the container taking as reference the **:**. In our case you will find the **/vault-config/config** in the repository.
** The next component is the _command_: You can pass any configuration or command in this option, the container has a default command but you can override it that's the case for the vault container where I defined a custom entry point. 


# Vault

With vault you protect sensitive data in my case I use it to encrypt the users and passwords of the databases.
You should start a server in DEV mode in order to create "secrets", and you will get these secrets through a  HTTP API.
Example, the catalog-service.json contain:

`{`
  `"spring.datasource.username": "root",`

  `"spring.datasource.password": "admin"`
`}` 

Here I encrypted the user and password to connect to the MySql database  in the catalog-service component 
with the following command: 
`
vault kv put secret/catalog-service @config/catalog-service.json 
`
Here I told vault to store a secret called catalog-service with the file in the path "config/catalog-service.json" the @ means that vault will look for the file where is the information we want to encrypt.

[For more information check Vault ](https://www.vaultproject.io/)