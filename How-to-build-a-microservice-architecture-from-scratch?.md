# Wie baue ich eine Microservice-Architektur?

## Überblick

Im folgenden werden die Arbeitsschritte beschrieben um von Null auf Hundert eine Microservice-Architektur zu bauen. Die hier gezeigt Architektur basiert auf folgenden Technologien, Tools oder Frameworks:

* Spring Boot für die Implementierung sämtlicher (fachlicher und technischer) Services
* Spring Cloud Netflix
  * Eureka als Service-Registry und -Discovery
  * Hystrix als Circuit-Breaker
  * Hystrix-Dashboard für die Überwachung
  * Turbine für die Aggregation der verschiedenen Informationen auf einem Dashboard
  * Zuul als Reverse-Proxy für das Routing
* Docker als Container
* Elastic-Search, Logstash und Kibana (ELK-Stack) für das Logging und Analyse

## Aufbau des Repositories
Das Repository hat zahlreiche [Branches](https://github.com/jdufner/microservice/branches/active). Jeder Branch repräsentiert einen Arbeitsstand auf dem ein oder mehrere neue Feature dazugekommen sind.
