# Backend Service

Backend Service — backend-приложение Task Tracker на Spring Boot.


## Запуск приложения

Linux / macOS:

```bash
./gradlew bootRun
```

Windows:

```powershell
.\gradlew.bat bootRun
```

Запустить тесты:

```bash
./gradlew test
```

Собрать проект:

```bash
./gradlew build
```

## Структура проекта

```text
backend-service/
├── gradle/
│   ├── wrapper/
│   └── libs.versions.toml
├── src/
│   ├── main/
│   │   ├── java/com/tasktracker/tasktrackerbackendservice/
│   │   │   └── TaskTrackerBackendServiceApplication.java
│   │   └── resources/
│   │       └── application.yaml
│   └── test/
│       └── java/com/tasktracker/tasktrackerbackendservice/
│           └── TaskTrackerBackendServiceApplicationTests.java
├── build.gradle
├── settings.gradle
├── gradlew
└── gradlew.bat
```

Структура будет дополняться по мере реализации функциональности.
