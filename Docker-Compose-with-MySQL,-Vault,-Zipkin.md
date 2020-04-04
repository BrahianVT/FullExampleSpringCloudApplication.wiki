## What is docker Compose?

Docker Compose is a tool for defining and running multi-container docker applications. All the instructions and commands are defined in the file call **docker-compose.yml** in the root folder, it is a YML file.

Inside it file you will find out in the first line the docker compose version.
* The next component is the _services:_  Those are the containers mysqldb, vault and zipkin-server.
* The next component is the _image:_ Here define the image's container, where define the image and the version.
* The next component is the _container_image:_  Just the name.
* The next component is the _ports:_  Here define the ports to access the container the left port is the port to access the 
 container and the right it is the container port.
* The next component is the _environment:_ These are environment variable defined inside the container.
* The next component is the _volumes:_ Here you can defined share folders in the left part is the path outside the container and the right will be the path in the container taking as reference the **:**. In our case you will find the **/vault-config/config** in the repository.
