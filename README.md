# Playwright-Java-Cucum-Demober

[![Java CI with Maven](https://github.com/hendisantika/Playwright-Java-Cucum-Demober/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/Playwright-Java-Cucum-Demober/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Playwright](https://img.shields.io/badge/Playwright-1.65-2EAD33?logo=playwright)
![Cucumber](https://img.shields.io/badge/Cucumber-8.1-23D96C?logo=cucumber)

BDD end-to-end test automation demo using **Playwright for Java** and **Cucumber**, running against the
[Swag Labs](https://www.saucedemo.com/) demo shop with the Page Object Model pattern.

## Tech Stack

| Tool                                  | Version |
|---------------------------------------|---------|
| Java (JDK)                            | 25      |
| Maven                                 | 3.9+    |
| Playwright for Java                   | 1.65.x  |
| Cucumber (java + junit)               | 8.1.x   |
| Jackson (JSON for Cucumber reports)   | 3.x     |
| ExtentReports                         | 5.x     |

## Project Structure

```
src/test
├── java/com/hendisantika
│   ├── pages/              # Page Objects (BasePage, LoginPage, ItemsPage, CheckoutPage)
│   ├── runner/TestRunner   # Cucumber JUnit runner
│   └── stepdefinitions/    # Step definitions (glue)
└── resources/features      # Gherkin feature files (Login, BuyProduct)
```

## Scenarios

| Feature    | Scenario                                   | Tag          |
|------------|--------------------------------------------|--------------|
| Login      | Login with correct credentials             | –            |
| Login      | Login with locked-out user is rejected     | `@SmokeTest` |
| BuyProduct | Buy a product end-to-end through checkout  | `@End2End`   |

## Prerequisites

- JDK 25 (e.g. Temurin)
- Maven 3.9+
- Internet access (Playwright downloads browser binaries on the first run)

## Running the Tests

```bash
# Run the full suite (headless Chromium)
mvn clean package

# Only run the test phase
mvn test

# Run by tag
mvn test -Dcucumber.filter.tags="@SmokeTest"

# Use another browser: Chromium | Firefox | Webkit
mvn test -Dbrowser=Firefox
```

Default system properties are set in the `maven-surefire-plugin` configuration in `pom.xml`:

| Property         | Default                       |
|------------------|-------------------------------|
| `browser`        | `Chromium`                    |
| `applicationUrl` | `https://www.saucedemo.com/`  |
| `executionMode`  | `Local`                       |

## Reports

After a run, reports are generated in `target/`:

- `target/cucumber-reports` – Cucumber HTML report
- `target/jsonreport.json` – Cucumber JSON report
- `target/junitreport.xml` – JUnit XML report
- `target/surefire-reports` – Surefire results

## CI/CD

- **GitHub Actions** (`.github/workflows/maven.yml`) builds and runs the suite on JDK 25 for every push and pull
  request to `main`, then submits the dependency graph.
- **Dependabot** (`.github/dependabot.yml`) keeps dependencies up to date:
  - Maven: daily, grouped (Cucumber, Jackson, SLF4J, ExtentReports, Maven plugins), commit prefix `chore(deps)`.
  - GitHub Actions: weekly, grouped into one PR, commit prefix `ci(deps)`.

## Author

**Hendi Santika** – [s.id/hendisantika](https://s.id/hendisantika) · Telegram [@hendisantika34](https://t.me/hendisantika34)
