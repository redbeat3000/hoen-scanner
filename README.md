# hoen-scanner
HoenScanner is a lightweight, high-performance Java-based web service built on the Dropwizard framework. It is designed to act as a centralized search engine for travel-related services, including hotel accommodations and rental car bookings.
cat << 'EOF' > README.md
# HoenScanner

## Description
HoenScanner is a lightweight, high-performance Java-based web service built on the **Dropwizard** framework. It is designed to act as a centralized search engine for travel-related services, including **hotel accommodations** and **rental car** bookings.

The application leverages a RESTful architecture to provide fast, reliable search results by parsing and serving data from structured JSON sources. It is built to demonstrate modern Java backend development practices, focusing on maintainability, automated validation, and production-ready metrics.

## Key Features
* **Unified Search API**: A single POST endpoint at `/search` that allows users to query multiple travel datasets simultaneously.
* **Dropwizard Infrastructure**: Utilizes Jetty for high-performance HTTP handling and Jersey for clean RESTful resource mapping.
* **Data Validation**: Implements `jakarta.validation` (Hibernate Validator) to ensure all incoming search requests contain valid parameters, such as mandatory city names.
* **Automated Metrics & Health**: Built-in support for operational monitoring via the Dropwizard admin interface on port 8081.
* **JSON Integration**: Seamlessly handles data serialization and deserialization using Jackson for local `hotels.json` and `rental_cars.json` data stores.

## Technical Stack
* **Language**: Java 21
* **Framework**: Dropwizard 4.0.0
* **Build Tool**: Maven (with Shade plugin for Uber-JAR deployment)
* **Validation**: Hibernate Validator
* **JSON Processing**: Jackson

## Getting Started

### Build the project
To compile and package the application into an Uber-JAR:
```bash
mvn clean install
