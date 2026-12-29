# JavaProjects

Two Spring Boot applications built for the Java course at Akademia Finansów i Biznesu Vistula.

| Task | Project | Description |
|---|---|---|
| 1 | [first-project-java-spring](first-project-java-spring) | MVC application that returns plain text and a Thymeleaf view |
| 2 | [first-rest-api-spring](first-rest-api-spring) | REST API that manages products and stores them in an H2 database |

## Requirements

- Java 25
- Port 8080 free. Both applications use it, so run one at a time.

Maven is not required. Each project includes the Maven Wrapper (`mvnw`).

## Task 1: first-project-java-spring

Dependencies: Spring Web, Thymeleaf, Lombok.

### Run

```bash
cd first-project-java-spring
./mvnw spring-boot:run
```

In IntelliJ IDEA, open the project folder and run `FirstProjectJavaSpringApplication`.

### Endpoints

| Method | URL | Result |
|---|---|---|
| GET | `/` | Plain text |
| GET | `/greeting?name={name}` | HTML view. `name` is optional and defaults to `World` |

### How it works

`HelloController` is annotated with `@Controller`, so Spring treats the `String` returned by a method as the name of a view.

**GET /** uses `@ResponseBody`. The annotation tells Spring to write the returned text directly to the HTTP response instead of looking for a view with that name.

![Text returned by the hello endpoint](docs/images/task1-hello.png)

**GET /greeting** follows the MVC pattern:

1. `@RequestParam` reads `name` from the URL.
2. The controller adds the value to the `Model`.
3. The method returns `greeting`, and Thymeleaf renders `templates/greeting.html` with the values of the model.
4. The browser loads the logo from `static/images/vistula.png`.

Result of `http://localhost:8080/greeting?name=Vistula`:

![Greeting view with the Vistula logo](docs/images/task1-greeting.png)

## Task 2: first-rest-api-spring

Dependencies: Spring Web, Spring Data JPA, H2 Database, Spring Boot DevTools, springdoc-openapi (Swagger UI).

### Run

```bash
cd first-rest-api-spring
./mvnw spring-boot:run
```

In IntelliJ IDEA, open the project folder and run `FirstRestApiSpringApplication`.

| Tool | URL |
|---|---|
| Swagger UI | http://localhost:8080/swagger-ui/index.html |
| OpenAPI documentation in JSON | http://localhost:8080/v3/api-docs |
| H2 console | http://localhost:8080/console |

### Structure

| Package | Content |
|---|---|
| `product.api` | `ProductController` receives HTTP requests and sends responses. `request` and `response` contain the classes mapped from and to JSON |
| `product.service` | `ProductService` contains the business logic |
| `product.repository` | `ProductRepository` reads and writes products in the database |
| `product.domain` | `Product` is the JPA entity stored in the `PRODUCTS` table |
| `product.support` | `ProductMapper` converts requests to entities and entities to responses. `ProductExceptionSupplier` and `ProductExceptionAdvisor` handle errors |
| `shared.api.response` | `ErrorMessageResponse` is the body of error responses |

Every request follows the same path:

```
HTTP request -> ProductController -> ProductService -> ProductRepository -> H2
```

### Endpoints

| Method | URL | Description | Success | Product does not exist |
|---|---|---|---|---|
| POST | `/api/v1/products` | Create a product | 201 | |
| GET | `/api/v1/products/{id}` | Find a product by id | 200 | 404 |
| GET | `/api/v1/products` | Find all products | 200 | |
| PUT | `/api/v1/products/{id}` | Update a product | 200 | 404 |
| DELETE | `/api/v1/products/{id}` | Delete a product | 204 | 404 |

![Swagger UI with all endpoints](docs/images/task2-swagger-ui.png)

The same documentation is available in JSON format:

![OpenAPI documentation in JSON](docs/images/task2-api-docs.png)

### Use cases

The screenshots show one session: create the products `one`, `two`, `three`, `four` and `five`, update product 2 and delete product 4.

#### Create a product

`@RequestBody` converts the JSON body to a `ProductRequest`. `ProductMapper` converts it to a `Product`, the repository saves it and the database generates the id. The response contains the saved product and status 201 Created.

![Create a product](docs/images/task2-create.png)

#### Find a product by id

`@PathVariable` reads the id from the URL. The repository returns an `Optional`. If it contains a product, the response has status 200 OK.

![Find a product by id](docs/images/task2-find.png)

#### Update a product

The service finds the product by the id in the URL, changes its name and saves it. The response contains the updated product.

![Update a product](docs/images/task2-update.png)

#### Delete a product

The service checks that the product exists and deletes it. The response has status 204 No Content and no body.

![Delete a product](docs/images/task2-delete.png)

#### Find all products

The service converts each product to a `ProductResponse` and returns the list. If there are no products, the list is empty.

![Find all products](docs/images/task2-find-all.png)

#### Product does not exist

`ProductService` throws `ProductNotFoundException`. `ProductExceptionAdvisor`, annotated with `@ControllerAdvice`, catches it and returns status 404 Not Found with an error message. Without it, the client would receive a generic 500 error.

Find:

![Find a product that does not exist](docs/images/task2-find-not-found.png)

Update:

![Update a product that does not exist](docs/images/task2-update-not-found.png)

Delete:

![Delete a product that does not exist](docs/images/task2-delete-not-found.png)

### Database

H2 keeps the data in memory. The data is lost when the application stops.

To query the database, open http://localhost:8080/console, set `JDBC URL` to `jdbc:h2:mem:testdb`, leave the user `sa` with an empty password and click `Connect`.

![H2 console login](docs/images/task2-h2-login.png)

`SELECT * FROM PRODUCTS` shows the result of the previous use cases:

![Products stored in H2](docs/images/task2-h2-products.png)

Hibernate creates the table from the `Product` entity. The property `logging.level.org.hibernate.SQL=DEBUG` prints every SQL query in the application console.

The H2 console and the API have no authentication. Use this configuration only on a local machine.

#### Why ProductRepository has no code

`ProductRepository` is an interface that extends `JpaRepository<Product, Long>`. It inherits the declarations of `save`, `findById`, `findAll` and `deleteById`, so `ProductService` compiles. When the application starts, Spring Data JPA creates an object that implements the interface and Spring injects it into `ProductService`. The type parameters are the entity and the type of its id.
