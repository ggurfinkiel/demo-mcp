# demo-mcp

Projet Spring Boot d'exemple (Java 21, Spring Boot 3.3.4).

## Lancer

```bash
./mvnw spring-boot:run
# ou
mvn spring-boot:run
```

## Tester

```bash
curl http://localhost:8080/hello
curl "http://localhost:8080/hello?name=Guillaume"
```

## Structure

- `DemoMcpApplication` — point d'entrée
- `HelloController` — endpoint GET `/hello`
