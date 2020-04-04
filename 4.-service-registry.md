# service-registry

This component is the eureka server that will register all the microservices.

The highlight configuration is:

`spring.application.name=service-registry`

`spring.cloud.config.uri=http://localhost:8888`

`spring.cloud.fail-fast=true` 

With this commands just told to the component to look at the config server for the component configuration and avoid to run  the application in the case it could not connect to the config server. 

I also added to the pom the **spring-cloud-starter-config , spring-cloud-starter-netflix-eureka-server** dependencies and I added in the main class the annotation **@EnableEurekaServer**

After that you will be able to visualize the Eureka Server dashboard in : [Eureka Server](http://localhost:8761)