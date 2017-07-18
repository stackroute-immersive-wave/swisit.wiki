
## Service Discovery ##
One of the standard problems with Microservices Architecture is the issue of service discovery.In traditional load balancers which work with servers with well known IP addresses and host names.It is very complicated to specify IP addresses and host name in every MicroServices.So,AWS cloud introduce Netflix’s Eureka is an implementation of a discovery server and integration is provided by Spring Boot.

Eureka is a REST (Representational State Transfer) based service  in the AWS cloud for locating services for the purpose of load balancing.Load balancing requires much more sophistication in registering and de-registering servers with load balancer on the fly.

****Eureka Server****: a server where microservices can register themselves so others can discover them.Enable[@EnableEurekaServer]

****Eureka Client**** : It can be a microservice that is ready to work so it registers itself to the Eureka server. That goes to the server and asks for directions to a specific microservice. Enable [@EnableEurekaClient]

****Eureka Instance**** : A single instance of a microservice (you can add more instances of the same microservice as your load grows i.e. horizontal scaling). 

