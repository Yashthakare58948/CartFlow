# CartFlow

CartFlow is a Java microservices e-commerce platform covering the full storefront and backoffice journey: product catalog, cart, inventory, orders, payments, promotions, search, ratings, and delivery. Each domain runs as an independent Spring Boot service behind dedicated BFF layers with a Next.js frontend.

**Stack:** Java 25, Spring Boot 4, Spring Cloud, Keycloak, Kafka, PostgreSQL, Redis, Elasticsearch, Docker, Kubernetes, GitHub Actions, SonarCloud, OpenTelemetry, Grafana, Loki, Prometheus, Tempo.

> CartFlow is based on [YAS (Yet Another Shop)](https://github.com/nashtech-garage/yas) by NashTech, distributed under the [MIT License](LICENSE). Original copyright and license notices are preserved.

## Technologies and frameworks

- Java 25
- Spring Boot 4.0
- Testcontainers
- Next.js
- Keycloak
- Kafka
- Elasticsearch
- K8s
- GitHub Actions
- SonarCloud
- OpenTelemetry
- Grafana, Loki, Prometheus, Tempo

## Local development architecture

![CartFlow - local development architecture](yas-architecture-local.png)

## Getting started with Docker Compose

1. Get the latest source code
2. Add the following records to your host file:
```
127.0.0.1 identity
127.0.0.1 api.yas.local
127.0.0.1 pgadmin.yas.local
127.0.0.1 storefront
127.0.0.1 backoffice
127.0.0.1 loki
127.0.0.1 tempo
127.0.0.1 grafana
127.0.0.1 elasticsearch
127.0.0.1 kafka
```
3. Open a terminal, go to the CartFlow project directory, run `docker compose up`, wait for all the containers up and running

> *_Warning:_* To run all the containers, you need a minimum of 16GB of RAM. Otherwise, you can only run the core services with this command `docker compose -f docker-compose.yml up`

4. All the containers up and running then we start source connectors by run script, open any terminal window... go to the CartFlow root folder and type: ./start-source-connectors.sh
5. Open your browser, now you can access the websites via `http://storefront/`; `http://backoffice/` login with admin/password

> *_Note:_* For the first run, the storefront and the backoffice might not work as expected. Stop all the containers (Ctrl + C) and run docker compose up again.

#### You might also want to explore:
1. `http://pgadmin.yas.local/`. Account login: `admin@yas.com` / admin. Register a server: postgres, port 5432, username admin, password admin. The Postgresql server is also exposed to the host machine: servername: localhost, port: 5432, username: admin, password: admin
2. `http://api.yas.local/swagger-ui/` for all the REST API document of all the services
3. `http://identity/` for Keycloak console, account admin/admin
4. `http://grafana/` for observability: log, trace, matrix
5. `http://elasticsearch/` for calling Elasticsearch APIs

#### About docker-compose files
1. docker-compose.yml for all core services
2. docker-compose.search.yml for search service
3. docker-compose.o11y.yml for observability services

## Deploy to Kubernetes
See [k8s/deploy](k8s/deploy) for the Kubernetes deployment manifests.

## Documentation
- [Architecture and components](docs)
- [Developer guidelines](docs/developer-guidelines.md)

## Contributing
- Report bugs and propose new features through issues
- Submit pull requests with a clear description of the change

By contributing, you agree that your contributions will be licensed under the MIT License.

## Screenshots

<table>
    <thead>
        <tr>
            <th>Backoffice &amp; Storefront</th>
            <th>Observability</th>
        </tr>
    </thead>
    <tbody>
        <tr valign="top">
            <td>
                <img src="screenshots/yas-backoffice.png" alt="CartFlow Backoffice"/>
                <img src="screenshots/yas-storefront.png" alt="CartFlow Storefront"/>
                <img src="screenshots/yas-swagger.png" alt="CartFlow Swagger"/>
            </td>
            <td>
                <img src="screenshots/yas-grafana-tracing.png" alt="CartFlow Grafana Tracing"/>
                <img src="screenshots/yas-grafana-metrics.png" alt="CartFlow Grafana Metrics"/>
            </td>
        </tr>
    </tbody>
</table>
