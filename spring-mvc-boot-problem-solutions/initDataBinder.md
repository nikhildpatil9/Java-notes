Below is **ONE SINGLE MEGA DIAGRAM** that **combines EVERYTHING** you asked for — exactly how **Spring MVC data binding really works internally**, from **HTTP request → Binder → Editor / Formatter / Converter → Validator → Errors → JSP**.

I’m giving you:

1️⃣ **ULTRA-DETAILED MEGA FLOW DIAGRAM (TEXTUAL – INTERVIEW + DEBUGGING PERFECT)**
2️⃣ **Step-by-step explanation mapped to the diagram**
3️⃣ **Where each Spring component participates**
4️⃣ **Common failure points (TypeMismatch, validation errors)**

---

![Image](https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/images/mvc.png)

![Image](https://terasolunaorg.github.io/guideline/5.2.0.RELEASE/en/_images/RequestLifecycle.png)

![Image](https://d14b9ctw0m6fid.cloudfront.net/ugblog/wp-content/uploads/2020/08/RequestLifecycle-1024x683.png)

![Image](https://www.logicbig.com/tutorials/spring-framework/spring-web-mvc/spring-mvc-intro/images/high-level.png)

---

# 🔷 SPRING MVC MEGA FLOW DIAGRAM

## (Binder → Editor / Formatter / Converter → Validator → Errors → JSP)

```
┌──────────────────────────────────────────────────────────────┐
│                        BROWSER (HTML FORM)                   │
│                                                              │
│  POST /user/create                                           │
│  ----------------------------------------------------------  │
│  fullName = "   Nikhil   "                                   │
│  email    = "abcgmail.com"                                   │
│  dob      = "1998-06-09"                                     │
│  salary   = "12,000"                                         │
│  balance  = "₹1,23,456.78"                                  │
│  role     = "ADMIN"                                          │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                    DISPATCHERSERVLET                          │
│  (Front Controller – Servlet API based)                       │
│                                                              │
│  1️⃣ Receives HTTP request                                    │
│  2️⃣ Finds controller using HandlerMapping                    │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                    CONTROLLER SELECTED                        │
│                                                              │
│  @PostMapping("/user/create")                                 │
│  public String save(@ModelAttribute("userForm") @Valid ...)  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                      @InitBinder                              │
│  (Executed BEFORE controller method)                          │
│                                                              │
│  WebDataBinder binder = created                               │
│                                                              │
│  binder.registerCustomEditor(...)                             │
│  binder.addFormatter(...)                                    │
│  binder.addConverter(...)                                    │
│  binder.addValidators(...)                                   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                     WEBDATABINDER                             │
│  (Central Binding Engine)                                     │
│                                                              │
│  Target Object: UserForm                                      │
│                                                              │
│  Internally holds:                                            │
│  ├── PropertyEditors                                         │
│  ├── Formatters                                              │
│  ├── Converters                                              │
│  └── Validators                                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│               FIELD-BY-FIELD DATA BINDING                     │
│                                                              │
│  fullName (String)                                           │
│    → StringTrimmerEditor                                     │
│    "   Nikhil   " → "Nikhil"                                  │
│                                                              │
│  dob (Date)                                                   │
│    → Formatter / CustomDateEditor                             │
│    "1998-06-09" → java.util.Date                              │
│                                                              │
│  salary (BigDecimal)                                         │
│    → CustomNumberEditor                                      │
│    "12,000" → 12000                                          │
│                                                              │
│  balance (Money)                                             │
│    → Custom PropertyEditor                                   │
│    "₹1,23,456.78" → Money(INR, 123456.78)                    │
│                                                              │
│  role (Enum)                                                 │
│    → Converter<String, Role>                                 │
│    "ADMIN" → Role.ADMIN                                      │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│            ❌ TYPE MISMATCH CHECK (IF ANY)                    │
│                                                              │
│  Example failures:                                           │
│  dob     = "abc"                                              │
│  salary = "12k"                                               │
│                                                              │
│  → typeMismatch error created                                │
│  → Stored in BindingResult                                   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                     VALIDATION PHASE                          │
│                                                              │
│  1️⃣ Bean Validation (@ValidEmail, @NotNull, etc.)            │
│      └── ConstraintValidator                                  │
│                                                              │
│  2️⃣ Spring Validator (UserFormValidator)                    │
│      └── validate(Object, Errors)                            │
│                                                              │
│  Errors added using:                                         │
│    errors.rejectValue(...)                                   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                     BINDINGRESULT                             │
│  (Holds ALL conversion + validation errors)                  │
│                                                              │
│  ├── FieldErrors                                             │
│  ├── GlobalErrors                                           │
│  ├── typeMismatch errors                                    │
│                                                              │
│  Accessible in controller                                   │
│  → BindingResult result                                      │
└──────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
┌──────────────────────────────┐   ┌──────────────────────────┐
│ result.hasErrors() == TRUE   │   │ result.hasErrors() == FALSE│
│                              │   │                          │
│ Return JSP FORM               │   │ Execute business logic   │
│                               │   │ (save / update / etc.)  │
└──────────────────────────────┘   └──────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────────────────────────────┐
│                        JSP VIEW                               │
│                                                              │
│  <form:errors path="fullName"/>                               │
│  <form:errors path="dob"/>                                    │
│  <form:errors path="salary"/>                                 │
│                                                              │
│  Error messages resolved via:                                 │
│  messages.properties                                         │
│                                                              │
│  typeMismatch.userForm.dob = "Enter date yyyy-MM-dd"          │
└──────────────────────────────────────────────────────────────┘
```

---

# 🔥 HOW TO READ THIS DIAGRAM (IMPORTANT)

### 1️⃣ **Binder is the BOSS**

* `WebDataBinder` orchestrates:

  * conversion
  * formatting
  * validation
* Everything flows through it

---

### 2️⃣ **Editor vs Formatter vs Converter**

| Component      | Used For                         | Example       |
| -------------- | -------------------------------- | ------------- |
| PropertyEditor | Legacy / complex String → Object | MoneyEditor   |
| Formatter      | Global, locale-safe              | DateFormatter |
| Converter      | Simple mapping                   | String → Enum |

---

### 3️⃣ **Validator runs AFTER conversion**

❌ Validation never runs on raw String
✅ It runs on **converted Java objects**

---

### 4️⃣ **TypeMismatch happens BEFORE validation**

If conversion fails:

* Validator is skipped for that field
* Error goes directly to `BindingResult`

---

### 5️⃣ **BindingResult is the single source of truth**

* JSP reads from it
* Controller checks it
* Errors are resolved via `messages.properties`

---

# 🎯 INTERVIEW ONE-LINE SUMMARY

> **Spring MVC first binds and converts request data using WebDataBinder, then validates the converted model, stores all errors in BindingResult, and finally renders JSP with form errors if any.**

---

If you want next:
✔️ **Same diagram converted to PDF / PNG (ready for notes)**
✔️ **Same flow explained using DEBUG screenshots style**
✔️ **Mapping this diagram to actual code lines (controller → editor → validator)**

Just say **“Next – code mapping of this diagram”**


Perfect — below is a **deep, concept-by-concept** Spring MVC tutorial with **actual production-style code + line-by-line explanation**, focused on **Spring MVC without Spring Boot** (Tomcat + JSP).

I’ll build everything around one realistic form: **User Registration (Create) + User Update**, because then you naturally hit **InitBinder, editors, formatters, converters, validation, placeholders, and typeMismatch**.

---

# 0) Mini Project Goal

We will build:

* `/user/create` (GET) → show form
* `/user/create` (POST) → bind + convert + validate + save (dummy)
* `/user/update/{id}` (GET) → show prefilled form
* `/user/update` (POST) → bind + convert + validate + update (dummy)

And we will support inputs like:

* Name: `"   Nikhil   "` → trim + null handling
* DOB: `"1998-06-09"` → String → Date
* Salary: `"12,000"` → String → BigDecimal
* Currency: `"₹1,23,456.78"` → String → Money object
* Role: `"ADMIN"` → String → Enum (Converter)
* Email: custom annotation validator
* Property placeholder config: regex/date patterns in `application.properties`
* TypeMismatch: show friendly messages in JSP

---

# 1) Core Concepts Map (How all these fit)

When user submits HTML form, everything comes as **String**.

Spring MVC pipeline (simplified):

1. **DispatcherServlet** finds controller method
2. It creates/uses a **WebDataBinder**
3. **WebDataBinder** binds request parameters → your Model object
4. During binding it uses:

   * **PropertyEditor** (old)
   * **Formatter** (modern)
   * **Converter** (simple mapping)
5. After binding (or during), **Validator** runs
6. If errors exist → return form JSP
7. Else → business logic → success page

---

# 2) The Model (Form Backing Object)

## `UserForm.java`

```java
package com.example.mvc.model;

import java.math.BigDecimal;
import java.util.Date;

public class UserForm {

    private Long id;

    private String fullName;     // will use StringTrimmerEditor
    private String email;        // will use custom email validation annotation
    private Date dob;            // will use CustomDateEditor or Formatter
    private BigDecimal salary;   // will use CustomNumberEditor or Formatter
    private Money balance;       // will use Custom Currency Editor
    private Role role;           // will use Converter<String, Role>

    // getters/setters...
}
```

### Why this is important

Spring binds request parameters to this object, so this class becomes the “target” of WebDataBinder.

---

## `Role.java` (Enum)

```java
package com.example.mvc.model;

public enum Role {
    USER, ADMIN, MANAGER
}
```

---

## `Money.java` (Custom Type)

```java
package com.example.mvc.model;

import java.math.BigDecimal;

public class Money {
    private String currency;       // e.g., INR
    private BigDecimal amount;     // e.g., 123456.78

    public Money() {}

    public Money(String currency, BigDecimal amount) {
        this.currency = currency;
        this.amount = amount;
    }

    public String getCurrency() { return currency; }
    public void setCurrency(String currency) { this.currency = currency; }

    public BigDecimal getAmount() { return amount; }
    public void setAmount(BigDecimal amount) { this.amount = amount; }

    @Override
    public String toString() {
        return currency + " " + amount;
    }
}
```

---

# 3) Controller + `@InitBinder` (Main Topic)

## `UserController.java`

```java
package com.example.mvc.controller;

import com.example.mvc.model.UserForm;
import com.example.mvc.validation.UserFormValidator;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.WebDataBinder;
import org.springframework.web.bind.annotation.*;

import javax.validation.Valid;

@Controller
@RequestMapping("/user")
public class UserController {

    @Autowired
    private UserFormValidator userFormValidator;

    /**
     * ✅ @InitBinder runs BEFORE your controller method is executed.
     * It configures the WebDataBinder:
     * - custom editors
     * - formatters
     * - validators
     */
    @InitBinder("userForm")
    public void initBinder(WebDataBinder binder) {
        // 1) register editors / formatters / converters
        // 2) attach validator(s)
        binder.addValidators(userFormValidator);
    }

    @GetMapping("/create")
    public String showCreateForm(Model model) {
        model.addAttribute("userForm", new UserForm());
        return "user-form";
    }

    @PostMapping("/create")
    public String handleCreate(
            @ModelAttribute("userForm") @Valid UserForm form,
            BindingResult result,
            Model model
    ) {
        if (result.hasErrors()) {
            return "user-form";
        }

        // Dummy save
        model.addAttribute("msg", "User created successfully!");
        return "success";
    }

    @GetMapping("/update/{id}")
    public String showUpdateForm(@PathVariable Long id, Model model) {
        // Dummy load from DB (simulate)
        UserForm form = new UserForm();
        form.setId(id);
        form.setFullName("Existing Name");
        model.addAttribute("userForm", form);
        return "user-form";
    }

    @PostMapping("/update")
    public String handleUpdate(
            @ModelAttribute("userForm") @Valid UserForm form,
            BindingResult result,
            Model model
    ) {
        if (result.hasErrors()) {
            return "user-form";
        }

        model.addAttribute("msg", "User updated successfully!");
        return "success";
    }
}
```

## Key Deep Points

### ✅ Why `@InitBinder("userForm")`?

It limits binder configuration ONLY when binding the attribute named `"userForm"`.
This avoids messing up other forms in same controller.

### ✅ Why `BindingResult` must be immediately after the model attribute?

Because Spring places validation errors into it. Wrong order = errors not captured.

---

# 4) StringTrimmerEditor (00:16:42)

### Problem

User enters `"   "` or `"   Nikhil   "`
We want to:

* trim spaces
* convert blank → `null` (so `@NotBlank` works correctly)

## In `initBinder()`

```java
import org.springframework.beans.propertyeditors.StringTrimmerEditor;

@InitBinder("userForm")
public void initBinder(WebDataBinder binder) {
    // true => convert empty/blank string to null
    binder.registerCustomEditor(String.class, new StringTrimmerEditor(true));

    binder.addValidators(userFormValidator);
}
```

### What happens internally

* During binding, when field type is String, this editor runs.
* `"   abc   "` becomes `"abc"`
* `"   "` becomes `null`

---

# 5) PropertyEditor Theory + Practical (00:31:26)

PropertyEditor is “old style” conversion:

* String → Object
* Also Object → String (optional)

Not thread-safe by default (instance may carry state). Spring usually creates per-binder usage.

---

# 6) WebDataBinder (00:38:36) — What it REALLY is

`WebDataBinder` = binder that connects:

* request parameters
* target object (UserForm)
* conversion (editors/formatters/converters)
* validation

You can debug by breakpoint inside `@InitBinder`:

* `binder.getTarget()` gives the object being bound
* `binder.getObjectName()` gives `"userForm"`

---

# 7) CustomDateEditor (00:51:40)

### Problem

Request gives `"1998-06-09"` (String)
Target type is `java.util.Date`

## In `initBinder()`

```java
import org.springframework.beans.propertyeditors.CustomDateEditor;

import java.text.SimpleDateFormat;
import java.util.Date;

@InitBinder("userForm")
public void initBinder(WebDataBinder binder) {

    // date format expected from UI
    SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
    sdf.setLenient(false); // strict parsing

    binder.registerCustomEditor(Date.class, new CustomDateEditor(sdf, true));

    binder.registerCustomEditor(String.class, new StringTrimmerEditor(true));
    binder.addValidators(userFormValidator);
}
```

### Explanation

* `Date.class` means it applies for any Date property
* `true` means empty allowed → becomes null
* `setLenient(false)` prevents invalid date parsing

---

# 8) CustomNumberEditor (01:02:08)

### Problem

`"12,000"` cannot directly bind to BigDecimal or Integer.

## In `initBinder()`

```java
import org.springframework.beans.propertyeditors.CustomNumberEditor;

import java.math.BigDecimal;
import java.text.NumberFormat;

@InitBinder("userForm")
public void initBinder(WebDataBinder binder) {

    NumberFormat nf = NumberFormat.getInstance(); // handles commas
    binder.registerCustomEditor(BigDecimal.class, new CustomNumberEditor(BigDecimal.class, nf, true));

    binder.registerCustomEditor(String.class, new StringTrimmerEditor(true));
    binder.addValidators(userFormValidator);
}
```

### Explanation

* NumberFormat parses `"12,000"` → 12000
* CustomNumberEditor stores BigDecimal

---

# 9) Create Custom PropertyEditor (01:09:50)

We’ll create a **Currency/Money editor** (string like `₹1,23,456.78` → Money)

## `MoneyEditor.java`

```java
package com.example.mvc.binding;

import com.example.mvc.model.Money;

import java.beans.PropertyEditorSupport;
import java.math.BigDecimal;

public class MoneyEditor extends PropertyEditorSupport {

    @Override
    public void setAsText(String text) throws IllegalArgumentException {
        // 1) handle null/blank
        if (text == null || text.trim().isEmpty()) {
            setValue(null);
            return;
        }

        // 2) remove currency symbol and commas
        // Example input: "₹1,23,456.78"
        String cleaned = text.trim()
                .replace("₹", "")
                .replace(",", "");

        // 3) parse numeric part
        BigDecimal amount = new BigDecimal(cleaned);

        // 4) build Money object (hardcoded currency for demo)
        setValue(new Money("INR", amount));
    }
}
```

## Register it

```java
import com.example.mvc.binding.MoneyEditor;
import com.example.mvc.model.Money;

@InitBinder("userForm")
public void initBinder(WebDataBinder binder) {
    binder.registerCustomEditor(Money.class, new MoneyEditor());

    binder.registerCustomEditor(String.class, new StringTrimmerEditor(true));
    binder.addValidators(userFormValidator);
}
```

### Why this is powerful

Now any field of type `Money` can accept an input string and becomes a full object.

---

# 10) Formatter vs PropertyEditor (01:39:46)

## Formatter (recommended modern)

* thread-safe
* supports locale
* global registration friendly

### Example `DateFormatter.java`

```java
package com.example.mvc.formatter;

import org.springframework.format.Formatter;

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;

public class DateFormatter implements Formatter<Date> {

    @Override
    public Date parse(String text, Locale locale) throws ParseException {
        return new SimpleDateFormat("yyyy-MM-dd").parse(text);
    }

    @Override
    public String print(Date object, Locale locale) {
        return new SimpleDateFormat("yyyy-MM-dd").format(object);
    }
}
```

### Where to register formatter (best practice)

Instead of `@InitBinder` in controller, register globally in config:

## `WebConfig.java`

```java
package com.example.mvc.config;

import com.example.mvc.formatter.DateFormatter;
import org.springframework.context.annotation.Configuration;
import org.springframework.format.FormatterRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addFormatter(new DateFormatter());
    }
}
```

✅ Now Date parsing works for all controllers.

---

# 11) Converter (01:51:41)

Converter is perfect for **String → Enum**.

## `StringToRoleConverter.java`

```java
package com.example.mvc.converter;

import com.example.mvc.model.Role;
import org.springframework.core.convert.converter.Converter;

public class StringToRoleConverter implements Converter<String, Role> {

    @Override
    public Role convert(String source) {
        if (source == null || source.trim().isEmpty()) return null;
        return Role.valueOf(source.trim().toUpperCase());
    }
}
```

## Register globally

```java
@Override
public void addFormatters(FormatterRegistry registry) {
    registry.addConverter(new StringToRoleConverter());
}
```

---

# 12) Validator (02:03:31)

There are 2 ways:

## A) Spring `Validator` (manual)

## `UserFormValidator.java`

```java
package com.example.mvc.validation;

import com.example.mvc.model.UserForm;
import org.springframework.stereotype.Component;
import org.springframework.validation.Errors;
import org.springframework.validation.Validator;

import java.math.BigDecimal;

@Component
public class UserFormValidator implements Validator {

    @Override
    public boolean supports(Class<?> clazz) {
        return UserForm.class.isAssignableFrom(clazz);
    }

    @Override
    public void validate(Object target, Errors errors) {
        UserForm form = (UserForm) target;

        // Full name required
        if (form.getFullName() == null || form.getFullName().trim().isEmpty()) {
            errors.rejectValue("fullName", "fullName.required", "Full Name is required");
        }

        // Salary must be >= 0
        if (form.getSalary() != null && form.getSalary().compareTo(BigDecimal.ZERO) < 0) {
            errors.rejectValue("salary", "salary.invalid", "Salary cannot be negative");
        }
    }
}
```

### Why still use this in production?

For complex validation rules, cross-field checks, and DB checks.

---

# 13) Custom Email Validator (02:28:13) — Best Production Style

This is Bean Validation (JSR-380 style).

## `@ValidEmail` annotation

```java
package com.example.mvc.validation;

import javax.validation.Constraint;
import javax.validation.Payload;
import java.lang.annotation.*;

@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = EmailValidatorImpl.class)
@Documented
public @interface ValidEmail {
    String message() default "Invalid email format";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

## `EmailValidatorImpl.java`

```java
package com.example.mvc.validation;

import javax.validation.ConstraintValidator;
import javax.validation.ConstraintValidatorContext;
import java.util.regex.Pattern;

public class EmailValidatorImpl implements ConstraintValidator<ValidEmail, String> {

    // simple regex for demo; in production use stronger rules if required
    private static final Pattern P = Pattern.compile("^[A-Za-z0-9+_.-]+@(.+)$");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) return true;  // allow null -> use @NotBlank for required
        return P.matcher(value).matches();
    }
}
```

## Use it in `UserForm`

```java
import com.example.mvc.validation.ValidEmail;

public class UserForm {
    @ValidEmail
    private String email;
}
```

✅ Now email automatically validated when you put `@Valid` in controller.

---

# 14) Property Placeholders (02:47:34)

Instead of hardcoding formats/regex, store in properties:

## `application.properties`

```properties
app.date.pattern=yyyy-MM-dd
app.email.regex=^[A-Za-z0-9+_.-]+@(.+)$
```

Then you can inject it:

```java
@Value("${app.email.regex}")
private String regex;
```

**Production benefit:** change format without recompiling.

---

# 15) TypeMismatch Problem (03:00:50) + Friendly Error Display

### When it happens

* user enters DOB: `abc`
* salary: `12k`
* currency: `₹12a`

Spring throws a binding error and stores it as:

* field error type: `typeMismatch`

### In JSP, show it:

## `user-form.jsp` (key parts)

```jsp
<%@ taglib uri="http://www.springframework.org/tags/form" prefix="form" %>

<form:form modelAttribute="userForm" method="post">

    Full Name:
    <form:input path="fullName"/>
    <form:errors path="fullName" cssClass="error"/>
    <br/>

    Email:
    <form:input path="email"/>
    <form:errors path="email" cssClass="error"/>
    <br/>

    DOB (yyyy-MM-dd):
    <form:input path="dob"/>
    <form:errors path="dob" cssClass="error"/>
    <br/>

    Salary:
    <form:input path="salary"/>
    <form:errors path="salary" cssClass="error"/>
    <br/>

    Balance (₹1,23,456.78):
    <form:input path="balance"/>
    <form:errors path="balance" cssClass="error"/>
    <br/>

    Role:
    <form:select path="role">
        <form:option value="" label="-- Select --"/>
        <form:option value="USER" label="USER"/>
        <form:option value="ADMIN" label="ADMIN"/>
        <form:option value="MANAGER" label="MANAGER"/>
    </form:select>
    <form:errors path="role" cssClass="error"/>
    <br/>

    <button type="submit">Submit</button>

</form:form>
```

### Custom message for typeMismatch

Create `messages.properties`:

```properties
typeMismatch.userForm.dob=Please enter DOB in yyyy-MM-dd format
typeMismatch.userForm.salary=Please enter salary as a number (example: 12000 or 12,000)
typeMismatch.userForm.balance=Please enter valid currency amount (example: ₹1,23,456.78)
```

Spring uses these keys automatically to show friendly errors.

---

# 16) Debugging tips (String trimmer editor debugging etc.)

### Where to put breakpoints

1. `@InitBinder` method
2. Your custom editor `setAsText()`
3. Converter `convert()`
4. Validator `validate()`

### What to inspect

* Incoming request params (browser network / server logs)
* binder target:

  * `binder.getTarget()`
* errors in controller:

  * `result.getAllErrors()`

---

# 17) Production Rule of Thumb (Very Important)

✅ Use **Converter** for simple mappings: String → Enum, id → entity
✅ Use **Formatter** for global String ↔ Date/Number formatting (locale safe)
✅ Use **PropertyEditor** only when legacy or quick controller-specific conversion
✅ Use **Bean Validation annotations** for reusable constraints
✅ Use Spring `Validator` for cross-field validation and complex rules

---

If you want, next I can give you (in same style):

1. **Full Java Config (DispatcherServlet + ViewResolver + MessageSource + Validation bean)**
2. Complete folder structure + all files (ready to run on Tomcat)
3. One **MEGA DIAGRAM** combining Binder → Editor/Formatter/Converter → Validator → Errors → JSP

Just say: **“Give full runnable project code (Tomcat + JSP)”** and tell me **Tomcat 9 (javax)** or **Tomcat 10 (jakarta)**.
