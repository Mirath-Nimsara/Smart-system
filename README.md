# smart-system

A brand new Spring Boot application managed by Maven.

## Requirements
- Java 17 or 21 (Java 21 configured by default in `pom.xml`)
- Maven (if running via command line) or an IDE with Maven support (IntelliJ IDEA, Eclipse, VS Code, etc.)

## Project Structure
```text
smart-system/
├── pom.xml
├── .gitignore
├── README.md
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── neocircuit/
    │               └── app/
    │                   ├── SmartSystemApplication.java  (Entry Point)
    │                   └── SystemController.java        (REST Controller)
    └── test/
        └── java/
            └── com/
                └── neocircuit/
                    └── app/
                        └── SmartSystemApplicationTests.java (Baseline Context Test)
```

## Running the Application

### 1. From IDE
Import the project as a Maven project and run `SmartSystemApplication.java`'s `main` method.

### 2. From Command Line (with Maven installed)
```bash
# Build the application fat JAR
mvn clean package

# Run the application
mvn spring-boot:run
```

Once running, you can access the baseline status endpoint at:
`http://localhost:8080/`

It should return the string:
`System Operational`
