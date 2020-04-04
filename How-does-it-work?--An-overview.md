Welcome to the Example Spring Cloud Application wiki!


Ok let's start with the application architecture:
![Overview](https://new.paradigmadigital.com/wp-content/uploads/2018/04/microservicios-5.png)

I found this picture that is basically what I did, instead of use the Zuul component for the gateway I use Spring Cloud Gateway.

I am using basically spring cloud components as previously said so let me explain each technology:

## Eureka Server

Eureka Server in this case the **_service-registry_** holds the information about all microservices in the application. Each microservice will register in this component with that, you will know relevant data about the microservices such as the ports and ip-address so you know what services are down and the ones that are up, also with this component you define a service-id for each microservice, you should implement the eureka server if you want to interact with the another spring cloud components because the integration will be easier.

For more information check : [Eureka Server](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-eureka-server.html)

## Ribbon

It is a component will help with dinamic routing and load balancing.
We will use the **spring-cloud-starter-netflix-ribbon** component.
For more information check:[Netflix Ribbon](https://github.com/Netflix/ribbon)

## Hystrix
Hystrix provides you with fault-tolerance functionalities so we can handle with issues when any microservice is down for example, in this case I use the fallBack method and circuit breaker.
The first one is a method that will be called when something goes wrong with a microservice and  instead of return a exception you will call a especific funcionality and the circuit breaker will help you to avoid to propagate a exception among microservices because we know some microservices will need data provided by others microservices so you will end up with chain requests among your microservices.
We will use the **spring-cloud-starter-netflix-hystrix**.
And the **_hystrix-dashboard_** is a component where you will visualize all the fallBack methods with some useful information about them.
For more information check: [Hystrix](https://github.com/Netflix/Hystrix)

## Feign Client
It is basically a Rest client a component that will help you to call others microservices and the main advantage is that it component has integration with another spring cloud components such as Ribbon and Hystrix so with this component you avoid to write a lot of boilerplate code. We will use the **spring-cloud-starter-openfeign**
For more information check: [OpenFeign](https://github.com/OpenFeign/feign)

## Sleuth
It is a component that helps you to implement distributed tracing for your microservices, it is difficult to dealing with that because eachvmicroservice is a independent project itself so sleuth is very useful.
We will use the **spring-cloud-starter-sleuth**

For more information check: [Sleuth](https://spring.io/projects/spring-cloud-sleuth)

## Zipkin

Because just with sleuth you will visualize the logs in the console, it will be tedious to find a bug root origin in a request chain between microservices so with Zipkin helps gather timing data needed to troubleshoot latency problems and visualize all the microservices involved in a chain request, in this case I use Zipkin server as a docker container and just I will connect to the microservices, so we will use the **spring-cloud-starter-zipkin** .
For more information check:[Zipkin](https://zipkin.io/) 

## Spring Cloud gateway

I implemented the gateway (**_api-gateway_**) with Spring cloud gateway to route the incoming requests to the microservices.
for more information check: [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)  

## More technologies

In this case I used some of the most common technologies to build the microservices such as Spring Boot 2, Spring Data, Maven, Junit, Mockito, Hamcrest, Lombok, MySql, H2 database, and Docker compose .