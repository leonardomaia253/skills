---
name: java
description: >-
  Boas práticas de Java 17/21+ e Spring Boot 3+: Records, Virtual Threads,
  injeção via construtor, ProblemDetail (RFC 7807), transações curtas e JPA
  sem N+1 ou Open Session in View. Use esta skill em projetos Java.
---

# Java Moderno (17/21+) e Spring Boot

Padrões de engenharia para serviços Java limpos, seguros e altamente escaláveis.

## 1. Java Moderno e Design

- Use `record` para DTOs/Value Objects imutáveis, `enum` e `sealed interface` para modelagem segura de estados.
- Use `Optional` apenas como retorno de métodos; nunca como campo de classe, parâmetro ou em listas (`List<Optional<T>>`).
- Sempre use `try-with-resources` para recursos `AutoCloseable` (streams, conexões, arquivos).

## 2. Spring Boot e Arquitetura

- Use **injeção de dependência via construtor** (campos `private final`); nunca use `@Autowired` em atributos.
- Nunca exponha entidades `@Entity` diretamente nos `@RestController` (risco de Mass Assignment e lazy-loading acidental). Mapeie para `record` DTOs.
- Centralize exceções com `@RestControllerAdvice` retornando `ProblemDetail` (RFC 7807) e valide inputs com `@Valid` + Bean Validation.
- Em Java 21+, avalie habilitar **Virtual Threads** (`spring.threads.virtual.enabled=true`) para workloads intensivos em I/O bloqueante, evitando `synchronized` longo ao redor de I/O (prefira `ReentrantLock` até Java 24).

## 3. JPA / Hibernate em Produção

- Desative **Open Session in View** (`spring.jpa.open-in-view=false`) para não segurar conexões do pool durante a serialização HTTP.
- Use `FetchType.LAZY` em todas as associações (`@ManyToOne` e `@OneToOne` vêm `EAGER` por padrão — mude explicitamente para `LAZY`!).
- Resolva N+1 com `JOIN FETCH` ou `@EntityGraph` (e paginação em memória evitada usando queries separadas para coleções).
- Mantenha `@Transactional(readOnly = true)` em leituras e nunca faça chamadas HTTP externas dentro de `@Transactional`.

## Checklist de Validação

- [ ] `spring.jpa.open-in-view=false` e `@ManyToOne(fetch = LAZY)` configurados?
- [ ] Entidades JPA nunca são retornadas diretamente pelos controllers?
- [ ] Nenhuma chamada de rede externa ocorre dentro de `@Transactional`?
