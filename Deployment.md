# Инструкция по развертыванию приложения

## Необходимые сервисы

Для запуска приложения в рабочей среде необходимы:

### Обязательные сервисы:
- **Java 17** или выше
- **PostgreSQL 13+** - для хранения динамических правил
- **Основная база данных** (настройки из application.properties)

### Опциональные сервисы:
- **Telegram** - для работы бота (если используется)


## Сборка JAR-архива

### Команды для сборки:

```bash
# Клонирование репозитория
git clone https://github.com/allllla2000/bank-recommendation-jdbc.git
cd bank-recommendation-jdbc

# Сборка приложения с тестами
mvn clean package

# Или сборка без тестов
mvn clean package -DskipTests

##Результат сборки:
JAR-файл будет создан в папке:

target/team-jdbc-project-1.0.0.jar

## Запуск приложения
Способ 1: Запуск из IDE (для разработки)

mvn spring-boot:run

Способ 2: Запуск собранного JAR-файла
java -jar target/team-jdbc-project-1.0.0.jar

Способ 3: Запуск с переменными окружения
java -jar -Dspring.profiles.active=prod target/team-jdbc-project-1.0.0.jar

## Конфигурация Spring Boot

###Основные переменные окружения:

База данных PostgreSQL (для правил):

SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/rules_db
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=pass

Основная база данных:

SPRING_JDBC_URL=jdbc:postgresql://localhost:5432/main_db
SPRING_JDBC_USERNAME=postgres  
SPRING_JDBC_PASSWORD=your_password

Настройки приложения:

SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=8080

## Пример полного запуска

# Установка переменных окружения
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/rules_db
export SPRING_DATASOURCE_USERNAME=postgres
export SPRING_DATASOURCE_PASSWORD=pass
export SPRING_JDBC_URL=jdbc:postgresql://localhost:5432/main_db
export SPRING_JDBC_USERNAME=postgres
export SPRING_JDBC_PASSWORD=pass
export SERVER_PORT=8080

# Запуск приложения
java -jar target/team-jdbc-project-1.0.0.jar

