# Unit Testing
Terminology: stubs, spies, mocks etc - see https://martinfowler.com/bliki/TestDouble.html
## Angular Unit Testing

To run all tests go to the root of the Angular code and type
```
  ng test
```

See more on : 
[Unit Test Guide for Talent Catalog Admin Portal](https://docs.google.com/document/d/1G0jvkf6vhl8FY9UPv1qIlZ7Kz_COBYpe/edit?usp=sharing&ouid=103371042357070995237&rtpof=true&sd=true)

See https://v17.angular.io/guide/testing

It uses Jasmine: https://jasmine.github.io/.

For doc on methods see https://jasmine.github.io/api/5.2/jasmine
## Disabling tests

### Use xit() or xdescribe() to Skip Specific Tests (Default generated tests)
You can skip specific test cases or test suites by prefixing them with x:

* xit(): Skips a specific test.
* xdescribe(): Skips an entire suite of tests.


## Tests failing for strange reasons?
Mostly tests will fail because your logic has changed and a test does not get what it expects.

But sometimes a test will fail because you have added new dependencies to your component, or you are calling new methods that the test calls. 
Then you can get strange errors. Here are some examples and possible fixes:

### _"NullInjectorError: No provider for HttpClient!"_

You need to add an import into TestBed for something that your component depends on. For example, HttpClientTestingModule in this case.

`    await TestBed.configureTestingModule({
      declarations: [ ChatsWithPostsComponent, ChatsComponent, ViewChatPostsComponent, ViewPostComponent, CreateUpdatePostComponent ],
      imports: [HttpClientTestingModule...]
      })
`

### _"Error: NG0302: The pipe 'translate' could not be found"_
You need to add TranslateModule.forRoot({}) to your imports

### _"Fixing ERROR: ['NG0303: Can't bind to]"_
This can be fixed by:
Adding schemas: [ CUSTOM_ELEMENTS_SCHEMA ] to every component or module 
[More details](https://stackoverflow.com/questions/39428132/custom-elements-schema-added-to-ngmodule-schemas-still-showing-error)
### _"Null config"_
Some modules don't handle null configs. Then you need to pass them an empty config. For example, if your component uses Local Storage, you need to configure it in the TestBed imports with an empty config. 
For example add ```LocalStorageModule.forRoot({})``` to the TestBed configuration imports.

### _"TypeError: this.chatService.combineChatReadStatuses is not a function"_
You have added a new method to a mocked up object (ChatService in this example) which is called during the test.
You need to add the method to the mocked up methods.

For example:

`
chatService = jasmine.createSpyObj('ChatService', ['combineChatReadStatuses',...])
`

## Testing components
https://v17.angular.io/guide/testing-components-basics

and

https://v17.angular.io/guide/testing-components-scenarios

For most of our components (which use services) look at https://v17.angular.io/guide/testing-components-scenarios#component-with-a-dependency

## HTTP Testing

### Overview
HttpTestingModule needs to be imported into your test if you are testing something that uses HttpClient. Otherwise you get an error like "NullInjectorError: No provider for HttpClient!" (see above).

You also need to inject an HttpTestingController - typically named something like "httpMock". 

Then HTTPClient calls like GET, POST etc will get intercepted by httpMock - and you can check what gets actually sent with code like:
```
    const req = httpMock.expectOne(`${apiUrl}?page=0&size=20`);
    expect(req.request.method).toBe('GET');
```
and you can simulate the data coming back in response to the request with code like
```
    req.flush(mockDefinitions);
```

See https://v17.angular.io/guide/http-test-requests

### Testing Services
See https://v17.angular.io/guide/testing-services

## Spring Unit Testing
???

## End-to-End (E2E) Testing

Talent Catalog uses [[Playwright](https://playwright.dev/)](https://playwright.dev/) for end-to-end testing of critical user journeys in a real browser environment.

E2E testing is currently implemented in the **Candidate Portal**.

### Location

The Playwright configuration and tests are located under:

```text
ui/candidate-portal/
├── playwright.config.ts
└── playwright-tests/
```

New Candidate Portal E2E tests should be added under `playwright-tests/` and grouped by feature.

### Running E2E Tests Locally

From the Candidate Portal directory:

```bash
cd ui/candidate-portal
npm install
npm run e2e:install
```

Create the local E2E configuration:

```bash
cp .env.e2e.example .env.e2e.local
```

Update `.env.e2e.local` with the appropriate test environment URLs and dedicated test-user credentials.

> `.env.e2e.local` contains environment-specific values and credentials and must not be committed.

Run the complete E2E suite:

```bash
npm run e2e
```

Useful commands:

```bash
npm run e2e:ui       # Playwright UI mode
npm run e2e:headed   # Run with visible browsers
npm run e2e:debug    # Debug tests
npm run e2e:report   # Open the latest HTML report
```

### Browser Coverage

The Playwright configuration includes:

* Chrome
* Firefox
* WebKit / Safari
* Android emulation
* iPhone emulation
* iPad emulation

### Adding E2E Tests

When adding E2E coverage:

* Focus on important user journeys rather than duplicating unit tests.
* Prefer user-facing Playwright locators such as `getByRole()`, `getByLabel()` and `getByText()`.
* Reuse existing fixtures, authentication setup and page objects where appropriate.
* Keep tests independent and avoid relying on execution order.
* Never commit test credentials or environment-specific secrets.

# Integration Testing in Talent Catalog (TC)

## Overview

Integration tests in Talent Catalog (TC) validate the interaction between application components (e.g., repositories, services, and APIs) and a PostgreSQL database that mirrors the production environment. These tests use a Testcontainers-managed Docker container initialized with a database dump to ensure consistency with staging/production data and schema. This guide covers the setup, structure, and best practices for writing and running integration tests in TC.

## Prerequisites

To run integration tests, you need:

- **Docker**: Ensure Docker is installed and running, as Testcontainers uses Docker to manage the PostgreSQL container.
- **Database Dump**: A SQL dump file (`dump.sql`) provided by TC developers, replicating the staging/production schema and data.
- **GitHub Workflows**: Configured to automatically fetch the database dump from AWS S3 during staging or production deployments.

## Setup Instructions

### 1. Obtaining the Database Dump

- **Requesting the Dump**: Request the latest `dump.sql` file from the TC development team. This file contains the database schema and sample data for integration tests.
- **Placement**: Place `dump.sql` in the `src/test/resources` directory to make it accessible to Testcontainers.
- **Automated Fetching**: During pushes to the staging branch or deployments to staging/production, GitHub Workflows automatically retrieve the latest `dump.sql` from AWS S3 and place it in `src/test/resources`. 

### 2. Docker Configuration

Integration tests use a Dockerized PostgreSQL database managed by Testcontainers. The configuration is defined in `docker/docker-compose.yml`:

Ensure `postgres.env` (e.g., `POSTGRES_DB=tctalent`, `POSTGRES_USER=tctalent`, `POSTGRES_PASSWORD=tctalent`) contains the required environment variables.

### 3. Testcontainers Configuration

The `PostgresTestContainer` class (`org.tctalent.server.integration.helper.PostgresTestContainer`) manages the PostgreSQL container and initializes it with the database dump. Key features include:

- **Container Setup**: Configures the `pgvector/pgvector:0.8.0-pg17` image with credentials (`tctalent`/`tctalent`).
- **Dump Loading**: Copies `dump.sql` from `src/test/resources` to the container and imports it to set up the schema and data.
- **Dynamic Properties**: Injects datasource properties (URL, username, password) into the Spring context.
- **Reuse**: Configured to reuse the container across test runs for performance optimization.

### 4. Integration Test Structure

Integration tests are located in the `src/test/java/org/tctalent/server/integration` directory, which contains all integration-related test classes.

#### Base Test Classes

TC provides two base classes for writing integration tests:

- **`BaseDBIntegrationTest`**:
  - Used for service and API-level integration tests.
  - Sets up the PostgreSQL container and injects database properties into the Spring context.
  - Extend this class for tests involving services or APIs.

- **`BaseJpaIntegrationTest`**:
  - Used for repository-specific integration tests.
  - Extends `BaseDBIntegrationTest` and includes Spring Data JPA configuration.
  - Extend this class for tests focusing on repository methods.
  - Example:
    ```java
    public abstract class BaseJpaIntegrationTest extends BaseDBIntegrationTest {
        // Inherits container setup and properties
    }
    ```

### 5. Test Data Factory

The `TestDataFactory` class (`org.tctalent.server.integration.helper.TestDataFactory`) provides utility methods to create and persist test data entities, ensuring consistent and reusable test setups. Key methods include:

- `createAndSaveCandidate(CandidateRepository, User)`: Creates and persists a `Candidate` entity.
- `createAndSaveTask(TaskRepository)`: Creates and persists a `TaskImpl` entity.
- `createAndSaveUser(UserRepository)`: Creates and persists a `User` entity.

**Example Usage**:
```java
Candidate candidate = TestDataFactory.createAndSaveCandidate(candidateRepository, TestDataFactory.createAndSaveUser(userRepository));
TaskImpl task = TestDataFactory.createAndSaveTask(taskRepository);
```

The factory supports entities like `Candidate`, `Task`, `User`, `SavedList`, and more, with randomized fields (e.g., candidate numbers) to avoid conflicts.

### 6. Running Integration Tests

- **Locally**:
  - Ensure Docker is running.
  - Place `dump.sql` in `src/test/resources`.
  - Run tests using IDE green btn or by right click on integration test class and select run.
  - The `PostgresTestContainer` class starts the container, loads the dump, and configures the datasource.

- **CI/CD (GitHub Workflows)**:
  - Tests run automatically during pushes to the staging branch or deployments to staging/production.
  - The workflow fetches `dump.sql` from AWS S3 and places it in `src/test/resources`.
  - Ensure AWS credentials and S3 bucket details are configured in the workflow.

### 7. Best Practices

- **Use `TestDataFactory`**: Create test data with the factory to ensure consistency and avoid manual setup errors.
- **Choose the Right Base Class**:
  - Use `BaseJpaIntegrationTest` for repository tests.
  - Use `BaseDBIntegrationTest` for service or API tests.
- **Check Container Status**: Use `isContainerInitialised()` to verify the container is running before test logic.
- **Validate Dump File**: Ensure `dump.sql` exists in `src/test/resources` and matches the application schema.
- **Optimize Performance**: Reuse the container (`withReuse(true)`) to avoid restarting it. Be cautious with data modifications to prevent affecting other tests.

### 8. Troubleshooting

- **Container Fails to Start**: Verify Docker is running and the `pgvector/pgvector:0.8.0-pg17` image is available. Pull it manually if needed: `docker pull pgvector/pgvector:0.8.0-pg17`.
- **Dump File Missing**: Ensure `dump.sql` is in `src/test/resources`. Request a new dump from the TC team if necessary.
- **Schema Mismatch**: If tests fail due to schema issues, verify `dump.sql` matches the current application schema (check Flyway migrations).
- **Connection Issues**: Ensure port `5432` is free. Update `docker-compose.yml` to use a different port if needed.

## Conclusion

Integration tests in TC leverage Testcontainers, Spring Boot, and `TestDataFactory` to ensure robust testing of application components against a production-like database. By following this guide, you can set up a reliable testing environment, write effective tests, and maintain consistency across development and CI/CD pipelines. For further assistance, contact the TC development team.