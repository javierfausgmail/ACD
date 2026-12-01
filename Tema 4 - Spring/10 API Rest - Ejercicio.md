# Introducción a las API REST con Spring Boot

Imagina que una familia quiere consultar desde el móvil cuánto dinero de la paga le queda a cada hijo. La pantalla puede mostrar «Lucía · 20 €», pero antes necesita pedirle ese dato al servidor. ¿Cómo le indica qué tarjeta quiere consultar? ¿Qué recibe si la tarjeta no existe?

En **Family Cash Card** vas a construir el servidor que responde a esas preguntas. Una **Cash Card** representa una tarjeta virtual con el dinero de bolsillo de un hijo o hija, como un monedero digital. Para esta práctica basta con guardar su identificador, su saldo y el nombre del titular. Los datos son ficticios y estarán en memoria. Primero aprenderás a consultar las tarjetas y después añadirás una nueva.

## 1. De la pregunta a la petición HTTP

Una **API** permite que dos programas se comuniquen. En este ejemplo, el cliente (la app del móvil, el navegador o `curl`) envía una petición HTTP y tu aplicación Spring Boot devuelve una respuesta.

En una **API REST**, organizamos las operaciones en torno a **recursos**. Una tarjeta es un recurso y `/cashcards` identifica la colección de tarjetas. Un **endpoint** se identifica por el método HTTP y la ruta que recibe la petición. Usaremos `GET` para leer datos y `POST` para crear una tarjeta.

| Qué quiere saber el cliente | Petición HTTP |
| --- | --- |
| ¿Qué tarjetas hay? | `GET /cashcards` |
| ¿Cuál es la tarjeta número 1? | `GET /cashcards/1` |
| ¿Qué tarjetas están a nombre de Lucía? | `GET /cashcards?ownerName=Luc%C3%ADa` |
| ¿Cómo añado una tarjeta? | `POST /cashcards` |

En la segunda petición, `1` forma parte de la ruta e identifica una tarjeta. En la tercera, lo que sigue a `?` es un **parámetro de consulta** que filtra la colección. `Luc%C3%ADa` es la forma de escribir «Lucía» codificada en la URL.

## 2. Crea el proyecto y prueba el primer endpoint

En [Spring Initializr](https://start.spring.io/), genera un proyecto **Maven** con **Java**, **Spring Boot 3.5.x**, **Java 17 o 21** y la dependencia **Spring Web**. Usa `com.example` como grupo y `cashcard` como nombre y artefacto. Abre el proyecto en tu IDE.

Sustituye el contenido de `pom.xml` por el siguiente y recarga Maven desde el IDE. `spring-boot-starter-test` incluye JUnit y AssertJ. Deja Spring Security comentado hasta el apartado 6 para poder probar primero las rutas de lectura. Maven descargará las dependencias en la primera compilación.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.7</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>cashcard</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>cashcard</name>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!--
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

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

Ejecuta la clase principal del proyecto y abre `http://localhost:8080/hello`. También puedes enviar la petición con `curl`, una herramienta de línea de comandos. Con la aplicación en marcha, abre una terminal (por ejemplo, PowerShell o la del IDE) y ejecuta el comando de abajo. Si PowerShell interpreta `curl` como un alias, usa `curl.exe` en los ejemplos.

```bash
curl -i http://localhost:8080/hello
```

La opción `-i` muestra el código de estado y las cabeceras junto al cuerpo. Busca `200`, que indica que la consulta se ha realizado correctamente, y el mensaje del controlador al final.

## 3. Representa una tarjeta en Java y en JSON

Crea `CashCard.java`. Cada tarjeta tiene un identificador (`id`), un saldo en euros (`amount`) y el nombre de su titular (`ownerName`).

Un `record` es una clase de Java para agrupar datos. Java genera el constructor y los métodos para leer los valores, como `id()` y `amount()`. Los valores de estos campos quedan fijados al crear la tarjeta.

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

En `pom.xml`, quita las marcas de comentario `<!--` y `-->` que rodean el bloque de Spring Security. Guárdalo y recarga Maven desde el IDE. La dependencia debe quedar así:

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

## 7. Crea una tarjeta con `POST /cashcards`

Una familia quiere añadir una tarjeta con 25 € para Sara. Enviará un `POST` a la misma ruta que usamos para listar tarjetas, `/cashcards`. El cliente indica el nombre y el saldo en el cuerpo de la petición. El servidor asigna el identificador, guarda la tarjeta y devuelve `201 Created`.

### Guarda las tarjetas en memoria

En `CashCardController.java`, añade estos imports:

```java
import java.net.URI;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.atomic.AtomicLong;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
```

Sustituye el campo `cards` por estos dos campos. La lista admite nuevas tarjetas mientras otras peticiones la consultan y el contador asigna identificadores distintos aunque lleguen dos altas a la vez.

```java
private final List<CashCard> cards = new CopyOnWriteArrayList<>(List.of(
        new CashCard(1L, 20.0, "Lucía"),
        new CashCard(2L, 15.0, "Marcos"),
        new CashCard(3L, 12.5, "Ana")
));
private final AtomicLong lastId = new AtomicLong(3);
```

Crea `CreateCashCardRequest.java` para representar los datos que envía el cliente:

```java
package com.example.cashcard;

public record CreateCashCardRequest(Double amount, String ownerName) {}
```

Añade este método dentro de `CashCardController`, junto a los métodos `GET`:

```java
@PostMapping
public ResponseEntity<CashCard> create(@RequestBody CreateCashCardRequest request) {
    if (request.ownerName() == null || request.ownerName().isBlank()
            || request.amount() == null || !Double.isFinite(request.amount())
            || request.amount() < 0) {
        return ResponseEntity.badRequest().build();
    }

    var card = new CashCard(lastId.incrementAndGet(), request.amount(),
            request.ownerName().strip());
    cards.add(card);

    return ResponseEntity.created(URI.create("/cashcards/" + card.id()))
            .body(card);
}
```

`var` solo se usa con variables locales que reciben un valor al declararlas. Java deduce el tipo al compilar. Aquí `card` es de tipo `CashCard` y ese tipo se mantiene fijo. `var` evita repetir el tipo cuando es evidente. Si cuesta saber qué devuelve una llamada, escribir el tipo explícito facilita la lectura.

`@RequestBody` convierte el JSON de la petición en un objeto Java. Si el nombre está vacío o el saldo falta, es negativo o no es un número finito, el método responde con `400 Bad Request`. Si la tarjeta se crea, la cabecera `Location` indica la ruta para consultarla y el cuerpo contiene la tarjeta completa. Las tarjetas añadidas se pierden al reiniciar la aplicación.

### Permite crear tarjetas al administrador

Añade `import org.springframework.http.HttpMethod;` a `SecurityConfig.java` y sustituye el método `securityFilterChain`. Conserva los dos usuarios de prueba.

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
            .csrf(csrf -> csrf.ignoringRequestMatchers("/cashcards"))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/hello").permitAll()
                    .requestMatchers(HttpMethod.POST, "/cashcards").hasRole("ADMIN")
                    .requestMatchers("/cashcards", "/cashcards/**").hasAnyRole("PARENT", "ADMIN")
                    .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());

    return http.build();
}
```

Spring aplica la primera regla que coincide, así que la regla específica del `POST` va antes que la regla general de `/cashcards`. Para probar el alta desde Bruno, la comprobación del token CSRF se omite solo en la ruta exacta `/cashcards` de esta práctica local. La petición sigue requiriendo las credenciales de un administrador.

### Prueba el alta en Bruno

Bruno es un programa como Postman que permite enviar peticiones HTTP y ver las respuestas. [Web oficial de Bruno](https://www.usebruno.com/)

1. Reinicia la aplicación y crea una petición **POST** a `http://localhost:8080/cashcards`.
2. En **Auth → Basic Auth**, introduce `admin` como usuario y `admin123` como contraseña.
3. En **Body → JSON**, escribe:

   ```json
   {
     "amount": 25.0,
     "ownerName": "Sara"
   }
   ```

4. Pulsa **Send**. La primera alta después de arrancar la aplicación devuelve `201 Created`, la cabecera `Location: /cashcards/4` y un objeto JSON con `id: 4`, `amount: 25.0` y `ownerName: "Sara"`.
5. Abre otra petición y usa **GET** con la ruta indicada en `Location`. Con las credenciales de `parent` o `admin` deberías recibir `200 OK` y la tarjeta que acabas de crear.

Vuelve a enviar el `POST` con las credenciales de `parent` para comprobar que devuelve `403 Forbidden`. Prueba después con `admin` y un saldo negativo para obtener `400 Bad Request`.

## 8. Comprueba el comportamiento con pruebas automáticas

Comprueba que `pom.xml` incluye `spring-boot-starter-test` con ámbito `test`. El `pom.xml` del apartado 2 ya la incluye. Crea `CashCardApiTests.java` en `src/test/java/com/example/cashcard`. Spring inicia la aplicación en un puerto libre y envía peticiones HTTP, igual que hiciste desde la terminal.

```java
package com.example.cashcard;

import java.net.URI;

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

    @Test
    void createsACardForAnAdmin() {
        var request = new CreateCashCardRequest(25.0, "Sara");
        var response = client.withBasicAuth("admin", "admin123")
                .postForEntity("/cashcards", request, CashCard.class);

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        var card = response.getBody();
        assertThat(card).isNotNull();
        assertThat(card.ownerName()).isEqualTo("Sara");
        assertThat(card.amount()).isEqualTo(25.0);
        assertThat(response.getHeaders().getLocation())
                .isEqualTo(URI.create("/cashcards/" + card.id()));

        var saved = client.withBasicAuth("parent", "parent123")
                .getForEntity("/cashcards/" + card.id(), CashCard.class);
        assertThat(saved.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(saved.getBody()).isEqualTo(card);
    }
}
```

Ejecuta las pruebas desde el IDE o con `./mvnw test` (`.\mvnw.cmd test` en PowerShell).

Crea otra tarjeta desde Bruno. Escribe la petición para consultarla por el identificador devuelto y otra para buscar las tarjetas de su titular. Antes de ejecutarlas, predice si cada respuesta tendrá un objeto JSON o un array.
