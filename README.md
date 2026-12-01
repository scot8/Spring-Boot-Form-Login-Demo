# Spring Boot Form and Login Demo

A Spring Boot web app that shows form handling with employee login and admin pages.

## Structure

- `controllers/MainController.java` - handles the web routes
- `model/Employee.java` - employee model
- `repositories/Accounts.java` - account data
- `services/LoginService.java`, `services/AdminService.java` - login and admin logic
- `src/main/resources/templates/` - Thymeleaf pages such as `admin.html` and `check.html`

## Run it

```bash
./mvnw spring-boot:run
```
