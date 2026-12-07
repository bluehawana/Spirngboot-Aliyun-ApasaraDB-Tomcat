# Weather Searching App on ApsaraDB RDS and Alibaba Cloud ECS

This application is a further development of a Swedish weather search app (EasyWeather). It provides weather information for cities, with a focus on Swedish cities. The application is built with Spring Boot and was deployed on an Alibaba Cloud Elastic Compute Service (ECS) instance, with the data stored in an ApsaraDB RDS (Relational Database Service) MySQL database.

## City Manager

The CityManager class is responsible for managing the cities. It stores Swedish cities along with their respective latitude and longitude coordinates. This data is used to fetch weather information from the weather API.

## OpenCageData API

The application uses the OpenCageData API, which allows the conversion of city names into geographical coordinates (latitude and longitude). When a new city is entered, the OpenCageData API is used to obtain the city's coordinates. These coordinates are then stored in the ApsaraDB RDS MySQL database, specifically in the weather table. The table stores the city name, latitude, and longitude.

## Open-Meteo.com

The application uses the Open-Meteo.com API to fetch weather information using the latitude and longitude of a city. When a city name is entered, the application first checks if the city's coordinates are already stored in the ApsaraDB RDS database. If they are, the application fetches the weather information directly from Open-Meteo.com using these coordinates. If the city's coordinates are not in the database, the application uses the OpenCageData API to obtain the coordinates, stores them in the ApsaraDB RDS database, and then fetches the weather information from Open-Meteo.com.

## Usage

To use the application, enter the name of the city you want to check the weather for. The application returns the current weather for that city.

## Deployment

This application was deployed on an Alibaba Cloud Elastic Compute Service (ECS) instance, with the data stored in an ApsaraDB RDS MySQL database. A `Procfile` for running the packaged JAR on a platform that sets `$PORT` is also included.

## Development

This application was developed with Java and Spring Boot, using Maven for dependency management. It interacts with the OpenCageData and Open-Meteo.com APIs for data retrieval. The goal is to check the weather in any city in the world by entering its name.

## Future Improvements

Future improvements to this application could include expanding the list of cities, improving the user interface, adding more detailed weather information, and implementing caching mechanisms to improve performance.

## Running locally

Requirements: Java 17 and a MySQL database.

The app reads its settings from Spring properties and environment variables:

- `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password`
- `opencage.api.key`
- `DB_SERVER`, `DB_PORT`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD`

No `application.properties` is committed, so provide these yourself (for example as environment variables such as `SPRING_DATASOURCE_URL` and `OPENCAGE_API_KEY`), then run:

```bash
./mvnw spring-boot:run
```

## Author
Hongzhi Li
