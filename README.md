# Room-Service-Spring

Console application for managing rooms and reservations. It was built as a Java 17, Spring Boot 2.5.3 and Spring Data JPA training exercise, with MariaDB for persistence.

## Features

- List, create, update and delete rooms.
- List all reservations or find reservations by room name or date.
- Create and delete reservations. The console accepts slots between 08:00 and 18:00; the service rejects overlapping reservations for the same room and date.
- Find rooms whose capacity is strictly greater than the value entered.

## Installation

Install JDK 17 and start a local MariaDB instance. The repository includes the Maven Wrapper.

```bash
git clone https://github.com/john7440/Room-Service-Spring.git
cd Room-Service-Spring
```

The default connection is `jdbc:mariadb://localhost:3308/rooms?createDatabaseIfNotExist=true`. Set the port and database credentials in [`application.properties`](src/main/resources/application.properties), or override them locally with Spring datasource environment variables. The configuration uses Hibernate `ddl-auto=update`; use a development database.

Run from PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux or macOS: `./mvnw spring-boot:run`. In an IDE, run `fr.fms.RoomServiceJpa.RoomServiceJpaApplication`.

On an empty database, use the console menu to add a room before creating a reservation. The sample seed in the code is commented out.

## Structure

| Layer | Role |
| --- | --- |
| `ui/BookingUI.java` | Interactive menu |
| `business/BookingService.java` | Room and reservation operations |
| `dao/` | Spring Data JPA repositories |
| `entities/` | The `Room` and `Booking` entities |

The project contains a Spring context test and no separate test datasource configuration. Use a development MariaDB instance for testing.
