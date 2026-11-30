# Introducción a las API REST con Spring Boot

Imagina que una familia quiere consultar desde el móvil cuánto dinero de la paga le queda a cada hijo. La pantalla puede mostrar «Lucía · 20 €», pero antes necesita pedirle ese dato al servidor. ¿Cómo le indica qué tarjeta quiere consultar? ¿Qué recibe si la tarjeta no existe?

En **Family Cash Card** vas a construir el servidor que responde a esas preguntas. Una **Cash Card** representa una tarjeta virtual con el dinero de bolsillo de un hijo o hija, como un monedero digital. Para esta práctica basta con guardar su identificador, su saldo y el nombre del titular. Los datos son ficticios y estarán en memoria. Solo vas a hacer consultas.

## 1. De la pregunta a la petición HTTP

Una **API** permite que dos programas se comuniquen. En este ejemplo, el cliente (la app del móvil, el navegador o `curl`) envía una petición HTTP y tu aplicación Spring Boot devuelve una respuesta.

En una **API REST**, organizamos las operaciones en torno a **recursos**. Una tarjeta es un recurso y `/cashcards` identifica la colección de tarjetas. Un **endpoint** se identifica por el método HTTP y la ruta que recibe la petición. Vamos a usar `GET` para leer datos.

| Qué quiere saber el cliente | Petición HTTP |
| --- | --- |
| ¿Qué tarjetas hay? | `GET /cashcards` |
| ¿Cuál es la tarjeta número 1? | `GET /cashcards/1` |
| ¿Qué tarjetas están a nombre de Lucía? | `GET /cashcards?ownerName=Luc%C3%ADa` |

En la segunda petición, `1` forma parte de la ruta e identifica una tarjeta. En la tercera, lo que sigue a `?` es un **parámetro de consulta** que filtra la colección. `Luc%C3%ADa` es la forma de escribir «Lucía» codificada en la URL.

## 2. Crea el proyecto y prueba el primer endpoint

En [Spring Initializr](https://start.spring.io/), genera un proyecto **Maven** con **Java**, **Spring Boot 3.5.x**, **Java 17 o 21** y la dependencia **Spring Web**. Usa `com.example` como grupo y `cashcard` como nombre y artefacto. Abre el proyecto en tu IDE.

Crea `HelloController.java` en `src/main/java/com/example/cashcard`, junto a la clase principal que ha generado Spring Initializr. En los pasos siguientes, coloca los demás archivos Java de la aplicación en esa misma carpeta.

```java
package com.example.cashcard;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hola desde Family Cash Card";
    }
}
```

`@RestController` indica que el valor devuelto por el método va en el cuerpo de la respuesta. `@GetMapping("/hello")` indica a Spring qué método debe ejecutar al recibir `GET /hello`.

Ejecuta la clase principal del proyecto y abre `http://localhost:8080/hello`. También puedes hacer la petición desde la terminal. Si usas PowerShell y `curl` se resuelve como un alias, escribe `curl.exe` en los ejemplos.

```bash
curl -i http://localhost:8080/hello
```

La opción `-i` muestra el código de estado y las cabeceras junto al cuerpo. Busca `200`, que indica que la consulta se ha realizado correctamente, y el mensaje del controlador al final.

## 3. Representa una tarjeta en Java y en JSON

Crea `CashCard.java`. Cada tarjeta tiene un identificador (`id`), un saldo en euros (`amount`) y el nombre de su titular (`ownerName`).

```java
package com.example.cashcard;

public record CashCard(Long id, Double amount, String ownerName) {}
```

Cuando un controlador devuelve un objeto `CashCard`, Spring lo convierte en **JSON**, un formato de texto que el cliente puede leer. Así se verá la tarjeta de Lucía en el cuerpo de una respuesta:

```json
{
  "id": 1,
  "amount": 20.0,
  "ownerName": "Lucía"
}
```

## 4. Lista las tarjetas y filtra por titular

Crea `CashCardController.java` con tres tarjetas de ejemplo.

```java
package com.example.cashcard;

import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/cashcards")
public class CashCardController {

    private final List<CashCard> cards = List.of(
            new CashCard(1L, 20.0, "Lucía"),
            new CashCard(2L, 15.0, "Marcos"),
            new CashCard(3L, 12.5, "Ana")
    );

    @GetMapping
    public List<CashCard> findAll(
            @RequestParam(name = "ownerName", required = false) String ownerName) {
        if (ownerName == null) {
            return cards;
        }

        return cards.stream()
                .filter(card -> card.ownerName().equalsIgnoreCase(ownerName))
                .toList();
    }
}
```

`@RequestMapping("/cashcards")` fija la ruta común del controlador. `@RequestParam` recoge el filtro de la URL. Si el cliente omite el parámetro, el método devuelve todas las tarjetas.

Reinicia la aplicación y prueba estas tres peticiones:

```bash
curl -i http://localhost:8080/cashcards
curl -i "http://localhost:8080/cashcards?ownerName=Luc%C3%ADa"
curl -i "http://localhost:8080/cashcards?ownerName=Pedro"
```

Las tres devuelven `200 OK` y un **array JSON**. La primera contiene tres tarjetas, la segunda contiene solo la de Lucía y la tercera devuelve `[]`. En esa última petición la consulta se ha ejecutado correctamente y el filtro ha encontrado cero coincidencias.

## 5. Consulta una tarjeta por su identificador

Añade estos imports a `CashCardController.java`:

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PathVariable;
```

Añade este método dentro de la clase, debajo de `findAll`:

```java
@GetMapping("/{id}")
public ResponseEntity<CashCard> findById(@PathVariable("id") long id) {
    if (id <= 0) {
        return ResponseEntity.badRequest().build();
    }

    return cards.stream()
            .filter(card -> card.id() == id)
            .findFirst()
            .map(ResponseEntity::ok)
            .orElseGet(() -> ResponseEntity.notFound().build());
}
```

`@PathVariable` toma el identificador de la ruta. Por ejemplo, cuando llega `GET /cashcards/1`, Spring pasa el valor `1` al método. `ResponseEntity` permite decidir el código de estado y, cuando hay una tarjeta, incluirla en el cuerpo.

| Petición | Resultado |
| --- | --- |
| `GET /cashcards/1` | `200 OK` con un objeto JSON que representa la tarjeta de Lucía. |
| `GET /cashcards/99` | `404 Not Found` porque no existe la tarjeta número 99. |
| `GET /cashcards/0` | `400 Bad Request` porque el identificador debe ser positivo. |

Reinicia la aplicación, prueba las tres rutas con `curl -i` y compara los códigos de estado con los de la tabla. Fíjate en la diferencia entre buscar una tarjeta concreta que no existe (`404`) y filtrar una colección que da cero resultados (`200` con `[]`).

## 6. Protege las consultas con Spring Security

Hasta ahora cualquiera que pueda llamar a la API puede consultar las tarjetas. En este paso, `/hello` seguirá siendo público y las consultas de tarjetas quedarán reservadas a usuarios con los roles `PARENT` o `ADMIN`.

- **Autenticación**. El servidor comprueba quién hace la petición mediante su usuario y contraseña.
- **Autorización**. El servidor comprueba si ese usuario tiene permiso para acceder a la ruta.

Añade esta dependencia dentro de `<dependencies>` en `pom.xml` y recarga el proyecto Maven:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Crea `SecurityConfig.java` con las reglas y dos usuarios de prueba en memoria. `BCryptPasswordEncoder` convierte las contraseñas de prueba en hashes para que Spring pueda verificarlas.

```java
package com.example.cashcard;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                .requestMatchers("/hello").permitAll()
                .requestMatchers("/cashcards", "/cashcards/**").hasAnyRole("PARENT", "ADMIN")
                .anyRequest().authenticated()
        ).httpBasic(Customizer.withDefaults());

        return http.build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    UserDetailsService users(PasswordEncoder encoder) {
        return new InMemoryUserDetailsManager(
                User.withUsername("parent")
                        .password(encoder.encode("parent123"))
                        .roles("PARENT")
                        .build(),
                User.withUsername("admin")
                        .password(encoder.encode("admin123"))
                        .roles("ADMIN")
                        .build()
        );
    }
}
```

Reinicia la aplicación y compara las respuestas. La opción `-u` de `curl` envía las credenciales mediante HTTP Basic.

```bash
curl -i http://localhost:8080/hello
curl -i http://localhost:8080/cashcards
curl -i -u parent:parent123 http://localhost:8080/cashcards/1
```

La primera petición devuelve `200 OK`. La segunda devuelve `401 Unauthorized` porque faltan las credenciales. La tercera devuelve `200 OK` con la tarjeta de Lucía. En esta práctica, los roles `PARENT` y `ADMIN` pueden consultar todas las tarjetas de ejemplo.

## 7. Comprueba el comportamiento con pruebas automáticas

Con `spring-boot-starter-test` en `pom.xml`, crea `CashCardApiTests.java` en `src/test/java/com/example/cashcard`. Spring inicia la aplicación en un puerto libre y envía peticiones HTTP, igual que hiciste desde la terminal.

```java
package com.example.cashcard;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.http.HttpStatus;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class CashCardApiTests {

    @Autowired
    private TestRestTemplate client;

    @Test
    void rejectsRequestsWithoutCredentials() {
        var response = client.getForEntity("/cashcards", String.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
    }

    @Test
    void returnsAnExistingCardForAnAllowedUser() {
        var response = client.withBasicAuth("parent", "parent123")
                .getForEntity("/cashcards/1", CashCard.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody()).isEqualTo(new CashCard(1L, 20.0, "Lucía"));
    }
}
```

Ejecuta las pruebas desde el IDE o con `./mvnw test` (`.\mvnw.cmd test` en PowerShell).

Añade una tarjeta de ejemplo con un identificador nuevo. Escribe la petición para consultarla por identificador y otra para buscar las tarjetas de su titular. Antes de ejecutarlas, predice si cada respuesta tendrá un objeto JSON o un array.
