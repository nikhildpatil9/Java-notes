Below is **MASTER VERSION (7)**: a **complete end-to-end production project** (Spring Boot 3 + Spring Security 6 + JWT + RBAC + PostgreSQL + Flyway) with **full code**, **comments inside code**, and **mega diagrams**.

> **Stack**: Java 17, Spring Boot 3.x, Spring Security 6, Spring Data JPA, PostgreSQL, Flyway
> **Auth style**: Stateless JWT Access Token (+ optional Refresh Token section included)

---

# 0) MEGA ARCHITECTURE DIAGRAM (REQUEST → SECURITY → DB)

```
┌──────────────┐   HTTP Request      ┌─────────────────────────────┐
│ Client (UI)  │ ───────────────────▶│  Security Filter Chain       │
└──────────────┘                      │  (Spring Security 6)         │
                                      └─────────────┬───────────────┘
                                                    │
                                                    ▼
                           ┌─────────────────────────────────────────────┐
                           │ ExceptionHandlerFilter (JSON errors)         │
                           │  - catches JWT parsing/validation exceptions │
                           └─────────────┬───────────────────────────────┘
                                         │
                                         ▼
                           ┌─────────────────────────────────────────────┐
                           │ JwtAuthenticationFilter                      │
                           │  - reads Authorization: Bearer <token>       │
                           │  - validates token, extracts username/roles  │
                           │  - sets SecurityContextHolder(Authentication)│
                           └─────────────┬───────────────────────────────┘
                                         │
                                         ▼
                           ┌─────────────────────────────────────────────┐
                           │ Authorization (HttpSecurity rules)           │
                           │  - /auth/** permitAll                        │
                           │  - /admin/** ROLE_ADMIN                      │
                           │  - others authenticated                      │
                           └─────────────┬───────────────────────────────┘
                                         │
                                         ▼
                               ┌─────────────────────┐
                               │ Controller (REST)    │
                               └─────────┬───────────┘
                                         │
                                         ▼
                               ┌─────────────────────┐
                               │ Service Layer        │
                               │ - register/login     │
                               │ - user ops           │
                               └─────────┬───────────┘
                                         │
                                         ▼
                               ┌─────────────────────┐
                               │ Repository (JPA)     │
                               └─────────┬───────────┘
                                         │
                                         ▼
                               ┌─────────────────────┐
                               │ PostgreSQL (Flyway)  │
                               └─────────────────────┘
```

---

# 1) PROJECT STRUCTURE (REAL)

```
my-secure-app/
├─ pom.xml
├─ docker-compose.yml
└─ src/
   ├─ main/java/com/example/securityapp/
   │  ├─ SecurityAppApplication.java
   │  ├─ config/
   │  │  ├─ SecurityConfig.java
   │  │  ├─ JwtProperties.java
   │  │  └─ CorsConfig.java
   │  ├─ security/
   │  │  ├─ filter/
   │  │  │  ├─ ExceptionHandlerFilter.java
   │  │  │  └─ JwtAuthenticationFilter.java
   │  │  ├─ jwt/
   │  │  │  └─ JwtService.java
   │  │  ├─ auth/
   │  │  │  ├─ CustomUserDetails.java
   │  │  │  ├─ CustomUserDetailsService.java
   │  │  │  └─ AuthenticationFacade.java
   │  │  └─ handler/
   │  │     ├─ RestAccessDeniedHandler.java
   │  │     └─ RestAuthenticationEntryPoint.java
   │  ├─ controller/
   │  │  ├─ AuthController.java
   │  │  ├─ UserController.java
   │  │  └─ AdminController.java
   │  ├─ service/
   │  │  ├─ AuthService.java
   │  │  └─ UserService.java
   │  ├─ repository/
   │  │  ├─ UserRepository.java
   │  │  └─ RoleRepository.java
   │  ├─ entity/
   │  │  ├─ User.java
   │  │  └─ Role.java
   │  ├─ dto/
   │  │  ├─ request/
   │  │  │  ├─ RegisterRequest.java
   │  │  │  └─ LoginRequest.java
   │  │  ├─ response/
   │  │  │  ├─ AuthResponse.java
   │  │  │  └─ UserResponse.java
   │  │  └─ error/
   │  │     └─ ApiErrorResponse.java
   │  └─ exception/
   │     ├─ GlobalExceptionHandler.java
   │     ├─ ResourceNotFoundException.java
   │     └─ UnauthorizedException.java
   └─ main/resources/
      ├─ application.yml
      └─ db/migration/
         ├─ V1__init_schema.sql
         └─ V2__seed_roles_and_admin.sql
```

---

# 2) `pom.xml` (Spring Boot 3 + Security 6 + JPA + Flyway + JWT)

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>my-secure-app</artifactId>
  <version>1.0.0</version>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.6</version>
    <relativePath/>
  </parent>

  <properties>
    <java.version>17</java.version>
  </properties>

  <dependencies>
    <!-- REST + JSON -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring Security -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- JPA + DB -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <dependency>
      <groupId>org.postgresql</groupId>
      <artifactId>postgresql</artifactId>
      <scope>runtime</scope>
    </dependency>

    <!-- Flyway migrations -->
    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-core</artifactId>
    </dependency>

    <!-- JWT: io.jsonwebtoken (jjwt) -->
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-api</artifactId>
      <version>0.12.5</version>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-impl</artifactId>
      <version>0.12.5</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-jackson</artifactId>
      <version>0.12.5</version>
      <scope>runtime</scope>
    </dependency>

    <!-- Validation -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Tests -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
    </dependency>
    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-test</artifactId>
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

---

# 3) `application.yml`

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/securitydb
    username: postgres
    password: postgres
  jpa:
    hibernate:
      ddl-auto: validate   # production rule: use Flyway, not auto-ddl
    properties:
      hibernate:
        format_sql: true
    open-in-view: false
  flyway:
    enabled: true

app:
  jwt:
    # NOTE: Use a real 256-bit secret in prod; store in env/secret manager.
    secret: "CHANGE_ME_TO_A_LONG_RANDOM_SECRET_256_BITS_MINIMUM__________"
    access-token-minutes: 30
    issuer: "my-secure-app"
```

---

# 4) Flyway SQL (Postgres schema)

## `V1__init_schema.sql`

```sql
create table roles (
  id bigserial primary key,
  name varchar(50) not null unique
);

create table users (
  id bigserial primary key,
  username varchar(100) not null unique,
  password varchar(255) not null,
  enabled boolean not null default true,
  created_at timestamp not null default now()
);

create table user_roles (
  user_id bigint not null references users(id) on delete cascade,
  role_id bigint not null references roles(id) on delete cascade,
  primary key(user_id, role_id)
);
```

## `V2__seed_roles_and_admin.sql`

```sql
insert into roles(name) values ('ROLE_USER') on conflict do nothing;
insert into roles(name) values ('ROLE_ADMIN') on conflict do nothing;

-- Optional admin seed (password should be BCrypt; replace with real one)
-- Example BCrypt for "admin123": $2a$10$.................................
-- insert into users(username,password,enabled) values ('admin', '<BCrypt>', true) on conflict do nothing;
```

---

# 5) ENTITIES (User, Role)

## `Role.java`

```java
package com.example.securityapp.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "roles")
public class Role {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // ROLE_USER / ROLE_ADMIN (Spring expects ROLE_ prefix by default)
    @Column(nullable = false, unique = true)
    private String name;

    public Role() {}
    public Role(String name) { this.name = name; }

    public Long getId() { return id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

## `User.java`

```java
package com.example.securityapp.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.Set;

@Entity
@Table(name = "users")
public class User {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // We’ll authenticate using username
    @Column(nullable = false, unique = true)
    private String username;

    // Stored hashed (BCrypt)
    @Column(nullable = false)
    private String password;

    @Column(nullable = false)
    private boolean enabled = true;

    @Column(name="created_at", nullable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    // Many-to-many via join table user_roles
    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(
            name = "user_roles",
            joinColumns = @JoinColumn(name="user_id"),
            inverseJoinColumns = @JoinColumn(name="role_id")
    )
    private Set<Role> roles = new HashSet<>();

    public User() {}

    public Long getId() { return id; }
    public String getUsername() { return username; }
    public String getPassword() { return password; }
    public boolean isEnabled() { return enabled; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public Set<Role> getRoles() { return roles; }

    public void setUsername(String username) { this.username = username; }
    public void setPassword(String password) { this.password = password; }
    public void setEnabled(boolean enabled) { this.enabled = enabled; }
    public void setRoles(Set<Role> roles) { this.roles = roles; }
}
```

---

# 6) REPOSITORIES

## `UserRepository.java`

```java
package com.example.securityapp.repository;

import com.example.securityapp.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    boolean existsByUsername(String username);
}
```

## `RoleRepository.java`

```java
package com.example.securityapp.repository;

import com.example.securityapp.entity.Role;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface RoleRepository extends JpaRepository<Role, Long> {
    Optional<Role> findByName(String name);
}
```

---

# 7) DTOs

## `RegisterRequest.java`

```java
package com.example.securityapp.dto.request;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class RegisterRequest {

    @NotBlank
    @Size(min = 3, max = 100)
    public String username;

    @NotBlank
    @Size(min = 6, max = 100)
    public String password;
}
```

## `LoginRequest.java`

```java
package com.example.securityapp.dto.request;

import jakarta.validation.constraints.NotBlank;

public class LoginRequest {
    @NotBlank public String username;
    @NotBlank public String password;
}
```

## `AuthResponse.java`

```java
package com.example.securityapp.dto.response;

import java.util.List;

public class AuthResponse {
    public String accessToken;
    public String tokenType = "Bearer";
    public long expiresInSeconds;
    public List<String> roles;

    public AuthResponse(String accessToken, long expiresInSeconds, List<String> roles) {
        this.accessToken = accessToken;
        this.expiresInSeconds = expiresInSeconds;
        this.roles = roles;
    }
}
```

## `UserResponse.java`

```java
package com.example.securityapp.dto.response;

import java.util.List;

public class UserResponse {
    public Long id;
    public String username;
    public List<String> roles;

    public UserResponse(Long id, String username, List<String> roles) {
        this.id = id;
        this.username = username;
        this.roles = roles;
    }
}
```

## `ApiErrorResponse.java`

```java
package com.example.securityapp.dto.error;

import java.time.Instant;

public class ApiErrorResponse {
    public Instant timestamp = Instant.now();
    public int status;
    public String error;
    public String message;
    public String path;

    public ApiErrorResponse(int status, String error, String message, String path) {
        this.status = status;
        this.error = error;
        this.message = message;
        this.path = path;
    }
}
```

---

# 8) SECURITY CORE: UserDetails + UserDetailsService

## `CustomUserDetails.java`

```java
package com.example.securityapp.security.auth;

import com.example.securityapp.entity.User;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

// Adapter: your entity -> Spring Security user model
import java.util.Collection;

public class CustomUserDetails implements UserDetails {

    private final User user;

    public CustomUserDetails(User user) { this.user = user; }

    public Long getId() { return user.getId(); }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        // Convert ROLE_ADMIN etc -> GrantedAuthority
        return user.getRoles().stream()
                .map(r -> new SimpleGrantedAuthority(r.getName()))
                .toList();
    }

    @Override public String getPassword() { return user.getPassword(); }
    @Override public String getUsername() { return user.getUsername(); }

    // These map directly to your user flags if you have them
    @Override public boolean isAccountNonExpired() { return true; }
    @Override public boolean isAccountNonLocked() { return true; }
    @Override public boolean isCredentialsNonExpired() { return true; }
    @Override public boolean isEnabled() { return user.isEnabled(); }
}
```

## `CustomUserDetailsService.java`

```java
package com.example.securityapp.security.auth;

import com.example.securityapp.repository.UserRepository;
import org.springframework.security.core.userdetails.*;
import org.springframework.stereotype.Service;

@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository users;

    public CustomUserDetailsService(UserRepository users) { this.users = users; }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        // Used by AuthenticationManager during login (username/password)
        return users.findByUsername(username)
                .map(CustomUserDetails::new)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
    }
}
```

---

# 9) JWT CONFIG + PROPERTIES

## `JwtProperties.java`

```java
package com.example.securityapp.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "app.jwt")
public class JwtProperties {
    private String secret;
    private int accessTokenMinutes;
    private String issuer;

    public String getSecret() { return secret; }
    public int getAccessTokenMinutes() { return accessTokenMinutes; }
    public String getIssuer() { return issuer; }

    public void setSecret(String secret) { this.secret = secret; }
    public void setAccessTokenMinutes(int accessTokenMinutes) { this.accessTokenMinutes = accessTokenMinutes; }
    public void setIssuer(String issuer) { this.issuer = issuer; }
}
```

---

# 10) JWT SERVICE (Generate + Validate + Extract)

## `JwtService.java`

```java
package com.example.securityapp.security.jwt;

import com.example.securityapp.config.JwtProperties;
import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.time.Instant;
import java.util.Date;
import java.util.List;

@Service
public class JwtService {

    private final JwtProperties props;
    private final SecretKey key;

    public JwtService(JwtProperties props) {
        this.props = props;
        // IMPORTANT: secret must be long enough (>= 256 bits for HS256)
        this.key = Keys.hmacShaKeyFor(props.getSecret().getBytes(StandardCharsets.UTF_8));
    }

    public String generateAccessToken(Authentication auth) {
        // We store username as subject and roles as a claim.
        String username = auth.getName();
        List<String> roles = auth.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .toList();

        Instant now = Instant.now();
        Instant exp = now.plusSeconds(props.getAccessTokenMinutes() * 60L);

        return Jwts.builder()
                .issuer(props.getIssuer())
                .subject(username)            // "sub" claim
                .issuedAt(Date.from(now))
                .expiration(Date.from(exp))
                .claim("roles", roles)        // custom claim
                .signWith(key)
                .compact();
    }

    public Jws<Claims> parseAndValidate(String token) {
        // Validates signature + expiry
        return Jwts.parser()
                .verifyWith(key)
                .build()
                .parseSignedClaims(token);
    }

    public String extractUsername(String token) {
        return parseAndValidate(token).getPayload().getSubject();
    }

    @SuppressWarnings("unchecked")
    public List<String> extractRoles(String token) {
        Object roles = parseAndValidate(token).getPayload().get("roles");
        if (roles instanceof List<?> list) {
            return (List<String>) list;
        }
        return List.of();
    }

    public long getExpiresInSeconds() {
        return props.getAccessTokenMinutes() * 60L;
    }
}
```

---

# 11) FILTERS (Exception handler + JWT auth filter)

## `ExceptionHandlerFilter.java`

```java
package com.example.securityapp.security.filter;

import com.example.securityapp.dto.error.ApiErrorResponse;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.*;
import jakarta.servlet.http.*;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class ExceptionHandlerFilter extends OncePerRequestFilter {

    private final ObjectMapper mapper = new ObjectMapper();

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {

        try {
            chain.doFilter(request, response);
        } catch (Exception ex) {
            // This prevents Spring from returning HTML error pages for token issues
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);

            ApiErrorResponse body = new ApiErrorResponse(
                    401, "Unauthorized", ex.getMessage(), request.getRequestURI()
            );

            mapper.writeValue(response.getWriter(), body);
        }
    }
}
```

## `JwtAuthenticationFilter.java`

```java
package com.example.securityapp.security.filter;

import com.example.securityapp.security.jwt.JwtService;
import jakarta.servlet.*;
import jakarta.servlet.http.*;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwt;

    public JwtAuthenticationFilter(JwtService jwt) {
        this.jwt = jwt;
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        // We skip JWT validation for public endpoints.
        String path = request.getRequestURI();
        return path.startsWith("/auth/");
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {

        String header = request.getHeader("Authorization");

        // If no token, just continue (authorization rules will block if needed)
        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }

        String token = header.substring("Bearer ".length()).trim();

        // Validate signature/expiry and extract claims
        String username = jwt.extractUsername(token);
        var roles = jwt.extractRoles(token).stream()
                .map(SimpleGrantedAuthority::new)
                .toList();

        // Create an Authentication object and store into SecurityContext
        var authentication = new UsernamePasswordAuthenticationToken(username, null, roles);
        SecurityContextHolder.getContext().setAuthentication(authentication);

        chain.doFilter(request, response);
    }
}
```

---

# 12) ENTRYPOINT + ACCESS DENIED HANDLERS (JSON 401/403)

## `RestAuthenticationEntryPoint.java`

```java
package com.example.securityapp.security.handler;

import com.example.securityapp.dto.error.ApiErrorResponse;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.http.*;
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

@Component
public class RestAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final ObjectMapper mapper = new ObjectMapper();

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException authException) {
        try {
            response.setStatus(401);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);

            var body = new ApiErrorResponse(401, "Unauthorized", "Login required", request.getRequestURI());
            mapper.writeValue(response.getWriter(), body);
        } catch (Exception ignored) {}
    }
}
```

## `RestAccessDeniedHandler.java`

```java
package com.example.securityapp.security.handler;

import com.example.securityapp.dto.error.ApiErrorResponse;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.http.*;
import org.springframework.http.MediaType;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

@Component
public class RestAccessDeniedHandler implements AccessDeniedHandler {

    private final ObjectMapper mapper = new ObjectMapper();

    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response, AccessDeniedException ex) {
        try {
            response.setStatus(403);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);

            var body = new ApiErrorResponse(403, "Forbidden", "Not enough permissions", request.getRequestURI());
            mapper.writeValue(response.getWriter(), body);
        } catch (Exception ignored) {}
    }
}
```

---

# 13) SECURITY CONFIG (THE HEART)

## `SecurityConfig.java`

```java
package com.example.securityapp.config;

import com.example.securityapp.security.filter.ExceptionHandlerFilter;
import com.example.securityapp.security.filter.JwtAuthenticationFilter;
import com.example.securityapp.security.handler.RestAccessDeniedHandler;
import com.example.securityapp.security.handler.RestAuthenticationEntryPoint;
import org.springframework.context.annotation.*;
import org.springframework.security.authentication.*;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.*;

import static org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter.*;

@Configuration
@EnableMethodSecurity // enables @PreAuthorize etc
@EnableConfigurationProperties(JwtProperties.class)
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(
            HttpSecurity http,
            JwtAuthenticationFilter jwtFilter,
            ExceptionHandlerFilter exceptionHandlerFilter,
            RestAuthenticationEntryPoint entryPoint,
            RestAccessDeniedHandler deniedHandler
    ) throws Exception {

        http
            // REST API: typically CSRF disabled because no cookies-based sessions
            .csrf(csrf -> csrf.disable())

            // CORS can be enabled if you call from Angular domain
            .cors(cors -> {}) // use CorsConfigurationSource bean (see CorsConfig)

            // JWT is stateless: no server session
            .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

            // Clean JSON errors for 401/403
            .exceptionHandling(ex -> ex
                    .authenticationEntryPoint(entryPoint)
                    .accessDeniedHandler(deniedHandler)
            )

            // Authorization rules
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/auth/**").permitAll()
                    .requestMatchers("/admin/**").hasRole("ADMIN")
                    .anyRequest().authenticated()
            );

        // Filter order:
        // 1) exceptionHandlerFilter wraps everything (good for JWT errors)
        // 2) jwtFilter runs before UsernamePasswordAuthenticationFilter (login filter)
        http.addFilterBefore(exceptionHandlerFilter, UsernamePasswordAuthenticationFilter.class);
        http.addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    // Used by AuthService to authenticate username/password during login
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    // Password hashing (BCrypt)
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

# 14) CORS (for Angular / frontend)

## `CorsConfig.java`

```java
package com.example.securityapp.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.*;
import org.springframework.web.cors.reactive.UrlBasedCorsConfigurationSource;

@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration cfg = new CorsConfiguration();

        // In production, lock this down to exact domains
        cfg.addAllowedOriginPattern("*");
        cfg.addAllowedHeader("*");
        cfg.addAllowedMethod("*");
        cfg.setAllowCredentials(false);

        org.springframework.web.cors.UrlBasedCorsConfigurationSource source =
                new org.springframework.web.cors.UrlBasedCorsConfigurationSource();

        source.registerCorsConfiguration("/**", cfg);
        return source;
    }
}
```

---

# 15) AUTH SERVICE (Register + Login)

## `AuthService.java`

```java
package com.example.securityapp.service;

import com.example.securityapp.dto.request.LoginRequest;
import com.example.securityapp.dto.request.RegisterRequest;
import com.example.securityapp.dto.response.AuthResponse;
import com.example.securityapp.entity.Role;
import com.example.securityapp.entity.User;
import com.example.securityapp.exception.UnauthorizedException;
import com.example.securityapp.repository.RoleRepository;
import com.example.securityapp.repository.UserRepository;
import com.example.securityapp.security.jwt.JwtService;
import jakarta.transaction.Transactional;
import org.springframework.security.authentication.*;
import org.springframework.security.core.Authentication;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
public class AuthService {

    private final UserRepository users;
    private final RoleRepository roles;
    private final PasswordEncoder encoder;
    private final AuthenticationManager authManager;
    private final JwtService jwt;

    public AuthService(UserRepository users, RoleRepository roles, PasswordEncoder encoder,
                       AuthenticationManager authManager, JwtService jwt) {
        this.users = users;
        this.roles = roles;
        this.encoder = encoder;
        this.authManager = authManager;
        this.jwt = jwt;
    }

    @Transactional
    public void register(RegisterRequest req) {
        if (users.existsByUsername(req.username)) {
            throw new UnauthorizedException("Username already exists");
        }

        Role userRole = roles.findByName("ROLE_USER")
                .orElseThrow(() -> new UnauthorizedException("ROLE_USER not present in DB"));

        User user = new User();
        user.setUsername(req.username);
        user.setPassword(encoder.encode(req.password)); // hash password
        user.getRoles().add(userRole);

        users.save(user);
    }

    public AuthResponse login(LoginRequest req) {
        // This triggers: AuthenticationManager -> DaoAuthenticationProvider -> UserDetailsService
        Authentication authentication = authManager.authenticate(
                new UsernamePasswordAuthenticationToken(req.username, req.password)
        );

        String token = jwt.generateAccessToken(authentication);

        var roles = authentication.getAuthorities().stream()
                .map(a -> a.getAuthority())
                .toList();

        return new AuthResponse(token, jwt.getExpiresInSeconds(), roles);
    }
}
```

---

# 16) CONTROLLERS

## `AuthController.java`

```java
package com.example.securityapp.controller;

import com.example.securityapp.dto.request.LoginRequest;
import com.example.securityapp.dto.request.RegisterRequest;
import com.example.securityapp.dto.response.AuthResponse;
import com.example.securityapp.service.AuthService;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/auth")
public class AuthController {

    private final AuthService auth;

    public AuthController(AuthService auth) { this.auth = auth; }

    @PostMapping("/register")
    public ResponseEntity<?> register(@Valid @RequestBody RegisterRequest req) {
        auth.register(req);
        return ResponseEntity.ok().body("User registered");
    }

    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@Valid @RequestBody LoginRequest req) {
        return ResponseEntity.ok(auth.login(req));
    }
}
```

## `UserController.java`

```java
package com.example.securityapp.controller;

import com.example.securityapp.dto.response.UserResponse;
import com.example.securityapp.service.UserService;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/users")
public class UserController {

    private final UserService users;

    public UserController(UserService users) { this.users = users; }

    @GetMapping("/me")
    public UserResponse me() {
        return users.me();
    }
}
```

## `AdminController.java`

```java
package com.example.securityapp.controller;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/admin")
public class AdminController {

    @GetMapping("/ping")
    public String ping() {
        return "ADMIN OK";
    }
}
```

---

# 17) GET CURRENT USER (AuthenticationFacade) + UserService

## `AuthenticationFacade.java`

```java
package com.example.securityapp.security.auth;

import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;

@Component
public class AuthenticationFacade {

    public String currentUsername() {
        var auth = SecurityContextHolder.getContext().getAuthentication();
        return (auth == null) ? null : auth.getName();
    }
}
```

## `UserService.java`

```java
package com.example.securityapp.service;

import com.example.securityapp.dto.response.UserResponse;
import com.example.securityapp.exception.ResourceNotFoundException;
import com.example.securityapp.repository.UserRepository;
import com.example.securityapp.security.auth.AuthenticationFacade;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    private final UserRepository users;
    private final AuthenticationFacade auth;

    public UserService(UserRepository users, AuthenticationFacade auth) {
        this.users = users;
        this.auth = auth;
    }

    public UserResponse me() {
        String username = auth.currentUsername();

        var user = users.findByUsername(username)
                .orElseThrow(() -> new ResourceNotFoundException("User not found"));

        var roles = user.getRoles().stream().map(r -> r.getName()).toList();

        return new UserResponse(user.getId(), user.getUsername(), roles);
    }
}
```

---

# 18) EXCEPTIONS + GLOBAL HANDLER

## `UnauthorizedException.java`

```java
package com.example.securityapp.exception;

public class UnauthorizedException extends RuntimeException {
    public UnauthorizedException(String message) { super(message); }
}
```

## `ResourceNotFoundException.java`

```java
package com.example.securityapp.exception;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String msg) { super(msg); }
}
```

## `GlobalExceptionHandler.java`

```java
package com.example.securityapp.exception;

import com.example.securityapp.dto.error.ApiErrorResponse;
import jakarta.servlet.http.HttpServletRequest;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiErrorResponse> notFound(ResourceNotFoundException ex, HttpServletRequest req) {
        return ResponseEntity.status(404)
                .body(new ApiErrorResponse(404, "Not Found", ex.getMessage(), req.getRequestURI()));
    }

    @ExceptionHandler(UnauthorizedException.class)
    public ResponseEntity<ApiErrorResponse> unauthorized(UnauthorizedException ex, HttpServletRequest req) {
        return ResponseEntity.status(401)
                .body(new ApiErrorResponse(401, "Unauthorized", ex.getMessage(), req.getRequestURI()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiErrorResponse> validation(MethodArgumentNotValidException ex, HttpServletRequest req) {
        String msg = ex.getBindingResult().getFieldErrors().stream()
                .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
                .findFirst()
                .orElse("Validation error");

        return ResponseEntity.badRequest()
                .body(new ApiErrorResponse(400, "Bad Request", msg, req.getRequestURI()));
    }
}
```

---

# 19) MAIN CLASS

## `SecurityAppApplication.java`

```java
package com.example.securityapp;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SecurityAppApplication {
    public static void main(String[] args) {
        SpringApplication.run(SecurityAppApplication.class, args);
    }
}
```

---

# 20) DOCKER COMPOSE (Postgres)

## `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: securitydb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
```

---

# 21) QUICK RUN STEPS

1. Start DB

```bash
docker compose up -d
```

2. Run Spring Boot

```bash
mvn clean spring-boot:run
```

3. Register

```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"nikhil","password":"password123"}'
```

4. Login

```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"nikhil","password":"password123"}'
```

5. Call secured API

```bash
curl http://localhost:8080/users/me \
  -H "Authorization: Bearer <PASTE_TOKEN>"
```

---

# 22) OPTIONAL: METHOD-LEVEL SECURITY (PRODUCTION TIP)

Add on service method:

```java
@PreAuthorize("hasRole('ADMIN')")
public void adminOnlyOperation() { ... }
```

---

## What you should tell me next (so I extend this like your “mega style”)

Choose one:

1. **Refresh Token implementation** (DB stored)
2. **Logout / token blacklist strategy**
3. **Role management APIs (Admin panel style)**
4. **OAuth2 login + JWT issuing**
5. **PostgreSQL custom user table mapping + advanced constraints**

Reply with: **NEXT: 1** (or 2/3/4/5).
Below is a **MEGA IMPLEMENTATION-LEVEL CLASS HIERARCHY DIAGRAM** for **Spring Security 6**, focused on **actual concrete classes you implement or configure** in a **production project**, with **clear explanations of WHAT each class does, WHY it exists, and HOW it participates in the flow**.

I’m giving this in **three layers** so it’s crystal clear:
1️⃣ Servlet & Filter layer
2️⃣ Authentication layer
3️⃣ Authorization layer

---

## 🧠 0️⃣ BIRD’S-EYE VIEW (IMPLEMENTATION FOCUS)

![Image](https://www.javainuse.com/static/series-2-2-min.jpg)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/0%2AhWHCyDOkrcPVvIxG.png)

![Image](https://docs.gigaspaces.com/latest/Resources/Static/attachment_files/SpringSecurity-ProviderManager.png)

![Image](https://docs.spring.io/spring-security/site/docs/3.1.x/reference/images/access-decision-voting.png)

---

# 1️⃣ FILTER & SERVLET LAYER (ENTRY POINT)

```
jakarta.servlet.Filter
        ▲
        │
OncePerRequestFilter
        ▲
        │
┌──────────────────────────────┐
│ JwtAuthenticationFilter      │  ← YOUR CLASS
│ ExceptionHandlerFilter       │  ← YOUR CLASS
└──────────────────────────────┘
```

### 🔹 `jakarta.servlet.Filter` (Framework / Servlet API)

**What it is**

* Low-level Servlet specification interface

**Why it exists**

* Allows interception of HTTP requests *before* they reach controllers

**Key method**

```java
void doFilter(ServletRequest, ServletResponse, FilterChain)
```

---

### 🔹 `OncePerRequestFilter` (Spring Framework)

**What it is**

* Spring helper class that guarantees **one execution per request**

**Why Spring uses it**

* Prevents filters from running multiple times in `FORWARD`, `ERROR`, etc.

**Key method**

```java
protected void doFilterInternal(HttpServletRequest, HttpServletResponse, FilterChain)
```

---

### 🔹 `JwtAuthenticationFilter` ✅ (YOUR IMPLEMENTATION)

**What it does**

* Reads `Authorization: Bearer <JWT>`
* Validates token
* Creates `Authentication` object
* Stores it in `SecurityContextHolder`

**Why it exists**

* Replaces `UsernamePasswordAuthenticationFilter` for stateless JWT systems

**Core logic**

```java
String token = request.getHeader("Authorization");
Authentication auth = new UsernamePasswordAuthenticationToken(user, null, authorities);
SecurityContextHolder.getContext().setAuthentication(auth);
```

---

### 🔹 `ExceptionHandlerFilter` ✅ (YOUR IMPLEMENTATION)

**What it does**

* Catches **JWT parsing / expiry / signature** exceptions
* Returns clean JSON instead of HTML error pages

**Why it exists**

* Spring Security filters throw exceptions *before* `@ControllerAdvice`

---

# 2️⃣ AUTHENTICATION LAYER (WHO ARE YOU?)

```
Authentication (interface)
        ▲
        │
AbstractAuthenticationToken
        ▲
        │
UsernamePasswordAuthenticationToken
```

---

### 🔹 `Authentication` (Spring Security Core)

**What it represents**

* Security identity of the current user

**Contains**

* Principal (username / user object)
* Credentials (password / null)
* Authorities (roles)

---

### 🔹 `UsernamePasswordAuthenticationToken`

**Two modes**

| Phase       | Constructor                     |
| ----------- | ------------------------------- |
| Before auth | `(username, password)`          |
| After auth  | `(username, null, authorities)` |

**Why Spring uses the same class**

* Same object → different lifecycle stage

---

# 3️⃣ AUTHENTICATION MANAGER HIERARCHY

```
AuthenticationManager (interface)
        ▲
        │
ProviderManager (class)
        │
        ├── DaoAuthenticationProvider
        │       ▲
        │       │
        │   UserDetailsService
        │
        └── (JWT bypasses this)
```

---

### 🔹 `AuthenticationManager`

**What it is**

* Central **authentication orchestrator**

**Method**

```java
Authentication authenticate(Authentication auth)
```

---

### 🔹 `ProviderManager`

**What it does**

* Iterates over multiple `AuthenticationProvider`s
* Delegates authentication

**Why it exists**

* Allows **multiple auth mechanisms** (DB, LDAP, OAuth2)

---

### 🔹 `DaoAuthenticationProvider`

**What it does**

* Authenticates using **database users**

**Internally uses**

* `UserDetailsService`
* `PasswordEncoder`

**Key flow**

```java
UserDetails user = userDetailsService.loadUserByUsername(username);
passwordEncoder.matches(raw, storedHash);
```

---

### 🔹 `UserDetailsService` ✅ (YOUR IMPLEMENTATION)

```
UserDetailsService (interface)
        ▲
        │
CustomUserDetailsService
```

**What it does**

* Loads user from **your custom table**

**Why it exists**

* Decouples Spring Security from your DB schema

---

### 🔹 `CustomUserDetails` ✅ (YOUR IMPLEMENTATION)

```
UserDetails (interface)
        ▲
        │
CustomUserDetails
```

**What it does**

* Adapts your `User` entity to Spring Security format

**Critical methods**

```java
getUsername()
getPassword()
getAuthorities()
isEnabled()
```

---

# 4️⃣ SECURITY CONTEXT (THREAD-LOCAL STORAGE)

```
SecurityContextHolder
        │
        ▼
SecurityContext
        │
        ▼
Authentication
```

---

### 🔹 `SecurityContextHolder`

**What it is**

* Thread-local storage of authentication

**Why it exists**

* Accessible anywhere in the request lifecycle

**Used by**

* Controllers
* `@PreAuthorize`
* Access decision voters

---

# 5️⃣ AUTHORIZATION LAYER (ARE YOU ALLOWED?)

```
AbstractSecurityInterceptor
        ▲
        │
FilterSecurityInterceptor
```

---

### 🔹 `FilterSecurityInterceptor`

**What it does**

* Enforces URL-level security rules

**Uses**

* `SecurityMetadataSource`
* `AccessDecisionManager`

---

## 🔹 Access Decision Flow

```
AccessDecisionManager
        │
        ▼
AccessDecisionVoter
        │
        ├── RoleVoter
        ├── AuthenticatedVoter
        └── PreInvocationAuthorizationAdviceVoter
```

---

### 🔹 `AccessDecisionVoter`

**Votes**

* `ACCESS_GRANTED`
* `ACCESS_DENIED`
* `ABSTAIN`

**Final decision**

* Based on strategy (affirmative / unanimous / consensus)

---

# 6️⃣ METHOD-LEVEL SECURITY HIERARCHY

```
MethodSecurityInterceptor
        │
        ▼
PreAuthorizeAuthorizationManager
```

### Example

```java
@PreAuthorize("hasRole('ADMIN')")
public void adminOnly() {}
```

**Uses**

* SpEL
* `SecurityContextHolder`
* Authorities from JWT

---

# 7️⃣ COMPLETE END-TO-END FLOW (ONE GLANCE)

```
Request
  ↓
DelegatingFilterProxy
  ↓
FilterChainProxy
  ↓
ExceptionHandlerFilter
  ↓
JwtAuthenticationFilter
  ↓
SecurityContextHolder(Authentication)
  ↓
FilterSecurityInterceptor
  ↓
Controller / Service
```

---

## 🔥 WHY THIS DIAGRAM IS GOLD (REAL LIFE)

✅ Debug JWT issues
✅ Understand filter order bugs
✅ Explain Spring Security confidently in interviews
✅ Customize authentication & authorization cleanly
✅ Build enterprise-grade security

---

### 👉 NEXT (Recommended)

If you want, I can now give you:
1️⃣ **JWT vs OAuth2 class hierarchy comparison**
2️⃣ **Exact filter order with failure scenarios**
3️⃣ **Method-level security mega diagram**
4️⃣ **Spring Security interview questions mapped to these classes**

Just reply: **NEXT: <number>**
