# Spring Boot Apache Kafka Producer

Este repositorio contiene un servicio **Producer (Productor)** robusto desarrollado con **Spring Boot 3.x** y **Java**, diseñado para la ingesta, configuración y envío eficiente de mensajes o eventos en tiempo real hacia un clúster de **Apache Kafka**.

El objetivo principal de este componente es actuar como la puerta de entrada en una arquitectura orientada a eventos (**Event-Driven Architecture**), garantizando un desacoplamiento total entre los emisores de información y los servicios consumidores.

## Características Principales

* **Configuración Programática de Kafka:** Implementación de `KafkaAdminConfig` para la creación y gestión automatizada de tópicos directamente desde la aplicación.
* **Abstracción de Mensajería:** Uso y personalización de `KafkaTemplate` mediante fábricas de productores (`StringProducerFactoryConfig`) para optimizar el ciclo de vida de las conexiones y el envío asíncrono.
* **Serialización Eficiente:** Configuración nativa de serializadores (`StringSerializer`) para estructurar de forma segura la carga útil (*payload*) enviada al clúster.
* **Exposición de Endpoints (Ingesta):** Capa de recursos (`StringProducerResource`) encargada de recibir flujos de datos externos y enviarlos de manera inmediata a las colas distribuidas de Kafka.
* **Ecosistema Empresarial:** Arquitectura limpia y modular gestionada a través de **Maven** y configurada dinámicamente mediante propiedades en formato YAML (`application.yml`).

## Stack Tecnológico

* **Lenguaje:** Java
* **Framework Base:** Spring Boot (Spring Kafka)
* **Gestor de Dependencias:** Maven
* **Plataforma de Eventos:** Apache Kafka
* **Serialización:** Apache Kafka Common Serializer

## Estructura del Proyecto

El código está organizado siguiendo las mejores prácticas de modularidad de Spring:

* `config/`: Contiene la infraestructura de conexión al clúster, propiedades del productor (`KafkaProducerConfig`) y administración de tópicos (`KafkaAdminConfig`).
* `resources/`: Controladores o interfaces expuestas (`StringProducerResource`) que gatillan los eventos hacia el broker.
* `services/`: Lógica de negocio encargada de procesar o transformar el mensaje antes de su publicación.