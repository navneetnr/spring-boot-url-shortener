# URL Shortener

A URL Shortener backend application built using **Java and Spring Boot**. The project converts long URLs into short, unique links and redirects users to the original URLs.

## Features

* Shorten long URLs into compact short links
* Generate unique short codes for URLs
* Redirect short URLs to their original URLs
* Store URL mappings in a database
* Provide REST APIs for URL shortening and redirection
* Handle URL mapping and retrieval through a backend service

## How It Works

The application follows a simple flow:

**Long URL → Generate Short Code → Store URL Mapping → Return Short URL → Redirect to Original URL**

When a user provides a long URL, the application generates a unique short code and stores the mapping between the short code and the original URL. When the short URL is accessed, the application retrieves the original URL and redirects the user.

## Tech Stack

* **Language:** Java
* **Framework:** Spring Boot
* **Database:** MySQL
* **API:** REST APIs
* **Testing:** Postman
* **Version Control:** Git & GitHub

## Project Structure

```text
src/
├── main/
│   ├── java/
│   │   └── ...
│   └── resources/
│       └── application.properties
└── test/
    └── ...
```

## API Operations

### Create Short URL

Accepts a long URL and generates a unique short URL.

### Redirect URL

Accepts the generated short code and redirects the user to the original URL.

## Database

The application stores URL mappings in a relational database. Each mapping contains the original URL and its corresponding short code.

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/navneetnr/spring-boot-url-shortener.git
```

### 2. Open the project

Open the project in IntelliJ IDEA or another Java IDE.

### 3. Configure the database

Update the database configuration in:

```text
src/main/resources/application.properties
```

### 4. Run the application

Run the Spring Boot application from the main application class.

The backend will start on the configured port.

## Future Improvements

* Add URL expiration
* Add click analytics
* Add custom short URLs
* Add user authentication
* Add caching for frequently accessed URLs
* Deploy the application to a cloud platform

## Author

**Navneet Ranjan**

GitHub: https://github.com/navneetnr
