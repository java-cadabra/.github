<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/java-cadabra/.github/main/profile/img/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/java-cadabra/.github/main/profile/img/logo-light.svg" alt="JavaCadabra logo: a rabbit coming out of a top hat" width="96">
</picture>

# JavaCadabra

**A bit of magic for Java, with no tricks: open source tools, skills and sample projects.**

Open tools and reference projects for Java developers working with AI agents. Measured, documented and ready to use.

✍️ [Blog](https://javacadabra.vercel.app/) (in Spanish) · 👤 [Who is behind this](https://github.com/vicente-priego-aviles) · 🇪🇸 En español, al final

## Tools for coding agents

### [forja](https://github.com/java-cadabra/forja)

Agent Skills that cover the small print of a framework: the facts coding agents get wrong. Each skill targets one pinned version, is checked against its official documentation and is measured with blind evals before it ships.

| Skill | For | Without → with the skill |
|---|---|---|
| [`likec4-forja`](https://github.com/java-cadabra/forja/tree/main/skills/likec4-forja) | LikeC4 1.61.1 | 36.8 % → 100 % (compared with the official skill alone) |
| [`archunit-forja`](https://github.com/java-cadabra/forja/tree/main/skills/archunit-forja) | ArchUnit 1.5.x | 81.6 % → 93.0 % |
| [`lombok-forja`](https://github.com/java-cadabra/forja/tree/main/skills/lombok-forja) | Project Lombok 1.18.x | 89.0 % → 97.3 % |
| [`camunda-forja`](https://github.com/java-cadabra/forja/tree/main/skills/camunda-forja) | Camunda 8.10 | 71.4 % → 94.3 % (one case got worse) |

```sh
npx skills add java-cadabra/forja --list
```

### [meta-harness-factory](https://github.com/java-cadabra/meta-harness-factory)

A software factory for Claude Code. It sets up, for each project, a versioned memory in Obsidian, work lanes that depend on the risk of the change, hooks that enforce the rules, and reviews by subagents with a clean context. Built for Java with Spring Boot, hexagonal DDD, Camunda 8 and Vaadin; its core works in any project.

📖 [Guide](https://java-cadabra.github.io/meta-harness-factory/) (in Spanish) · 🧪 [meta-harness-petclinic](https://github.com/java-cadabra/meta-harness-petclinic), the Spring PetClinic Modulith used to test and measure it

## Reference projects in Java

Their documentation is in Spanish.

### [arquitectura-microservicios](https://github.com/java-cadabra/arquitectura-microservicios)

Microservices with Spring Boot from zero to pro: an online shop built chapter by chapter, with one Git branch per chapter. Hexagonal DDD, Neo4j and PostgreSQL, RabbitMQ and Kafka, transactional outbox, and the Saga pattern solved twice, with choreography and with orchestration.

`Java 25` `Spring Boot 4.1`

### [sistema-reservas-viaje](https://github.com/java-cadabra/sistema-reservas-viaje)

Flight, hotel and car bookings orchestrated with Camunda 8: six microservices with hexagonal DDD, parallel bookings and Saga compensations. It is a learning project in progress and has no automated tests yet.

`Java 25` `Spring Boot 4.1` `Camunda 8.9`

---

<details>
<summary><b>En español</b></summary>

## En español

**Un poco de magia para Java, sin trucos: herramientas, skills y proyectos de ejemplo de código abierto.**

Herramientas abiertas y proyectos de referencia para desarrollar en Java con agentes de IA. Medidos, documentados y listos para usar.

✍️ [Blog](https://javacadabra.vercel.app/) · 👤 [Quién está detrás](https://github.com/vicente-priego-aviles)

### Herramientas para agentes

#### [forja](https://github.com/java-cadabra/forja)

Agent Skills que cubren la letra pequeña de un framework: lo que los agentes de programación suelen hacer mal. Cada skill es para una versión concreta, se contrasta con su documentación oficial y se mide con evaluaciones a ciegas antes de publicarse. [Más información en español](https://github.com/java-cadabra/forja/blob/main/docs/es/README.md).

| Skill | Para | Sin la skill → con ella |
|---|---|---|
| [`likec4-forja`](https://github.com/java-cadabra/forja/tree/main/skills/likec4-forja) | LikeC4 1.61.1 | 36,8 % → 100 % (frente a la skill oficial sola) |
| [`archunit-forja`](https://github.com/java-cadabra/forja/tree/main/skills/archunit-forja) | ArchUnit 1.5.x | 81,6 % → 93,0 % |
| [`lombok-forja`](https://github.com/java-cadabra/forja/tree/main/skills/lombok-forja) | Project Lombok 1.18.x | 89,0 % → 97,3 % |
| [`camunda-forja`](https://github.com/java-cadabra/forja/tree/main/skills/camunda-forja) | Camunda 8.10 | 71,4 % → 94,3 % (un caso empeoró) |

```sh
npx skills add java-cadabra/forja --list
```

#### [meta-harness-factory](https://github.com/java-cadabra/meta-harness-factory)

Una software factory para Claude Code. Monta en cada proyecto una memoria versionada en Obsidian, carriles de trabajo según el riesgo del cambio, hooks que hacen cumplir las reglas y revisiones con subagentes de contexto limpio. Pensada para Java con Spring Boot, DDD hexagonal, Camunda 8 y Vaadin; el núcleo sirve para cualquier proyecto.

📖 [Guía](https://java-cadabra.github.io/meta-harness-factory/) · 🧪 [meta-harness-petclinic](https://github.com/java-cadabra/meta-harness-petclinic), el Spring PetClinic Modulith con el que se prueba y se mide

### Proyectos de referencia en Java

#### [arquitectura-microservicios](https://github.com/java-cadabra/arquitectura-microservicios)

De cero a pro en microservicios con Spring Boot: una tienda online construida capítulo a capítulo, con una rama de Git por capítulo. DDD hexagonal, Neo4j y PostgreSQL, RabbitMQ y Kafka, outbox transaccional y el patrón Saga resuelto de dos maneras: con coreografía y con orquestación.

`Java 25` `Spring Boot 4.1`

#### [sistema-reservas-viaje](https://github.com/java-cadabra/sistema-reservas-viaje)

Reservas de vuelo, hotel y coche orquestadas con Camunda 8: seis microservicios con DDD hexagonal, reservas en paralelo y compensaciones con el patrón Saga. Es un proyecto de aprendizaje en marcha y todavía no tiene tests automáticos.

`Java 25` `Spring Boot 4.1` `Camunda 8.9`

</details>
