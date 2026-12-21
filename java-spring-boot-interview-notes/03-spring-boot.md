# Spring Boot, MVC, security, and testing

**What does `@SpringBootApplication` do?** It combines configuration, component scanning, and auto-configuration. Scanning normally starts from the application's package. Auto-configuration evaluates conditions involving the classpath, properties, and existing beans. A starter brings dependencies together. Use the condition evaluation report to see why a configuration matched or backed off.

**What happens at startup?** `SpringApplication.run` prepares the environment, creates and refreshes the application context, and starts the embedded web server for applicable web applications. The container creates eligible non-lazy singleton beans, applies bean post-processors, and runs initialization callbacks. Runners execute before the application-ready event.

**How do bean definitions and dependencies work?** A scanned `@Component` supplies a bean definition. `@Bean` registers a value returned by an explicit factory method, which is useful for third-party types. `@Service` and `@Repository` express roles. A repository stereotype also participates in exception translation when configured. Constructor injection makes required dependencies explicit. Use `@Qualifier` or `@Primary` when multiple beans match. A singleton is scoped to the container and can serve concurrent requests, so protect or avoid mutable shared state.

**How do profiles and configuration properties differ?** Profiles choose environment-specific beans or configuration documents. External configuration supplies values from sources such as files, environment variables, and command-line arguments according to precedence rules. Use validated `@ConfigurationProperties` for related settings. Check active profiles and property origins when diagnosing overrides.

**What happens when a Spring MVC request arrives?** Servlet filters run first, including the Spring Security filter chain when configured. `DispatcherServlet` resolves a handler through a handler mapping and invokes it through a handler adapter. Argument resolution, binding, and validation prepare controller inputs. A message converter serializes a REST response. Exception resolvers can route failures to `@RestControllerAdvice`.

![Spring MVC request path](images/mvc.svg)

**How do you design errors and validation?** Validate request DTOs with Bean Validation, enforce domain invariants in the service, and map expected errors centrally. Return stable error fields and appropriate HTTP status codes. Reserve internal exception details for logs and attach a correlation ID for troubleshooting.

**How does bearer authentication work?** A resource server validates token signature and required claims such as issuer, expiry, and intended audience according to configuration, then maps authorities and checks access. Authentication establishes identity. Authorization evaluates permissions. Decide CSRF protection based on whether browsers attach credentials automatically. CORS controls allowed browser cross-origin interactions.

**Which test should you write?** Use a unit test for business logic, `@WebMvcTest` and MockMvc for MVC behavior, `@DataJpaTest` for persistence, and `@SpringBootTest` for cross-layer wiring. Use a real database in integration tests when SQL dialect, locking, schema migration, or indexes matter. Choose a random port when the test must exercise the real HTTP server.

**What is Actuator useful for?** Health checks, metrics, and operational diagnostics. Readiness controls whether an instance should receive traffic. Liveness helps determine whether a restart is warranted. Be deliberate about network exposure and authorization for management endpoints.
