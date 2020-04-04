# config-server

This component is responsible to store configurations for the components in our application in this case if we look at the **aplication.properties** there are:

`spring.config.name=config-server`

`server.port=8888`

`spring.cloud.config.server.native.search-locations=classpath:/config-repo`

`spring.profiles.active=native`

In the first line we define the application name and in the second one the port. In the third line we told spring config server to look at the path _/config-repo_ where it will find all the component property files.

In the path there are: 

* api-gateway.properties
* application.properties 
* catalog-service.properties 
* config-service.properties
* hystrix-dashboard.properties
* inventory-service.properties
* service-registry.properties

Each file correspond to each component and also there is another file called _application.properties_ in this file there are defined global properties for all the components in this case:

`eureka.instance.prefer-ip-address=false`

`eureka.instance.client.serviceUrl.defaultZone=http://localhost:8761/eureka/` 

Here are defined properties related to the eureka server config, here I said I prefer use host name instead of a ip address and I defined the URL to registry all the microservices to the eureka server.

In order to enable the Config Server I added in the pom the **spring-cloud-config-server** dependency, and you just add the **@EnableConfigServer** annotation in the main class.