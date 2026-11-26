## Angular unit tests (Vitest)

Talent Catalog uses [Vitest](https://vitest.dev/) through Angular's supported `@angular/build:unit-test` builder for unit tests in all three Angular portals. These tests cover components, services, pipes, directives and other frontend logic without starting the application server or a full browser.

| Portal | Workspace |
| --- | --- |
| Admin | `ui/admin-portal` |
| Candidate | `ui/candidate-portal` |
| Public | `ui/public-portal` |

The previous Karma/Jasmine runner was replaced in TC-1610 ([PR #3999](https://github.com/Talent-Catalog/talentcatalog/pull/3999)). See the [migration report](https://github.com/Talent-Catalog/talentcatalog/blob/staging/docs/testing/karma-jasmine-to-vitest.md) for the technical changes, baseline comparison and migration-specific compatibility notes.

### Prerequisites

1. Use the Node version specified in the repository's `.nvmrc`. From the repository root, if using nvm:

   ```bash
   nvm install
   nvm use
   node --version
   ```

2. Install dependencies from the root of the portal you want to test. For example:

   ```bash
   cd ui/admin-portal
   npm ci
   ```

Repeat the dependency installation in each portal that you work on. `npm ci` uses the committed lockfile and is also used in CI. Use the project's local Angular CLI through npm scripts or `npx ng` rather than relying on a globally installed CLI. No separate Chrome installation or `CHROME_BIN` setting is required for the normal jsdom-based unit-test suite.

### Running tests locally

Run the following commands from the relevant portal workspace (for example, `ui/admin-portal`). The same commands work for all three portals.

| Task | Command |
| --- | --- |
| Run tests once | `npm test -- --watch=false` |
| Run tests in watch mode | `npm test -- --watch=true` |
| Run all tests with coverage | `npm run test:coverage` |
| Run once without coverage | `npm test -- --watch=false --coverage=false` |
| Run a specific file or glob | `npm test -- --watch=false --include="<path-or-glob>"` |
| Show Angular's test options | `npx ng test --help` |

For example, from `ui/admin-portal`:

```bash
npm test -- --watch=false --include="src/app/components/account/change-password/change-password.component.spec.ts"
```

Or, to run a group of related files:

```bash
npm test -- --watch=false --include="src/app/components/account/**/*.spec.ts"
```

Paths and globs are relative to the current portal's workspace. Keep globs quoted so the shell does not expand them before Angular receives them. Press `Ctrl+C` to stop watch mode. Candidate and Public enable coverage in their test target, so pass `--coverage=false` when you do not need the extra instrumentation. Admin generates coverage when requested explicitly.

#### Run all three suites

From the repository root, with dependencies installed (or install them as shown below):

```bash
for portal in admin-portal candidate-portal public-portal; do
  (cd "ui/$portal" && npm ci && npm run test:coverage) || exit 1
done
```

This uses a subshell for each portal so that the working directory remains the repository root. It stops if any dependency installation or test command fails. These are three separate Angular workspaces, not one combined Vitest workspace.

### Writing new unit tests

Keep unit-test files alongside the corresponding source file using the `*.spec.ts` naming convention. Use the existing Angular TestBed patterns for dependency injection and component fixtures. Follow [CONTRIBUTING.md](https://github.com/Talent-Catalog/talentcatalog/blob/staging/CONTRIBUTING.md) for repository conventions and copyright headers.

The test TypeScript configurations expose Vitest global test types. Use `vi` for mocking and spying, and import Vitest utilities and types as needed. A small illustrative example:

```typescript
import {describe, expect, it, vi} from 'vitest';
import {Observable, of} from 'rxjs';

interface ExampleService {
    load: () => Observable<string>;
}

describe('service mock', () => {
    it('returns the expected result', () => {
        // Arrange
        const service: ExampleService = {
            load: vi.fn().mockReturnValue(of('ready'))
        };
        const result = vi.fn();

        // Act
        service.load().subscribe(result);

        // Assert
        expect(service.load).toHaveBeenCalledTimes(1);
        expect(result).toHaveBeenCalledWith('ready');
    });
});
```

The example illustrates mock syntax, not a new production test to add. In a real test, inject the mock service into the component or service under test using `TestBed.configureTestingModule({providers: [...]})` and assert the observable behaviour of that unit. For a real repository example, see [ChangePasswordComponent's spec](https://github.com/Talent-Catalog/talentcatalog/blob/staging/ui/admin-portal/src/app/components/account/change-password/change-password.component.spec.ts).

#### Mocking and spying

```typescript
const serviceMock = {
    load: vi.fn().mockName('Service.load')
};
serviceMock.load.mockReturnValue(of('ready'));

// When spying on an existing object, stub the behaviour explicitly if needed:
const spy = vi.spyOn(serviceMock, 'load').mockReturnValue(of('updated'));
```

Use `vi.fn()` for fake dependencies and `vi.spyOn()` to observe or replace existing methods. A new `vi.spyOn()` calls the original implementation by default, unlike Jasmine's default spy behaviour. Use `.mockReturnValue()`, `.mockImplementation()`, `.mockResolvedValue()` or `.mockRejectedValue()` as appropriate. For typed service mocks, use `import type {MockedObject} from 'vitest'` where the type reflects the actual mocked object, or define a narrow type for only the methods under test.

Keep each test independent. Create fresh mocks in `beforeEach` where appropriate, clean up resources and subscriptions, and do not leave fake timers or modified global APIs active. `vi.restoreAllMocks()` restores spies but does not reset standalone `vi.fn()` mocks; use fresh mocks or explicit `.mockClear()`/`.mockReset()` when appropriate.

#### Angular and asynchronous testing

- Continue using Angular's `TestBed`, `ComponentFixture`, `fixture.detectChanges()` and dependency-injection testing utilities. The runner initializes Angular's testing environment.
- Prefer explicit `async`/`await`, deterministic Observables and `fixture.whenStable()` when they match the unit's behaviour. Await or return asynchronous operations and verify their result.
- Existing Zone-based tests can use the configured Angular `fakeAsync`/`tick` integration. Do not combine that fake clock with `vi.useFakeTimers()` in the same test without verifying compatibility. Restore real timers after tests that use Vitest fake timers.
- Where a spec configures HTTP testing itself, register `provideHttpClient(...)` before `provideHttpClientTesting()` and verify outstanding requests with `HttpTestingController` as appropriate. Be aware of the Candidate Portal's shared providers before duplicating configuration.
- Assert actual user-visible or service behaviour. Do not remove assertions, catch and ignore unexpected errors, or skip tests merely to make CI green.

### Test configuration and shared setup

Each portal contains its own `angular.json`, `tsconfig.spec.json`, `package.json` and `package-lock.json`. The Angular test builder configures Vitest, jsdom and coverage. Use `npm test`/`npx ng test`, not a bare `vitest` command that bypasses Angular's configuration.

| Portal | Setup and configuration |
| --- | --- |
| Admin | [`test-setup.ts`](https://github.com/Talent-Catalog/talentcatalog/blob/staging/ui/admin-portal/src/test-setup.ts) and [`test-global-custom-elements.ts`](https://github.com/Talent-Catalog/talentcatalog/blob/staging/ui/admin-portal/src/test-global-custom-elements.ts): shared TC component stubs, Zone change detection, storage, document commands and Blob URL compatibility. |
| Candidate | [`test-setup.ts`](https://github.com/Talent-Catalog/talentcatalog/blob/staging/ui/candidate-portal/src/test-setup.ts): routing, translation, HTTP testing, local storage and common DOM API compatibility helpers. |
| Public | Angular test bootstrap and its testing build configuration; no custom global `setupFiles` entry at the migration snapshot. |

Do not import test setup files or mocks into production code. Before adding a global shim or shared stub, check whether the existing setup already supplies the required behaviour. Prefer a scoped mock inside the test when the requirement is specific to a single unit. All three testing build targets retain `zone.js/testing` and `zone.js/plugins/vitest-patch` for existing Zone-based tests.

### Coverage reports

Run this from the portal workspace:

```bash
npm run test:coverage
```

The runner prints a summary in the terminal and generates HTML and LCOV reports under `coverage/<portal>/`. For example:

| Portal | LCOV report (from repository root) |
| --- | --- |
| Admin | `ui/admin-portal/coverage/admin-portal/lcov.info` |
| Candidate | `ui/candidate-portal/coverage/candidate-portal/lcov.info` |
| Public | `ui/public-portal/coverage/public-portal/lcov.info` |

To review coverage locally, open the generated HTML report (typically `coverage/<portal>/index.html`) in a browser. On macOS, from `ui/admin-portal`:

```bash
open coverage/admin-portal/index.html
```

The HTML report shows covered and uncovered statements, branches, functions and lines. Use it to identify meaningful gaps in the changed code. CI uploads the LCOV reports to [Codecov](https://codecov.io/gh/Talent-Catalog/talentcatalog) using the separate portal flags. Do not commit generated coverage reports.

### Continuous integration (CI)

GitHub Actions runs the relevant portal suite when portal files, its workflow, `.nvmrc` or `codecov.yml` change on a pull request to `staging`/`master` or a push to `staging`.

| Portal | Workflow |
| --- | --- |
| Admin | [tc-admin-portal-test.yml](https://github.com/Talent-Catalog/talentcatalog/blob/staging/.github/workflows/tc-admin-portal-test.yml) |
| Candidate | [tc-candidate-portal-test.yml](https://github.com/Talent-Catalog/talentcatalog/blob/staging/.github/workflows/tc-candidate-portal-test.yml) |
| Public | [tc-public-portal-test.yml](https://github.com/Talent-Catalog/talentcatalog/blob/staging/.github/workflows/tc-public-portal-test.yml) |

Each workflow uses the pinned Node version, `npm ci`, and `npm run test:coverage` with `CI=true`. Codecov uploads use the configured portal flag and fail the workflow on upload errors. [`codecov.yml`](https://github.com/Talent-Catalog/talentcatalog/blob/staging/codecov.yml) defines the existing reporting configuration; its project and patch statuses are informational, not newly introduced enforced coverage thresholds. The workflows try to archive coverage/test result files on failure when those files exist.

Before opening a PR, run the unit tests for the affected portal. Run all three suites when modifying shared testing infrastructure. Review failing tests, unexpected unhandled errors, skipped tests and coverage changes in the CI logs. An upload step passing means that the report was accepted for processing; check the commit on Codecov for the final displayed result when needed.

### Troubleshooting

| Issue | What to check |
| --- | --- |
| Angular CLI or dependency errors | Use the repository's `.nvmrc`, enter the correct portal directory, and run `npm ci`. Check `npx ng test --help` for supported options. |
| No tests found | Check the `--include` path relative to the current portal, quote the glob, and confirm the file is under `src/` and named `*.spec.ts`. |
| `jasmine` or `.and.returnValue` is not defined | Use `vi.fn()`, `vi.spyOn()` and `.mockReturnValue()` instead of Jasmine-only APIs. |
| `localStorage` is undefined or inaccessible | Check the portal's test setup and the difference between `window.localStorage` and `globalThis.localStorage`. Avoid changing production storage code simply to satisfy the test DOM. |
| `matchMedia`, `scrollIntoView`, `ImageData`, `URL.createObjectURL`, media or canvas APIs fail | Check existing test-only shims; mock the required API locally when appropriate. jsdom does not implement all browser features. Use a real-browser Playwright test for genuine rendering/media behaviour. |
| Angular duplicate component/pipe matching (for example, NG0300 or NG0313) | Inspect shared TestBed setup and test-local declarations/imports. Do not declare a real component or pipe alongside a conflicting stub. |
| Zone/fakeAsync or ProxyZone errors | Run through Angular's test builder, check the testing target and Zone polyfills, and avoid combining conflicting timer mechanisms. |
| Tests pass individually but fail together | Check shared mocks, timers, storage, subscriptions and asynchronous work. Restore spies and global state; reproduce with the full suite. |
| Unhandled errors despite passing assertions | Await asynchronous operations, provide appropriate Observable success/error responses and complete pending HTTP requests. Inspect the stack trace; do not suppress unexpected errors. |
| Missing LCOV / Codecov failures | Run the coverage script, check the expected `coverage/<portal>/lcov.info` path and inspect the Codecov upload step. Check CI's secret/configuration through the maintainers; never commit tokens. |

When investigating failures, start with the exact spec using `--include`, inspect the first relevant stack trace, reproduce with watch mode, and finally rerun the full suite with coverage. In IntelliJ, use an npm run configuration for the relevant portal and add the Angular CLI test arguments as needed.

### Unit tests versus end-to-end tests

Vitest is used for frontend unit tests. It does not replace real-browser end-to-end tests or prove that a feature works in Safari, Chrome, Firefox or on mobile devices. The Candidate Portal's Playwright scripts and tests remain separate under `ui/candidate-portal/playwright-tests/`.

For Candidate Portal E2E, from `ui/candidate-portal`:

```bash
npm run e2e:install
npm run e2e
```

Follow the existing E2E setup, authentication and test-environment instructions elsewhere on this Wiki before running the suite. Backend and performance testing are also separate; retain the existing documentation for those workflows.

### Further reading

- [Angular testing documentation](https://angular.dev/guide/testing)
- [Vitest documentation](https://vitest.dev/guide/)
- [Vitest mocking guide](https://vitest.dev/guide/mocking.html)
- [TC-1610 migration report](https://github.com/Talent-Catalog/talentcatalog/blob/staging/docs/testing/karma-jasmine-to-vitest.md)
- [Legacy Protractor to Playwright migration](https://github.com/Talent-Catalog/talentcatalog/blob/staging/docs/testing/legacy-protractor-to-playwright.md)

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