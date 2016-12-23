# Wie baue ich eine Microservice-Architektur?

## Überblick

Im folgenden werden die Arbeitsschritte beschrieben um von Null auf Hundert eine Microservice-Architektur zu bauen. Die hier gezeigt Architektur basiert auf folgenden Technologien, Tools oder Frameworks:

* [Spring Boot](http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/) für die Implementierung sämtlicher (fachlicher und technischer) Services
* [Spring Cloud Netflix](http://cloud.spring.io/spring-cloud-netflix/spring-cloud-netflix.html)
  * [Eureka](https://spring.io/guides/gs/service-registration-and-discovery/) als Service-Registry und -Discovery
  * [Ribbon](https://spring.io/guides/gs/client-side-load-balancing/) für die clientseitige Lastverteilung
  * [Hystrix](https://spring.io/guides/gs/circuit-breaker/) als Circuit-Breaker
  * [Hystrix-Dashboard](https://github.com/Netflix/Hystrix/wiki/Dashboard) für die Überwachung
  * [Turbine](https://github.com/Netflix/Turbine) für die Aggregation der verschiedenen Informationen auf einem Dashboard
  * [Zuul](https://spring.io/guides/gs/routing-and-filtering/) als Reverse-Proxy für das Routing und Filterung
* Docker als Container
* Elastic-Search, Logstash und Kibana (ELK-Stack) für das Logging und Analyse

## Aufbau des Repositories
Das Repository hat zahlreiche [Branches](https://github.com/jdufner/microservice/branches/active). Jeder Branch repräsentiert einen Arbeitsstand zu dem ein oder mehrere neue Feature dazugekommen sind. Jeder dieser Branches / Arbeitsstände kann ausgecheckt und laufen gelassen werden. Die Anleitung zum jeweiligen Arbeitsstand ist in der [readme.md](https://github.com/jdufner/microservice/readme.md) zu finden.

