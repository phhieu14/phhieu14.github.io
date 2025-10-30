# Employee CRUD (Spring Boot + JPA + H2 + Thymeleaf)

## Run
```bash
mvn spring-boot:run
```
Open: http://localhost:8080/employees

H2 Console: http://localhost:8080/h2-console  
JDBC URL: `jdbc:h2:mem:employee_db` — user: `sa`, blank password.

## Features
- Create / Read / Update / Delete employee
- Search by name (contains, case-insensitive)
- Validation: name, email, salary (>= 1000)
- Thymeleaf + Bootstrap UI
- Sample data via `data.sql`

## Switch to MySQL (optional)
Replace `application.properties` with:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db?useSSL=false
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
and add MySQL driver dependency if needed.
