Below is a **complete Spring MVC (WITHOUT Spring Boot) validation project code** with **advanced validation + groups + custom validators + JSP views**, and **heavy comments** so you understand every line.

This is a **production-style template** you can directly use on **Tomcat + Maven WAR**.

---
| Annotation         | Applies To                | What It Validates                     | Example                          | When to Use (Real-World)          |
| ------------------ | ------------------------- | ------------------------------------- | -------------------------------- | --------------------------------- |
| `@NotNull`         | Any Object                | Value must not be `null`              | `@NotNull Integer age;`          | Mandatory fields (ID, references) |
| `@NotEmpty`        | String, Collection, Map   | Not `null` & not empty                | `@NotEmpty List roles;`          | Lists, arrays, collections        |
| `@NotBlank`        | String                    | Not `null`, not empty, not whitespace | `@NotBlank String name;`         | User input text fields            |
| `@Size(min, max)`  | String, Collection, Array | Length/size range                     | `@Size(3,15) String username;`   | Username, password length         |
| `@Min(value)`      | Number                    | Minimum numeric value                 | `@Min(18) int age;`              | Age, quantity                     |
| `@Max(value)`      | Number                    | Maximum numeric value                 | `@Max(60) int age;`              | Limits                            |
| `@Positive`        | Number                    | Must be > 0                           | `@Positive int qty;`             | Price, quantity                   |
| `@PositiveOrZero`  | Number                    | ≥ 0                                   | `@PositiveOrZero int stock;`     | Inventory                         |
| `@Negative`        | Number                    | < 0                                   | `@Negative int loss;`            | Accounting                        |
| `@NegativeOrZero`  | Number                    | ≤ 0                                   | `@NegativeOrZero int balance;`   | Financial                         |
| `@Email`           | String                    | Valid email format                    | `@Email String email;`           | Email validation                  |
| `@Pattern(regexp)` | String                    | Regex match                           | `@Pattern("[A-Z]{2}\\d{4}")`     | PAN, Employee ID                  |
| `@AssertTrue`      | Boolean                   | Must be `true`                        | `@AssertTrue boolean terms;`     | T&C checkbox                      |
| `@AssertFalse`     | Boolean                   | Must be `false`                       | `@AssertFalse boolean deleted;`  | Flags                             |
| `@Past`            | Date / Time               | Date must be in past                  | `@Past LocalDate dob;`           | DOB                               |
| `@PastOrPresent`   | Date / Time               | Past or today                         | `@PastOrPresent Date joined;`    | Joining date                      |
| `@Future`          | Date / Time               | Date must be future                   | `@Future LocalDate expiry;`      | Subscription expiry               |
| `@FutureOrPresent` | Date / Time               | Today or future                       | `@FutureOrPresent Date booking;` | Booking systems                   |


# ✅ FULL PROJECT CODE (Spring MVC + JSP + Tomcat)

## Advanced Validation + Custom Validation + Groups (Create / Update)

---

# 0) Folder Structure (Copy Exactly)

```
spring-mvc-validation-app
├── pom.xml
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com/example/validationapp
│   │   │       ├── config
│   │   │       │   ├── WebAppInitializer.java
│   │   │       │   └── WebMvcConfig.java
│   │   │       ├── controller
│   │   │       │   └── UserController.java
│   │   │       ├── dto
│   │   │       │   └── UserDTO.java
│   │   │       └── validation
│   │   │           ├── groups
│   │   │           │   ├── CreateGroup.java
│   │   │           │   └── UpdateGroup.java
│   │   │           ├── ValidUsername.java
│   │   │           ├── UsernameValidator.java
│   │   │           ├── PasswordMatch.java
│   │   │           ├── PasswordMatchValidator.java
│   │   │           ├── UpdatePasswordRule.java
│   │   │           └── UpdatePasswordRuleValidator.java
│   │   └── webapp
│   │       └── WEB-INF
│   │           └── views
│   │               ├── register.jsp
│   │               ├── update.jsp
│   │               └── success.jsp
```

---

# 1) `pom.xml` (WAR project, NO Boot)

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>spring-mvc-validation-app</artifactId>
    <version>1.0.0</version>
    <packaging>war</packaging>

    <properties>
        <java.version>17</java.version>
        <spring.version>5.3.30</spring.version>
        <hibernate.validator.version>6.1.7.Final</hibernate.validator.version>
    </properties>

    <dependencies>

        <!-- Spring MVC -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- Servlet API (provided by Tomcat) -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>4.0.1</version>
            <scope>provided</scope>
        </dependency>

        <!-- JSP API (provided by Tomcat) -->
        <dependency>
            <groupId>javax.servlet.jsp</groupId>
            <artifactId>javax.servlet.jsp-api</artifactId>
            <version>2.3.3</version>
            <scope>provided</scope>
        </dependency>

        <!-- JSTL -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>jstl</artifactId>
            <version>1.2</version>
        </dependency>

        <!-- Bean Validation API (JSR-380 spec) -->
        <dependency>
            <groupId>javax.validation</groupId>
            <artifactId>validation-api</artifactId>
            <version>2.0.1.Final</version>
        </dependency>

        <!-- Hibernate Validator (implementation of JSR-380) -->
        <dependency>
            <groupId>org.hibernate.validator</groupId>
            <artifactId>hibernate-validator</artifactId>
            <version>${hibernate.validator.version}</version>
        </dependency>

        <!-- EL implementation needed by Hibernate Validator on some setups -->
        <dependency>
            <groupId>org.glassfish</groupId>
            <artifactId>javax.el</artifactId>
            <version>3.0.1-b12</version>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <!-- Compile with Java 17 -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
                <configuration>
                    <source>${java.version}</source>
                    <target>${java.version}</target>
                </configuration>
            </plugin>

        </plugins>
    </build>
</project>
```

---

# 2) Spring MVC Configuration (No XML)

## 2.1 `WebAppInitializer.java`

```java
package com.example.validationapp.config;

import org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer;

/**
 * This class replaces web.xml.
 * Tomcat will auto-detect it and register DispatcherServlet for Spring MVC.
 */
public class WebAppInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class<?>[] getRootConfigClasses() {
        // We don't use a root config here (services/repositories could go here)
        return null;
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        // This is the main Spring MVC config
        return new Class<?>[]{ WebMvcConfig.class };
    }

    @Override
    protected String[] getServletMappings() {
        // Map DispatcherServlet to "/"
        return new String[]{ "/" };
    }
}
```

## 2.2 `WebMvcConfig.java`

```java
package com.example.validationapp.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.ViewResolver;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.view.InternalResourceViewResolver;

/**
 * Pure Spring MVC Java Config (NO Spring Boot).
 */
@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "com.example.validationapp")
public class WebMvcConfig {

    /**
     * View Resolver:
     * Controller returns "register" -> /WEB-INF/views/register.jsp
     */
    @Bean
    public ViewResolver viewResolver() {
        InternalResourceViewResolver vr = new InternalResourceViewResolver();
        vr.setPrefix("/WEB-INF/views/");
        vr.setSuffix(".jsp");
        return vr;
    }
}
```

---

# 3) Validation Groups

## 3.1 `CreateGroup.java`

```java
package com.example.validationapp.validation.groups;

/**
 * Group used during Registration (Create flow)
 */
public interface CreateGroup {}
```

## 3.2 `UpdateGroup.java`

```java
package com.example.validationapp.validation.groups;

/**
 * Group used during Profile Update (Update flow)
 */
public interface UpdateGroup {}
```

---

# 4) Custom Username Validation

## 4.1 `ValidUsername.java`

```java
package com.example.validationapp.validation;

import javax.validation.Constraint;
import javax.validation.Payload;
import java.lang.annotation.*;

/**
 * Custom annotation for username rules.
 * Example rule: Must start with capital letter and contain only alphabets (3-15 length)
 */
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = UsernameValidator.class)
public @interface ValidUsername {

    String message() default "Username must start with capital letter and contain only alphabets (3-15)";

    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

## 4.2 `UsernameValidator.java`

```java
package com.example.validationapp.validation;

import javax.validation.ConstraintValidator;
import javax.validation.ConstraintValidatorContext;

/**
 * Validator implementation for @ValidUsername
 */
public class UsernameValidator implements ConstraintValidator<ValidUsername, String> {

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {

        // null is invalid (we want username always)
        if (value == null) return false;

        // Business rule:
        // 1) Start with capital letter
        // 2) Only alphabets
        // 3) Total length 3-15
        return value.matches("^[A-Z][a-zA-Z]{2,14}$");
    }
}
```

---

# 5) Cross-field Validation for Create (Password match)

## 5.1 `PasswordMatch.java`

```java
package com.example.validationapp.validation;

import javax.validation.Constraint;
import javax.validation.Payload;
import java.lang.annotation.*;

/**
 * Class-level validation:
 * password and confirmPassword must match (used during Create only).
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PasswordMatchValidator.class)
public @interface PasswordMatch {

    String message() default "Password and Confirm Password must match";

    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

## 5.2 `PasswordMatchValidator.java`

```java
package com.example.validationapp.validation;

import com.example.validationapp.dto.UserDTO;
import javax.validation.ConstraintValidator;
import javax.validation.ConstraintValidatorContext;

/**
 * Validator for @PasswordMatch (Create flow).
 */
public class PasswordMatchValidator implements ConstraintValidator<PasswordMatch, UserDTO> {

    @Override
    public boolean isValid(UserDTO dto, ConstraintValidatorContext context) {

        if (dto == null) return true;

        String p = dto.getPassword();
        String cp = dto.getConfirmPassword();

        if (p == null || cp == null) return false;

        return p.equals(cp);
    }
}
```

---

# 6) Conditional Validation for Update (Password optional)

## 6.1 `UpdatePasswordRule.java`

```java
package com.example.validationapp.validation;

import javax.validation.Constraint;
import javax.validation.Payload;
import java.lang.annotation.*;

/**
 * Update flow rule:
 * Password is optional. BUT if password is entered, confirmPassword must match.
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = UpdatePasswordRuleValidator.class)
public @interface UpdatePasswordRule {

    String message() default "If you enter new password, confirm password must match";

    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

## 6.2 `UpdatePasswordRuleValidator.java`

```java
package com.example.validationapp.validation;

import com.example.validationapp.dto.UserDTO;
import javax.validation.ConstraintValidator;
import javax.validation.ConstraintValidatorContext;

/**
 * Validator for @UpdatePasswordRule (Update flow).
 */
public class UpdatePasswordRuleValidator implements ConstraintValidator<UpdatePasswordRule, UserDTO> {

    @Override
    public boolean isValid(UserDTO dto, ConstraintValidatorContext context) {

        if (dto == null) return true;

        String p = dto.getPassword();
        String cp = dto.getConfirmPassword();

        // If password is empty -> user is not changing password -> valid
        if (p == null || p.trim().isEmpty()) return true;

        // If password is entered, confirm must exist and match
        if (cp == null || cp.trim().isEmpty()) return false;

        return p.equals(cp);
    }
}
```

---

# 7) DTO with Group Rules (MOST IMPORTANT)

## `UserDTO.java`

```java
package com.example.validationapp.dto;

import com.example.validationapp.validation.PasswordMatch;
import com.example.validationapp.validation.UpdatePasswordRule;
import com.example.validationapp.validation.ValidUsername;
import com.example.validationapp.validation.groups.CreateGroup;
import com.example.validationapp.validation.groups.UpdateGroup;

import javax.validation.constraints.*;

/**
 * Form backing bean / DTO.
 *
 * NOTE:
 * - Same DTO used for both Register and Update forms
 * - Different rules applied using Validation Groups.
 */
@PasswordMatch(groups = CreateGroup.class)          // apply only during registration
@UpdatePasswordRule(groups = UpdateGroup.class)    // apply only during update
public class UserDTO {

    // common rule for both create/update (custom validation)
    @ValidUsername
    private String username;

    // email required only during registration, optional during update (common real-world rule)
    @NotBlank(message = "Email cannot be blank", groups = CreateGroup.class)
    @Pattern(
            regexp = "^[a-zA-Z0-9._%+-]+@company\\.com$",
            message = "Only company email allowed (example: abc@company.com)",
            groups = CreateGroup.class
    )
    private String email;

    // password required in Create, optional in Update
    @NotBlank(message = "Password is required", groups = CreateGroup.class)
    @Size(min = 6, message = "Password must be at least 6 characters",
            groups = {CreateGroup.class, UpdateGroup.class})
    private String password;

    // confirm required only in Create
    @NotBlank(message = "Confirm Password is required", groups = CreateGroup.class)
    private String confirmPassword;

    // common validation
    @Min(value = 18, message = "Age must be 18 or above",
            groups = {CreateGroup.class, UpdateGroup.class})
    private int age;

    // terms only for Create
    @AssertTrue(message = "Please accept Terms & Conditions", groups = CreateGroup.class)
    private boolean termsAccepted;

    // ---------------- Getters/Setters ----------------
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }

    public String getConfirmPassword() { return confirmPassword; }
    public void setConfirmPassword(String confirmPassword) { this.confirmPassword = confirmPassword; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    public boolean isTermsAccepted() { return termsAccepted; }
    public void setTermsAccepted(boolean termsAccepted) { this.termsAccepted = termsAccepted; }
}
```

---

# 8) Controller (Register + Update Endpoints)

## `UserController.java`

```java
package com.example.validationapp.controller;

import com.example.validationapp.dto.UserDTO;
import com.example.validationapp.validation.groups.CreateGroup;
import com.example.validationapp.validation.groups.UpdateGroup;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.*;

/**
 * This controller shows:
 * - Register flow validation using CreateGroup
 * - Update flow validation using UpdateGroup
 *
 * IMPORTANT:
 * BindingResult MUST come immediately after DTO parameter.
 */
@Controller
public class UserController {

    // ------------------ REGISTER (CREATE) ------------------

    @GetMapping("/register")
    public String showRegister(Model model) {
        model.addAttribute("user", new UserDTO());
        return "register";
    }

    @PostMapping("/register")
    public String doRegister(
            @Validated(CreateGroup.class) @ModelAttribute("user") UserDTO dto,
            BindingResult result) {

        // if validation fails -> return same form page
        if (result.hasErrors()) {
            return "register";
        }

        // else -> pretend we saved to database and show success
        return "success";
    }

    // ------------------ UPDATE (EDIT PROFILE) ------------------

    @GetMapping("/update")
    public String showUpdate(Model model) {

        // In real app, data comes from DB.
        UserDTO existing = new UserDTO();
        existing.setUsername("JohnDoe");
        existing.setEmail("john@company.com");
        existing.setAge(28);

        model.addAttribute("user", existing);
        return "update";
    }

    @PostMapping("/update")
    public String doUpdate(
            @Validated(UpdateGroup.class) @ModelAttribute("user") UserDTO dto,
            BindingResult result) {

        if (result.hasErrors()) {
            return "update";
        }

        return "success";
    }
}
```

---

# 9) JSP Views

## 9.1 `register.jsp`

```jsp
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<html>
<head>
    <title>Register</title>
    <style>
        .error { color: red; margin-left: 12px; font-size: 14px; }
        .box { width: 260px; padding: 6px; }
    </style>
</head>
<body>

<h2>Register (CreateGroup Validation)</h2>

<form:form method="post" modelAttribute="user">

    <p>
        Username:
        <form:input path="username" cssClass="box"/>
        <form:errors path="username" cssClass="error"/>
    </p>

    <p>
        Email (must be @company.com):
        <form:input path="email" cssClass="box"/>
        <form:errors path="email" cssClass="error"/>
    </p>

    <p>
        Password:
        <form:password path="password" cssClass="box"/>
        <form:errors path="password" cssClass="error"/>
    </p>

    <p>
        Confirm Password:
        <form:password path="confirmPassword" cssClass="box"/>
        <!-- Global error (PasswordMatch) shown using no path -->
        <form:errors cssClass="error"/>
    </p>

    <p>
        Age:
        <form:input path="age" cssClass="box"/>
        <form:errors path="age" cssClass="error"/>
    </p>

    <p>
        <form:checkbox path="termsAccepted"/>
        I accept Terms & Conditions
        <form:errors path="termsAccepted" cssClass="error"/>
    </p>

    <p>
        <input type="submit" value="Register"/>
    </p>

</form:form>

</body>
</html>
```

## 9.2 `update.jsp`

```jsp
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<html>
<head>
    <title>Update</title>
    <style>
        .error { color: red; margin-left: 12px; font-size: 14px; }
        .box { width: 260px; padding: 6px; }
    </style>
</head>
<body>

<h2>Update Profile (UpdateGroup Validation)</h2>

<form:form method="post" modelAttribute="user">

    <p>
        Username:
        <form:input path="username" cssClass="box"/>
        <form:errors path="username" cssClass="error"/>
    </p>

    <p>
        Email (optional update here):
        <form:input path="email" cssClass="box"/>
    </p>

    <p>
        New Password (optional):
        <form:password path="password" cssClass="box"/>
        <form:errors path="password" cssClass="error"/>
    </p>

    <p>
        Confirm New Password:
        <form:password path="confirmPassword" cssClass="box"/>
        <!-- Global error from UpdatePasswordRule -->
        <form:errors cssClass="error"/>
    </p>

    <p>
        Age:
        <form:input path="age" cssClass="box"/>
        <form:errors path="age" cssClass="error"/>
    </p>

    <p>
        <input type="submit" value="Update"/>
    </p>

</form:form>

</body>
</html>
```

## 9.3 `success.jsp`

```jsp
<html>
<head><title>Success</title></head>
<body>
<h2>✅ Success! Validation Passed.</h2>
<p>Form submitted successfully.</p>
<p>
    Try:
    <a href="register">Register</a> |
    <a href="update">Update</a>
</p>
</body>
</html>
```

---

# 🔟 How to Run (Tomcat)

1. `mvn clean package`
2. Deploy generated WAR to Tomcat:

   * `target/spring-mvc-validation-app.war`
3. Open:

   * `http://localhost:8080/spring-mvc-validation-app/register`
   * `http://localhost:8080/spring-mvc-validation-app/update`

---

# ✅ What This Project Demonstrates (All Concepts Covered)

### Built-in annotations

* `@NotBlank`, `@Size`, `@Pattern`, `@Min`, `@AssertTrue`

### Validation groups

* CreateGroup vs UpdateGroup

### Custom validations

* `@ValidUsername`

### Cross-field validation (Create only)

* `@PasswordMatch`

### Conditional validation (Update only)

* `@UpdatePasswordRule`

### JSP error rendering

* Field errors with `path`
* Global errors with `<form:errors/>`

---

If you want, I can also add:

✅ **Multi-step form validation using groups** (Step1, Step2, Step3)
✅ **Nested DTO validation** (`UserDTO -> AddressDTO`) with cascading `@Valid` + group propagation
✅ **Database-based validation** (username already exists) using Spring `Validator` interface

Just say: **“Add multi-step + nested + DB check also”**
